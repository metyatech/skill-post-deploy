---
name: post-deploy
description: Use after code changes that affect a globally linked package, running service or daemon, or scheduled task. Trigger to verify the deployed revision and affected user workflows in their real runtime; not for general development, CI setup, or initial deployment.
---

# Post-deploy verification

Verify that deployed changes work through the user workflows they affect.
Process and version checks support this verification but cannot replace it.

## Detect and scope

1. Detect globally linked packages by enumerating the package manager's global
   links and matching resolved paths to the changed repository. Inspect running
   processes and service-manager entries for services or daemons that reference
   the repository. Inspect registered scheduled-task definitions and their
   commands or configuration for repository references. Identify each deployed
   revision or version, runtime environment, affected user-visible behavior,
   and the normal user-facing entrypoint.
2. Select the primary workflow affected by the change and materially adjacent
   workflows based on changed contracts, shared components, blast radius, and
   risk. Do not exercise unrelated workflows.
3. Before execution, define scenario preconditions and concrete expected
   outcomes: user-visible output or state, expected persisted data or artifact,
   relevant downstream side effect or event, and useful correlated runtime
   evidence. Include normal success and only relevant boundary, failure, retry,
   reload, or persistence cases.

## Rebuild and exercise workflows

1. Rebuild linked packages and service components using their repository
   procedures. Build to an isolated or non-live output location where feasible.
   Use read-only inspection to check the loaded revision before changing any
   existing deployment.
2. Restart, reconfigure, replace, or stop a pre-existing or shared service or
   daemon only when the user explicitly authorized that exact action. Mutate a
   registered scheduled-task definition only when that exact change is needed
   and explicitly authorized. A general request to verify or deploy is not
   action-specific authorization.
3. If a required service or task change lacks explicit authorization, leave
   pre-existing resources unchanged. Do not restart, stop, reconfigure, mutate
   the task definition, or trigger production work. Record the required action
   as `NOT RUN`, with the reason and residual risk. Do not claim completion when
   the intended revision is not loaded.
4. Apply only the authorized change with the supported service or task manager.
   Check whether the action succeeded and whether the intended revision or
   version is loaded before exercising workflows. Record supporting evidence
   such as process identity, service status, listener state, version output, or
   correlated logs as applicable.
5. If the action fails or the intended revision remains unloaded, mark the
   deployment action `FAILED`, record its failure reason and residual risk, and
   stop. Do not automatically repeat a disruptive action. Before any separately
   justified retry, reassess the current state and confirm the action-specific
   authorization still covers it. Do not claim completion while the intended
   revision is not loaded.
6. Once the intended revision is loaded, execute each selected scenario through
   the normal user-facing entrypoint: a CLI command, UI or API flow, or
   supported safe task trigger. Do not substitute unit or integration suites,
   internal methods, health endpoints, process or port checks, or version output
   for this workflow exercise; they are supporting evidence only. Never trigger
   a live production schedule or use production inputs merely to test a
   deployment.
7. Compare observed output and state with the predeclared assertions. Verify
   relevant persistence and downstream effects, recheck the loaded revision,
   and correlate runtime evidence to the exercised scenario.

## Protect data and clean up

- Use dedicated test accounts, tenants, and records, and sandbox or
  non-billable routes where available. Capture relevant pre-state and compare
  it with post-state.
- Never create real charges, send real customer communications, destroy or
  mutate real user data, or trigger live scheduled jobs with production inputs
  for verification. Use supported safe triggers or test mode.
- If a safe identity and non-destructive entrypoint are unavailable, do not
  improvise. Mark the scenario `NOT RUN`, record why and the residual risk, and
  do not claim complete post-deploy verification.
- Remove only task-owned test records and artifacts after verifying ownership.
  Preserve user data and pre-existing resources; report cleanup failures.

## Report and completion

Report the deployed commit or version and environment; process or service
evidence; normal entrypoint; each scenario's status, expected and observed
outcomes, persistence and downstream assertions; test-data cleanup; and
unverified scope with residual risks. Completion requires both confirmation
that the running instance reflects the intended revision and observable success
through the affected user workflow. A failed scenario or an unverified required
workflow is not complete.

Use these contracts to plan scenarios and report evidence:

```ts
type DeploymentKind = 'linked-cli' | 'service' | 'daemon' | 'scheduled-task';
interface DeploymentActionEvidence {
  required: boolean;
  explicitlyAuthorized: boolean;
  action: string;
  status: 'NOT REQUIRED' | 'COMPLETED' | 'FAILED' | 'NOT RUN';
  notRunReason?: string;
  failureReason?: string;
}
interface WorkflowScenario {
  id: string;
  normalEntryPoint: string;
  preconditions: string[];
  action: string;
  expectedObservableOutcomes: string[];
  observedOutcomes: string[];
  safeTestData: string;
  cleanup: string;
  status: 'PASS' | 'FAIL' | 'NOT RUN';
  notRunReason?: string;
}
interface PostDeployEvidence {
  kind: DeploymentKind;
  deployedRevision: string;
  environment: string;
  loadedRevisionVerified: boolean;
  deploymentAction: DeploymentActionEvidence;
  scenarios: WorkflowScenario[];
  residualRisks: string[];
}
```
