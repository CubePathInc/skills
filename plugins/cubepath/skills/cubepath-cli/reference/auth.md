# cubecli auth

Log in, log out and inspect credentials

## `cubecli auth login`

Log in to CubePath and store the credentials in a profile

Log in to CubePath and store the credentials in a profile.

cubecli login signs you in through the browser when the CubePath API supports
it; otherwise it asks for an API token, which you create at
https://my.cubepath.com/organization/tokens.

Browser sign-in opens the CubePath authorization page in your browser and
receives the result on a local 127.0.0.1 port. On a machine without a browser
(an SSH session, a server with no desktop) it prints that URL instead: open it
on any device, then paste the 127.0.0.1 URL the browser ends up on. This is
detected automatically; '--no-browser' forces it and '--no-browser=false'
forces opening a browser.

Each profile holds the credentials of one organization. Log in once per
organization and switch with 'cubecli profile use' or '--profile'.

Without a profile name, the active profile is used ('default' if none).

For CI and other non-interactive use, pass '--token' or set CUBE_API_TOKEN.

Usage: `cubecli auth login [profile] [flags]`

- `--api-url string`: API URL for this profile (kept from the existing profile if omitted)
- `--no-browser`: For browser sign-in, print the authorization URL instead of opening a browser (automatic over SSH or without a desktop)
- `--skip-mcp`: Do not offer to add the CubePath MCP server to AI agents
- `--skip-skills`: Do not offer to install the CubePath skills for AI agents
- `--token`: Use an API token instead of the browser sign-in
- `--use`: Make this the active profile

Examples:

```
  cubecli login
  cubecli login work
  cubecli login staging --api-url https://api.staging.cubepath.com
  cubecli login ci --token        # always use an API token
```

## `cubecli auth logout`

Revoke the session of a profile and remove its credentials

Revoke the browser session of a profile on CubePath and remove its stored
credentials. The profile itself (name, API URL) is kept, so 'cubecli login
<profile>' logs it back in. Use 'cubecli profile delete' to remove it entirely.

API tokens are only removed locally: revoke them in the dashboard.

Usage: `cubecli auth logout [profile] [flags]`

- `--all`: Log out every profile

## `cubecli auth status`

Show how each profile is authenticated

Show how each profile is authenticated.

For the active profile it also asks the API for the organization's plan (Free,
Pro, Business or Enterprise, with its renewal or end date). In --json the
active profile has "plan": null on Free, the plan block of /account/me
otherwise, and no "plan" key when the API could not be reached. See
'cubecli org plan' for the details.

Usage: `cubecli auth status`
