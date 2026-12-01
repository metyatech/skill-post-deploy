# skill-post-deploy

Agent skill for verifying deployments after code changes to globally linked
packages, running services or daemons, and scheduled tasks. It checks that the
intended revision is loaded and that affected user workflows succeed through
their normal entrypoints. Deployment health, process state, tests, and version
output are supporting evidence; they do not prove user-visible behavior.

## What it verifies

- Detects linked packages, services, daemons, and scheduled tasks associated
  with the changed repository.
- Rebuilds or restarts the affected deployment and verifies its loaded
  revision.
- Selects the primary and materially adjacent user workflows based on changed
  contracts and risk.
- Exercises those workflows with safe test data and checks observable output,
  persisted state, relevant side effects, and correlated runtime evidence.
- Records scenarios that cannot be run safely as `NOT RUN`, including the
  reason and residual risk, and cleans up only owned test data.

## Install

```bash
npx skills add metyatech/skill-post-deploy --yes --global
```

## When it triggers

Use after code changes affect a repository installed globally through
`npm link`, a running service or daemon, or a scheduled task. The skill guides
the agent to inspect deployment state and verify affected behavior using the
actual user-facing CLI, UI/API, or supported task trigger.

## Example deployment checks

Use each platform's supported tools and the repository's documented commands.
These checks establish deployment state; follow them with the affected user
workflow.

For a globally linked Node.js CLI, inspect global links and rebuild with the
repository's build script:

```bash
npm ls -g --depth=0
npm run build
```

For a Windows service, inspect its status with PowerShell. Run
`Restart-Service` only when the user has explicitly authorized that exact
restart action. Otherwise, do not restart; record the deployment action as
`NOT RUN`, including the reason and residual risk. Do not claim completion if
the intended revision remains unloaded.

```powershell
Get-Service -Name 'ExampleService'
Restart-Service -Name 'ExampleService'
Get-Service -Name 'ExampleService'
```

For a scheduled task, inspect its registered action. Use only a supported
non-production or otherwise safe test trigger with dedicated test inputs. Do
not change the registered definition without explicit authorization for that
exact change, and never run a live production schedule merely to test a
deployment.

## Verification flow

<!-- markdownlint-disable MD013 -->
```mermaid
flowchart TD
 A[Detect linked package, service or scheduled task] --> B[Identify target revision, runtime and affected workflows]
 B --> C[Select primary and material adjacent scenarios]
 C --> D{Is the intended revision loaded?}
 D -->|No| E{Is the required restart or task-definition change explicitly authorized?}
 E -->|No| F[Leave existing resources unchanged; record NOT RUN and residual risk]
 E -->|Yes| G[Apply only the authorized change with its supported manager]
 G --> D
 D -->|Yes| H{Safe test identity and non-destructive entrypoint available?}
 H -->|No| I[Record NOT RUN and residual risk; do not claim complete]
 H -->|Yes| J[Capture pre-state and use the normal user entrypoint]
 J --> K[Assert observable output, persisted state and relevant side effects]
 K --> L[Recheck loaded revision and correlated runtime evidence]
 L --> M[Clean owned test data and report evidence]
```
<!-- markdownlint-enable MD013 -->

## License

[MIT](LICENSE)
