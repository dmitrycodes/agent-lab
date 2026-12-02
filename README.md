# agent-lab

Definitions of the agents and workspaces I run on my local [agentlab](https://github.com/giantswarm/agentlab)
lab (`agentlab-3`), so a rebuilt lab can be restored from git. A personal project. No
secrets live here: the model login is a Secret in the cluster.

## Layout

One directory per purpose. A purpose has one workspace and the agents that work in it.

```
<purpose>/
  workspace.json                 input of x_workspace-manager_create_workspace
  agents/<agent-name>/
    agent.json                   input of x_agent-manager_create_agent
    prompt.md                    the system prompt; bin/render-agent puts it into agent.json
bin/render-agent                 prints an agent.json with its prompt filled in
```

Agent names are unique across the whole lab namespace, so they start with their purpose
(`backstage-pr-reviewer`). Workspace names are unique too.

| Purpose | Workspace | Agents |
|---|---|---|
| `backstage` | `dmitrycodes/backstage`, `dmitrycodes/backstage-plans` | `backstage-pr-reviewer` |

## Prerequisites

- The workspace GitHub App is installed on every repository a workspace lists.
- The model config the agent names exists on the lab (`chatgpt-subscription`).

## Apply

Through muster as the signed-in lab user. In a Claude Code session with the lab's muster
added (`claude mcp add --transport http muster https://muster.lab3.127.0.0.1.nip.io:8444/mcp`):

1. `x_workspace-manager_create_workspace` with `<purpose>/workspace.json`, then
   `x_workspace-manager_get_workspace <name>` until `lastSync.result` is `Succeeded`.
2. `x_agent-manager_create_agent` with the output of `bin/render-agent <agent directory>`,
   then `x_agent-manager_get_agent_status <name>` until it is Ready.
3. `x_workspace-manager_authorize_workspace <name>`, and sign in if it asks.
4. `x_agent-manager_start_session <agent>` with the workspace grant and the first message.

Change an existing agent with `x_agent-manager_update_agent`, an existing workspace with
`x_workspace-manager_update_workspace`, then update the file here to match.
