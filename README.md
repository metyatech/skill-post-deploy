# skill-post-deploy

Agent skill for verifying the revision and affected behavior of an existing
deployment in its actual runtime. It limits checks to affected deployments
and workflows, using the global quality and safety rules.

## Install

```bash
npx skills add metyatech/skill-post-deploy --yes --global
```

## When it triggers

Use after changes affecting a globally installed or linked package, running
service or daemon, or scheduled task. Confirm the intended revision is
installed or loaded; for behavior changes, exercise the affected user-facing
workflows safely. A push, process check, or health check alone is not enough.

## Example

For an affected globally linked Node.js CLI, use the repository's documented
build procedure and confirm that the invoked CLI resolves to the intended
revision. For a changed CLI behavior, invoke the affected command normally
with safe inputs and check its expected result. Inspect other deployments only
if the change affects them.

## License

[MIT](LICENSE)
