---
name: post-deploy
description: Use when a change affects an existing deployment, such as a globally installed or linked package, service, daemon, or scheduled task, to confirm the deployed revision and affected behavior in the actual runtime.
---

# Post-deploy verification

Follow global `engineering-standards`, `quality-and-verification`, and
`command-execution` for deployment, verification, and safety requirements.

1. Identify the deployments affected by the change, using known configuration
   and targeted read-only inspection. Do not enumerate unrelated deployments.
   If none are affected, no post-deploy checks are needed.
2. Confirm the intended revision is actually installed or loaded, as applicable.
   If it is not, use the documented update or rebuild procedure. Require
   action-specific authorization before disrupting, reconfiguring, replacing,
   or stopping an existing service or daemon, or changing a registered task.
   Check the result and loaded revision. If authorization is missing, record
   `NOT RUN`; if the action fails or the revision remains unloaded, record
   `FAILED` and stop. Reassess before any separately justified disruptive retry.
3. For deployed behavior changes, exercise affected and materially adjacent
   workflows through their normal user-facing entrypoints. Select only the
   necessary scenarios and observable outcomes, including relevant persistence
   and downstream effects. Process, version, health, and test-suite results
   alone do not establish user-facing behavior. Reuse sufficient evidence.
4. Use safe test identities, data, and non-production triggers as needed.
   Never create real charges, send real customer communications, mutate real
   user data, or trigger live production schedules merely for verification.
   If a necessary safe path is unavailable, record `NOT RUN` rather than
   improvise. Clean up only verified task-owned test resources.

Report the verified revision and environment, relevant observable results, and
any failed or unrun required checks with reasons and residual risks. Do not
claim completion while the intended revision or required behavior is unverified.
