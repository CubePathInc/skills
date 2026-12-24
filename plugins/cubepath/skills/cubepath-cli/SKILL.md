---
name: cubepath-cli
description: Use cubecli, the CubePath Cloud command-line tool, to inspect and manage CubePath infrastructure. Covers installation, login and profiles (one per organization), JSON output, finding project/location/plan/SSH key IDs, confirmations for destructive actions, common API errors, working as a project collaborator (limited to some projects and levels) or with an API token limited to projects and reading the organization's commercial plan (Free, Pro, Business, Enterprise) with cubecli org plan. Load it whenever the user mentions CubePath, cubecli or api.cubepath.com, before using any other cubepath-* skill.
---

# cubecli basics

`cubecli` is the official CLI for CubePath Cloud (VPS, baremetal, private networks,
NAT gateways, floating IPs, load balancers, DNS, CDN, Kubernetes, Object Storage,
Stream video on demand).
Every other `cubepath-*` skill builds on the rules here.

The exact commands and flags are in [reference/](reference/commands.md), generated
from cubecli itself. Check them there or with `cubecli <group> <command> --help`
instead of guessing a flag.

## 1. Check the CLI and the session

```bash
cubecli version
cubecli auth status --json
```

- **Not installed**: tell the user and offer the install command. Do not run it
  without their OK:
  `curl -fsSL https://raw.githubusercontent.com/CubePathInc/cubecli/main/install.sh | sh`
