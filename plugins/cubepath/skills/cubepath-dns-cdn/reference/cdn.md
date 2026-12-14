# cubecli cdn

Manage CDN zones and distribution

## `cubecli cdn bot-protection`

Set the bot protection mode and the AI crawler policy of a zone

Bot protection spots automated clients by their request fingerprint (tool user
agents, headless browsers, missing browser headers). Verified search engine
and monitoring crawlers are never touched.

Modes:
  off        nothing is done (default)
  log        requests that would be acted on are only recorded (see "cdn events --action monitored")
  challenge  suspicious requests get the JavaScript challenge
  block      suspicious requests are refused

The challenge answers HTTP 503 to clients that cannot run JavaScript (APIs,
mobile apps, webhooks). Try "log" first and except those requests with a WAF
rule of type bypass and {"skip": ["bot_protection"]}.

--ai-crawlers block refuses the known AI training and scraping crawlers.

Usage: `cubecli cdn bot-protection <zone_uuid> [flags]`

- `--ai-crawlers string`: allow or block the known AI crawlers
- `--mode string`: off, log, challenge or block

Examples:

```
  cubecli cdn bot-protection <zone_uuid> --mode log
  cubecli cdn bot-protection <zone_uuid> --mode challenge --ai-crawlers block
  cubecli cdn bot-protection <zone_uuid> --mode off
```

## `cubecli cdn cache limits`

Show the cache limits of a zone (read only)

Show the limits that apply to the cache of a zone and how much of them is used.
"no limit" means nothing is capped. The limits are set by CubePath; a request
that exceeds one is refused with a cdn_cache_limit error that names it.

Usage: `cubecli cdn cache limits <zone_uuid>`

Examples:

```
  cubecli cdn cache limits <zone_uuid>
  cubecli cdn cache limits <zone_uuid> --json
```

## `cubecli cdn cache purge`

Purge paths, path prefixes, cache tags, hostnames or the whole cache of a zone

