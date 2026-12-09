# Command execution flow trace
_Exported on 09/12/2026 at 14:25:02 GMT+5:30 from Grok Build (3.33.23)_

---

**User**

Trace the execution flow for this command:

`bgagent submit --repo owner/repo --task "Fix a typo in a README file."`

Focus on task submission and intake.

Find:

1. Which CLI file and function handle the command?
2. Which API endpoint is called?
3. Which backend handler receives the request?
4. What validations and checks happen before compute resources are started?
5. Where and how is the task stored?
6. How is the orchestrator triggered?
7. What response does the CLI receive?

For each step, provide:

- Exact file path and function name.
- What happens in that function.
- Which function or component is called next.

Follow actual function calls through the source code. Don't rely only on documentation.

Don't guess or assume behaviour. Discuss with me anything that you cannot verify.

Keep the response concise and structured.


---

**Grok Build**

Here is the trace for `bgagent submit --repo owner/repo --task "Fix a typo in a README file."`, read from the source. All paths are relative to the repo root.

## 1. CLI: parse, validate, build the request
**`cli/src/commands/submit.ts` → `makeSubmitCommand()` → the `.action(async (opts) => …)` callback.** `cli/src/bin/bgagent.ts:78` registers the command (`program.addCommand(makeSubmitCommand())`).

- **Local checks.** `--repo` and `--task` are present, and no numeric or attachment options are set, so every other check is skipped.
- **Workflow.** `--repo` is set and there is no `--workflow`, `--pr` or `--review-pr`, so `workflowRef = DEFAULT_CODING_WORKFLOW_ID`. This is `coding/new-task-v1`, according to the code comment at lines 210–226. I did not open `cli/src/types.ts` to confirm the constant's value.
- **Body.** It builds `{ repo, task_description, workflow_ref }`.
- **Next:** `new ApiClient()`, then `client.createTask(body, opts.idempotencyKey)`.

## 2. API client and endpoint
**`cli/src/api-client.ts` → `ApiClient.createTask()` (line 203) → private `request()` (line 118).**

- `createTask` calls `request('POST', '/tasks', req, headers)`. It adds an `Idempotency-Key` header only if you passed `--idempotency-key`.
- `request()` sets `Authorization: await getAuthToken()` (a Cognito token). It sets `X-API-Key` instead if `BGAGENT_API_KEY` is set.
- It builds the URL from `config.api_url + path` and sends it with `fetch`.

**Endpoint:** `POST {api_url}/tasks`. The API URL already contains the stage, for example `/v1/`.

## 3. API Gateway to Lambda
**`cdk/src/constructs/task-api.ts:934`** has `tasks.addMethod('POST', new apigw.LambdaIntegration(createTaskFn, …), cognitoAuthOptions)`.

- The route is protected by a `CognitoUserPoolsAuthorizer` (line 593).
- A `RequestValidator` with `validateRequestBody: true` is defined at line 597. I saw it declared, but I did not check that a JSON model is attached to this method, so I don't know what it enforces.
- `createTaskFn` is a `NodejsFunction` at line 666. I did not open its `entry` option. By its name and the handler file it should be `cdk/src/handlers/create-task.ts`, but that is inferred.

## 4. Handler entry
**`cdk/src/handlers/create-task.ts` → `handler(event)`.**

- It calls `extractUserId(event)` (`shared/gateway.ts:51`), which reads `authorizer.claims.sub`. If that is missing, it returns 401.
- It calls `parseBody()` (`shared/validation`). Invalid JSON returns 400.
- It reads the `Idempotency-Key` header.
- It calls `createTaskCore(body, { userId, teamIds: extractUserGroups(event), channelSource: 'api', channelMetadata, idempotencyKey }, requestId)`. Any thrown error becomes a 500.

## 5. Validation and admission
**`cdk/src/handlers/shared/create-task-core.ts` → `createTaskCore()` (line 141).** These checks run in order, before any compute is started:

