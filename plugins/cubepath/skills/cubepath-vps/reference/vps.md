# cubecli vps

Manage VPS instances

## `cubecli vps addon remove`

Remove a billing add-on from a VPS

Remove a billing add-on from a VPS, for example the 10 Gbps port (vps-port-10g).

Billing for it stops at once and what was already charged is not refunded. The
port goes back to 1 Gbps shortly, with no restart and no downtime. To add the port
again, use the Addons tab of the server in the panel.

Usage: `cubecli vps addon remove <vps_id> <slug|uuid> [flags]`

- `-f, --force`: Skip confirmation

## `cubecli vps backup configure`

Configure backup settings for a VPS

Usage: `cubecli vps backup configure <vps_id> [flags]`

- `--disable`: Disable automatic backups
- `--enable`: Enable automatic backups
- `--hour int`: Schedule hour for backups (0-23) (default 3)
- `--max int`: Maximum number of backups to keep (default 3)
- `--retention int`: Retention period in days (default 7)

## `cubecli vps backup create`

Create a backup for a VPS

Usage: `cubecli vps backup create <vps_id> [flags]`

- `-n, --notes string`: Notes for the backup

## `cubecli vps backup delete`

Delete a VPS backup

Usage: `cubecli vps backup delete <vps_id> <backup_id> [flags]`

- `-f, --force`: Skip confirmation prompt

## `cubecli vps backup list`

List backups for a VPS

Usage: `cubecli vps backup list <vps_id>`

## `cubecli vps backup restore`

Restore a VPS from a backup

Usage: `cubecli vps backup restore <vps_id> <backup_id> [flags]`

- `-f, --force`: Skip confirmation prompt

## `cubecli vps backup settings`

Show backup settings for a VPS

Usage: `cubecli vps backup settings <vps_id>`

## `cubecli vps change-password`

Change VPS root password

Usage: `cubecli vps change-password <vps_id> [flags]`

- `-p, --new-password string`: New root password (required)

## `cubecli vps console`

Open a console session (valid for 5 minutes)

Open a console session on a running VPS. Use the console from the CubePath
panel (my.cubepath.com).

Usage: `cubecli vps console <vps_id>`

## `cubecli vps create`

Create a new VPS instance

Create a new VPS instance from an OS template (--template) or from a
snapshot of your organization (--snapshot, see "cubecli snapshot list").

A snapshot can be deployed in any location, on a plan whose disk is at least
the snapshot disk. Custom cloud-init and apps are not available with a
snapshot: on Linux only the hostname, user, password and SSH keys are applied
and the machine-id is regenerated; Windows keeps the SID and licence of the
source server. Up to 3 servers can deploy from one snapshot at the same time.

Usage: `cubecli vps create [flags]`

- `--addon stringSlice`: Billing add-on to contract at deploy, by slug (repeatable), e.g. vps-port-10g
- `--availability-group string`: UUID of the availability group to place the VPS in
- `--backups`: Enable backups
- `--firewall intSlice`: Firewall group IDs (repeatable)
- `--ipv4`: Enable IPv4 (default true)
- `--ipv6`: Enable public IPv6 (default true)
- `--label string`: VPS label
- `--network int`: Network ID
- `--no-backups`: Disable backups
- `--no-ipv4`: Disable IPv4
- `--no-ipv6`: Disable public IPv6 (requires --network)
- `--password string`: Root password
- `--project int`: Project ID (required)
- `--snapshot string`: UUID of a snapshot to deploy instead of a template (see cubecli snapshot list)
- `-c, --cloudinit string`: Cloud-init configuration or file path
- `-l, --location string`: Location name (required)
- `-n, --name string`: VPS name (required)
- `-p, --plan string`: Plan name (required)
- `-s, --ssh intSlice`: SSH key IDs (repeatable)
- `-t, --template string`: Template name (required unless --snapshot)

## `cubecli vps destroy`

Destroy a VPS instance

Usage: `cubecli vps destroy <vps_id> [flags]`

- `--keep-ips`: Keep floating IPs
- `--release-ips`: Release floating IPs
- `-f, --force`: Skip confirmation

## `cubecli vps iso list`

