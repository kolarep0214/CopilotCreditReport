# Copilot Credit Report (Power Platform solution)

A scheduled Power Automate cloud flow that downloads the **Copilot Credit usage report** with the
Power Platform for Admins V2 connector, flags report rows above a credit threshold, and emails them as a table.
It follows the Power Automate cloud flow steps in Microsoft's tutorial
[Download Copilot Credit usage reports programmatically (preview)](https://learn.microsoft.com/power-platform/admin/programmability-tutorial-download-copilot-credit-usage-reports).

| | |
|---|---|
| Solution | `CopilotCreditReport` (Copilot Credit Report) 1.0.0.0 |
| Publisher | `kolarep` (prefix `kolarep`) |
| Flow | Weekly Copilot Credit report: every Monday 08:00 India Standard Time |

## What the flow does

1. **Submit**: *Generate Licensing Report* (`FeatureDetailsPerResource`, `Summary`, JSON) for the last *N* complete UTC days.
2. **Poll**: *Get Licensing Report Operation Status* in a Do until loop, waiting the service's `Retry-After` between polls.
3. **Check**: stops the run as Failed unless the status is `Succeeded` and a file name is returned.
4. **Download**: *Download Licensing Report File*, then Parse JSON with the full report schema.
5. **Act**: Select → Filter rows where BilledCredits + NonBilledCredits > threshold → HTML table → email.

## Contents

| Path | What it is |
|---|---|
| `solution/CopilotCreditReport_1_0_0_0.zip` | Unmanaged export: import into a dev environment where you want to keep editing |
| `solution/CopilotCreditReport_1_0_0_0_managed.zip` | Managed export: import into test or production |
| `src/CopilotCreditReport/` | The unmanaged zip unpacked, for reading and diffs (not used for import) |
| `deploymentSettings.json` | Template for environment variable values and connections (for `pac solution import --settings-file`) |

## Components

| Component | Notes |
|---|---|
| Cloud flow: Weekly Copilot Credit report | |
| Connection reference `new_sharedpowerplatformadminv2_c1c6f` | Power Platform for Admins V2 |
| Connection reference `demo_Office365Outlook` | Office 365 Outlook |
| Environment variable `kolarep_ReportRecipients` | Text, **no default**: set it on import. Semicolon-separated addresses |
| Environment variable `kolarep_CreditThreshold` | Number, default 1000 |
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
4. **Environment variables**: enter **Report Recipients**; keep or change the threshold and lookback days.
5. **Import**. Then open the solution, open the flow, and turn it **On** if it isn't already.
6. To test now: open the flow → **Test** → **Manually**. The first status check waits the service's
   `Retry-After` (about 5 minutes). If no row is over the threshold, no email is sent: set
   **Credit Threshold** to `0` for one test run, then put it back.

## Import (Power Platform CLI)

```powershell
pac auth create --environment "<target environment URL>"
# Fill ConnectionId values and Report Recipients in deploymentSettings.json first
pac solution import --path .\solution\CopilotCreditReport_1_0_0_0_managed.zip --settings-file .\deploymentSettings.json --activate-plugins
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| Flow can't be turned on: `ApiPolicyApiGroupViolation` | A data policy blocks Power Platform for Admins V2. Allow it in the Power Platform admin center |
| Parse report JSON gets `$content-type` / `$content` | Set its Content to `json(base64ToString(body('Download_Licensing_Report_File')?['$content']))` |
| Parse report JSON fails on CSV text | The connector is returning CSV, which means JSON format isn't available in that region yet |
| `429` on Generate Licensing Report | Wait the `Retry-After` interval before running again; don't resubmit in a loop |