1. **Workflow.**
   - `isValidWorkflowRef` and `resolveWorkflowRef` resolve the workflow, with a 400 for an unknown ref or an unsatisfiable `@version` pin.
   - `disallowedWorkflowModel` rejects a pinned model that is not on the allow-list.
2. **Repo.**
   - `requiresRepo` and `isValidRepo` check the repo field.
   - `lookupRepo(repo)` (`shared/repo-config.ts:157`) does a DynamoDB `GetItem` on the RepoTable. Not found, or a status other than `active`, returns **422 `REPO_NOT_ONBOARDED`**.
   - If a lookup fails with an error, it throws, so there is no fail-open path. The exception is when `REPO_TABLE_NAME` is unset, where the gate is disabled with a warning.
   - The same lookup reads the blueprint's `approval_gate_cap`, which is bounds-checked (503 if invalid).
3. **Inputs.**
   - `hasTaskSpec`: `coding/new-task-v1` needs `one_of: [issue_number, task_description]` (`agent/workflows/coding/new-task-v1.yaml:39-40`). Your `--task` satisfies it.
   - `validatePrNumber`, `isValidTaskDescriptionLength`, `validateMaxTurns`, `validateMaxBudgetUsd`, `validateAttachments`, and the approval timeout, sleep-after and `initial_approvals` checks.
4. **Idempotency.** This runs only when a key is given. It queries the `IdempotencyIndex` GSI and replays the original task through `replayResponse` (no new write, no orchestrator call). A key owned by another user gets 409.
5. **Budget.** `checkBudgetAdmission()` returns 429 `BUDGET_EXCEEDED` for a hard stop, and 503 if the check itself fails (fail-closed).
6. **Guardrail.** If `GUARDRAIL_ID` and `GUARDRAIL_VERSION` are set, `ApplyGuardrailCommand` screens the task description. An intervention returns 400, and a Bedrock error returns 503 (fail-closed).
7. **Attachments.** Skipped for your command.

## 6. Storage
Still in `createTaskCore`:

- **Task ID and branch.** It generates `taskId = ulid()` and a branch name from `generateBranchName(taskId, description)`. `isPrTask` is false for this workflow, so the branch is not `pending:pr_resolution`.
- **Status.** It sets `initialStatus = SUBMITTED`. That would be `PENDING_UPLOADS` only if there were presigned attachments.
- **Task record.** A `PutCommand` to `TASK_TABLE_NAME` writes the record with `ConditionExpression: 'attribute_not_exists(task_id)'` (line 828).
  - The `TaskRecord` holds `task_id`, `user_id`, `status`, `repo`, `task_description`, `workflow_ref`, `resolved_workflow`, `branch_name`, `channel_source: 'api'`, `status_created_at`, timestamps, `approval_gate_cap`, `approval_gate_count: 0` and `microvm_sleep_after_s`.
- **Event.** A best-effort `task_created` event goes to `TASK_EVENTS_TABLE_NAME`. A failure is logged and not fatal.

## 7. Orchestrator trigger
Still in `createTaskCore`, step 8: if `initialStatus === SUBMITTED` and `ORCHESTRATOR_FUNCTION_ARN` is set, it calls `lambdaClient.send(new InvokeCommand({ FunctionName, InvocationType: 'Event', Payload: {"task_id": …} }))`. This is an **asynchronous fire-and-forget** invoke.

- If the invoke fails, the error is only logged and the task is still returned with 201. The task would then stay in `SUBMITTED`. I did not look for a sweeper that picks it up.
- If `ORCHESTRATOR_FUNCTION_ARN` is unset, nothing is invoked and nothing is logged.

**`cdk/src/handlers/orchestrate-task.ts`** exports `handler = withDurableExecution(durableHandler)`. Its steps run in this order:

1. `load-task`
2. `load-blueprint`
3. `admission-control`: when concurrency is at capacity, the task is `QUEUED`, not failed.
4. `pre-flight`: `runPreflightChecks`
5. `hydrate-context`: `hydrateAndTransition`, which moves the task to `HYDRATING`.
6. `start-session`: resolves the compute strategy and starts the runtime.