List available ISOs for a VPS

Usage: `cubecli vps iso list <vps_id>`

## `cubecli vps iso mount`

Mount an ISO to a VPS

Usage: `cubecli vps iso mount <vps_id> <iso_id>`

## `cubecli vps iso unmount`

Unmount the ISO from a VPS

Usage: `cubecli vps iso unmount <vps_id>`

## `cubecli vps list`

List VPS instances

Usage: `cubecli vps list [flags]`

- `-l, --location string`: Filter by location
- `-p, --project int`: Filter by project ID

## `cubecli vps move-project`

Move a VPS to another project in the same organization

Usage: `cubecli vps move-project <vps_id> [flags]`

Aliases: move

- `-p, --project int`: Target project ID (required)

## `cubecli vps network attach`

Attach a VPS to a private network in its location

Attach a VPS to a private network. An address is picked automatically
(see 'vps show'); restart the VPS to apply the change.

Usage: `cubecli vps network attach <vps_id> [flags]`

- `--network int`: Private network ID (required)

## `cubecli vps network detach`

Detach a VPS from its private network

Usage: `cubecli vps network detach <vps_id> [flags]`

- `-f, --force`: Skip confirmation prompt

## `cubecli vps plan list`

List available VPS plans

Usage: `cubecli vps plan list`

## `cubecli vps power reset`

Reset a VPS instance

Usage: `cubecli vps power reset <vps_id>`

## `cubecli vps power restart`

Restart a VPS instance

Usage: `cubecli vps power restart <vps_id>`

## `cubecli vps power start`

Start a VPS instance

Usage: `cubecli vps power start <vps_id>`

## `cubecli vps power stop`

Stop a VPS instance

Usage: `cubecli vps power stop <vps_id>`

## `cubecli vps protection`

Enable or disable destruction protection

Usage: `cubecli vps protection <vps_id> [flags]`

- `--disable`: Disable destruction protection
- `--enable`: Enable destruction protection

## `cubecli vps reinstall`

Reinstall a VPS with a new template

Usage: `cubecli vps reinstall <vps_id> [flags]`

- `-f, --force`: Skip confirmation
- `-t, --template string`: Template name (required)

## `cubecli vps resize`

Resize a VPS instance

Move a VPS to another plan.

Without --grow-disk only CPU and RAM change and the disk stays as it is, so
the resize is reversible: you can go back to a smaller plan as long as its
included disk still fits the current disk. With --grow-disk the disk also
grows to the size the new plan includes. Growing the disk is permanent:
disks never shrink.

Usage: `cubecli vps resize <vps_id> [flags]`

- `--grow-disk`: Also grow the disk to the new plan's size (permanent); without it only CPU and RAM change and the disk stays
- `-f, --force`: Skip confirmation
- `-p, --plan string`: New plan name (required)

## `cubecli vps show`

Show VPS details

Usage: `cubecli vps show <vps_id>`

## `cubecli vps spot`

Show the spot block of a VPS: interruption notice and risk

Show the spot block of a spot VPS: the interruption notice in progress, if any,
and the interruption risk (normal or elevated).

When a notice is open the server is deleted at "Action at" (a graceful ACPI
shutdown is sent then) and at the latest at "Hard stop at". In that case the
command exits with status 3, so a script can tell it apart from "no notice" (0)
and from errors (1):

  cubecli vps spot 12345 --json > /dev/null; [ $? -eq 3 ] && ./fail-over.sh

Fails if the server is not a spot instance. See the full history with
"cubecli spot interruptions --vps <id>".

Usage: `cubecli vps spot <vps_id>`

## `cubecli vps ssh-key add`

Add SSH keys to a VPS

Usage: `cubecli vps ssh-key add <vps_id> <ssh_key_id>...`

## `cubecli vps ssh-key remove`

Remove an SSH key from a VPS

Usage: `cubecli vps ssh-key remove <vps_id> <ssh_key_id>`

## `cubecli vps template list`

List available VPS templates

Usage: `cubecli vps template list`

## `cubecli vps update`

Update a VPS instance

Usage: `cubecli vps update <vps_id> [flags]`

- `--label string`: New label
- `-n, --name string`: New name
