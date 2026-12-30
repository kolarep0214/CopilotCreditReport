# Copilot Credit Report (Power Platform solution)

A scheduled Power Automate cloud flow that downloads the **Copilot Credit usage report** with the
Power Platform for Admins V2 connector, flags agents (or report rows) above a credit threshold, and emails them as tables.
It follows the Power Automate cloud flow steps in Microsoft's tutorial
[Download Copilot Credit usage reports programmatically (preview)](https://learn.microsoft.com/power-platform/admin/programmability-tutorial-download-copilot-credit-usage-reports).

| | |
|---|---|
| Solution | `CopilotCreditReport` (Copilot Credit Report) 1.0.2.0 |
| Publisher | `kolarep` (prefix `kolarep`) |
| Flow | Weekly Copilot Credit report: every Monday 08:00 India Standard Time |

## What the flow does

1. **Submit**: *Generate Licensing Report* (`FeatureDetailsPerResource`, `Summary`) for the last *N* complete UTC days.
   No `format` is sent, so the connector returns its default CSV. The JSON format isn't available in every tenant yet;
   sending it there fails the save with `WorkflowOperationParametersExtraParameter`.
2. **Existing report**: if `Location` already points at a finished file (`/files/...`), polling is skipped.
3. **Poll**: *Get Licensing Report Operation Status* in a Do until loop, waiting the service's `Retry-After` between polls.
4. **Check**: stops the run as Failed unless the status is `Succeeded` and a file name is returned.
5. **Download**: *Download Licensing Report File*. The body arrives either as plain text or as base64 `$content`; both are handled.
6. **CSV → JSON**: standard actions turn the CSV into the same JSON array the JSON format would return (see below).
7. **Act**: Parse JSON → total each row (BilledCredits + NonBilledCredits) → alert by **agent** (default) or by **row** → email.

### Alert level: why per agent is the default

The report has one row per agent × environment × product × feature × channel × model × knowledge source × tool,
so one agent can have dozens of rows. Checking rows one at a time misses agents whose spend is spread out
(600 + 600 + 600 = 1,800 credits, but no single row is over 1,000).

| Alert Level | What's compared to Credit Threshold | Email |
|---|---|---|
| `Agent` (default) | Each agent's total across all its rows (grouped by agent ID + environment ID) | Flagged agents, largest first, then their top 50 contributing rows (feature, channel, model) |
| `Row` | Each report row on its own (Microsoft's tutorial behaviour) | Flagged rows, largest first |

The per-agent totals are computed without loops: `union()` gives the distinct agents, and one XPath `sum()` per agent adds
up its rows. Each row total is written as a plain decimal first, because XPath 1.0 can't read scientific notation such as `1E-05`.

### How the CSV is converted (no premium connectors, no loops)

| Action | What it does |
|---|---|
| `CSV_normalized` | Removes a byte-order mark and turns CRLF/CR line endings into LF |
| `CSV_segments` | Splits the whole text on `"`. Odd-numbered segments are inside quotes |
| `Protect_quoted_values` | Inside quotes, swaps commas and line breaks for placeholders; marks escaped `""` quotes |
| `CSV_lines` | Splits into lines and drops blank lines |
| `CSV_matrix` | Escapes `\` and tabs, rewrites separators, and parses the result as a JSON array of arrays |
| `Header_index` | Maps each header name to its column position |
| `Check_CSV_columns` | Stops the run with the columns found if `BilledCredits` or `NonBilledCredits` is missing |
| `CSV_rows_as_JSON` | Builds one object per row with the 18 report properties (a missing column → empty value; credits → numbers) |

The connector's CSV headers are the same case-sensitive names as the JSON properties (`ResourceName`, `BilledCredits`, ...),
so Parse JSON and everything after it is unchanged from the JSON version. A line break inside a quoted value becomes a space.

### Threshold period: total or per day

| Threshold Period | Credits needed to alert (threshold 1000, 14 days) | Use when |
|---|---|---|
| `Window` (default) | 1,000 over the whole period | You think in "credits per report", as Microsoft's tutorial does |
| `Day` | 1,000 × 14 = 14,000 over the period | You want alerts to stay equally strict if Report Lookback Days changes |

`Window` is the default so that upgrading doesn't change what an existing threshold means. In `Day` mode the email
shows the calculation, for example *14,000 (1,000 per day x 14 days)*. To match the default behaviour at 14 days, a
per-day threshold of about 71 is equivalent.

## Contents

| Path | What it is |
|---|---|
| `solution/CopilotCreditReport_1_0_2_0.zip` | Unmanaged export: import into a dev environment where you want to keep editing |
| `solution/CopilotCreditReport_1_0_2_0_managed.zip` | Managed export: import into test or production |
| `src/CopilotCreditReport/` | The unmanaged zip unpacked, for reading and diffs (not used for import) |
| `deploymentSettings.json` | Template for environment variable values and connections (for `pac solution import --settings-file`) |

## Components

| Component | Notes |
|---|---|
| Cloud flow: Weekly Copilot Credit report | |
| Connection reference `new_sharedpowerplatformadminv2_c1c6f` | Power Platform for Admins V2 |
| Connection reference `demo_Office365Outlook` | Office 365 Outlook |
| Environment variable `kolarep_ReportRecipients` | Text, **no default**: set it on import. Semicolon-separated addresses |
| Environment variable `kolarep_CreditThreshold` | Number, default 1000. Applied per agent or per row, see Alert Level |
| Environment variable `kolarep_ThresholdPeriod` | Text, default `Window`. `Day` makes Credit Threshold a per-day rate (see below) |
| Environment variable `kolarep_AlertLevel` | Text, default `Agent`. Set to `Row` for per-row alerts; any other value means Agent |
| Environment variable `kolarep_ReportLookbackDays` | Number, default 14. The flow keeps it between 1 and 30 (the API's limit) |

The report name, granularity, API version and schedule are intentionally not configurable: the Parse JSON schema
and column mapping depend on the `FeatureDetailsPerResource` / `Summary` report.

## Prerequisites in the target environment

- A Dataverse-enabled environment.
- The account that owns the Power Platform for Admins V2 connection must be a **Global Administrator**,
  **Power Platform Administrator** or **Dynamics 365 Administrator** (the usage reports API supports delegated user auth only).
- Data policies (classic DLP and advanced connector policies) must allow **Power Platform for Admins V2** and
  **Office 365 Outlook** in the same group. Otherwise the flow can't be turned on (`ApiPolicyApiGroupViolation`).

## Import (maker portal)

1. Go to <https://make.powerautomate.com>, pick the target environment, and open **Solutions** → **Import solution**.
2. Browse to the zip from `solution/` (managed for test/prod, unmanaged to keep developing) → **Next**.
3. **Connections**: pick or create a connection for each connector. For Power Platform for Admins V2 use the
   **OAuth Connection** type and sign in with an admin account.
4. **Environment variables**: enter **Report Recipients**; keep or change the threshold, threshold period, lookback days and alert level.
5. **Import**. Then open the solution, open the flow, and turn it **On** if it isn't already.
6. To test now: open the flow → **Test** → **Manually**. The first status check waits the service's
   `Retry-After` (about 5 minutes). If no row is over the threshold, no email is sent: set
   **Credit Threshold** to `0` for one test run, then put it back.

## Import (Power Platform CLI)

```powershell
pac auth create --environment "<target environment URL>"
# Fill ConnectionId values and Report Recipients in deploymentSettings.json first
pac solution import --path .\solution\CopilotCreditReport_1_0_2_0_managed.zip --settings-file .\deploymentSettings.json --activate-plugins
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| Flow can't be turned on: `ApiPolicyApiGroupViolation` | A data policy blocks Power Platform for Admins V2. Allow it in the Power Platform admin center |
| Save fails with `WorkflowOperationParametersExtraParameter` | The connector in that environment lacks a parameter the flow sends. Version 1.0.0.1 no longer sends `format` |
| Run fails at `Terminate_unexpected_CSV` | The download wasn't the expected CSV. The error message lists the columns found and the first 300 characters |
| Run fails at `CSV_rows_as_JSON` with a float error | A credit value is blank or not a number in that row. This fails on purpose rather than counting it as zero |
| `429` on Generate Licensing Report | Wait the `Retry-After` interval before running again; don't resubmit in a loop |