Compute only starts at step 6, so the orchestrator's admission control, pre-flight and hydration also run before compute. I only read down to the start of `start-session` in this file. Further steps are out of scope for intake.

## 8. Response to the CLI
`createTaskCore` returns `successResponse(201, toTaskDetail(taskRecord), requestId)`. It returns 202 with `upload_instructions` and `task_expires_at` only for presigned attachments.

Back in `request()`, a non-2xx status becomes an `ApiError` with the `error.message (code)` text. For 2xx, `createTask` returns `res.data`.

In the `submit` action:

- **No upload instructions:** it skips the upload branch.
- **Without `--wait`:** it prints `formatTaskDetail(task)`, or `formatJson(task)` with `--output json`, and the command ends.
- **With `--wait`:** it calls `waitForTask(client, task.task_id)`, prints the final task, and sets `process.exitCode = exitCodeForStatus(...)`.

## Things I could not verify
- **API Gateway request model:** whether the `RequestValidator` has a JSON schema for `POST /tasks`.
- **`createTaskFn` entry file:** I inferred `create-task.ts` and did not read the `entry` option.
- **Env wiring:** that `ORCHESTRATOR_FUNCTION_ARN` is set on `createTaskFn` in a normal deploy. `task-api.ts:652` sets it conditionally on `props.orchestratorFunctionArn`. I did not check the stack that passes that prop.
- **Recovery path:** what recovers a task stuck in `SUBMITTED` after a failed orchestrator invoke.
- **CLI constant:** the value of `DEFAULT_CODING_WORKFLOW_ID` in `cli/src/types.ts`.

I can follow any of these next, or continue into `admissionControl`, `runPreflightChecks` and `hydrateAndTransition`.

---

**User**

I've followed the request up to `orchestrate-task.ts`. Now I want to understand what happens next.
Trace the flow until a PR is created.

Mainly look at:
- What each orchestrator step does.
- How the compute environment is chosen and started.
- How the repo is cloned and the branch is created.
- How the agent gets the task and makes changes.
- How tests, commits and PR creation happen.

Show me the files and functions involved, in order. Explain anything important that is not obvious from the code.
be crisp 

---

**Grok Build**

Now the core `run_task` and the workflow runner.

Here is the flow from `orchestrate-task.ts` to the PR, in order. I read the code for each step, and I list the parts I did not verify at the end.

## A. Orchestrator (`cdk/src/handlers/orchestrate-task.ts`)

`durableHandler` is a Lambda durable-execution workflow. Each `context.step` is checkpointed, so a step is not re-run once it has succeeded.

| Step | Function (`shared/orchestrator.ts` unless noted) | What it does |
|---|---|---|
| `load-task` | `loadTask` | Reads the task row. |
| `load-blueprint` | `loadBlueprintConfig` (line 381) | Merges the per-repo RepoTable config with platform defaults. This is where `compute_type` is chosen: `resolveRepositoryBackend(repoConfig.compute_type, DEPLOYED_COMPUTE_TYPE)` in `shared/compute-backend.ts`. |
| `admission-control` | `admissionControl` (line 191) | A conditional DynamoDB update on the concurrency table. It increments `active_count` only if it is below `MAX_CONCURRENT`. Otherwise `queueTask` sets the task to `QUEUED` and the function returns without starting anything. |
| `pre-flight` | `runPreflightChecks` (`shared/preflight.ts:358`) | Checks external dependencies (repo, GitHub access) before a runtime is used. Failure calls `failTask` and emits a `preflight_failed` event. |
| `hydrate-context` | `hydrateAndTransition` (line 577) | Moves `SUBMITTED` → `HYDRATING`. `hydrateContext` (`shared/context-hydration.ts`) builds the prompt. Then it resolves attachments and registry assets, and builds the payload. |
| `start-session` | `resolveComputeStrategy` → `startSessionWithRetry` → `strategy.startSession` | Starts the compute, then `transitionTask(HYDRATING → RUNNING)` stores `session_id`, `compute_type` and `compute_metadata`. |
| `await-agent-completion` | `pollTaskStatus` (line 957) | Polls DynamoDB until the agent writes a terminal status. |
| `finalize` | `finalizeTask` (line 1036) | Emits events, releases concurrency, and deletes the ECS or MicroVM payload object. |

