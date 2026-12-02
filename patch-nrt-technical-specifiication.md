This consolidated design implements a Tail-Recursive AWX Workflow with Upfront List, Dual-Gate Control, and Checkpoint Resume. Each interface runs as an independent AWX Workflow Job linked by a shared session_id and a persistent JSON ledger (session_ID.json).
1. Launch Inputs (Workflow Survey & API Variables)
Configure the Main Workflow Template with Prompt on Launch enabled for Variables (extra_vars) and an AWX Survey with two optional fields:
| Variable | Source | Purpose |
|---|---|---|
| interface_list | Survey (Manual Run #1) | Upfront list of interfaces and their Prod/Test parameters (YAML/JSON or Git file path) |
| resume_session_id | Survey (Manual Restart) | Existing session_id to resume a stopped or failed session; leave blank for a new run |
| session_id | API only (Auto-loop) | Passed automatically by Node 6 to chain Run #2, Run #3, and beyond |
| current_index | API only (Auto-loop) | Zero-based index passed by Node 6 to select the next interface |
2. End-to-End 6-Node Workflow Topology
 * Node 1 — Init, Load & Resume (JT):
   * New manual run (blank session_id and resume_session_id): Validates interface_list, generates a new session_id, creates session_ID.json with status: "IN_PROGRESS" and next_index: 0, and records the active awx_workflow_job_id.
   * Manual resume (resume_session_id provided): Opens session_ID.json, verifies status is not COMPLETED, queries the AWX API to ensure last_workflow_job_id is not still running, updates status to "IN_PROGRESS", and sets current_index = next_index.
   * Auto-looped run (session_id and current_index provided via API): Opens session_ID.json, updates last_workflow_job_id, and loads interfaces[current_index].
   * All runs: Publishes the selected interface's parameters downstream using ansible.builtin.set_stats (per_host: false, aggregate: false).
 * Node 2 — Existing Menu Automation Pipeline:
   * Executes Sanity Checks → Deployment → Execution → Verification (Production and Test) → Comparison using the variables exported by Node 1.
 * Node 3 — Record Iteration Result (JT — On Success):
   * Appends the current interface's Prod status, Test status, comparison outcome, and workflow job ID to the results array in session_ID.json.
   * Does not increment next_index yet, keeping the checkpoint safe until Approval 1 passes.
 * Node 4 — Approval 1: Accept Interface Result? (Approval Node):
   * Deny (Reject): No failure handler attached → workflow terminates immediately as Failed.
   * Approve: Proceeds to Approval 2.
 * Node 5 — Approval 2: Continue to Next Interface? (Approval Node):
   * Deny (Stop): Follows the On Failure edge to Send Summary Email JT.
   * Approve (Continue): Follows the On Success edge to Next Iteration Controller JT.
 * Node 6A — Send Summary Email (JT — Approval 2 On Failure):
   * Verifies via AWX API that Approval 2 was manually denied (not timed_out: true); fails the job if it timed out.
   * Increments next_index to current_index + 1, sets status to "PAUSED" (or "COMPLETED" if no interfaces remain), and emails the consolidated summary of all completed results—including the session_id and next pending interface for easy restart.
   * Succeeding on this failure-handler branch marks the overall AWX workflow as Successful.
 * Node 6B — Next Iteration Controller (JT — Approval 2 On Success):
   * Increments next_index to current_index + 1 in session_ID.json.
   * If more interfaces remain: Calls awx.awx.workflow_launch (wait: false) on the same Workflow Template, passing only session_id and current_index: next_index. Current run finishes Successful.
   * If the last interface just finished: Marks status: "COMPLETED", invokes the summary email task automatically, and finishes Successful.
3. Approval Decision Matrix & Restart Behavior
| User Action / Event | Approval 1 | Approval 2 | AWX Run Status | Saved Ledger State | What Happens on Restart (resume_session_id) |
|---|---|---|---|---|---|
| Accept & Continue | Approve | Approve | Successful | IN_PROGRESS, next_index + 1 | Auto-loops immediately; manual resume blocked while active |
| Stop Early | Approve | Deny | Successful (handled failure) | PAUSED, next_index + 1 | Resumes cleanly at the next pending interface |
| Reject Result | Deny | (Not reached) | Failed | next_index unchanged | Retries the rejected interface |
| Pipeline Error / Crash | (Not reached) | (Not reached) | Failed | next_index unchanged | Retries the failed interface |
| Approval 2 Timeout | Approve | Timed Out | Failed (caught by guard) | next_index unchanged | Retries or lets operator re-run safely |
| Last Interface Done | Approve | Approve | Successful | COMPLETED | Resume rejected ("Session already completed") |
4. Session Ledger Schema (session_ID.json)
{
  "session_id": "menu-20261202-a1b2",
  "status": "PAUSED",
  "next_index": 2,
  "last_workflow_job_id": 4103,
  "interfaces": [
    { "interface_name": "IF_01", "prod_ver": "2.4", "test_ver": "2.5" },
    { "interface_name": "IF_02", "prod_ver": "1.8", "test_ver": "1.9" },
    { "interface_name": "IF_03", "prod_ver": "3.1", "test_ver": "3.2" }
  ],
  "results": [
    {
      "index": 0,
      "interface_name": "IF_01",
      "prod_status": "PASS",
      "test_status": "PASS",
      "comparison": "MATCH",
      "awx_workflow_job_id": 4102
    },
    {
      "index": 1,
      "interface_name": "IF_02",
      "prod_status": "PASS",
      "test_status": "PASS",
      "comparison": "MATCH",
      "awx_workflow_job_id": 4103
    }
  ]
}

5. Mandatory AWX Settings & Guardrails
 * Enable Concurrent Jobs (Allow Simultaneous): Required on the Main Workflow Template so Node 6B can trigger Run N+1 while Run N is still completing.
 * Fire-and-Forget Launch (wait: false): Prevents Run N from holding an execution pod open while waiting for Run N+1.
 * Protect Variable Precedence: On API-triggered loops, pass only session_id and current_index in extra_vars. Never pass interface-level parameters at launch, or they will override set_stats from Node 1.
 * Approval 2 Timeout Guard: Always inspect the AWX API timed_out flag at the start of Send Summary Email so an abandoned approval fails instead of sending a Stop summary as Success.
 * Concurrency Lock on Resume: Check last_workflow_job_id status via the AWX API in Node 1 before resuming so two users cannot run the same session simultaneously.
 * Scoped AWX Credential: Attach a least-privilege Controller credential (Execute on this Workflow Template + read access to workflow node/job status) to Node 1, Node 6A, and Node 6B.
