# Death 2 Documentation

Build a searchable data dictionary and a guide to the reports that use it. Trace a measure back to its inputs, see where each field appears and approve glossary definitions before sharing them with business readers.

**[Download Death 2 Documentation 1.4.0 for Windows x64](https://github.com/gdeckler/Death2Documentation/releases/download/v1.4.0/Install-1.4.0.exe)** · [Release notes and SHA-256](https://github.com/gdeckler/Death2Documentation/releases/tag/v1.4.0) · [User Manual](USER-MANUAL.md) · [Installation](#install-for-yourself-or-everyone)

> The installer carries the Death 2 Software self-signed certificate also used for Death 2 Measures and Death 2 Tabular 3. Windows may show an unknown publisher. Compare the file hash and publisher certificate fingerprint with the release notes. Follow your organization's software policy.

## Try it in 30 seconds

1. Open **Samples → Retail → Field use**. Search for **Margin** and choose **Field lineage** beside the measure in **Orders**.
2. Look for two related visuals and one visual that uses Margin only for sorting. Choose **Trace inputs** and set **Link kind** to **Field formulas**.
3. Use **Alt+Left** to go back. To try the same investigation in a browser, open **Retail guide.html** in the program folder and select **Field lineage**. The sample works offline.

## What's new in 1.4.0

- **[Field lineage](USER-MANUAL.md#field-lineage)** shows where a field comes from and what uses it. Follow calculations in either direction. [Start from a visual or table](USER-MANUAL.md#start-from-a-visual-or-table) to see which fields it uses. These details also appear in private technical HTML guides.
- Use **[Filter paths](USER-MANUAL.md#trace-a-filter-between-tables)** to follow the recorded relationship directions between two tables. Reverse the route, include inactive relationships for review and export the steps. A path describes the model structure. It cannot establish a user's effective permissions.
- **[Compare CSV](USER-MANUAL.md#compare-a-report-with-a-csv)** now supports twelve sheets. Compare field counts, individual links and file information, including the recorded connection mode. Use **Listed rows only** with a partial reference on supported sheets. Use **All pages CSV** to export visual placements across the selected reports, even with filters active.
- **[Compare practices](USER-MANUAL.md#compare-a-reference-list-or-a-pbit-copy)** lets you inspect a second PBIT for changes to visibility, definitions, filters and visual placement. Choose **Check before hiding** to identify fields that have other uses, including fields hidden by their parent table.

## Explore reports and schedule documentation

- **[Scheduled workspace documentation](USER-MANUAL.md#scheduled-workspace-documentation)** can check your sign-in and the application's access separately. Require specific reports and review the result for each workspace in **History → Details**.
- **[Report coverage](USER-MANUAL.md#compare-reports-on-a-shared-model)** shows how up to 16 selected reports use a shared model. Find fields used by just one report and export the comparison. In [paginated reports](USER-MANUAL.md#inspect-a-paginated-report), check a field in its own dataset.
- **[Ask Your Model](USER-MANUAL.md#ask-your-model)** and **[Documentation quality assessment](USER-MANUAL.md#documentation-quality-assessment)** let you [review citations and edit AI replies](USER-MANUAL.md#review-an-answer-with-ai). Check changes against the captured evidence or restore the original reply. AI stays off until you choose a provider.

## Try a job offline

Press **Ctrl+T → Try offline sample**. Keep **On demand**, choose **Review & save → Save job**, then **Run now**. Open the index to see two generated guides. Run the same job again to see two unchanged guides. Open **History → Details** or use the following command from the application folder to inspect the counts for the current job settings.

```powershell
.\d2docs.exe jobs audit --job "Offline preview"
```

For a live workspace, [connect an application identity](USER-MANUAL.md#connect-an-application-identity) and [review your destination](USER-MANUAL.md#choose-the-output-and-github-destination). Use **Dry run** to check access before publishing. Daily, weekday and weekly tasks can run with the app closed while the same Windows account is signed in. The installed [command line](USER-MANUAL.md#use-the-cli) can also run a saved job. For example, replace the job name below with yours.

```powershell
.\d2docs.exe automate --job "Nightly Documentation" --dry-run
```

## Install for yourself or everyone

Save **Install-1.4.0.exe** outside the application folder. Start setup normally on Windows x64 with .NET Framework 4.8. The desktop app and CLI include their runtimes.

| Choose | Who can run the installed copy | Where to find it in Start |
|---|---|---|
| **Just me** | Your Windows account. Use this for an existing personal installation. | Death 2 Documentation |
| **All users** | Everyone using the PC. Changes require administrator approval. | Death 2 Documentation (all users) |

To add the Power BI ribbon button, leave **Add to Power BI External Tools** checked for **All users** or select **Add a personal Power BI button** for **Just me**. Registration requires administrator approval. Restart Power BI Desktop after setup.

Choose **Install** or **Update**. Read the terms and third-party notices. If you accept, choose **Install or update**, then **Open app**. Keep the installer for **Restore** and **Remove**. Select the original scope to see that installation's versions. Close the app and CLI in affected sessions before making changes.

Each Windows account keeps its own library and license state. A valid perpetual license already activated under that account in Death 2 Measures or Death 2 Tabular 3 is recognized automatically. Otherwise the first normal launch or analysis starts a 60-day trial.

## Explore the product

| Task | In the User Manual |
|---|---|
| Read a report, project, template or model | [Open a local definition](USER-MANUAL.md#open-a-local-definition) |
| Connect to Power BI Desktop or Analysis Services | [Connect to a running model](USER-MANUAL.md#connect-to-a-running-model) |
| Select a workspace, capacity or linked reports | [Power BI Service and Fabric](USER-MANUAL.md#power-bi-service-and-fabric) |
| Review visual placements, dependencies and relationships | [Reports and relationships](USER-MANUAL.md#reports-and-relationships) |
| Check DAX, Power Query and saved role restrictions | [Expressions](USER-MANUAL.md#read-dax-and-power-query) · [Security and coverage](USER-MANUAL.md#security-and-coverage) |
| Draft, review and include approved text | [AI documentation wizard](USER-MANUAL.md#ai-documentation-wizard) · [Choose the evidence](USER-MANUAL.md#choose-the-evidence) · [Include approved notes](USER-MANUAL.md#include-approved-notes) |
| Define terms and review suggestions | [Business glossary](USER-MANUAL.md#write-a-business-glossary) · [Optional AI drafts](USER-MANUAL.md#optional-ai-description-drafts) |
| Compare revisions and choose rules | [Changes](USER-MANUAL.md#compare-two-revisions) · [Best practices](USER-MANUAL.md#choose-a-best-practice-profile) |
| Name the report folder | [Output options](USER-MANUAL.md#name-the-report-folder) |
| Produce HTML, Markdown, CSV, Word or PDF | [Business guide](USER-MANUAL.md#generate-a-business-guide) · [Technical guide](USER-MANUAL.md#generate-a-technical-guide) · [Branding](USER-MANUAL.md#branding-and-printed-guides) |
| Deploy approved HTML or Markdown | [Publish to a private GitHub repository](USER-MANUAL.md#deploy-a-guide-to-github) |

## Before sharing

Review **Coverage** first. A missing reference can reflect incomplete metadata. Saved role restrictions alone cannot establish effective access for a particular viewer. Keep technical guides private and review the business edition before distribution.

Microsoft connections require your existing access. Embedded sign-in depends on Microsoft Edge WebView2. PDF export uses a supported local browser. AI drafts start off and require a separate review before each handoff. Provider terms and fees may apply.

Use **F1 → Updates → Check for updates** to check this repository on demand. In 1.3.0, 1.2.0, 1.1.0 or 1.0.1, choose **Download and install on exit**, then **Yes** at exit to review setup. In 1.0.0, save the installer and close the app before running it. Keep your existing installation scope. GitHub's automatically generated source archives contain the public documentation. Use the signed installer under **Assets** to run the application.