**Not obvious from the code:**
- **Payload.** The payload that `hydrateAndTransition` builds is the agent's whole input. It includes `repo_url`, `task_id`, `branch_name`, `prompt`, `max_turns`, `hydrated_context`, `resolved_workflow` and `cedar_policies`.
- **Default backend.** `compute_type` defaults to `agentcore` when neither the repo nor the deployment names one.
- **Pre-flight.** It exists so a bad repo or token fails before a runtime is billed.
- **Restart safety.** `start-session` has guards against double launches. ECS uses `clientToken: taskId`, and the MicroVM path has its own claim and reap logic.

## B. Compute selection and start (`shared/compute-strategy.ts`, `shared/strategies/`)

`resolveComputeStrategy` is a switch on `compute_type`:

- **`agentcore`** → `agentcore-strategy.ts: startSession`.
  - It generates a UUID `sessionId` and calls `InvokeAgentRuntimeCommand` with the body `{input: payload}` and `runtimeUserId: userId`.
  - The call returns once the agent accepts the task. The agent works in the background.
- **`ecs`** → `ecs-strategy.ts: startSession` (line 136).
  - It writes the payload to S3, because ECS limits container overrides to 8 KB.
  - It calls `RunTaskCommand` on Fargate. A read-only workflow uses the smaller planning task definition.
  - The container command is a Python one-liner. It fetches the payload and calls `entrypoint.run_task_from_payload(p)`, so the web server is skipped.
- **`lambda-microvm`** → `lambda-microvm-strategy.ts: startSession` (line 663). The payload goes to S3 through `PutObjectCommand`. I did not read the rest of this path.

## C. Agent entry

- **AgentCore.** The `POST /invocations` handler in `agent/src/server.py` (`invoke_agent`, line 749) does four things:
  1. `_extract_invocation_params`.
  2. `_validate_required_params`, which returns 400 `TASK_RECORD_INCOMPLETE` if fields are missing.
  3. `_spawn_background`, which starts a thread running `_run_task_background`. That thread starts a heartbeat thread and calls `run_task`.
  4. It returns `"Task accepted"` immediately.
- **ECS.** `run_task_from_payload` in `agent/src/pipeline.py` (line 2053) calls the same `run_task`.
- **Status.** The agent itself writes the status. `run_task` calls `task_state.write_running` and `write_heartbeat` first, and the orchestrator only watches DynamoDB.

## D. `run_task` in `agent/src/pipeline.py` (line 1060)

All the code below is in `run_task`.

1. **Config.** `build_config` creates the task config.
2. **Prompt.** `HydratedContext.model_validate(hydrated_context)` validates the context, and `hc.user_prompt` becomes the prompt.
3. **Git identity.** It sets `GIT_AUTHOR_*`, `GIT_COMMITTER_*`, `GITHUB_TOKEN` and `GH_TOKEN` as environment variables. It does not write a git config.
4. **Clone and branch.** `setup_repo(config)` (`agent/src/repo.py:664`) does these in order:
   - `gh repo clone --no-upstream <repo> /workspace/<task_id>`.
   - Sets the remote to a plain https URL and configures `gh auth git-credential` as the credential helper.
   - Runs `_preflight_push_capability`, which fails in seconds if the token cannot push.
   - Runs `git checkout -b <branch>`. For this command the branch is `config.branch_name`, the platform's `bgagent/<taskId>/<slug>` from `generateBranchName`.
   - Runs `mise trust` and `mise install`.
   - Runs a baseline build and lint (`build_before` / `lint_before`), so later failures can be told apart from ones that were already there.
