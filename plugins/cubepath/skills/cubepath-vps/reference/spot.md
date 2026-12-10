# cubecli spot

Spot instances: interruptions, capacity and event rules

## `cubecli spot capacity`

Show which spot plans can be ordered and how often they were interrupted

Show, for each spot plan and location, whether it can be ordered now and how
often its servers were interrupted over the last 30 days (a band such as <5%,
5-10% or >20% of instance-months). It is information about the platform, the same
for every organization.

Usage: `cubecli spot capacity [flags]`

- `--location string`: Only this location code, for example us-mia-1
- `--plan string`: Only this spot plan name

Examples:

```
  cubecli spot capacity --location us-mia-1
  cubecli spot capacity --plan gp.small.spot
```

## `cubecli spot interruptions`

List the spot interruptions of the organization, newest first

List the spot interruptions of the organization, newest notice first, also for
servers that are already deleted.

States: notified (notice in progress), completed (deleted by CubePath),
completed_by_customer (you deleted it during the notice) and cancelled (the
interruption did not go ahead).

--since and --before take an RFC 3339 time and compare with the notice time.
With more results than --limit, the command prints the --before value of the
next page.

Usage: `cubecli spot interruptions [flags]`

Aliases: interruption

- `--before string`: Only notices before this RFC 3339 time (pagination)
- `--limit int`: Results per page, 1 to 200 (default 50)
- `--project int`: Only servers of this project id
- `--since string`: Only notices at or after this RFC 3339 time
- `--state string`: Only this state: notified, completed, completed_by_customer or cancelled
- `--vps int`: Only this VPS id

Examples:

```
  cubecli spot interruptions --state notified
  cubecli spot interruptions --vps 12345 --since 2026-12-01T00:00:00Z --limit 100
```

## `cubecli spot rules create`

Create a spot event rule

Create a rule that sends spot events to an event destination (uuid or name). The
destination must be active. Without --project the rule covers every project.

Usage: `cubecli spot rules create [flags]`

- `--destination string`: Event destination uuid or name (required)
- `--disabled`: Create the rule disabled
- `--events stringSlice`: Events: notice, interrupted, risk, cancelled (comma separated) (required)
- `--name string`: Rule name (1 to 64 characters) (required)
- `--project int`: Only servers of this project id (default: the whole organization)

Examples:

```
  cubecli spot rules create --name failover --destination ops-hook --events notice,interrupted
  cubecli spot rules create --name risk-ch --destination ops --events risk --project 7 --disabled
```

## `cubecli spot rules delete`

Delete a spot event rule (uuid or name)

Usage: `cubecli spot rules delete <rule> [flags]`

- `-f, --force`: Skip confirmation

## `cubecli spot rules list`

List the spot event rules

Usage: `cubecli spot rules list`

## `cubecli spot rules update`

Change the name, events or state of a spot event rule (uuid or name)

Change a rule. The destination and the project of a rule cannot change: delete
the rule and create another. --events replaces the whole list.

Usage: `cubecli spot rules update <rule> [flags]`

- `--disable`: Disable the rule
- `--enable`: Enable the rule
- `--events stringSlice`: New events: notice, interrupted, risk, cancelled
- `--name string`: New name