Purge cached content on every edge location. Give exactly one of:
up to 100 paths starting with "/", the URL your visitors use even if a url_rewrite rule changes it (a trailing "*" purges every URL under a prefix),
--tag (up to 30 cache tags, needs the zone's cache tag header), --host (one or two
of the zone's hostnames) or --everything. Without --host, both the system and the
custom domain are purged.

Usage: `cubecli cdn cache purge <zone_uuid> [path...] [flags]`

- `--everything`: Purge the whole cache of the zone
- `--host stringSlice`: Purge the objects cached for this hostname of the zone (up to 2)
- `--tag stringSlice`: Purge the objects with this cache tag (repeat or comma separate, up to 30)

Examples:

```
  cubecli cdn cache purge <zone_uuid> /assets/app.css "/images/*"
  cubecli cdn cache purge <zone_uuid> --tag news --tag product-42
  cubecli cdn cache purge <zone_uuid> --host www.example.com
  cubecli cdn cache purge <zone_uuid> --everything
```

## `cubecli cdn cache purges`

Show the latest 20 purges and their progress per edge location

Usage: `cubecli cdn cache purges <zone_uuid>`

## `cubecli cdn events`

List the blocked, rate limited and challenged requests of a zone

List the security events of a zone: requests that were blocked, rate limited or
(with --action challenged) sent to a challenge. Events are kept for 30 days and
start the day the feature was enabled. Only the path of the request is stored,
never the query string.

Visitor IPs are shown only to members with the permission to see them; for the
others the IP column is "-".

Usage: `cubecli cdn events <zone_uuid> [flags]`

- `--action string`: blocked, rate_limited, challenged or monitored (challenged and monitored are left out by default; monitored = would have been acted on, bot protection log mode and monitor rules)
- `--all`: Follow the cursor and print up to 20 pages
- `--asn int`: Autonomous system number
- `--client-ip string`: Visitor IP (needs the permission to see visitor IPs)
- `--country string`: Two letter country code
- `--cursor string`: Continue from the cursor of a previous page
- `--path-prefix string`: Path starts with
- `--reason string`: Block reason, for example blocked_ip
- `--request-id string`: Request id
- `--rule string`: UUID of the rule that acted
- `--status int`: Response status code
- `-l, --limit int`: Events per page (1 to 200) (default 50)
- `-m, --minutes int`: Time range in minutes (1 to 43200) (default 60)

Examples:

```
  cubecli cdn events <zone_uuid> --minutes 1440 --action blocked
  cubecli cdn events <zone_uuid> --country ES --path-prefix /admin --all
```

## `cubecli cdn logs`

Search the request logs of a CDN zone

Search the request logs of a CDN zone (or of all the zones of the organization with the word "all"),
newest first, with the query language of the dashboard Log Explorer.

Query language (--q). Fields are camelCase names of the log catalog (status, cacheStatus, host, method, path,
country, outcome, requestId, totalTimeMs...). Operators: = != > >= < <= and ":" (contains), in (...), NOT in (...),
startsWith(field, "x"), endsWith(field, "x"), contains(field, "x"), exists(field). Combine with AND, OR, NOT and
parentheses (at most 10 conditions, depth 4). A 32 character hex value alone is a requestId. Examples:

  status >= 500 AND cacheStatus = "MISS" AND host = "static.example.com"
  outcome = "mitigated" AND NOT country in ("ES", "FR")
  path startsWith "/api/" AND method in ("POST", "PUT")

Window: --since 15m|1h|24h|7d (default 1h, at most 30 days) or --from/--to (RFC 3339 or Unix milliseconds).
A window that is too large for the query is refused with the longest window that would be admitted and the
fields whose condition would make it cheaper.

Rows: --limit is the number of rows in total (default 100, at most 5000, read in pages of 200). When there are
more, the cursor to continue is printed (--cursor). --fields chooses the columns.

--follow polls every 5 seconds for new rows (like tail -f) until Ctrl-C or until the 60 minute session of the
server ends. Rows reach the table about 15 seconds after the request, so the newest rows are always a bit behind.

Output: a table, or JSON with --output json (or the global --json). Text from third parties (paths, headers,
user agents) is printed with control characters escaped (\n, \xNN), never raw.

Fields of the visitor (clientIp, userAgent, ja4, referer, queryKeys...) need the cdn_visitors:view permission;
every read of them is audited. Reading never changes anything.

Usage: `cubecli cdn logs <zone_uuid|all> [flags]`

- `--cursor string`: Continue after this cursor (<timestampMs>:<requestId>, printed as next cursor)
- `--dataset string`: requests, origin_requests or security_events (default requests)
- `--fields stringSlice`: Columns to return, comma separated (default: the server default set)
- `--follow`: Keep polling for new rows until Ctrl-C (like tail -f)
- `--from string`: Start of the window: RFC 3339 time or Unix milliseconds (use with --to)
- `--limit int`: Rows to return in total (1 to 5000; with --follow, the rows of the first page, at most 200) (default 100)
- `--output string`: table or json (default table)
- `--q string`: Query: status >= 500 AND cacheStatus = "MISS" AND path startsWith "/api/"
- `--since string`: Window ending now, for example 15m, 1h, 24h or 7d (default 1h; at most 30d)
- `--to string`: End of the window: RFC 3339 time or Unix milliseconds (default now)

Examples:

```
  cubecli cdn logs 0b9e5a2c-1111-2222-3333-444455556666 --q 'status >= 500' --since 1h
  cubecli cdn logs <zone_uuid> --q 'cacheStatus = "MISS"' --fields host,path,status,totalTimeMs --limit 50
  cubecli cdn logs <zone_uuid> --follow --q 'outcome = "mitigated"'
  cubecli cdn logs all --dataset security_events --since 24h --output json
  cubecli cdn logs export <zone_uuid> --format csv --since 24h --out logs.csv
```

## `cubecli cdn logs export`

Export the matching log rows as CSV or NDJSON

Export the rows that match --q as CSV or NDJSON. One export is at most 5000 rows and 8 MiB (whichever comes
first; the answer says when it was cut), and the window is at most 7 days (default 1h). Same query language and
permissions as "cdn logs"; an export that asks for visitor fields needs the cdn_visitors:view permission, is
charged to a lower budget and is always audited.

The content goes to standard output, or to --out (mode 0600, also on an existing file with --force; a symbolic
link is refused; with --json the file is written and the summary is printed). With --json and no --out the content is
a JSON string. A CSV cell that starts with = + - @ is already prefixed with ' by the server so a spreadsheet does not
run it; in CSV the control characters other than tab and line breaks are escaped (\xNN), in NDJSON they are JSON
\uXXXX escapes, so every line stays valid JSON.

Usage: `cubecli cdn logs export <zone_uuid|all> [flags]`

- `--dataset string`: requests, origin_requests or security_events (default requests)
- `--fields stringSlice`: Columns to return, comma separated (default: the server default set)
- `--force`: Overwrite --out if it exists
- `--format string`: csv or ndjson (default csv)
- `--from string`: Start of the window: RFC 3339 time or Unix milliseconds (use with --to)
- `--out string`: Write to this file instead of standard output
- `--q string`: Query: status >= 500 AND cacheStatus = "MISS" AND path startsWith "/api/"
- `--since string`: Window ending now, for example 15m, 1h, 24h or 7d (default 1h; at most 30d)
- `--to string`: End of the window: RFC 3339 time or Unix milliseconds (default now)

Examples:

```
  cubecli cdn logs export <zone_uuid> --format csv --since 24h --out errors.csv --q 'status >= 500'
  cubecli cdn logs export <zone_uuid> --format ndjson --fields host,path,status | jq .
```

## `cubecli cdn metrics bandwidth`

Show CDN bandwidth metrics

Usage: `cubecli cdn metrics bandwidth <zone_uuid> [flags]`

- `--interval int`: Interval in seconds (default 60)
- `-g, --group-by string`: Group by field (default time)
- `-m, --minutes int`: Time range in minutes (default 60)

## `cubecli cdn metrics blocked`

Show blocked request metrics

Usage: `cubecli cdn metrics blocked <zone_uuid> [flags]`

- `-m, --minutes int`: Time range in minutes (default 60)

## `cubecli cdn metrics cache`

Show CDN cache metrics

Usage: `cubecli cdn metrics cache <zone_uuid> [flags]`

- `-m, --minutes int`: Time range in minutes (default 60)

## `cubecli cdn metrics file-extensions`

Show metrics by file extension

Usage: `cubecli cdn metrics file-extensions <zone_uuid> [flags]`

- `-l, --limit int`: Maximum number of results (default 20)
- `-m, --minutes int`: Time range in minutes (default 60)

## `cubecli cdn metrics pops`

Show metrics by PoP location

Usage: `cubecli cdn metrics pops <zone_uuid> [flags]`

- `-m, --minutes int`: Time range in minutes (default 60)

## `cubecli cdn metrics requests`

Show CDN request metrics

Usage: `cubecli cdn metrics requests <zone_uuid> [flags]`

- `--interval int`: Interval in seconds (default 60)
- `-m, --minutes int`: Time range in minutes (default 60)

## `cubecli cdn metrics status-codes`

Show CDN status code metrics

Usage: `cubecli cdn metrics status-codes <zone_uuid> [flags]`

- `-m, --minutes int`: Time range in minutes (default 60)

## `cubecli cdn metrics summary`

Show CDN metrics summary

Usage: `cubecli cdn metrics summary <zone_uuid> [flags]`

- `-m, --minutes int`: Time range in minutes (default 60)

## `cubecli cdn metrics top-asn`

Show top ASNs by requests

Usage: `cubecli cdn metrics top-asn <zone_uuid> [flags]`

- `-l, --limit int`: Maximum number of results (default 20)
- `-m, --minutes int`: Time range in minutes (default 60)

## `cubecli cdn metrics top-countries`

Show top countries by requests

Usage: `cubecli cdn metrics top-countries <zone_uuid> [flags]`

- `-l, --limit int`: Maximum number of results (default 20)
- `-m, --minutes int`: Time range in minutes (default 60)

## `cubecli cdn metrics top-ja4`

Show top TLS client fingerprints (JA4) by requests

Show the most frequent JA4 TLS client fingerprints with a sample user agent.
Needs the permission to see visitor data. A JA4 fingerprint is shared by every
client built on the same TLS library, often millions of browsers: use it to
spot a tool, not to identify one visitor.

Usage: `cubecli cdn metrics top-ja4 <zone_uuid> [flags]`

- `-l, --limit int`: Maximum number of results (default 20)
- `-m, --minutes int`: Time range in minutes (default 60)

Examples:

```
  cubecli cdn metrics top-ja4 <zone_uuid> --minutes 1440 --limit 10
```

## `cubecli cdn metrics top-urls`

Show top requested URLs

Usage: `cubecli cdn metrics top-urls <zone_uuid> [flags]`

- `-l, --limit int`: Maximum number of results (default 20)
- `-m, --minutes int`: Time range in minutes (default 60)

## `cubecli cdn metrics top-user-agents`

Show top user agents by requests

Usage: `cubecli cdn metrics top-user-agents <zone_uuid> [flags]`

- `-l, --limit int`: Maximum number of results (default 20)
- `-m, --minutes int`: Time range in minutes (default 60)

## `cubecli cdn metrics waf`

Show what the managed WAF (detection) found

Show what the managed WAF found in a zone: requests evaluated, flagged, the ones
that would be blocked (score 5 or more, indicative) and the rules, paths and
countries seen most. The managed WAF only detects and logs: it does not block,
does not inspect the body and does not evaluate what is served from cache.

Usage: `cubecli cdn metrics waf <zone_uuid> [flags]`

- `-m, --minutes int`: Time range in minutes (1 to 1440) (default 60)

## `cubecli cdn metrics waf-events`

List the requests the managed WAF flagged

Usage: `cubecli cdn metrics waf-events <zone_uuid> [flags]`

- `--min-score int`: Only requests with at least this score
- `--rule-id string`: Only requests that matched this rule id
- `-l, --limit int`: Maximum number of events (1 to 200) (default 50)
- `-m, --minutes int`: Time range in minutes (1 to 1440) (default 60)

## `cubecli cdn origin create`

Create a new CDN origin

Create a CDN origin. An origin is either an address (--url or --address) or
one of your Object Storage buckets (--bucket): the CDN then reads the bucket with a
read-only key it manages, and deleting the origin disconnects the bucket. A bucket
can be the origin of one zone at a time.

The health check is a TCP connect by default. --health-type http makes the edge request
--health-path and take the origin out when the answer is not one of --health-expect (if it
is the only origin of the zone, the zone answers 503). All the origins of a zone share one
check: the one of the first origin by priority that has its check enabled.

Usage: `cubecli cdn origin create <zone_uuid> [flags]`

- `--backup`: Mark origin as backup
- `--base-path string`: Base path for the origin
- `--bucket string`: Object Storage bucket (name or uuid) to serve through this zone
- `--health-expect string`: Statuses or classes an http health check accepts, up to 8 separated by spaces (default "2xx 3xx"), e.g. "200 301"
- `--health-interval int`: Seconds between health checks from each edge node, 5 to 300 (default 10)
- `--health-method string`: Method of an http health check: GET (default) or HEAD
- `--health-path string`: Health check path (default /health)
- `--health-threshold int`: Results in a row that change the health status, 1 to 10 (default 3)
- `--health-type string`: Health check type: tcp (default) or http
- `--host-header string`: Host header override
- `--no-health-check`: Disable health checks
- `--no-verify-ssl`: Disable SSL verification
- `--priority int`: Origin priority (default 1)
- `--protocol string`: Origin protocol
- `-a, --address string`: Origin address
- `-n, --name string`: Name of the origin (required)
- `-p, --port int`: Origin port
- `-u, --url string`: Origin URL
- `-w, --weight int`: Origin weight (default 100)

Examples:

```
  cubecli cdn origin create <zone_uuid> --name web --url https://origin.example.com
  cubecli cdn origin create <zone_uuid> --name web --url https://origin.example.com --health-type http --health-path /ping --health-expect 200
  cubecli cdn origin create <zone_uuid> --name photos --bucket photos
```

## `cubecli cdn origin delete`

Delete a CDN origin

Delete a CDN origin. If the origin is an Object Storage bucket, this
disconnects the bucket: the CDN stops reading it and its public URLs stop working.

Usage: `cubecli cdn origin delete <zone_uuid> <origin_uuid> [flags]`

- `-f, --force`: Skip confirmation prompt

## `cubecli cdn origin list`

List CDN origins for a zone

Usage: `cubecli cdn origin list <zone_uuid>`

## `cubecli cdn origin update`

Update a CDN origin

Usage: `cubecli cdn origin update <zone_uuid> <origin_uuid> [flags]`

- `--base-path string`: New base path
- `--health-expect string`: Statuses or classes an http health check accepts, up to 8 separated by spaces (default "2xx 3xx"), e.g. "200 301"
- `--health-interval int`: Seconds between health checks from each edge node, 5 to 300 (default 10)
- `--health-method string`: Method of an http health check: GET (default) or HEAD
- `--health-threshold int`: Results in a row that change the health status, 1 to 10 (default 3)
- `--health-type string`: Health check type: tcp (default) or http
- `--host-header string`: New host header override
- `--priority int`: New priority
- `--protocol string`: New protocol
- `-a, --address string`: New address
- `-n, --name string`: New name for the origin
- `-p, --port int`: New port
- `-w, --weight int`: New weight

## `cubecli cdn plan list`

List available CDN plans

Usage: `cubecli cdn plan list`

## `cubecli cdn rule create`

Create a new CDN rule

Create an edge rule. --action is a JSON object that depends on --type:
  cache         {"ttl": 3600, "browser_ttl": 600} plus optional "cache_everything" (also cache HTML,
                JSON and XML), "grace", "stale_if_error" and "status_ttl" ({"404": 60})
  cache_key     {"query": "none"} (all, none, allow or strip, with "query_params"), "vary_device"
                and "vary_headers". Adding, changing or removing one empties the cache of the zone.
  url_rewrite   {"path": {"mode": "prefix", "from": "/old/", "to": "/new/"}, "strip_query": ["utm_*"],
                "set_query": {"src": "cdn"}}. The origin gets the rewritten URL and so does the cache.

Usage: `cubecli cdn rule create <zone_uuid> [flags]`

- `--disabled`: Create rule in disabled state
- `-a, --action string`: Action configuration (JSON string) (required)
- `-m, --match string`: Match conditions (JSON string)
- `-n, --name string`: Name of the rule (required)
- `-p, --priority int`: Rule priority (default 100)
- `-t, --type string`: Rule type (cache, cache_key, cache_bypass, url_rewrite, redirect, header_request, header_response) (required)

Examples:

```
  cubecli cdn rule create <zone_uuid> --name key --type cache_key --action '{"query":"none"}'
  cubecli cdn rule create <zone_uuid> --name old --type url_rewrite \
    --action '{"path":{"mode":"prefix","from":"/old/","to":"/new/"}}'
```

## `cubecli cdn rule delete`

Delete a CDN rule

Usage: `cubecli cdn rule delete <zone_uuid> <rule_uuid> [flags]`

- `-f, --force`: Skip confirmation prompt

## `cubecli cdn rule list`

List CDN rules for a zone

Usage: `cubecli cdn rule list <zone_uuid>`

## `cubecli cdn rule show`

Show CDN rule details

Usage: `cubecli cdn rule show <zone_uuid> <rule_uuid>`

## `cubecli cdn rule update`

Update a CDN rule

Usage: `cubecli cdn rule update <zone_uuid> <rule_uuid> [flags]`

- `-a, --action string`: New action configuration (JSON string)
- `-m, --match string`: New match conditions (JSON string)
- `-n, --name string`: New name for the rule
- `-p, --priority int`: New priority

## `cubecli cdn security-level`

Set the security level (IP reputation) of a zone

The security level applies shared reputation lists to the zone:
  off     nothing (default)
  low     refuse IPs on the FireHOL level 1 list
  medium  low, plus a challenge for Tor exit nodes and repeat offenders
  high    medium, plus a challenge for hosting networks (verified crawlers excepted)

A challenge answers HTTP 503 to clients that cannot run JavaScript (APIs, apps,
webhooks). Except them with a WAF rule of type bypass and {"skip": ["reputation"]}.
The under attack mode is not a level: use "cdn under-attack".

Usage: `cubecli cdn security-level <zone_uuid> [flags]`

- `--level string`: off, low, medium or high (required)

Examples:

```
  cubecli cdn security-level <zone_uuid> --level low
  cubecli cdn security-level <zone_uuid> --level off
```

## `cubecli cdn security-top`

Rank the security events of a zone by reason, rule, IP, ASN, country, path, user agent, PoP or JA4

Count the blocked, challenged, monitored and rate limited requests of a zone
grouped by one dimension. Events are kept for 30 days. Grouping by ip,
user_agent or ja4 needs the permission to see visitor data.

Usage: `cubecli cdn security-top <zone_uuid> [flags]`

- `--by string`: Group by: reason, rule, ip, asn, country, path, user_agent, pop, ja4 (default reason)
- `-l, --limit int`: Rows to return (1 to 100) (default 20)
- `-m, --minutes int`: Time range in minutes (1 to 43200) (default 60)

Examples:

```
  cubecli cdn security-top <zone_uuid> --by reason --minutes 1440
  cubecli cdn security-top <zone_uuid> --by asn --limit 10 --json
```

## `cubecli cdn token-auth disable`

Turn Token Auth off (the secret is kept)

Usage: `cubecli cdn token-auth disable <zone_uuid>`

## `cubecli cdn token-auth enable`

Turn Token Auth on (the first time prints the secret)

Usage: `cubecli cdn token-auth enable <zone_uuid> [flags]`

- `--ip-binding`: Bind signed URLs to the client IP (--ip-binding=false to unbind)

## `cubecli cdn token-auth rotate-secret`

Replace the secret; every URL signed before stops working

Usage: `cubecli cdn token-auth rotate-secret <zone_uuid> [flags]`

- `-f, --force`: Skip confirmation prompt

## `cubecli cdn token-auth sign-url`

Sign a URL of the zone

Usage: `cubecli cdn token-auth sign-url <zone_uuid> <path> [flags]`

- `--client-ip string`: Client IP (required when the zone binds tokens to IPs)
- `--expires-in int`: Seconds the URL stays valid (60-604800) (default 3600)

Examples:

```
  cubecli cdn token-auth sign-url <zone_uuid> /videos/clip.mp4 --expires-in 3600
```

## `cubecli cdn under-attack off`

Turn the under attack mode off

Usage: `cubecli cdn under-attack off <zone_uuid>`

Examples:

```
  cubecli cdn under-attack off <zone_uuid>
```

## `cubecli cdn under-attack on`

Turn the under attack mode on, with an optional end

Turn the under attack mode on. Without --duration it stays on until you run
"under-attack off". With --duration (5m to 24h) it turns itself off when it expires.

Requests that must not be challenged (APIs, webhooks, health checks) are
excepted with a WAF rule of type bypass, not with a flag here:
  cubecli cdn waf create <zone_uuid> --type bypass ...

Usage: `cubecli cdn under-attack on <zone_uuid> [flags]`

- `--duration duration`: How long the mode stays on, 5m to 24h (for example 30m). Default: until turned off (default 0s)
- `--level int`: Challenge level: 2 or 3 (default 2)

Examples:

```
  cubecli cdn under-attack on <zone_uuid>
  cubecli cdn under-attack on <zone_uuid> --duration 2h --level 3
```

## `cubecli cdn under-attack status`

Show whether the under attack mode is on

Usage: `cubecli cdn under-attack status <zone_uuid>`

Examples:

```
  cubecli cdn under-attack status <zone_uuid> --json
```

## `cubecli cdn waf create`

Create a new WAF rule

Create a WAF rule. Types: firewall_ip, firewall_country, firewall_asn, firewall_ua,
rate_limit, js_challenge, limit_download_speed, limit_connections,
limit_bandwidth and bypass.

Firewall rules take an action in --action: "block" (default), "challenge" (the
JavaScript challenge) or "allow" (let the match through; not for firewall_ua):
  --action '{"block_ips": ["198.51.100.0/24"], "action": "challenge"}'
A challenge answers HTTP 503 to clients that cannot run JavaScript (APIs, apps,
webhooks): except them with a bypass rule.

In a firewall_ip or firewall_country rule, allow_ips and allow_countries mean only
these: when the list is not empty, a client that is not on it gets a 403, and
block_ips and block_countries win over the allow lists. In allow_countries, XX is a
client of no known country (blocked unless XX is listed). An IPv6 client is not on a
list of IPv4 addresses.

Match conditions (--match) narrow any rule. They include path_pattern, ip_range,
and ja4, a list of up to 100 JA4 TLS fingerprints (lowercase). One fingerprint is
shared by every client built on the same TLS library, often millions of browsers:
use it to target a tool, never alone to block "a user":
  --match '{"ja4": ["t13d1516h2_8daaf6152771_02713d6af862"]}'

rate_limit takes requests, period (1, 10, 60, 300, 600 or 3600 s), by (ip,
ip_path, net, asn, country, ja4, header, cookie or query; header, cookie and query
also need by_name), count_status (only count these status codes, for example
[401, 403]), action (block or challenge) and mitigation_timeout (0, or 60 to
86400 s of block after the limit is hit; 0 with challenge):
  --action '{"requests": 20, "period": 60, "by": "ja4", "count_status": [401, 403], "action": "block", "mitigation_timeout": 600}'

js_challenge also takes optional difficulty (12 to 22) and ttl (300 to 86400 s).

A bypass rule lets the requests it matches skip protections. Its action lists
what to skip, any of under_attack, managed_waf, rate_limit, bot_protection and
reputation:
  --action '{"skip": ["under_attack"]}'
It needs --match with conditions that narrow the traffic: not empty, not only a
host and not the path /*. A zone holds up to 20 enabled bypass rules. Firewall
rules (IP, country, ASN, user agent) still apply to bypassed requests.

Usage: `cubecli cdn waf create <zone_uuid> [flags]`

- `--disabled`: Create rule in disabled state
- `-a, --action string`: Action configuration (JSON string); allow_ips and allow_countries mean only these (required)
- `-m, --match string`: Match conditions (JSON string)
- `-n, --name string`: Name of the WAF rule (required)
- `-p, --priority int`: Rule priority (default 100)
- `-t, --type string`: WAF rule type (firewall_ip, firewall_country, firewall_asn, firewall_ua, rate_limit, js_challenge, limit_download_speed, limit_connections, limit_bandwidth, bypass) (required)

Examples:

```
  cubecli cdn waf create <zone_uuid> --name eu-only --type firewall_country --action '{"allow_countries":["ES","FR","XX"]}'
  cubecli cdn waf create <zone_uuid> --name "API under attack" --type bypass \
    --action '{"skip": ["under_attack"]}' --match '{"path_pattern": "/api/*"}'
  cubecli cdn waf create <zone_uuid> --name "Webhooks" --type bypass \
    --action '{"skip": ["bot_protection", "reputation"]}' --match '{"path_pattern": "/hooks/*"}'
  cubecli cdn waf create <zone_uuid> --name "Office" --type bypass \
    --action '{"skip": ["under_attack", "managed_waf", "rate_limit", "bot_protection", "reputation"]}' --match '{"ip_range": ["203.0.113.0/24"]}'
  cubecli cdn waf create <zone_uuid> --name "Challenge a network" --type firewall_asn \
    --action '{"block_asns": [64500], "action": "challenge"}'
  cubecli cdn waf create <zone_uuid> --name "Login limit" --type rate_limit \
    --action '{"requests": 10, "period": 60, "by": "ip", "count_status": [401], "action": "challenge"}' --match '{"path_pattern": "/login"}'
```

## `cubecli cdn waf delete`

Delete a WAF rule

Usage: `cubecli cdn waf delete <zone_uuid> <rule_uuid> [flags]`

- `-f, --force`: Skip confirmation prompt

## `cubecli cdn waf list`

List WAF rules for a zone

Usage: `cubecli cdn waf list <zone_uuid>`

## `cubecli cdn waf show`

Show WAF rule details

Usage: `cubecli cdn waf show <zone_uuid> <rule_uuid>`

## `cubecli cdn waf update`

Update a WAF rule

Usage: `cubecli cdn waf update <zone_uuid> <rule_uuid> [flags]`

- `-a, --action string`: New action configuration (JSON string)
- `-m, --match string`: New match conditions (JSON string)
- `-n, --name string`: New name for the WAF rule
- `-p, --priority int`: New priority

## `cubecli cdn zone create`

Create a new CDN zone

Usage: `cubecli cdn zone create [flags]`

- `--project int`: Project ID
- `-d, --domain string`: Custom domain
- `-n, --name string`: Name of the CDN zone (3-32 characters) (required)
- `-p, --plan string`: Plan name (required)

## `cubecli cdn zone delete`

Delete a CDN zone

Usage: `cubecli cdn zone delete <zone_uuid> [flags]`

- `-f, --force`: Skip confirmation prompt

## `cubecli cdn zone list`

List CDN zones

Usage: `cubecli cdn zone list`

## `cubecli cdn zone move-project`

Move a CDN zone to a different project in the same organization

Usage: `cubecli cdn zone move-project <zone_uuid> [flags]`

- `--project int`: Target project ID (required)

## `cubecli cdn zone pricing`

Show CDN zone pricing

Usage: `cubecli cdn zone pricing <zone_uuid>`

## `cubecli cdn zone request-ssl`

Re-trigger automatic SSL issuance for the zone's custom domain

Use after fixing a missing/incorrect CNAME on your custom domain. The initial PATCH zone flow only queues a cert task when custom_domain changes, so this is the way to retry without resetting the field.

Usage: `cubecli cdn zone request-ssl <zone_uuid>`

## `cubecli cdn zone show`

Show CDN zone details

Usage: `cubecli cdn zone show <zone_uuid>`

## `cubecli cdn zone update`

Update a CDN zone

Usage: `cubecli cdn zone update <zone_uuid> [flags]`

- `--always-https`: Redirect plain HTTP requests to HTTPS (--always-https=false to turn it off)
- `--cache-tag-header string`: Origin response header that carries the cache tags (empty turns tag purges off)
- `--certificate string`: SSL certificate
- `--challenge-difficulty int`: Proof-of-work difficulty of the JS challenge, 12 to 22
- `--challenge-ttl int`: Minutes a visitor that solved the JS challenge is not asked again, 5 to 1440
- `--compression`: Compress text responses at the edge; off by default, with it off nothing is compressed, gzip included (--compression=false to turn it off)
- `--hsts-include-subdomains`: HSTS also applies to every subdomain
- `--hsts-max-age int`: HSTS max-age in seconds, 300 to 63072000
- `--hsts-preload`: Mark the host for browser preload lists (needs --hsts-include-subdomains and a max-age of at least 31536000; hard to undo)
- `--hsts`: Send Strict-Transport-Security (--hsts=false sends max-age=0 so browsers forget it)
- `--image-transform`: Serve /cdn-cgi/image/<options>/<path> through the image service (--image-transform=false to turn it off)
- `--min-tls string`: Lowest TLS version the zone accepts: 1.2 or 1.3
- `--ssl-type string`: SSL type
- `--waf-exclude-categories stringSlice`: Categories the managed WAF ignores (replaces the list, up to 64; pass an empty value to clear)
- `--waf-exclude-rule-ids stringSlice`: Rule ids the managed WAF ignores (replaces the list, up to 256; pass an empty value to clear)
- `--waf-level int`: Managed WAF sensitivity level: 1 or 2
- `--waf-mode string`: Managed WAF mode: off, log (log only, nothing is blocked) or block (403 to a request whose anomaly score reaches the threshold)
- `--waf-threshold int`: Managed WAF block threshold, 1 to 100 (anomaly score at which mode block answers 403; default 5)
- `--websockets`: Let WebSocket connections through to the origin (--websockets=false to refuse them)
- `-d, --domain string`: Custom domain
- `-n, --name string`: New name for the CDN zone
