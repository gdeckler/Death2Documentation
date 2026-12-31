# Death 2 Documentation

Build a searchable data dictionary and a guide to the reports that use it. Trace a measure back to its inputs, see where each field appears and approve glossary definitions before sharing them with business readers.

**[Download Death 2 Documentation 1.0.1 for Windows x64](https://github.com/gdeckler/Death2Documentation/releases/download/v1.0.1/Install-1.0.1.exe)** · [Release notes and SHA-256](https://github.com/gdeckler/Death2Documentation/releases/tag/v1.0.1) · [User Manual](USER-MANUAL.md) · [Installation](#install-for-yourself-or-everyone)

> The installer carries the Death 2 Software self-signed certificate also used for Death 2 Measures and Death 2 Tabular 3. Windows may show an unknown publisher. Compare the file hash and publisher certificate fingerprint with the release notes. Follow your organization's software policy.

## Try it in 30 seconds

1. Open **Death 2 Documentation**. The built-in **Retail** sample works offline.
2. Choose **Field use**, select **East** and open **Usage paths**. Choose **Via report measure** and search for **Freight**.
3. Follow **East margin → Margin → Shipping → Freight**. Switch to **West**. The same calculation name appears there, but it has different inputs.

To try the new relationship diagram, choose **Generate guide → Review relationships**. Review the link between Region and Orders, choose **Select matching**, then **Generate locally**. Confirm and choose **Open guide → Relationships**. Press **F1** to keep the offline manual open while you work.

## What's new in 1.0.1

- [Open a report from the Power BI ribbon](USER-MANUAL.md#add-the-power-bi-external-tools-button). Setup registers Death 2 Documentation in External Tools for shared or personal installations.
- [Review relationships](USER-MANUAL.md#review-relationships-before-generating) before generating a business guide. Approve table connections without exposing hidden key columns.
- [Explore dependencies](USER-MANUAL.md#read-the-offline-guide) starting with the full selection. Use **Fit** for the overview, **Reset** to clear filters and **Draw all links** to expand a large preview.
- [Choose when to update](USER-MANUAL.md#check-for-software-updates). Starting with 1.0.1, download a verified installer and decide at exit whether to open setup.

## Install for yourself or everyone

Save **Install-1.0.1.exe** outside the application folder. Start setup normally on Windows x64 with .NET Framework 4.8. The desktop app and CLI include their runtimes.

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
| Define terms and review suggestions | [Business glossary](USER-MANUAL.md#write-a-business-glossary) · [Optional AI drafts](USER-MANUAL.md#optional-ai-description-drafts) |
| Compare revisions and choose rules | [Changes](USER-MANUAL.md#compare-two-revisions) · [Best practices](USER-MANUAL.md#choose-a-best-practice-profile) |
| Produce HTML, Markdown, CSV, Word or PDF | [Business guide](USER-MANUAL.md#generate-a-business-guide) · [Technical guide](USER-MANUAL.md#generate-a-technical-guide) · [Branding](USER-MANUAL.md#branding-and-printed-guides) |
| Deploy approved HTML or Markdown | [Publish to a private GitHub repository](USER-MANUAL.md#deploy-a-guide-to-github) |

## Before sharing

Review **Coverage** first. A missing reference can reflect incomplete metadata. Saved role restrictions alone cannot establish effective access for a particular viewer. Keep technical guides private and review the business edition before distribution.

Microsoft connections require your existing access. Embedded sign-in depends on Microsoft Edge WebView2. PDF export uses a supported local browser. AI drafts start off and require a separate review before each handoff. Provider terms and fees may apply.

Use **F1 → Updates → Check for updates** to check this repository on demand. From 1.0.0, save the installer, close the app and run setup using your existing installation scope. GitHub's automatically generated source archives contain the public documentation. Use the signed installer under **Assets** to run the application.
