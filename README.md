# eswater

Async Python client for **Essex & Suffolk Water** (Northumbrian Water Group)
smart water meter data.

Built to be consumed by a Home Assistant custom integration (see the companion
`ha-essex-suffolk-water` repo), but usable standalone.

> ⚠️ **Alpha.** The ESW/NWG API is private and undocumented; this library was
> built by reverse-engineering the web portal — see [`docs/api.md`](docs/api.md).
> Auth and usage retrieval are implemented and verified end-to-end against the
> live API, but the API is unofficial and may change or break without notice.

## Install

```bash
pip install eswater           # once published
# or, for development:
pip install -e ".[dev]"
```

## Usage

Log in with the **email + password** of your ESW online account.

```python
import asyncio
from datetime import datetime

import aiohttp
from eswater import ESWaterClient, Granularity


async def main() -> None:
    async with aiohttp.ClientSession() as session:
        client = ESWaterClient(session, "you@example.com", "your-password")
        await client.authenticate()

        meter = (await client.get_meters())[0]
        # Hourly for a specific day (returns ~24 readings):
        usage = await client.get_usage(
            meter.account_id, meter.serial, datetime(2026, 7, 18), Granularity.HOURLY
        )
        for reading in usage:
            print(reading.timestamp, reading.consumption_litres, "L", reading.cost, "£")


asyncio.run(main())
```

Consumption is in **litres** and cost in **GBP**, both provided by the API.
The smart-usage JWT (~10 min) is refreshed automatically; the login session
(~1 hour) is re-established on expiry.

Give each client its **own `aiohttp.ClientSession`**: authentication cookies and
selected-account state belong to that client. The caller owns the session and
must close it (as in the example above); the client's context manager only
authenticates and does not close a caller-owned session. In Home Assistant, use
`async_create_clientsession(hass)`, not the shared `async_get_clientsession`.

> **Timestamps are naive local (UK) time**, exactly as the API returns them —
> `UsageReading.timestamp` carries no `tzinfo`. Convert to your own zone before
> use (e.g. attach `ZoneInfo("Europe/London")`); don't assume UTC, or readings
> will be off by up to an hour across BST/GMT.

### CLI

Handy for debugging against the live API without Home Assistant:

```bash
export ESW_USERNAME=you@example.com ESW_PASSWORD='…'
eswater meters
eswater usage --account-id 1000000000 --meter-serial TESTMETER01 \
    --start 2026-07-18 --granularity hourly
```

## Public API

| Method | Description |
| --- | --- |
| `authenticate()` | Log in (cookie session) and fetch the first smart JWT |
| `refresh()` | Re-fetch the short-lived smart-usage JWT (usually automatic) |
| `get_accounts()` | List billing accounts, each populated with meters |
| `get_meters()` | List all smart meters (each has `account_id` + `serial`) |
| `get_usage(account_id, serial, start_date, granularity)` | Readings (litres + £) |
| `get_meter_usage(meter, start_date, granularity)` | Same, taking a `Meter` |
| `get_latest_reading(account_id, serial)` | Most recent daily reading |

Errors are typed: `InvalidAuth`, `NotAuthenticated`, `ServiceUnavailable`,
`ApiError` (all subclass `ESWaterError`).

## Development

```bash
pip install -e ".[dev]"
ruff check .
mypy src
pytest
```

## Releasing

Open **Actions → Release → Run workflow** on **main**. Choose `patch`, `minor`
or `major`. Leave **dry_run** checked to validate the proposed version, token,
tests and package build without changing GitHub or publishing. Uncheck it to
release. Add the relevant changelog notes before running a real release.

The manual workflow updates `pyproject.toml` and `src/eswater/__init__.py`,
tests and builds with read-only repository access, then commits the version bump.
It waits for CI on that exact commit before pushing the version tag. The
tag-triggered run tests and builds the tagged source in a read-only job. The
PyPI and GitHub publishing jobs download the same verified distributions by
artifact ID. PyPI uses **trusted publishing**. Manual version commits and
matching `vX.Y.Z` tags also work.

If a tag exists and neither registry has published it, enter that tag in
**existing_tag** when running **Release** on **main**. Leave **dry_run** checked
to validate and build that tagged commit first. Uncheck it to publish the tag
without creating a version commit or a new tag. If PyPI already has the release
and GitHub publishing failed, re-run only the failed job.

### Release token

Create a **fine-grained personal access token** owned by `mikezs`, with access
only to `python-eswater` and `ha-essex-suffolk-water`, **Contents: read and write**
and the automatically included Metadata read permission. Save it as the repository
Actions secret **`RELEASE_TOKEN`** in both repositories (Settings → Secrets and
variables → Actions). Renew/replace the secret when the token expires; never put
the value in source code or workflow inputs. Workflows write permission is not
needed: the release commit changes version files, not workflow files.

The token's owner must retain the admin-role bypass already configured in each
repository's `main-ci` ruleset: a new version commit has no CI results until it
has been pushed. The workflow checks its tests before pushing and waits for the
remote CI result before tagging. A failed/timed-out CI run leaves a version commit
on main but creates no tag or release; inspect/fix it before preparing another
release, or tag that exact commit manually once its checks pass.

The manual tagging job uses `RELEASE_TOKEN` for its authentication check and
Git pushes. Those pushes trigger the CI and tag-release workflows. The built-in
token uses `actions: read` while waiting for CI and `contents: write` in the
GitHub release job. Only the PyPI job can request an OIDC token. The dry run
tests Git push authentication with `git push --dry-run`. A real protected-branch
update depends on the owner's configured bypass.

## Disclaimer

Not affiliated with or endorsed by Essex & Suffolk Water or Northumbrian Water
Group. Uses a private API that may change or restrict access at any time. For
personal use with your own account.

## License

MIT
