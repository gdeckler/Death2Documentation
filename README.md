# Death 2 Documentation

Build a searchable data dictionary and a guide to the reports that use it. Trace a measure back to its inputs, see where each field appears and approve glossary definitions before sharing them with business readers.

**[Download Death 2 Documentation 1.1.0 for Windows x64](https://github.com/gdeckler/Death2Documentation/releases/download/v1.1.0/Install-1.1.0.exe)** · [Release notes and SHA-256](https://github.com/gdeckler/Death2Documentation/releases/tag/v1.1.0) · [User Manual](USER-MANUAL.md) · [Installation](#install-for-yourself-or-everyone)

> The installer carries the Death 2 Software self-signed certificate also used for Death 2 Measures and Death 2 Tabular 3. Windows may show an unknown publisher. Compare the file hash and publisher certificate fingerprint with the release notes. Follow your organization's software policy.

## Try it in 30 seconds

1. Open **Death 2 Documentation** with the built-in **Retail** sample. Press **Ctrl+J** and choose **Executive summary**.
2. Choose **Use outline**. Edit the text and choose **Approve text**. This example works offline without an AI model.
3. Choose **Generate guide → Private technical guide → Approved guide notes**. In **Output**, enter **Retail First Review** for the report folder name.
4. Choose **Generate locally** and confirm. Choose **Open guide** and read your summary in **Overview** or **Guide notes**.

Press **F1** to keep the offline manual open while you work.

## What's new in 1.1.0

- [AI documentation wizard](USER-MANUAL.md#ai-documentation-wizard) lets you draft definitions in batches, explain DAX in business terms and summarize a model, a report or a revision. Review practice advice and check documentation quality.
- [Review the evidence](USER-MANUAL.md#choose-the-evidence) for each suggestion. Start with a local outline, supply text manually or choose a model. You decide what to send and what to approve.
- [Choose which notes to include](USER-MANUAL.md#include-approved-notes) when generating a guide. Review business-facing text separately before sharing.
- [Name the report folder](USER-MANUAL.md#name-the-report-folder) or leave the field blank for a dated name. An existing folder is protected from overwriting.

## Install for yourself or everyone

Save **Install-1.1.0.exe** outside the application folder. Start setup normally on Windows x64 with .NET Framework 4.8. The desktop app and CLI include their runtimes.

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

Use **F1 → Updates → Check for updates** to check this repository on demand. In 1.0.1, choose **Download and install on exit**, then **Yes** at exit to review setup. In 1.0.0, save the installer and close the app before running it. Keep your existing installation scope. GitHub's automatically generated source archives contain the public documentation. Use the signed installer under **Assets** to run the application.