5. **Agent setup.** `build_system_prompt`, `configure_channel_mcp`, attachment download and `discover_project_config`.
6. **Run the agent.** `_execute_agent_step` calls `run_workflow(only_kinds={"run_agent"})` in `agent/src/workflow/runner.py`, which calls `runner.run_agent` (line 491).
   - It uses `ClaudeSDKClient` with `permission_mode="bypassPermissions"`.
   - It sets `cwd` to the repo and loads `setting_sources` from the repo's own Claude settings.
   - It runs a Cedar policy engine through PreToolUse hooks. This is the real safety control.
   - It sends the prompt with `client.query(prompt)`.
7. **Post-hooks.** These run in `run_task` if the agent did not ask for clarification (`needs_input`):
   - `reconcile_agent_branch` re-points the platform branch at the agent's HEAD if the agent switched branches.
   - `ensure_committed` makes a safety-net `git commit`.
   - `verify_build` and `verify_lint` run in `agent/src/post_hooks.py`.
   - `ensure_pr` (`post_hooks.py:658`).
8. **Result.** `_apply_post_hook_gates`, `_resolve_overall_task_status` and `_apply_delivery_gate` compute the status. `task_state.write_terminal` writes it. The orchestrator's `pollTaskStatus` then picks it up and `finalizeTask` runs.

## E. How the agent gets its task and makes changes

The prompt template is `agent/src/prompts/new_task.py`. It tells the agent to:
- read the repo first;
- implement the change;
- run the build and any tests, and report the results;
- commit and push often;
- run `gh pr create` itself.

The code has no step that edits files. The model does that through its tools.

## F. Tests, commit and PR

- **Commit and push by the agent.** The prompt tells the agent to run `git commit` and `git push -u origin <branch>`. If it leaves uncommitted changes, `ensure_committed` commits them with the message `chore(agent): save uncommitted work from session end`.
- **Tests and build.** The agent runs them itself, as the prompt asks. The platform then runs its own check, `verify_build`, using `build_command` or the default `mise run build`. Lint runs the same way. The workflow declares `gate: regression_only`. A build that was already red before the agent started does not fail the task.
- **PR.** `ensure_pr` (strategy `create` for this workflow) works in this order:
  1. It runs `_gh_pr_field(... "url")` to see whether the agent already opened a PR.
  2. If one exists, it pushes any remaining commits and corrects the base branch with `_reconcile_pr_base`.
  3. If none exists, it checks that there are commits beyond `origin/<default>`.
  4. It then runs `gh pr create --head <branch> --base <default>`. The title is the first commit subject, and the body has the task, the commits and the build and lint status.
- **Failed build.** A PR is still opened when the build fails, and the body shows FAIL. Whether the task is then marked failed depends on the gate rules in `_apply_post_hook_gates`.
- **Delivery gate.** If a `create` task reports success but has no PR and no commit, `_apply_delivery_gate` fails it.
- **PR URL.** `write_terminal` stores `pr_url` in the task record. The `pr_created` milestone is written with `progress.write_agent_milestone`.

## Not verified
- `lambda-microvm` internals, including what happens after the S3 payload write.
- How `github_token` reaches the agent's `build_config`. I did not trace the Secrets Manager lookup.
- The contents of `hydrateContext` (`context-hydration.ts`). I only saw how its output is used.
- The workflow-driven clone, build and PR steps listed in `new-task-v1.yaml`. In the code I read, `run_task` runs clone, build and PR inline, and only `run_agent` goes through `run_workflow`.
- `finalizeTaskOutcome` beyond the failure branches (lines 1091–1150).

I can go deeper on any of these.

---

**User**

Check how the system handles crashes, recovery and resource limits.

Look at:

- Task recovery if the agent or runtime crashes.
- Recovery if orchestrator invocation fails.
- Concurrent task limits.
- Runtime isolation and cleanup.