- **No profile, or "logged out"**: ask the user to run `cubecli login` themselves
  in their terminal. It asks for an API token (created at
  https://my.cubepath.com/organization/tokens) or opens a browser, so it cannot
  be completed by you.
- **`env_token: true`**: `CUBE_API_TOKEN` is set and overrides every profile.

`auth status` also shows the commercial plan of the active profile's
organization (Free, Pro, Business or Enterprise, with its renewal or end date).
In `--json` the active profile has `"plan": null` on Free, the plan block of the
API otherwise, and no `plan` key when the API could not be reached. Details in
section 8.

Never ask for, print, copy or store API tokens or OAuth tokens. Never read or edit
`~/.cubecli/config.json`. If credentials are missing, the user logs in.

## 2. Profiles and organizations

A profile holds the session of one organization. Before changing anything,
confirm you are in the right one:

```bash
cubecli auth status              # * marks the active profile
cubecli --profile work vps list  # one command against another profile
```

If the user names a company, brand or account, pick the matching profile with
`--profile` on every command rather than switching the active one with
`cubecli profile use`, which would affect their other terminals.

`Access: read-only` means the session can list but not create or change
resources. Ask the user to log in again with `cubecli login <profile>` and grant
write access. `Access: unusable` means the profile must be logged in again with
`cubecli login <profile> --token`.

## 3. Always use `--json`

Tables are for humans and truncate. Pass `--json` and parse the result
(for example with `jq`):

```bash
cubecli project list --json | jq '.[].project | {id, name}'
```

The JSON is the raw API response, and its shape varies by command. Inspect it
first (`jq 'keys'` or `jq '.[0]'`) before writing a filter. Some list filters
(such as `vps list --project`) only apply to the table output. Filter the JSON
yourself.

## 4. Resolve IDs before creating anything

Create commands take IDs and exact names. Look them up and never invent them:

| Needed | Command | Where in the JSON |
|---|---|---|
| Project ID (`--project`) | `cubecli project list --json` | `.[].project.id` (each entry also lists its `vps`, `baremetals`, `networks`) |
| Location name (`--location`) | `cubecli location list --json` | `.vps.locations[].location_name`, e.g. `eu-bcn-1`, `us-hou-1`, `us-mia-1` (also `.baremetal`, `.loadbalancer`, `.cdn`) |
| SSH key IDs (`--ssh`) | `cubecli ssh-key list --json` | `.sshkeys[] \| {id, name}` |
| VPS plan (`--plan`) | `cubecli vps plan list --json` | `.locations[].clusters[].plans[]`: `plan_name`, `cpu`, `ram` (MB), `storage` (GB), `price_per_hour`, `status` (2 in stock, 1 out of stock) |
| VPS template (`--template`) | `cubecli vps template list --json` | `.operating_systems[].template_name`, e.g. `debian-12`, `ubuntu-24` |

Plans are per location: check the plan is in stock **in the chosen location**.

If there are several projects and the user did not say which, ask. If none
exists, propose `cubecli project create --name <name>`.

## 5. Destructive and billable actions

Before running any command that deletes data, interrupts service or costs money,
show the user exactly what will happen (resource name, ID, plan and monthly
price when known) and wait for an explicit yes:

- `destroy`, `delete`, `release`, `reinstall`, `restore`, `remove-node`,
  `power stop|reset`, `reset-bmc`, `unassign`
- `create`, `deploy`, `acquire`, `resize`, `add-nodes` (billable)

Commands that delete ask for confirmation on stdin, which you cannot answer.
After the user confirms in the conversation, add `--force` (or `-f`). Never add
it before they confirm, and never loop over resources deleting them in bulk
without listing them first.

## 6. Asynchronous operations

Creating or changing servers, clusters and gateways returns immediately with a
status such as `deploying`. The work continues in the background. Poll the
`show` command every 15 to 30 seconds until the status settles (`active`, or
`failed`) rather than assuming it is ready:

```bash
cubecli vps show <vps_id> --json | jq -r '.status'
```

Operations on a resource that is still deploying, resizing or has a task pending
are rejected (HTTP 409 or 400). Wait and retry.

## 7. Errors

cubecli prints the API's `detail` message. Common ones:

| Message | What to do |
|---|---|
| `Account not verified` | The organization needs a payment method. The user adds it in the dashboard. |
| `Insufficient balance...` (402) | The organization must top up its balance. |
| `... limit reached. Your {tier} tier allows...` (403) | Tier quota. The user must remove resources or ask support for more. |
| `Plan '...' is currently out of stock` | Suggest another plan or location from the plan list. |
| `session ... expired or was revoked` | The user runs `cubecli login <profile>`. |
| 403 on a write | Read-only session or the member lacks the permission in that organization. A project collaborator: see section 9. |
| 404 on a project resource | It does not exist, or (project collaborator) it is in a project the user does not reach. See section 9. |
| 429 | Rate limited. Wait before retrying and do not retry in a tight loop. |

## 8. Organization plan

Each organization has a commercial plan: Free, Pro, Business or Enterprise.
Read it with:

```bash
cubecli org plan          # alias: cubecli organization plan
cubecli org plan --json
```

It shows the plan, its status (`pending_payment`, `active`, `past_due`,
`lapsed`), the billing interval (`monthly`, `quarterly`, `semiannually`,
`yearly`), the price in USD for that interval, the current period, the renewal
or end date, any plan or interval change or cancellation scheduled for the end
of the period, the monthly plan credit and the plan invoices. Plans are always
priced and billed in USD.

`--json` returns the API response unchanged:

| Field | Meaning |
|---|---|
| `.subscription` | `null` on Free; else `status`, `plan.code`/`plan.name`, `billing_interval`, `amount_usd` (one full interval), `current_period_start`/`current_period_end` (UTC, end exclusive = renewal date), `cancel_at_period_end`, `next_plan`, `next_billing_interval` |
| `.scheduled_change` | The next change of terms (`plan`, `billing_interval`, `effective_at`, `amount_usd`), or `null` |
| `.next_renewal` | `date`, `amount_usd`, `billing_interval` of the next unpaid period, or `null` when the plan ends |
| `.invoices[]` | Plan invoices: `invoice_number`, `status`, `amount`, `currency` (`USD`), `due_date`, `kind`, `period_start`, `period_end` |
| `.credit` | `monthly_credit_usd`, `this_month_granted_usd`, `active_grants[]` |

The command only reads. Buying, upgrading, downgrading, changing the interval,
cancelling or resuming a plan is done by the user on the Plan page of the
dashboard (https://my.cubepath.com/organization/plan); there is no cubecli
command for it. A 403 means the member or token cannot see billing.

`cubecli org plan` ships in the cubecli release after 1.12.0; with an older
cubecli the command does not exist and `auth status` shows no plan.

## 9. If the user is a project collaborator

A project collaborator is a member of the organization who reaches only the
projects they were added to, each with a level. `cubecli login` prints
"Limited to your projects ('cubecli project list') and to your level on each."
and `cubecli project list` lists only those projects. The token itself carries
every permission cubecli asks for; **the API applies the limit on every call**,
using the user's projects and level at that moment, so a change of level or of
projects takes effect with no new login.

| Level | What it allows |
|---|---|
| Reader | Read what is in the project. |
| Editor | Also power on and off, create, change and manage the project's resources and use its credentials (kubeconfig, database passwords). Anything that costs money (new servers, plan changes, new clusters, databases, load balancers, buckets...) only works when an organization owner or admin turned on "Collaborators can create resources with cost". |
| Project lead | Also delete whole resources and move them to another project. On servers: the console, the root password, reinstall, SSH keys and rescue mode. Rotate or reset credentials (the CDN token secret, the passwords of database users) and copy or restore resources (restore a database, create a server from a snapshot, replicate a bucket, clone a firewall group). Manage the project's dedicated servers (console, reinstall, rescue, BMC reset, network, deploy with balance when the setting above is on); an Editor can still power them on and off. |

What to do:

- Work only with the IDs of `cubecli project list --json`. A resource of a
  project the user does not reach answers 404 (it does not exist for them),
  not 403. Do not look for it elsewhere, and do not try other IDs.
- A 403 on a write ("This action needs a higher level on this project." or
  "This action needs the Project lead level.") means the level is too low; a
  404 means the resource is in another project. Tell the user which level the
  action needs and that an owner or administrator of the organization can
  change it. Do not retry.
- A cost refused with "Creating resources with a cost is allowed by an
  organization administrator." is the organization setting, not a bug: ask the
  user to talk to an organization administrator.
- A login without write permissions tells a collaborator that writing needs the
  Editor or Project lead level on one of their projects. Once they have it, they
  run `cubecli login` again.
- `cubecli project create`, `update` and `delete` answer "Projects are managed
  by an organization administrator." The user asks an administrator.
- A collaborator signs in with `cubecli login` (browser) or uses an API token
  limited to their projects (next section). Support tickets show only the ones
  they opened.
- The MCP connection of a collaborator is limited the same way; write
  permissions are offered only for projects where the user is Editor or above.

## 10. API tokens limited to projects

An API token can be limited to some projects: an organization owner or admin
limits it when creating it, and a project collaborator creates their own, only
when an organization owner or admin allows it ("Collaborators can create API
tokens", off by default). The effective access is the creator's access at that
moment, cut to the token's scopes and to the token's projects. Projects created
after the token do not enter it. Never ask for the token's value.

- `cubecli login <profile> --token` and `cubecli auth status` print "Access:
  limited to N projects" (also for `CUBE_API_TOKEN`). "limited to some
  projects" means the token lacks the `account:read` scope, which gives the
  count.
- A project outside the token answers 404, the same as one that does not exist;
  organization-wide commands (billing, team, API tokens, floating IPs, alert
  channels, tickets) answer 403, and so do
  `cubecli project create`, `update` and `delete`. cubecli adds "the resource
  does not exist or is outside this token's projects". Do not retry with other
  IDs, and do not conclude a resource was deleted: it may only be outside the
  token.
- A command that creates something without `--project` answers "Project ID is
  required: pass --project with one of the token's projects". A limited token
  has no default project: use an ID of `cubecli project list --json`.
- A collaborator's token follows the organization setting: with it off, every
  collaborator token answers 403 "Collaborator tokens are paused" until an
  owner or admin turns it on again. Creating or widening a collaborator token
  with it off answers "Creating tokens is allowed by an organization
  administrator."
- `cubecli ssh-key create` works with a limited token, and the token deletes
  only the SSH keys its creator created.
- Do not limit the token of software that manages floating IPs: those routes
  are organization-wide.

## Other tools

- **MCP server**: the CubePath MCP server (`https://mcp.cubepath.com/mcp`)
  exposes the same operations as tools, for agents without a shell. If the user
  wants it, `cubecli mcp install` adds it to their agents; they then approve
  the access in the browser, where they choose the organizations (one or
  several) and permissions. With several organizations, write permissions are
  not preselected: the user ticks them on the consent screen and each change
  applies to the organization the request names.
- **Stream**: for video on demand (libraries, uploads, the embeddable player,
  subtitles, analytics), see the `cubepath-stream` skill.
- **Terraform**: for infrastructure the user wants versioned as code, see the
  `cubepath-terraform` skill.
