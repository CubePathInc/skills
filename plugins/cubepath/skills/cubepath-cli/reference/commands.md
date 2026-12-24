# cubecli command reference

Generated from the cubecli command tree with `cubecli docs markdown`. Do not edit by hand.

## Global flags

- `--json`: Output in JSON format
- `--profile string`: Profile to use (overrides CUBE_PROFILE and current profile)
- `-v, --verbose`: Enable verbose output

## Command groups

- `alert`: Manage cloud alerts and their notification channels
- `auth`: Log in, log out and inspect credentials
- `availability-group`: Manage VPS availability groups
- `baremetal`: Manage baremetal servers (a server is named by its uuid)
- `cdn`: Manage CDN zones and distribution
- `config`: Configure CubeCLI
- `ddos-attack`: Manage DDoS attack information
- `ddos-mitigation`: Manage DDoS protection of Premium floating IPs
- `dns`: Manage DNS zones and records
- `feedback`: Send feedback to CubePath
- `firewall`: Manage VPS firewall groups
- `floating-ip`: Manage floating IPs
- `kubernetes`: Manage Kubernetes clusters
- `lb`: Manage load balancers
- `lists`: Manage Managed Lists (IP lists used by CDN rules, DDoS profiles, API tokens and managed databases)
- `location`: Manage locations
- `login`: Log in to CubePath and store the credentials in a profile
- `logout`: Revoke the session of a profile and remove its credentials
- `managed-database`: Manage managed databases (MySQL, PostgreSQL, Valkey, ClickHouse, Apache Kafka)
- `mcp`: Connect the CubePath MCP server to your AI agents
- `nat-gateway`: Manage NAT gateways
- `network`: Manage networks
- `objectstorage`: Manage Object Storage buckets, access keys and replication (S3 compatible)
- `org`: Inspect your organization
- `profile`: Manage authentication profiles
- `project`: Manage projects
- `skills`: Install the CubePath skills for AI coding agents
- `snapshot`: Manage VPS snapshots
- `spot`: Spot instances: interruptions, capacity and event rules
- `ssh-key`: Manage SSH keys
- `stream`: Manage CubePath Stream: video libraries, uploads, player and analytics
- `transcoder`: Manage video transcoding jobs
- `update`: Update CubeCLI to the latest version
- `version`: Show CubeCLI version
- `vps`: Manage VPS instances
