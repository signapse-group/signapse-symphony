# Symphony

Agent Jira reads and scheduler admission share one [dependency contract](elixir/README.md#jira-dependency-contract). Workflow updates reject missing repository runbook references before activation.

Symphony turns project work into isolated, autonomous implementation runs, allowing teams to manage
work instead of supervising coding agents.

[![Symphony demo video preview](.github/media/symphony-demo-poster.jpg)](https://player.vimeo.com/video/1186371009?h=5626e4b899)

_In this [demo video](https://player.vimeo.com/video/1186371009?h=5626e4b899), Symphony monitors a Linear board for work and spawns agents to handle the tasks. The agents complete the tasks and provide proof of work: CI status, PR review feedback, complexity analysis, and walkthrough videos. When accepted, the agents land the PR safely. Engineers do not need to supervise Codex; they can manage the work at a higher level._

> [!WARNING]
> Symphony is a low-key engineering preview for testing in trusted environments.

## Running Symphony

### Requirements

Symphony works best in codebases that have adopted
[harness engineering](https://openai.com/index/harness-engineering/). Symphony is the next step --
moving from managing coding agents to managing work that needs to get done.

### Option 1. Make your own

Tell your favorite coding agent to build Symphony in a programming language of your choice:

> Implement Symphony according to the following spec:
> https://github.com/openai/symphony/blob/main/SPEC.md

### Option 2. Use our experimental reference implementation

Check out [elixir/README.md](elixir/README.md) for instructions on how to set up your environment
and run the Elixir-based Symphony implementation. You can also ask your favorite coding agent to
help with the setup:

> Set up Symphony for my repository based on
> https://github.com/openai/symphony/blob/main/elixir/README.md

Each target repository owns its `WORKFLOW.md` configuration and agent prompt, including its
implementation, verification, and PR handoff rules. Symphony loads that file; optional agent skills
are maintained by the target repository independently of Symphony releases.
The [profile runtime contract](elixir/docs/profiles.md) defines how Signapse loads
multiple Jira profiles with independent settings and one upstream instructions branch per profile.
The grouped runtime pauses an affected profile after repeated infrastructure failures,
preserving its workspace and retry record. See [grouped host limits](ops/grouped/host-resources.md)
and the [shared browser lease](docs/grouped-browser-lease.md).
QA Resume and dispatch can proceed when the optional Playwright MCP is unavailable.
The dashboard shows eligible tasks waiting for worker capacity in the current runtime, excluding
dependency-blocked tasks; see [web dashboard](elixir/README.md#web-dashboard) for refresh semantics.

The retry queue shows the last admission hold alongside the previous worker failure and its UTC time when available.
The dashboard's **Update workflow** button can fast-forward the current service's clean target
checkout from `origin/main` while idle, validate and reload its workflow, and preserve issue clones.
See [workflow updates](elixir/README.md#workflow-updates) for supported changes and prerequisites.
Workflows with an active review task receive a fresh session and prompt when an agent crosses
the configured review boundary, while retaining the issue workspace.
Additional task phases, such as a Ready survey before implementation, can opt into
`tracker.session_boundary_states` without changing continuation for other workflows.
Reconciliation interrupts a running turn when it observes a configured boundary and waits for
confirmed session/worker stop before dispatching the next phase. Unconfirmed stops retain ownership;
restart during handoff requires operator-confirmed recovery. Polling leaves a delay before detection.
Boundary sessions use a per-session systemd cgroup on Linux, locally and over SSH;
a leased guard cleans up daemonized tools when the worker or connection disappears.
See [session containment](docs/codex-session-containment.md) for host prerequisites and recovery.

Tracker polling, retry lookups and admission refreshes run outside the scheduler mailbox.
Startup registration failures proven to precede process launch retry normally; uncertain process
stops still retain ownership for operator recovery.

Boundary sessions tolerate heartbeat gaps up to 60 seconds. Pending retries reserve
worker capacity; three consecutive heartbeat expiries pause their configured control group.

Deployments sharing a Codex account can opt into durable, shared runtime controls. A usage-limit
failure pauses all participating services, lets current turns finish, and requires an operator to
Resume after a successful quota check. The dashboard exposes the shared state without changing
tracker issue states; see [runtime controls](elixir/README.md#shared-runtime-controls) for setup.

For Jira Subtask workers, see the [Jira configuration and execution example](elixir/README.md#routed-jira-subtask-workflows).

Updates to this repository's `main` deploy the verified Linux Burrito artifact to the four Signapse
server services after CI and build succeed. Deployment restarts agents immediately and rolls back
the service configuration if startup or health checks fail. See the [CD handoff](docs/symphony-cd-handoff.md)
for one-time access setup and operational checks.

---

## License

This project is licensed under the [Apache License 2.0](LICENSE).
