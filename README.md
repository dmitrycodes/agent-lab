# agent-lab

Definitions of the agents and workspaces I run on my local [agentlab](https://github.com/giantswarm/agentlab)
lab (`agentlab-3`), and the lab's own values overlays, so a rebuilt lab can be restored
from git. A personal project. No secrets live here: the model login is a Secret in the
cluster, and the lab's `agentlab.yaml` (users, passwords, secret references) is not
committed.

## Layout

One directory per purpose. A purpose has one workspace and the agents that work in it.

```
<purpose>/
  workspace.json                 input of x_workspace-manager_create_workspace
  agents/<agent-name>/
    agent.json                   input of x_agent-manager_create_agent
    prompt.md                    the system prompt; bin/render-agent puts it into agent.json
lab/                             values overlays for the lab itself (see below)
bin/render-agent                 prints an agent.json with its prompt filled in
bin/apply-agent                  creates or updates an agent from its directory
```

Agent names are unique across the whole lab namespace, so they start with their purpose
(`backstage-pr-reviewer`). Workspace names are unique too.

| Purpose | Workspace | Agents |
|---|---|---|
| `backstage` | `dmitrycodes/backstage`, `dmitrycodes/backstage-plans` | `backstage-pr-reviewer` |

## Apply agents and workspaces

Prerequisites: the workspace GitHub App is installed on every repository a workspace
lists, the model config the agent names exists on the lab (`chatgpt-subscription`), and
`muster` is signed in to the lab (`muster auth status`, context `lab3`).

A workspace, then wait until `lastSync.result` is `Succeeded`:

```sh
muster call x_workspace-manager_create_workspace --json "$(cat backstage/workspace.json)"
```

An agent. `apply-agent` updates an existing agent, `--create` makes a new one, and
`--dry-run` writes nothing:

```sh
bin/apply-agent --dry-run --create backstage/agents/backstage-pr-reviewer
bin/apply-agent --create backstage/agents/backstage-pr-reviewer
bin/apply-agent backstage/agents/backstage-pr-reviewer          # later changes
```

Updating is two calls, because agent-manager splits it: `update_agent` takes the identity
fields (description, `systemMessage`, `modelConfig`, ...) and `update_agent_access` the
reach fields (`toolset`, `harness`, `defaultWorkspace`, `defaultToolchains`, ...).
`apply-agent` splits `agent.json` between them and refuses a field neither takes.

Then `x_workspace-manager_authorize_workspace backstage`, signing in if it asks. A tool's
parameters are printed by `muster call describe_tool --name <tool>`.

## The lab overlays (`lab/`)

Values overlays for `platform.valuesFiles` in the lab's `agentlab.yaml`. They merge like
`helm -f`: maps merge, **lists replace**. Before overriding a list, look for a dedicated
key in the chart's values (the kagent controller's `env` holds the sign-in settings).

| File | What it sets |
|---|---|
| `lab/mcp-kubernetes-one-replica.yaml` | one replica of mcp-kubernetes |
| `lab/toolchains.yaml` | enables toolchains: agent-manager's `toolchains.repository` and the kagent controller's `sessionToolImageRepositories`. Agents then mount tool images at `/opt/kagent/tools/<name>`, for example `github` (gh) and `data` (jq) through `defaultToolchains` |

Wire them into the lab by listing their absolute paths in `agentlab.yaml`:

```yaml
platform:
    valuesFiles:
        - <path to this repository>/lab/mcp-kubernetes-one-replica.yaml
        - <path to this repository>/lab/toolchains.yaml
```

Apply and check:

```sh
agentlab platform --lab agentlab-3 --open=false --trust=false    # the releases roll
agentlab status --lab agentlab-3                                  # names each overlay and what it sets
muster call x_agent-manager_get_info -o json | jq .capabilities.toolchains    # true
```

`agentlab coding-test --part toolchains --harness codex --toolchains github --lab agentlab-3`
proves a session mounts the toolchain. It runs a mock model in a Linux container, so it
needs a static linux/amd64 build of `agentlab`, passed with `--mockllm-binary`. That
binary is not in this repository (about 100 MB); mine lives at
`~/work/agentlab-lab/bin/agentlab-linux-amd64`.

## After a rebuild

1. Recreate the lab (`agentlab up`) and put the two overlay paths back under
   `platform.valuesFiles`, then run `agentlab platform` as above.
2. Create each workspace and agent as in the first section.
3. Authorize each workspace again and check an agent with a short session.
