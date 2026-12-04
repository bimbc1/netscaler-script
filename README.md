# NetScaler Cleanup and Upgrade

Frees space in `/var` on NetScaler appliances before an upgrade, then schedules and
verifies the upgrade job in NetScaler Console. Runs from GitLab on the RHEL 9 runner
(PowerShell 7), or by hand on Windows.

## Files

| File | What it does |
|---|---|
| `NetScalerCleanup.ps1` | Checks `/var` and `/flash`, cleans `/var/nsinstall`, `/var/log`, `/var/ns_sys_backup` and old `/var/nslog` archives, reports PASS/FAIL |
| `NetScalerUpgrade.ps1` | Checks HA pairs in Console, creates a scheduled upgrade job, verifies it afterwards |
| `.gitlab-ci.yml` | The pipeline |

## One-time setup

1. **Settings > CI/CD > Runners:** enable the RHEL 9 runner (tag `nutanix`). It needs PowerShell 7 (`pwsh`) and HTTPS access to the appliances and Console.
2. **Settings > CI/CD > Variables** (Masked + Protected):
   - `NS_PASSWORD`: appliance password
   - `NSC_PASSWORD`: NetScaler Console password
3. **Settings > CI/CD > Auto DevOps:** turn off.
4. Optional: protect the `production` environment so the manual steps need approval.

## Running it

**Build > Pipelines > Run pipeline**, then choose **PIPELINE**: `cleanup` or `upgrade`.
Fill in only the fields for that pipeline (their descriptions start with CLEANUP or UPGRADE).

### Cleanup pipeline

| Variable | Example |
|---|---|
| `APPLIANCES` | `10.150.10.101,10.150.10.102` |
| `NSLOG_KEEP` | `6` |
| `TARGET_BUILD` (optional) | `14.1-73.58`: skips and stops if an appliance is already on it |

| Job | Runs |
|---|---|
| `runner-check` | automatically |
| `cleanup-test` | automatically; nothing is deleted |
| `cleanup-real` | **manual button**, after reading the test report |

### Upgrade pipeline

| Variable | Example |
|---|---|
| `CONSOLE` | `10.9.210.121` |
| `PAIRS` | `10.150.10.101-10.150.10.102` |
| `IMAGE` | `build-14.1-73.58_lx_64.tgz` (must already be on Console) |
| `JOB_NAME`, `SCHEDULE` | `NS_Upgrade_PROD`, `2026-11-20 20:30` (Eastern) |

| Job | Runs |
|---|---|
| `runner-check` | automatically |
| `upgrade-check` | automatically; nothing is created |
| `create-job` | **manual button**: schedules the job in Console |
| `verify-upgrade` | **manual button**, after the upgrade window |

Run the cleanup pipeline first, then the upgrade pipeline. Reports are kept as job artifacts.

## Safety

- Nothing is deleted or scheduled without a manual click.
- `-TargetBuild` stops the pipeline (exit 3) if an appliance already runs the target build.
- The running build's installer, the current nslog, and current logs are never deleted.
- Passwords are never written to disk.

Exit codes: `0` ok, `1` error or FAIL, `2` bad settings, `3` already upgraded / not ready / still running.