Show the relevant files and functions. Explain where each control is actually enforced, not just where it is configured.

Keep it short.


---

**Grok Build**

Here are the four areas, with the file and function where each control is enforced. I checked only the code paths below and list what I did not verify at the end.

## 1. Agent or runtime crashes

Four mechanisms cover this, and they overlap:

| Failure | Where it is caught | What happens |
|---|---|---|
| Python exception in the pipeline | `agent/src/pipeline.py`, the `except Exception` at the end of `run_task` (~line 1946) | `task_state.write_terminal(task_id, "FAILED", crash_dict)`, then it re-raises. `agent/src/server.py: _run_task_background` also has a backup failure write. |
| Container or process dies silently (AgentCore, MicroVM) | `pollTaskStatus` in `shared/orchestrator.ts` (line 957), using `evaluateAgentHeartbeat` in `shared/agent-heartbeat.ts` | Heartbeat check: a RUNNING task is stale when its heartbeat is over 240 s old (120 s grace after start). `finalizeTaskOutcome` then moves it to `FAILED` ("Agent session lost"). |
| ECS container exits | `orchestrate-task.ts`, the poll step | `computeStrategy.pollSession` calls `DescribeTasks`. A failed task fails the task at once, after 3 failed polls, or after 5 polls where the container exited 0 but DynamoDB never reached a terminal status. |
| Never leaves `SUBMITTED` or `HYDRATING`, or sits in `AWAITING_APPROVAL` | `cdk/src/handlers/reconcile-stranded-tasks.ts: failStrandedTask` | A scheduled Lambda (every 5 min per the construct's documented default, `stranded-task-reconciler.ts`) fails tasks older than 1200 s in `SUBMITTED` or `HYDRATING`, and older than 7200 s in `AWAITING_APPROVAL`. It also releases the concurrency slot. |
| Poll window runs out | `finalizeTaskOutcome` | `RUNNING` or `FINALIZING` becomes `TIMED_OUT`. `AWAITING_APPROVAL` and `HYDRATING` become `FAILED`. The window is 1020 polls at 30 s, about 8.5 h, and the durable execution timeout is 9 h (`task-orchestrator.ts`). |

**Not obvious:**
- **No automatic task retry.** There is no automatic retry of a crashed task. Only the start of a session is retried once, in `startSessionWithRetry`, and only for transient errors.
- **Stale heartbeats on AgentCore.** On a heartbeat or poll timeout for AgentCore and ECS, I found no `stopSession` call. In `orchestrate-task.ts` and the other handlers, `stopSession` appears only in these places:
  - the `start-session` step;
  - the MicroVM supervisor and finalize path (`stopMicrovmWithDiagnostics`);
  - cancel, through `stopTaskCompute`.
- **What this means.** The task is marked failed, but a hung AgentCore or ECS runtime is not actively stopped by the orchestrator. Whether something else bounds it (a runtime idle or max lifetime, an ECS task timeout) I did not find in the code. I searched `constructs` and `stacks` for `maxLifetime`, `idleRuntimeSessionTimeout` and `lifecycleConfiguration` and found nothing, though those settings may live elsewhere.

## 2. Orchestrator invocation fails

- **Where it is sent.** `create-task-core.ts` step 8 sends an async `InvokeCommand` (`InvocationType: 'Event'`). If the call throws, the error is only logged (`task.admitted.orchestrator_invoke_failed`). The API still returns 201.
- **Lambda retries.** `task-orchestrator.ts:833` sets `configureAsyncInvoke({ retryAttempts: 0 })` on the `live` alias. The code comments say this is to avoid a double run, with the durable execution handling retries instead.
- **What recovers the task.** The task stays in `SUBMITTED`, and `reconcile-stranded-tasks.ts` fails it after 1200 s. The same reconciler is the one named in `confirm-uploads.ts:553` for the same case.
- **Consequence.** There is no re-invoke. The task is failed and the user has to resubmit, after a wait of 20 minutes or more.
- **Inside the orchestrator.** Each step is checkpointed, and an exception in a step is retried by the durable execution. The `hydrate-context` and `start-session` steps call `failTask` first. That function releases the concurrency slot and moves the task to `FAILED`. Because the step then rethrows, the retry sees a task that is already terminal and does not start a session (see the status re-read in `start-session`).

## 3. Concurrent task limits

- **Enforcement.** `admissionControl` in `shared/orchestrator.ts:191` does a single DynamoDB conditional update on the concurrency table. It increments `active_count` only if `attribute_not_exists(active_count) OR active_count < :max`. Two simultaneous tasks cannot both pass the check, because DynamoDB applies the condition per item.
- **The limit value.** The limit is `MAX_CONCURRENT_TASKS_PER_USER`. The orchestrator code defaults it to 3. `stacks/agent.ts:666` hard-codes `maxConcurrentTasksPerUser = 10`, which is what a deployed stack passes, so the effective limit is 10 unless you change that line. The limit is per user, not global.
- **Over the limit.** The task goes to `QUEUED` through `queueTask` and no slot is held. `reconcile-admission-queue.ts` (scheduled) reads the free capacity, moves the oldest `QUEUED` tasks back to `SUBMITTED` and re-invokes the orchestrator. Admission is then checked again atomically.
- **Counter drift.** The slot is released by `decrementConcurrency` on every terminal path in `finalizeTaskOutcome`, and by `failTask` and the stranded reconciler. `reconcile-concurrency.ts` recounts active tasks (`SUBMITTED`, `HYDRATING`, `RUNNING`, `FINALIZING`) per user through the `UserStatusIndex` GSI. It corrects the counter when it differs, with a conditional write so it cannot overwrite a concurrent change.
- **Other limits.**
  - Per-user budget: `checkBudgetAdmission` at submit time, which returns 429.
  - `max_turns` and `max_budget_usd` go into the payload. The agent enforces them at run time through the Claude SDK. I did not trace that code.

## 4. Isolation and cleanup

- **Per-task compute.**
  - AgentCore: a fresh `runtimeSessionId` (UUID) per task in `agentcore-strategy.ts`.
  - ECS: one Fargate `RunTask` per task. The payload object in S3 is deleted in the `finalize` step (`deleteEcsPayload`). The bucket lifecycle rule is the backstop.
  - MicroVM: one MicroVM per task, stopped in `finalize` (`stopMicrovmWithDiagnostics`), with a service maximum of 8 hours.
- **Data access.** `agent/src/aws_session.py` assumes a per-task SessionRole tagged with `{user_id, repo, task_id}` when `AGENT_SESSION_ROLE_ARN` is set. It fails closed (`SESSION_SCOPING_FAILED`) if scoping was requested but cannot be built. The actual isolation depends on the IAM policy of that role, which I did not read.
- **Workspace.** `repo.py: _prepare_clone_dir` wipes `/workspace/<task_id>` before cloning. This is a safeguard for reused or persistent storage, not an end-of-task cleanup. I did not find a cleanup of the workspace at the end of a task.
- **Credentials.** `run_task` calls `clear_jira_task_credentials()` first, because AgentCore may reuse a process.
- **Shared process.** On AgentCore, the process can be reused across tasks, as that comment says. The reset of `hooks.reset_blocker_reason`, `reset_stuck_summary` and the Jira credentials happens at the start of `run_task`, so isolation between tasks on a shared process is by reset, not by separate processes.
- **Cancel.** `cancel-task-core.ts: stopTaskCompute` stops ECS (`StopTask`) and the others, best effort. It does nothing if no `session_id` has been written yet.

## Not verified
- Runtime-level time limits for AgentCore and ECS (see section 1).
- The scheduled-rule rates other than the documented defaults.
- The SessionRole's IAM policy.
- How the agent enforces `max_turns` and `max_budget_usd`.
- The MicroVM supervisor's own recovery logic (`shared/microvm/supervisor.ts`).

