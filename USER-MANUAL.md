# Death 2 Documentation User Manual

**Windows x64 · 1.4.0** · [Download the signed installer](https://github.com/gdeckler/Death2Documentation/releases/download/v1.4.0/Install-1.4.0.exe) · [Setup and rollback](#optional-setup-and-rollback) · [Release notes](https://github.com/gdeckler/Death2Documentation/releases/tag/v1.4.0)

Press **F1** to search these chapters offline. You can keep the manual open while using the application. In **Samples → Retail**, [follow a field](#field-lineage) or [trace a filter between tables](#trace-a-filter-between-tables). Try **Ctrl+J** to [write an executive summary offline](#try-it-in-30-seconds) and [choose your own report folder name](#name-the-report-folder).

| Get started and explore | Author and publish | Install and manage |
|---|---|---|
| [Start with the Retail sample](#start-with-the-retail-sample) | [Choose a best-practice profile](#choose-a-best-practice-profile) | [Optional setup and rollback](#optional-setup-and-rollback) |
| [Moving from Power BI Documenter](#moving-from-power-bi-documenter) | [Create custom rules](#create-custom-rules) | [Project library](#project-library) |
| [Open a local definition](#open-a-local-definition) | [Export a practice review](#export-a-practice-review) | [Documentation history](#documentation-history) |
| [Search the dictionary](#search-the-dictionary) | [Generate a business guide](#generate-a-business-guide) | [Local guides and recovery](#local-guides-and-recovery) |
| [Reports and relationships](#reports-and-relationships) | [Generate a technical guide](#generate-a-technical-guide) | [Appearance and shortcuts](#appearance-and-shortcuts) |
| [Read DAX and Power Query](#read-dax-and-power-query) | [Branding and printed guides](#branding-and-printed-guides) | [Troubleshooting](#troubleshooting) |
| [Security and coverage](#security-and-coverage) | [Deploy a guide to GitHub](#deploy-a-guide-to-github) | [Snapshots and evidence](#snapshots-and-evidence) |
| [Write a business glossary](#write-a-business-glossary) | [Read the offline guide](#read-the-offline-guide) | [Review shared definitions](#review-shared-definitions) |
| [Optional AI description drafts](#optional-ai-description-drafts) | [Use the command line](#use-the-command-line) | [Connect to a running model](#connect-to-a-running-model) |
| [Compare two revisions](#compare-two-revisions) | [Trial and shared perpetual license](#trial-and-shared-perpetual-license) | [Power BI Service and Fabric](#power-bi-service-and-fabric) |
| [Review practices](#review-practices) | [Check for software updates](#check-for-software-updates) | [AI documentation wizard](#ai-documentation-wizard) |
| [Ask Your Model](#ask-your-model) | [Documentation quality assessment](#documentation-quality-assessment) | [Scheduled workspace documentation](#scheduled-workspace-documentation) |

## Start with the Retail sample

Death 2 Documentation turns a file, a captured snapshot or a connected Power BI model into a guide that opens in a web browser without a server. The desktop workspace is an authoring tool. It can show private information that a business reader should never see.

For installation, search for **Choose who can use the app**. The examples under **Samples** work offline. Optional project examples with paths under **test-inputs** or **examples** illustrate expected results for the separate development project. These files are outside the installer.

The app looks for an existing Death 2 perpetual license before starting its own 60-day trial. Choose the shield in the lower-right corner to check your status. Press **F1 → Updates** for a manual release check.

In **1.4.0**, try **Samples → Retail → Field use**. Find **Margin** in **Orders** and choose **Field lineage** beside it. Follow **Revenue** to inspect its inputs. Use **Alt+Left** to return. The private technical HTML guide includes the same investigation under **Field lineage**. Open **Retail guide.html** beside the desktop app for an offline example with synthetic data. In your own projects, use a business guide for approved reader content.

Open **Schedules** with **Ctrl+T**. Choose **Try offline sample** for a local demonstration or **Check my access** to find your reports. Use **Check app access** to verify the Entra application separately before saving. **History → Details** shows the report counts for each workspace and the result of any GitHub comparison. See **Scheduled workspace documentation**.

To compare a report with another inventory, open the saved PBIT and choose **Reports > Compare CSV**. You can review twelve sheets, including **Field lineage**, **Field links**, **File information** and **Query use**. Search this manual for **Compare a report with a CSV**.

To see which fields merit review, try **Samples → Atlas → Practices → Documenter Compatibility**. Check **DC02** for **Reconciliation adjustment**. **Show hidden and excluded** explains why other fields stay in place. Open **Compare practices** to compare a list or inspect another template. Search for **Read the compatibility checks**.

To check every layout on a shared model, choose **Samples → Linked reports → Field use → Compare reports → Report coverage**. Choose **1** for **StudioPPU / Route 15** under **Only here**. It leads to **Reconciliation adjustment** in one visual. Atlas on its own had no placement for that column. The shared review protects it. Choose **Samples → Route capacity** to compare two datasets in a paginated report without connecting to a server.

For a quick walkthrough, press **Ctrl+J** or search this manual for **AI documentation wizard**. The offline outline example works without a model.

For a local question, press **Ctrl+Q** and ask **Where is Revenue used?**. To prioritize missing definitions, press **Ctrl+Shift+Q** from the main window.

### Your first five minutes

1. Open **Death 2 Documentation.exe**. The standalone Windows x64 app includes its runtime. If you use the ZIP, extract it first. Allow a few seconds for the first launch. The built-in Retail sample loads automatically.

2. In **Dictionary**, search for **Margin**. Compare the three exact matches. Northwind Retail owns the model measure. East and West own their own calculations.

3. Open the model measure. Check its source description, DAX, inputs and consumers. Follow a link under **Used by** and choose **Back** to return.

4. Choose **Add definition**. Enter “Revenue less cost of sales”, supply the owner alias “Finance” and choose **Approve both**.

5. Choose **Generate guide**. The sample starts with eligible names selected. Choose **Review relationships**, read the Region and Orders row and choose **Select matching**. Check that one relationship is selected. Select **Generate locally** and confirm.

6. Choose **Open guide** to launch **index.html**. In **Glossary**, find the approved definition. Open **Relationships** and follow the line between Region and Orders. Open **Dependencies** and choose **Fit** for an overview of the connected entries.

> The app reads definitions without changing the source, evaluating a query or removing an object. **Improved PBIT** creates a separate private template only after you review the selection.

## Moving from Power BI Documenter

### Find a familiar task

**Upload PBIT** becomes **Open file**. Select a template on this computer. No Data Vizioner account or upload is required.

For a list of your work, open **Project library** or press **Ctrl+L**. Recent files, saved connections and documentation history are local to this computer. There is no hosted file store.

**Report** becomes **Reports**. Filter by page or visual and follow a field into the dictionary. For **Model**, choose **Coverage > Table details**, **Dictionary** or **Relationships**. For **Info**, choose **Coverage > Source info**.

**M Scripts** becomes **DAX & queries**. **Roles** becomes **Security**. Select **Lineage** on an entry to step through dependencies or choose **Trace dependencies** for the full diagram.

Choose **Field use > Unused candidates** for a conservative review across the captured reports and model. **No visual found** is a wider list for the selected report. Check **Other consumers** for calculations, filters, relationships and roles.

**Practices** offers Death 2 Recommended, Documenter Compatibility and Custom Enterprise. Choose **Rules** to edit a custom profile using the Death 2 Measures editor. For the equivalent of Download Improved Version, open a local template and choose **Documenter Compatibility → Improved PBIT**.

**Generate guide** creates a new local folder. Use **Connect** to choose a running model or cloud inventory. GitHub can receive an approved business edition after a separate review.

## Open a local definition

Choose **Open file** or press **Ctrl+O**. Use a saved PBIX, PBIT, RDL, BIM, PBIP, definition.pbir, definition.pbism, TMDL document, D2M project.json or a compatible technical snapshot manifest.json.

### Inspect a paginated report

Open an **.rdl** file or select **Paginated definition (RDL)** for a paginated report in Power BI Service or Fabric. The **Reports** page opens its saved layout. Start with the counts of datasets, textboxes, parameters, groups and filters. A static layout can contain textboxes and no datasets.

- Use **Layout dataset** to isolate a dataset before filtering by kind. **No dataset match** collects references whose scope could not be resolved. The picker is disabled on a static layout. A dataset row counts declarations, distinct fields with a match, matched references and unresolved items. A declared alias can have several references. **No reference observed** means the reader found no match in this saved layout.
- Choose **Layout kind** to show declared fields or a role such as textbox, group or filter. Search for a dataset, field or location. Select a name to open the dictionary. **Export CSV** includes the summary, matching rows and dataset IDs. The summary always describes the full report. Reset restores the full list.
- **Matched in dataset** means a reference resolves to a field declared in that report's dataset. It cannot establish a Power BI semantic model link. Dynamic references, unsupported expressions or ambiguous aliases can remain unresolved. Check **Coverage** before drawing conclusions.
- In **Binding review**, **RDL_LAYOUT_ONLY** means the read stops at the saved layout. Even when all aliases match, verify the actual source and runtime output separately in Report Builder. **RDL_LAYOUT_PARTIAL** also flags skipped constructs or unresolved references. Check their dataset scope before relying on field counts.
- This read omits connection strings, dataset commands, text values and parameter defaults. It never runs the report, evaluates expressions, connects to a declared source or retrieves data rows. Printed page counts depend on rendering and are unknown. The HTML overview identifies the saved paginated layout. A technical guide shows its summary and a **Review layout** button. On a static report, **Layout summary only** is expected when there are no dataset fields or expressions.
- Choose a **private technical guide** to include layout details. Open **Reports** in HTML, **paginated-report.md** in Markdown or **paginated-report.csv** in CSV. Word and PDF include a paginated report section. The business edition can include the approved report name. Layout details stay private.

In the optional source project, try **test-inputs → Paginated → Depot dispatch.rdl**. The Shipments dataset declares two fields. Filter to **textbox** to see two matched references. Search for **PalletTotal** to keep only the Pallets field. An exported CSV now has one layout summary and one result. Open **Opening hours.rdl** for a single static textbox.

For a two-dataset example, choose **Samples → Route capacity** or open **test-inputs → Paginated → Route capacity.rdl** in the development folder. Choose **Trips** under **Layout dataset**, then **dataset field** under **Layout kind**. Find **RouteCode**. Four references match this alias in Trips. Change the dataset to **Routes** to see one match for the identically named alias there. Reset and search for **RunCode** to see a declaration with no observed reference. The sample includes grouping, sorting, filtering, a calculated field and parameter choices. Its connection and commands are fictitious. Open it only for layout inspection.

**Why is there only one row for 29 textboxes?** A saved page can contain headings, labels and other static text without referring to any dataset. The two paginated definitions checked in December 2026 each had 29 textboxes, zero datasets, zero parameters, zero groups and zero filters. Both had a single **Static text layout** row. The reader counts the boxes without copying their text into the guide. **Complete** here covers the saved static layout only. It says nothing about rendered pages or printing. With the optional source project, open **test-inputs → Paginated → Transfer board.rdl** and review **Reports**. The invented transfer schedule has the same counts.

### Choose the right scope

Prefer **project.json** with durable project and artifact keys to compare versions. Select a PBIP for its associated report and model. Select the model alone if report usage is outside your review. Saved files cannot include unsaved Desktop edits.

For projects, keep the report and semantic model folders together. A thin report without its shared model can have local calculations but incomplete upstream links. A missing model does not establish that a field is unused.

Keep the original package path for a repeat build. Moving a PBIX or PBIT to another folder can change its identity even when its contents are identical. If a previous approval no longer matches, reopen the package at its new location and review a fresh selection.

### Local paths

Use a trusted, fully downloaded folder on a local drive. The shared reader rejects network roots, symbolic links and reparse points. OneDrive can mark even downloaded folders as reparse points. Copy the source project into an ordinary local working folder if required.

> The executable may live in this project. The input definitions and generated guide require non-linked locations.

## Search the dictionary

Press **Ctrl+K** or **Ctrl+F**. Enter part of a name, path, display folder, source description, definition, owner or alias. Filter by type, source and property. The property choices include display folders, owner aliases and observed use. Choose a folder on the right to see its entries. Clear the search and return all three lists to their first option to reset. **Export results** saves a private CSV for the matching entries. Only approved definitions are included.

The selected object appears on the right. Its parent path distinguishes repeated names. Click the path to inspect its parent. A hidden label describes model metadata. It is independent of role permissions.

**Contains** lists children. **Inputs** lists direct providers. **Used by** lists direct consumers, including nonvisual links. Follow another entry to trace a longer path. **Alt+Left** returns through object links.

A field referenced by both sorting and display can have two evidence types. A hidden tooltip can still consume a measure. Review the link labels before interpreting the results.

### Lineage

Select a dictionary entry and choose **Lineage**. **Inputs** lists the objects it references. **Used in visuals** lists placements on report pages. **Other consumers** lists calculations, filters and other objects that refer to the entry. Several roles on the same visual count once. A visual's own filters stay with that visual. Clear **Show empty** to hide groups without matches.

Try the Retail sample. Search for **Margin** and choose the one under **Northwind Retail / Orders**. Its screened DAX subtracts cost of sales from revenue. Look for two inputs, three visuals and four other consumers. Open **Revenue**, then use **Back** to return to Margin with the search still applied. Open **Gross margin** to inspect its display, formatting and tooltip links along with the bookmark that uses it.

**Show details** returns to descriptions and glossary actions. **Trace dependencies** opens a diagram for longer paths. Counts are limited to direct links present in the current edition. In the Retail business guide, readers see just one permitted Margin placement. The hidden tooltip and technical formula stay private.

## Reports and relationships

Choose **Reports**. The six totals count distinct pages, placements, types, referenced tables, measures and columns for the current filter. A visual with no fields still counts. Layout groups hold other visuals. The desktop and HTML report views keep groups out of placement totals, page counts and visual CSVs. Each child visual counts once. Group entries remain in the technical inventory. Click a type bar, then a page bar. Export the intersecting rows to CSV. **Reset** clears the selection. Open a visual to see its fields and select one to inspect other consumers. Use **Alt+Left** to return.

When you select **Measures** or **Columns** under **Field type**, the chart ranks pages by the number of matching placements. Ties stay in report order. Pages with zero matches remain available. The selected totals change with the filter. The complete report totals stay in the tile headings or above the list in HTML. **Reports > Pages** counts distinct direct fields on each page across all references, including sorts. A field on three pages counts once on each page and once in the report total. **Export CSV** retains the original seven-column page inventory. **Page totals CSV** includes distinct counts and separates saved phone positions from unknowns. In a guide with CSV output look for **tables/page-totals.csv**.

Choose **Visual fields CSV** in the desktop app or a private technical guide for one row per selected visual and resolved field. It keeps every field on a matching visual. **Visual Name** is the screened source identifier when available. **Title** is the display label. A hierarchy includes its level, and multiple uses of the same field share a row. **No resolved field** can mean a decorative visual or an unresolved binding. Check **Coverage → Binding review** before drawing conclusions.

When a page, type, field kind, mobile or text filter is active, **All pages CSV** exports the full set of placements for the selected report or reports. It retains **All references** or **Related fields**. Your other filters stay on the screen. This works in the desktop workspace and technical HTML guide. Use **Visual fields CSV** to export only the filtered result. Both choices preserve a placement with no resolved fields.

When the report uses a field only to sort a visual, **Field references** offers two choices. **All references** includes those fields. **Related fields** omits just the sort-only pairs. It keeps fields with any other role, including filters and tooltips, and retains placements with no fields. Selecting **Measures** keeps all the fields of each matching visual. A sort-only measure can therefore change both the placement count and the number of rows exported. The technical guide adds **tables/related-fields.csv** when the views differ and CSV is selected.

The **Visual fields CSV** button uses different filenames for each selection. Save **Visual fields.csv** for all references and **Related fields.csv** for the narrower view. Keep both when comparing results. A caption can have the same text as a field without referring to it. Review the table name and the evidence column before counting a match.

Try **Samples > Retail > Reports**. Search for **Margin**. The model measure has three placements across the report set. In **Related fields** it appears on two. The remaining placement uses Margin to sort. **Reset** restores all references. In **Field use**, all three placements still count toward impact. A visual with no explicit title may show a readable type label. Use the source name and ID to tell repeated labels apart.

**Mobile layout** shows **Saved** when the shared reader can link that placement to its mobile definition. **Unknown** can mean missing or unsupported evidence. Neither value rates the design on a phone. A technical guide with CSV selected and at least one visual also contains **tables/visual-fields.csv** for the full scope. **Export CSV** continues to give one row per visual.

When at least one placement has saved mobile evidence, **Reports > Visuals** offers **All layouts**, **Mobile saved** and **Mobile unknown**. Use a bar or a field type to narrow the same selection. The bar counts and both visual CSVs follow the selection. **Reset** clears it. The technical HTML guide has the same choices.

### Compare a report with a CSV

Open a local PBIT with one report. Choose **Reports > Compare CSV** or **Coverage > Source info > Compare CSV**. This private review runs offline. The CSV is read as text. No expressions or formulas run.

1. Select a **Comparison sheet**. Start with **Full template**. When you open the dialog from filtered visuals you can also choose **Current visual filters** on the **Visual fields** and **Related fields** sheets. Match the filter and field scope used for the reference. **Save current CSV** gives you the supported headings and the input file’s SHA-256 fingerprint.
2. Choose **Open reference** and select a UTF-8 comma-separated file. An existing visual fields or package export also works. For other formats, map a copy to the example headings. Keep the original export. Never add a fingerprint to an export whose source you cannot verify.
3. Check the source notice and the header summary first. A different or blank value in a fingerprint column blocks comparison. Without that column the source remains unknown. A matching fingerprint is a declaration about the input. It cannot identify or authenticate an exporter.
4. Choose **Differences** for changed cells or rows found on only one side. Check **Unknown or ambiguous** for missing evidence, repeated identifiers or withheld values. **Equal** concerns compared properties only. **Save results** includes all observations, even when the screen is filtered. A fresh comparison starts when you reopen the dialog.

Choose the sheet that matches the question. **Visual fields** and **Related fields** compare placement and field pairs. **Page totals** compares counts by page. **Model fields** compares model columns, calculated columns and measures by table, name and kind. It separates related placements from all placements. **Unused candidates** applies the same model scope to the review list. Both model sheets exclude private tables and report-local measures. Review those separately in **Table details** and **Report measures**.

**File information** adds Connection Mode, read mode, compatibility and container version to the dated properties. For a one-row observation use the headers **Property,Value** and enter **Connection Mode,Data Import** only when shown. Choose **Listed rows only** for a partial observation. The **Source dates** sheet keeps its original columns.

**Field lineage** checks model fields by **Table**, **Field** and **Kind**. Use **Column**, **Calculated column** or **Measure** and at least one count heading from the example. The sheet excludes private tables and report-local measures. A blank, invalid number or missing category stays unknown. Enter zero only when you saw a loaded group with no items. **Field links** checks individual edges by field path, category, related object path and related kind. It compares **Evidence** separately if supplied. You can use **All links CSV** from Field lineage. Repeated identities stay ambiguous. A different target gives a current-only row and a reference-only row, even when the total stays the same.

For **Field lineage**, **Field links**, **File information** and **Source dates**, choose **Listed rows only** when your reference covers only part of a template. Count comparisons include the listed fields. Property comparisons include the listed properties. For links, every current link of each listed field is still checked. Unlisted fields or properties remain outside this comparison. **Save current CSV** always gives the complete sheet for these four choices. **Save results** records the scope and the number of current rows included. **Full template** remains the default.

In the local project open **test-inputs/Practice lab.pbit**. Compare **Field lineage** against **test-inputs/Field review/Partial counts.csv** using **Listed rows only**. Choose **Differences**. The reference has three inputs for Margin, while the model shows two. Now compare **Field links** with **Swapped target.csv** in that folder. Each side has 178 links. Net sales is missing from the reference and Returns takes its place.

**Relationships** compares the two endpoint paths in source order, cardinality, filter direction and active state. **Query use** compares query paths and categories, known functions, steps and consumers. **Custom visuals** checks packages and placements. **Source dates** keeps the file, document, model and processing clocks separate. A sheet with no rows offers no evidence of a match. Save an unaltered copy of each external CSV alongside the original template and record the filters used.

Visual rows match by page, source visual name, related table, field and level. Keep the level column even when empty. Each field appears once per placement. An image can have a blank field. Mobile and custom flags accept Yes or No, TRUE or FALSE and 1 or 0. Missing mobile evidence cannot establish No. Packages match by key, including a GUID or Visual GUID header. Dates match by property. Compare the displayed value and its source independently. Use the shown UTC date format. Times without a time zone stay uncertain. Extra columns are counted and excluded. The limits are 30,000 rows, 64 columns and 16 MiB per input.

To try it with the optional source project files, open **test-inputs/Export check/Transit audit.pbit**. Under **Visual fields**, choose **Fields.csv** in the same folder. All 94 rows pair. Six visuals have saved mobile entries. Now open **Review fields.csv**. Five differences and one duplicate identity are intentional. **Review packages.csv** changes one version. **Review dates.csv** changes both the value and the evidence for Last processed. These reference files were calculated from synthetic source definitions.

Open **Pages** for the source order, page type and number of visuals on each page, including tooltips. Select a count to see the visuals on that page. Use **Export CSV** for the page list. In Atlas the five counts are 25, 16, 22, 1 and 1.

Try **Samples → Atlas**. The report has 65 visuals. Choosing Card narrows it to 33. The Channel performance page has seven of those cards. The filtered CSV contains seven rows. Use **Custom visuals** to inspect package claims, including packages with no observed placement. **Report measures** keeps same-name calculations separate even if a report's model is unavailable.

### Check custom visual metadata

In the optional source project, open **test-inputs\Channel operations.pbit** and choose **Reports → Custom visuals**. Four entries appear. Three come from manifests and one is a placed type without a manifest. Search for **ChannelHeatLayer**. The Channel heatmap declares visual API 5.3.0. Choose **Show placements** to see the three instances. **Reset** restores the full report.

Return to **Custom visuals** and search for **RibbonShift142**. Its publisher and version are unknown. **Show placements** still opens its three visuals. In the HTML guide, use your browser’s Back button to return to the same filtered list. The CSVs preserve the difference between an unplaced package and a placement without a manifest.

**Export CSV** follows the active filter. The package file includes the report ID, visual key, available version and publisher, placement count, page names and IDs, visual IDs, manifest status, and any selected package details. **Visuals** also exports field IDs and separate X, Y, Z, width and height when the source supplies them. Compare IDs for an exact match when names repeat.

Choose the package details option in a private technical guide to include permitted descriptions, addresses, API version, visual name and class. Manifest claims are unverified statements. The viewer does not execute visual code or follow links. Author contacts stay out of the guide. A package with zero placements is different from a placement without a manifest.

For a running Power BI Desktop report, the shared reader checks the selected process and its saved layout before reading package declarations. Save changes in Desktop and reconnect to refresh that evidence. A live model can contain edits absent from a saved template. Open the exact PBIT for a reproducible CSV comparison.

### Report measures

In **Reports > Report measures**, filter by report and visual use. Each report owns its local calculations, even if their names match. Try Retail and select **Used in visuals**. Both reports have a local Margin. East subtracts shipping and West subtracts 125. Search for **[Shipping]** to isolate East when screened DAX is visible. Use **Reset** and select **All reports** to widen the scope.

Open a measure for details or follow its page and visual links. **Export CSV** saves the filtered metadata with report and measure identities, format, direct visual count and other consumer count. For an excerpt, open the measure and use **Save excerpt**. Missing or unverified DAX stays withheld. Try **Thin pair** to see two distinct local calculations with missing upstream models.

### Field use

Choose **Field use** in a project with fields and reports. You can also open **See direct visual use** from a column or measure in the dictionary. This pins a single field. Choose **Show all fields** to remove the pin or **Reset** to clear the entire selection.

1. Choose **Samples > Atlas > Field use**. Look for 47 columns and measures. Choose **Used in visuals** to see 29 fields used directly across 65 visuals. Displays, sorts, tooltips, conditional formatting, drillthrough and visual filters can all count.
2. Choose **No visual found**. Eighteen fields lack direct placements. **Other use only** keeps the 17 with other observed consumers. Search for **Review code** and open its role to see an object restriction.
3. Clear the search and choose **No references found**. Only **Reconciliation adjustment** remains. Coverage is partial. Check other reports and security before treating a result as a cleanup candidate.
4. Choose **Reset**, select the Sales table and inspect **After freight**. Expand **Screened DAX** where available. Follow a visual and use **Back** to return to the same filters.
5. **Export CSV** saves all matching rows, including subsequent result pages. A field has one row for each visual, with all observed binding roles together. A field without a matching visual has a single status row.

**Tables without visuals** finds fields whose entire table lacks a direct placement within the selected report scope. **No linked layout** means usage is unknown. A blank count carries that uncertainty. Selecting a report keeps its own measures and those from a verified model. Indirect DAX references and role restrictions remain separate from direct placements. The technical view can filter hidden objects, including fields in hidden tables.

In a private technical review, **Unused candidates** starts with the Death 2 Measures unused-field check and requires a linked layout. It checks for consumers across all captured reports and model links, even when you select just one report. It includes hidden fields. Verify partial coverage, external reports, dynamic expressions and security before removing anything. **Field visibility > Exclude private tables** hides fields belonging to tables explicitly marked private by the source. A hidden table can still be public in this sense. Use **Private tables only** to review the difference. The same two choices are in **Table details > Table category**.

When a query cannot be fully traced, the field list and the **Model fields** and **Unused candidates** comparison sheets keep the **Unknown · partial coverage** warning. Omitting Power Query text from a technical guide keeps the warning for known trace gaps. Treat each candidate as a prompt for review. Verify who uses it before hiding or removing the field.

The usual **Field use** CSV keeps its existing columns. With **Unused candidates** selected, the export adds **Unused review** and **Private table**. A technical guide with CSV output includes **tables/unused-fields.csv** for a report with model fields. An empty list contains only the header. When the source declares private tables, **tables/private-tables.csv** lists them separately. The regular **model-tables.csv** keeps its original columns. The full inventory can include private tables. Apply the same visibility scope on both sides before comparing.

### Field lineage

Choose **Field lineage** beside a column or measure in **Field use** or **Dictionary**. You can also reach it from the dictionary’s **Lineage** view. A technical HTML guide offers **Field lineage** in its sidebar. Every card looks across the reports in the current capture. A report filter from **Field use** cannot remove evidence from a second report here.

1. Try **Samples → Retail**. Choose **Field use**, find **Margin** under **Orders** and open **Field lineage**. Look for two related visuals and one **Visual sort only** entry. **Field use** counts all three placements.
2. Choose **Depends on fields or tables**. This limits the list to fields with those inputs and puts that section first. **Follow** opens another field’s card. Select an object name for its dictionary or report detail. Use **Alt+Left** in the desktop app or the guide's **Back** control to return.
3. Use **Trace inputs** to follow dependencies through successive calculations. **Trace impact** looks in the opposite direction. Open **Usage paths** for the sequence from a consumer to its source. A field parameter can select several targets. A possible selection cannot confirm which one was active.
4. Choose **Other use only** to see fields with another consumer but no related visual. Try **No linked layout** on a model opened by itself. With **Show empty**, an empty report category says **Not captured** when a report is missing. **Review candidates** is a starting point. Check partial coverage and other workspaces before acting.

The first nine groups count the fields or tables that consume the selected field, its inputs, relationship endpoints, role predicates, fields it sorts, its own sort key, filters, bookmarks and related visuals. One object is counted once in a group. A visual and its filters can contribute to different groups. A sort-only reference appears separately.

**Other inputs** and **Other consumers** retain evidence such as an unqualified column reference, a calculated table output or a field parameter definition. **Related grouping keys** and **Used for grouping** track possible grouping through a relationship. **Object restrictions** separates object security from row filters. **Other report uses** retains remaining report links. Open a graph to see the underlying objects. Omitting DAX from a technical guide keeps calculated column labels without including the formula.

**Export counts** includes all matching fields across pages. **Export links** includes every category for the selected field. **All links CSV** ignores field filters and exports the complete list. A technical guide built with CSV output includes **tables/field-lineage.csv** and **tables/field-links.csv**. Business guides omit these sheets and the card data. A zero means no such link was observed. An empty report-use cell means no linked layout was available. Treat both exports as private metadata.

### Start from a visual or table

In **Reports → Visuals**, choose **Lineage** on a row. In **Coverage → Table details**, choose **Lineage** beside a table. In a technical HTML guide, the row links are **Visual lineage** and **Table lineage**. You can also open these views from the object in **Dictionary** or from a field card that links to the object.

- For a visual, use **Reference at origin** to select **Related fields**, **Visual sort only** or a recorded role such as **Display**, **Tooltip** or **Visual filter**. **Sort** includes every field used for sorting, even if it is also displayed. **Visual sort only** isolates fields with no other role on that visual. One field can have several roles.
- For a table, select **Table columns** or **Table measures** to see the fields it owns. A calculated table may also list inputs from elsewhere. A table reference and table membership are different. **All references** includes both.
- Try **Samples → Retail → Coverage → Table details → Orders → Lineage**. Select **Table measures**, find **Margin**, and open its card. The list is limited to that table. The card includes uses across all captured reports. A matching name in a different table never merges the two objects.

**Export scope** writes one row per matching field with the origin ID, field ID and all recorded roles. **Export counts** uses the same filtered fields. **All links CSV** still covers the entire capture. **Reset** clears the filters while retaining the visual or table. **Leave scope** returns to all fields and keeps the current field selected where possible. Use **Alt+Left** or the guide’s **Back** control to restore a scoped search.

These lists contain resolved columns and measures. A visual with only hierarchy references, an unavailable model or no bindings can have an empty list. Use the original visual, **Reports** and **Coverage** to investigate. A blank list alone cannot show that an object is safe to remove.

### Follow indirect usage

Start in **Field use > Usage paths**. The current report and any pinned field carry over. Clear the origin filter to see model-wide rules and queries. In a model without a report, open a column in **Dictionary** and choose **See usage paths**. The private HTML guide also has **Usage paths** in the sidebar.

1. Open **Samples > Retail**. Select **East** in **Field use**, open **Usage paths**, choose **Via report measure** and enter **Freight**. Follow **East margin → Margin → Shipping → Freight**. Freight contributes to the visual without being placed directly on it. Select **West** to check its different Margin.
2. Choose **Inputs** on the consumer to see its upstream graph. **Impact** on a field shows downstream consumers across the project. Both open **Dependencies** at **Transitive** depth. Use **Alt+Left** to return. Choose **Reset** before inspecting another origin.
3. Choose **Calculation item**. **Prior year** explicitly reads **Order date**. The active measure depends on context. **Unknown** preserves the open question. Choose **Row security** for the **Access group** filter and **Object security** for **Legacy code**. These refer to saved definitions. They cannot establish a viewer's access.
4. In the optional source project’s **test-inputs/Usage paths/project.json** example, choose **East** and **Field parameter**. The grouping slicer can select **Tariff** or **Segment**. Neither is a direct placement. The example also adds **Regional shipping** between **Margin** and **Shipping**.
5. For a query example, open **Samples > Decisions**, select the **Chosen fare** column and follow **See usage paths**. **Power Query** lists the selector, three candidate inputs and the decision that cannot be resolved from metadata. Include screened DAX and Power Query when generating a technical guide to see the corresponding issues and query evidence.

**Static** means a reference is explicit. **Possible** identifies a choice or fallback. **Unconfirmed** stops at an inferred link or missing binding. **Unknown** records a decision or unresolved reference without choosing an input. A path shows one short explanation per consumer, input, use and evidence level. It does not count executions. A limit warning means the list is incomplete. Open an individual graph for more detail.

**Export CSV** includes all matching rows and stable IDs. The technical CSV set contains **tables/usage-paths.csv** when evidence is available. Business guides omit this analysis. **Field use** and **Compare reports** continue to count direct placements only.

### Compare reports on a shared model

For a quick offline test, choose **Samples → Linked reports** and start at step 2. The 16 layouts come from the synthetic Atlas model. Each has five pages and 65 visuals. They share 29 placed model fields. Route 15 adds one field, so its summary shows 30 placed fields and **1** under **Only here**.

1. Choose **Power BI Service** and list the exact workspace names together. Choose a semantic model, select **Definition** or **XMLA**, then use **Review linked reports**. Add two or more reports. Save the connection for later review if needed.
2. Open the selection and choose **Field use > Compare reports**. This view is also available in private HTML guides with a shared model. Select a reference report. Reports with the same caption keep separate identities.
3. Choose **Used elsewhere only**. Every result has a direct placement in another selected report and no observed placement here. Choose a field to see the visuals and other consumers, then choose **Back**. **Several reports** shows fields shared by multiple reports.
4. Choose **Report coverage** to see one row per selected report on this model. Compare the number of pages, visuals, distinct model fields, fields seen **Only here** and fields shared by several reports. Choose a report to see all its placed fields. Choose a positive **Only here** count to see just those fields. The **Only here** placement filter follows the reference report. **One report** finds single-report placements anywhere in the selection.
5. In **Report coverage**, **Export CSV** saves the entire selected model’s report list, including coverage limits and report IDs. Choose **Compare fields** to return to the previous filters. Clicking a field opens its visual placements. **Back** restores your comparison.
6. In the field list, **Export CSV** saves every match for the current reference and filters. The complete technical CSV package includes **tables/report-comparison.csv** with all model fields and no reference selected. The two reference columns are blank in that file. The report summary is in **tables/report-coverage.csv** and **markdown/report-coverage.md**. The private Word and PDF guides include a **Report coverage** section.

A missing reference layout makes the local count unavailable and disables any inference of absence. Partial coverage can miss visual references. Report-local measures remain in **Field use**. This comparison uses confirmed model links and observed visual placements. Check calculations, relationships and role rules before removing a field. A blank count or dash means unavailable. If any selected layout is missing, **Only here** cannot rule out a placement there and stays unavailable for every report. **Selected reports only** means additional known reports were left out. Even when all listed reports are included, the service may hide other consumers from your account.

### Compare City Fares and Route Load

If the City Fares sample is already published, start in **Connect → Power BI Service**. You can repeat this check without publishing either report again. The **Fare review** example for editing a Desktop template is a separate model.

1. Enter the two exact workspace names together, separated by a semicolon. Choose **List workspaces**. In the workspace containing the model, choose **Semantic models → List items → D2D City Fares** and **Fabric definition**.

2. Choose **Review linked reports**. Use **Add report** for **D2D City Fares** in the model workspace and **D2D Route Load** in the other workspace. Check the workspace beside each name. The live check found three linked reports. Leave the third unselected so you can reproduce the two-report comparison. Other reports stay in place.

3. Choose **Save connection** to keep the selection, then **Open selection**. The two sample reports share one model. Each report has one page and nine visuals. If a layout is missing, verify both workspaces, the current model link and your existing access before interpreting an empty result.

4. In **Field use → Compare reports**, choose **D2D City Fares** as the reference and **Used elsewhere only**. The one result, **Load factor**, appears in three Route Load visuals. Choose **Export CSV** to save that result. Change the reference to **D2D Route Load**. The one result is now **Average fare**.

5. Choose **Several reports**. Both reports use **District**, **Fare revenue**, **Riders**, **Route** and **Seat capacity**. Additional selected layouts can change either list. Reopen the saved connection from the project library and use **Review linked reports** again to confirm the same report IDs.

For the security check, search this manual for **Check the West dispatch role**.

### Relationships and dependencies

Choose **Relationships** for the endpoints, cardinality, active state and filter direction of each model relationship. Click a table or endpoint to inspect it. Try **Active only** to exclude inactive joins. Choose **Expand table** for the edge list or **Export CSV** to save it.

Choose **Dependencies** or **Trace dependencies** on an object. Add one or more objects with **Focus**. Follow **Inputs** to providers or **Impact** to consumers. Pick a depth and filter by report or type of link. A group of mutually dependent objects is marked as a cycle. The desktop workspace draws up to 200 objects. The paged edge list and CSV contain the full selected result within the chosen depth. For the generated HTML diagram, see **Read the offline guide**.

In a technical view, choose **Link kind → Field formulas** to follow confirmed formula references between measures and columns. Try **Field lineage → Trace inputs** on Margin. Switch between **Direct** and **Transitive**, then **Inputs** and **Impact**. **Export CSV** saves the selected edges. Return to **All links** before making a visibility decision. Contextual reads, calculated table outputs, grouping keys, layout, security and other uses can be outside the field-only trace.

Drag the diagram background to pan. Use **+**, **−** or Ctrl and the mouse wheel to zoom. **Fit** centers the drawing. **Reset** restores the initial scope.

An arrow shows filter propagation. A two-headed arrow indicates both directions. A question mark means the direction was indeterminate. An inactive relationship is still a model relationship.

### Trace a filter between tables

Choose **Relationships → Filter paths** in the app or a private technical HTML guide. The diagram lets you explore neighbors on either side of a table. Filter paths follows each relationship’s recorded direction within one model.

1. Choose **Start table** and **End table**. To try the example in the project, open **test-inputs/Harbor network.bim** and select **Regions** and **Loads**. The active path goes through **Ports** and **Sailings** using **Origin key**.
2. Choose **Reverse**. Filters from Loads cannot travel back to Regions through those one-way links. Choose **Reverse** again, then **Include inactive**. Select **Path 2** and find **Arrival key**. This path uses an inactive relationship and needs different model behavior to propagate.
3. Select a key to open its dictionary entry. **Back** restores your tables and selected path. **Export paths** writes one row per step for all returned paths, six rows in this example. **Back to diagram** returns to the table view.

A path never revisits a table. Bidirectional relationships can be followed in either direction. Reversing a link also reverses the cardinality shown in the step. The security direction is displayed separately. These paths do not simulate DAX overrides, row-level security or effective access.

The app excludes automatic and unknown directions. The summary counts exclusions for the selected model. A partial search stops at 200 paths, 128 steps or 250,000 examined links. Check the warning and **Coverage** before ruling out a path. A business guide offers only the approved relationship diagram.

> Retail links Region and Orders through a hidden key. In a business guide, choose **Generate guide → Review relationships** and approve the **tables only** row to draw the connection. The key columns stay private. A technical guide can show the full relationship, including the keys.

## Read DAX and Power Query

Choose **DAX & queries** and select **DAX** or **M** when available. Select a calculation, partition or shared query. Screened code appears in a selectable text area. A withheld expression cannot be recovered from that area.

DAX comes from the captured definition. M requires matching model metadata. Power Query evidence can come from BIM, TMDL, a supported Power BI package or a frozen attached definition. The reader checks each model separately. A bare snapshot has no M text.

Open **Coverage** for the reason. An unavailable listing is different from a model with no transformations. No query is executed.

Technical export has separate **Screened DAX** and **Screened Power Query** options. Listings containing quoted strings, connectors or unsafe syntax may be withheld. Inspect the excerpts privately before sharing.

### Follow a Power Query field

1. Choose **Samples** and **Orchard**. Open **Power Query map**. This view appears when the current model includes Power Query evidence.
2. In **Query steps**, find **Packing list**. Its inputs are **Dispatches** and **MinimumBoxes**. Select a name to open the object, or **Impact** to see downstream references. Steps follow declaration order. A listed step can exist without contributing to the result.
3. Filter for parameters. **MinimumBoxes** is a required number. Values, connection addresses, SQL text and file locations are omitted from the map. A missing type or requirement is unknown.

**Used by queries** lists direct Power Query consumers. **Table used by** shows direct DAX consumers of the loaded table, including calculated tables. These lists answer different questions. Reading one column alone does not create a whole-table link. Search for a consumer or follow its name. The query steps CSV includes both lists. For a protected query, the shared reader can still identify known functions. The map labels a partial trace and omits protected values. A missing step count is unknown.
4. Select **Column lineage** and find **Net value**. Follow the two inputs from **BoxCount** and **UnitPrice** through the rename and added column. **Static trace** means the supported transformations could be followed in the supplied definition. Row membership, counts and actual values cannot be inferred.
5. Clear the search. Find **April**. The pivot has no supported static path, so **Stopped** gives the reason. **Partial trace** means some inputs could be followed. **No input fields** applies to a declared empty inline table. Missing fields elsewhere are unresolved.
6. Choose **Export CSV** to save the filtered view. The step file includes declarations and inputs. The lineage file has one row per path.

Select **Screened Power Query** in a technical guide to include the map, alongside any permitted M excerpts. A withheld excerpt can still have usable structural evidence. HTML supports search, input links, impact and filtered CSV downloads. Markdown links to the object pages. Word and PDF include the map and the tables folder includes **query-steps.csv** and **column-lineage.csv** when available. The business guide omits the map and the code.

Analysis is local and read-only. A missing or ambiguous query, dynamic expression, nested scope, unsupported transform or analysis limit may prevent a link. Two different models never share a query namespace. Review all displayed metadata before sharing a technical guide.

### Follow conditional fields

Open **Samples → Routes → Power Query map → Column lineage**. Find **Price offered**. **Peak** controls the choice. **Express fare** and **Standard fare** are possible inputs. **Value-dependent selection** means only a real evaluation can identify the selected branch. The tool never evaluates it. Search for **Unmapped price** to see an unconstrained runtime field name stop.

The extended reader handles bounded literal lookups, certain record or list expansions and simple joins with separate declared schemas. It checks literal field labels and input ownership before drawing a path. Nested dynamic code, ambiguous names, pivots and arbitrary functions can still stop a trace. **Static trace** concerns value inputs. It cannot establish filtered row counts or which rows survived a join.

### Trace parameters, branches and fallback inputs

Open **Samples > Decisions > Power Query map > Column lineage**. Use **Input evidence** to find columns by the part an input plays. The list and CSV keep all paths for matching columns so you can see the alternatives together.

- **Chosen fare** uses **Peak** as its selector. The first branch uses Peak rate and Fee. The other uses Basic rate.
- **Settled amount** uses Charged and Trips first. Refund is an error fallback. A fallback can occur only if the first expression raises an error.
- **Daily fare** uses the logical parameter **Use weekend** to choose a table. Both possible input fields are shown.
- **Listed rate** comes from a declared SQL Server projection. The server is a parameter. Verify the selected environment in Desktop.
- **Rate applied** uses a parameter as the field name. No column is assumed from its default value.

**Confirmed input** describes a source in a supported expression. **Possible input** identifies a branch that may supply the result. **Unresolved** marks the evidence limit. No branch is evaluated and no server is contacted. The sample includes a deliberately broken reference to a retired field.

For a comparison such as `if [Trips] > 0 then [Charged]/[Trips] else 0`, Trips is both a selector and a possible input. A constant, including `otherwise null`, appears as **Literal result** with its value withheld. The result has no source field. A missing or ambiguous source stops the trace.

Choose **Coverage > Binding review** and select **DAX**. Look for **Fares over ten** and **Share of selection**. Their guidance separates added filters from the selection used for totals. **Prior method** has an unresolved dependency. A reference to a retired field creates no new model object.

### Explain a Power Query

1. Choose **Samples → Orchard → Power Query map**. Filter to **Shared query** and choose **Explain** beside **Dispatches**. Parameters have no explanation request. You can enter a business summary and a technical explanation by hand.
2. For optional assistance, choose **Draft with AI**. Select either or both styles. The provider starts **Off**. Choose **Manual chat**, your local model or an authorized provider. See **Optional AI description drafts** for setup, network behavior and costs.
3. Choose **Preview request**. Review the exact operation names, sequence, input counts and coverage. Raw M, source locations, object and step names, comments, literals, SQL and parameter values stay out of the request. A short, recognized sequence is required. Partial coverage can omit important transformations. Review the original before relying on a draft.
4. Approve a single transfer or use the manual handoff and paste the complete reply with its review code. Edit each explanation, check only the versions you want, and choose **Keep selected drafts**. Close the assistant. Each style allows up to 500 plain-text characters.
5. **Save draft** keeps unfinished wording in this workspace. **Approve** signs only the displayed style for the current source. **Discard draft** returns to any previously approved wording. **Withdraw** removes the approval. Close the editor and use **Ctrl+S** to save the private glossary with the notes.
6. Generate a **Private technical guide** with **Screened Power Query** enabled. Check **Power Query map**, the query steps CSV, Markdown and any selected Word or PDF output. Both styles are private. Business guides omit them. An untrusted reviewer or a changed source requires fresh approval.

## Security and coverage

Choose **Security**. Review row-level security (RLS) and object-level security (OLS) separately for each model. The page shows saved role names, affected objects and restriction states. Choose **Trace dependencies** on a role or **Open target** on a rule. **Export restrictions** saves a CSV. Only enable **Show screened row predicates** for an authorized technical review. The setting also controls the CSV. Literals can appear as [value withheld]. It cannot calculate a person's effective service access.

**Coverage** lists what the shared reader inspected. Complete applies to the supported definition scope. Partial or unavailable means information is missing. Excluded means an area was intentionally omitted. A security gap can remove a model from the eligible business list.

A role's denied table or column is conservatively excluded from business selection. The private workspace can still show restricted names. Do not share screenshots of private technical material.

### Compare role evidence

1. In Power BI Service, open a semantic model using **Definition**. While signed in to the same account, open that exact model again using **XMLA**. You can also use the reverse order.
2. Open **Source info > Compare role evidence** or choose **Security**. The app requires the same workspace, model and session. It uses the two reads already in memory.
3. Compare the visible role count, RLS filters, OLS hidden tables and OLS hidden columns. **1 observed** means at least one record was visible. **Unknown** never means zero.
4. Check the summary even when the object totals agree. A change to a filter or permission on the same target can change the result without changing the count. A withheld predicate, missing rule on a partial read or ambiguous role name prevents a conclusive match.

**Visible rules match · coverage unknown** means the rules that could be paired agree. More roles or restrictions may exist. A role seen only on one route may reflect access or timing. The comparison retains totals only. Guides, restriction CSVs and the list below the comparison use the current read. Unknown object security excludes the affected model from business selection.

### Check the West dispatch role

Use the published **D2D City Fares** semantic model in its own workspace. Open the model by itself with **Fabric definition**, then **XMLA model** under the same sign-in. On **Security** or **Source info → Compare role evidence**, look for one matching role, **West dispatch**.

- **Row-level security** has one filter on Routes. It limits District to West. The technical review can screen the predicate. You can confirm the target without including the expression in a guide.

- **Object-level security** denies metadata access to **Routes[Audit tag]**. The complete saved definition had one hidden column and zero hidden tables. The normal visibility flag of a field is separate from a permission in a role.

- **Visible rules match · coverage unknown** was the live result. Both routes exposed the same filter and denied column. XMLA could not establish that all restrictions were visible. The observed counts remain useful even when totals show **Unknown**.

Return to **Fabric definition** for a business guide. The sample keeps **District** and excludes **Audit tag** and **West dispatch**. When object coverage is unknown, the model is excluded from business selection. The comparison checks metadata only. It does not test how many rows a signed-in viewer can see or determine that person's membership. No role assignment is needed for this check.

### Binding review

Choose **Coverage → Binding review**. Select an area and search for a field, formula function, path or reason. **Open object** follows the evidence to the affected item. **Back** returns to the filtered review. **Export CSV** writes only the matches.

In **Routes**, choose **DAX**. **SWITCH** and **SELECTEDVALUE** indicate decisions that depend on context. A reference can exist without being selected at runtime. In the optional example **test-inputs\Binding review.pbit**, search for **Retired revenue**. The report still uses Net sales on that card. Its missing field claim is separate. No target or visual use is invented for it. Sensitive claims are withheld.

A technical guide includes a binding review under **Coverage** and in **tables/binding-review.csv** when applicable. Select **Visual** and search for **Retired revenue** in the Channel operations guide. Follow the object name, then use your browser’s Back button. The area and search are restored. **Export review** downloads just the matches. DAX and Power Query observations follow the corresponding guide options. Business guides omit this review.

### Source info

Open **Coverage > Source info**. Check the read mode first. A running model with a saved report has two read times. A model-only connection cannot tell you when a report was saved. **Running Desktop** identifies the application you connected to. **Compatibility** is the model level, which can differ from the original authoring version.

**Container version** is the numeric format marker in an opened PBIX or PBIT. The Atlas demonstration template uses **1.28** and the tabular compatibility level is **1600**. A missing or unreadable marker stays unknown. Neither number identifies the original authoring application. File timestamps can change when a file is copied.

**Entry file** shows dates on this disk for the chosen file or saved project entry. Copying the file may change them. **Model history** shows the selected database's creation, schema update and last processing dates when available. These dates cannot establish whether every data source is current. **Unknown** means the source supplied no usable value. An unmarked time zone stays unknown.

**Connection mode** in Info summarizes the storage observed for a single model. **Data Import** means all known storage in the reviewed model is Import. Mixed supported modes show **Composite**. Missing storage, an unresolved default or multiple models leave the summary **Unknown**. See the table inventory for individual modes. **Read mode** describes how the application opened the source.

**Document modified** comes from saved package metadata or the modified property in the document itself. **Modification source** names the property. **Compare CSV > Source dates** lists the original fields for the authoring build and document dates. A conflict stays unknown. Processing, partition refresh, document changes and disk times can all differ.

**Capture** records the metadata snapshot. **Last local build** shows the latest recorded guide for the same source on this computer. Check for **Other revision** before relying on an earlier guide. The source panel's file and database dates stay out of generated guides. Built-in examples and imported snapshots omit container file dates.

**Authoring evidence** reads the package’s declared monthly release, numeric build and creation details when present. A monthly marker can be available without an exact build. Conflicting document dates or builds stay unknown. File format, compatibility and the currently running application are independent evidence.

For a saved PBIX with embedded model metadata, choose **Read saved dates** to check the selected file again. This can take time. **Esc** cancels. The CLI requests this read with **inspect --info**. Model definitions and connected tabular databases can also supply timestamps. Only the current selection is examined. History stays out of published guides.

Try **Samples → Distribution → Coverage → Source info**. The synthetic file declares release **2026.05**. Its database was processed at 05:45 UTC on 9 December 2026. Two of six partitions have saved refresh times, ranging from 05:35 to 05:40 UTC. The other four are unknown. The range never replaces the processing date. Mixed local and UTC evidence without a known offset cannot be ranked. **Last local build** refers to a guide you generated here.

### Table details

Choose **Coverage > Table details**. Search for a table, model or storage mode. Filter by table category to find a calculated table or calculation group. Open a row to inspect its fields and dependencies. **Back** returns to the filtered view. **Export tables** saves all matching rows to **Model tables.csv**. Choose **Reset** to remove both filters.

Storage comes from the visible partitions and any declared model default. Multiple modes on one row describe a mixed table. An unknown mode is left visible. Counts include all observed model columns and measures. Report-local measures stay under **Reports > Report measures**. For example, the Atlas template has 23 model columns. Its visuals reference five of them. Business snapshots omit the technical inventory.

## Write a business glossary

Select a field and choose **Add definition** or **Edit**. Use plain language, state units and clarify what the value includes. Enter an owner alias such as “Sales operations”. Enter a **Domain**, a **Unit** and optional **Search aliases**. Link related terms if needed. You can select an existing term in the first list to reuse it. Clear **Use as primary definition** to link a secondary term.

Choose **Save draft** for unfinished wording or **Submit** to request review. Choose **Approve term** for the wording alone. Choose **Approve link** to accept the current approved term for this object. **Approve both** signs both decisions. **Reject proposal** drops the proposed wording. **Unlink** removes the association with this object. A definition on the model Margin does not replace the East or West report measure.

Open **Glossary → Review queue**. Filter by status, owner or name. Choose **History** to review previous edits. Use **Reassign** on an orphan to move its links to one unlinked object of the same kind. A source change can invalidate approval. Edit and approve the new wording to restore it. Unmatched entries remain in the private file and do not publish.

### Save your work

Press **Ctrl+S** or choose **Save copy**. Use a new JSON filename outside the source and guide folders. Use **Glossary → Files & keys → Reviewer keys → Export current** to keep the verification keys separately. When you return to the project, inspect and trust the key IDs you verified, then use **Files & keys → Open glossary**. To update a v2 file you have opened, choose **Update current file** and confirm the filename. If another writer changed it, your edits are preserved in an adjacent conflict copy.

> Definitions live in memory until you save a private copy. Treat the glossary and selection files as trusted private editorial records. Approval in this preview is a local reviewer decision.

## AI documentation wizard

Open a project and choose **AI wizard** in the left rail, or press **Ctrl+J**. The wizard checks the open capture. No provider runs during a scan, guide generation or export. The wizard never writes to a semantic model or report.

### Try it in 30 seconds

1. With the Retail sample open, choose **AI wizard → Executive summary**. The panel shows the visible table, measure and report counts.
2. Choose **Use outline**. This creates an editable starting point locally using a template. No model, sign-in or internet access is required. Check the wording and choose **Approve text**.
3. Choose **Generate guide**. For a private example, select **Private technical guide → Approved guide notes**. In **Output**, enter **Retail – First review** as the **Report folder name** or leave it blank. Choose **Generate locally**, confirm the destination, then **Open guide**. Check the executive summary on Overview and open **Guide notes**.
4. To share a business guide, choose **Review guide notes** and check only the approved notes intended for your readers. For Retail, choose **Review relationships → Select matching** to include the Region and Orders connection without exposing the hidden key. Give the second guide its own folder name.

### Write for a whole model

1. Choose **Definitions**, leave search empty and choose **Missing** to fill gaps. **All states** also lets you propose replacements for approved definitions. The count covers eligible objects across the current project. To narrow the list, type a table or model name in the search field. Hidden objects, inaccessible objects, role rules and uncertain object security are excluded.
2. Choose **Draft matching with AI** to review the matching selection, or choose **Draft with AI** for the current object. Eligibility protects shared terms and unfinished edits. Use the regular glossary editor for shared terms.
3. Choose a transfer method as described under **Optional AI description drafts**. The provider starts **Off**. The preview identifies the requested task, the screened evidence, and each local E number. The local key maps numbers back to objects. A batch holds up to 12 items. If long formulas push the preview above 40,000 characters, the wizard splits the selection into smaller previews. Each one requires a new decision. Approval covers exactly one transfer. Finish or discard the batch before previewing the next one.
4. Edit the returned suggestions and tick the ones you want. Choose **Keep selected drafts** and close the draft window. Choose **Drafts** to return to unfinished work. Saved suggestions are private drafts until you choose **Approve text**. A definition also needs an **Owner alias**. This signs the definition and its primary link.
5. For a local alternative, **Create offline outlines** fills only missing matching tasks. **Use outline** fills one edit box. Outlines are generated from metadata and templates without AI. They can be incomplete. Review them against the model before use.
6. For model-wide work, choose **Review drafts** after retaining proposals. Read each item and check only the ones to sign. Supply an owner alias for unassigned definitions. Existing owners are preserved. **Approve selected** applies the checked decisions together. A stale or incomplete decision stops the batch.

Changing topics clears the text and state filters. Your unsaved text stays with its task in this window. Save drafts before closing. After closing the wizard press **Ctrl+S** to save the review file.

### Choose the evidence

- **Business DAX** describes what a calculation means to a reader. **Technical DAX** explains operations, references and checks for filter context, blanks or totals. Use the link under the evidence to switch styles for the same object. Approve each style separately. The wizard does not run DAX. In the dictionary, select an eligible calculation and choose **Explain DAX** to open its two styles.
- **Executive summary** covers a visible model, examples of metrics ranked by observed visual references, and linked report coverage. When only a report is available the summary uses layout evidence. Confirm the business purpose with the owner. A model summary counts measures defined in that model. It lists report-local measures separately. Retail has 11 model measures plus two report-local measures. Business Overview counts all 13 included measures. The technical guide also lists one hidden measure, for 14 total. Hidden measures stay outside the wizard.
- **Report description** covers a report and its visible pages. **Page description** covers its mix of visuals and observed fields. Layout evidence alone cannot establish interaction behavior, data values or trends.
- **Change summary** compares two compatible captures in this window. For a sample choose **Retail → Changes → Compare with Revised → Draft change summary**. Inspect the expression edits, affected consumers and proposed validation. A missing observation can reflect partial coverage. The short earlier-capture reference identifies the comparison. A guide manifest baseline is a separate comparison of published editions. To compare previously generated documentation, select **Compare guides**. Choose the earlier manifest.json and then the later manifest.json. Keep both complete folders. The wizard checks each file and requires the same project, audience, profile and stable identity. Review the entry changes by category. Only aggregate evidence is used from these guides. The wizard counts only eligible objects. In Retail → Revised, Changes lists ten differences. The summary counts eight because a partition was added and another removed. Those operational details stay outside the prompt. A note can appear under Changes even when you did not select a separate guide baseline.
- **Practice advice** uses the current profile from **Practices** and general checks. Try Death 2 Recommended, Documenter Compatibility or Custom Enterprise. The evidence includes the rule and observed context. A custom predicate, private title and its advice stay local. Test any recommendation on a copy. The wizard cannot hide fields, rewrite DAX or change a model.
- **Documentation quality** flags absent or vague wording, repeated definitions, inconsistent meanings, conflicting aliases, differences from the source and outdated links. It checks visible glossary targets. Select a flag and choose **Review definition** to correct the actual text. Approving a quality note documents the concern and does not correct the definition. Use **Refresh** after edits. A flag is a question for a reviewer, not proof of an error.

### Review privacy and keep your work

The right panel can show more than the AI request. **Preview request** is the exact outgoing text. Names are excluded by default. **Include object names** can add related field, page and table names. **Include screened DAX** requires names and can expose business logic. Unsupported or sensitive expressions stay out. Source descriptions, free-form custom rules, Power Query text, memberships, security conditions and data rows are excluded. A local server can forward prompts. Only use a provider you trust. The app includes no paid service.

Use **Save draft** to keep unfinished wording without replacing an approved note. **Reset** reverts the edit box. **Discard draft** removes the proposed note. **Withdraw approval** removes it from subsequent guides. For definitions use **Glossary → Review queue**. Close the wizard and press **Ctrl+S** to save a private review JSON. Keep a separate copy of the public reviewer keys as described under **Save your work**. Restore trusted keys and load this JSON to reopen the approvals. Older files without notes still work. Keep an original when sharing files with older app versions.

Use **Saved notes** to find retained notes across comparisons and profiles. Filter by approval state and review or withdraw text. Close without applying to cancel withdrawals. **Apply changes** updates this session. Save a private copy to keep the change.

### Include approved notes

**Business guide**. Choose **Review guide notes** or open the **Guide notes** value filter. Review every word, including related names mentioned inside the text, for this audience. Select the summaries, business DAX, report and page notes you want to share. Selecting a note selects the target and required parent names. A note is a separate sharing decision from the object's name and glossary term. Private DAX explanations, practice advice, change and quality notes are unavailable here.

**Private technical guide**. Select **Approved guide notes** to include all current approved notes. This option can reveal technical details even if the separate raw formula options are off. Keep this guide inside the authorized team. In the command line, use **--guide-notes** on a technical build with your saved **--glossary** and trusted **--reviewers** files. Automation reads approved text and never sends a request.

**Read the output**. Use **Guide notes** in the HTML guide, search by topic or object, or follow the link to the dictionary. Notes also appear in Markdown under guide-notes.md and object pages, in tables/guide-notes.csv, and in Word and PDF when selected. No approval keys, drafts or request history appear in these notes. A changed capture requires review again. Regenerate a guide after edits. Previously generated files stay unchanged.

## Ask Your Model

Choose **Ask Your Model** in the left sidebar or press **Ctrl+Q** with a capture open. You can also open it from **AI wizard** or choose **Ask about this** on an eligible dictionary entry. The window uses the current capture and your local review. No model or subscription is required for a local answer.

### Find where a measure is used

1. Open **Samples → Retail**. Choose **Ask Your Model**, type **Where is Revenue used?** and press **Enter**. Look for seven direct consumers and a downstream path to a visual. Across this capture the measure reaches seven visuals on three pages in three reports. A direct consumer may be another measure. A visual can use Revenue through that measure.
2. Expand a numbered entry in **Evidence**. Match the full path to the answer. **[Model]** refers to the capture totals and their limitations. Other numbers such as **[E1]** identify a specific object in this answer. **Inputs** follows the calculation upstream. **Where used** follows downstream links. The app shows up to 16 evidence entries per answer. Counts may cover more items.
3. Ask **What does Margin depend on?**. The sample contains three measures called Margin. Choose a path in Evidence or type **What does 'Orders'[Margin] depend on?** to select the model measure. Its direct inputs include Revenue and Cost of sales. The app waits for your choice before offering AI on an ambiguous match.
4. Choose **Find object** or press **Ctrl+F**. Search for **COGS** to find the approved alias for Cost of sales. Select the result to pin it. **Clear focus** removes the pin. **Focus here** pins an answer's subject. The quick follow-up buttons use their subject for one question at a time.
5. Try **Which reports use Revenue?**, **Which measures are used most often?**, **Which tables are related?** and **Which measures are missing documentation?**. Usage ranks distinct observed consumers. It does not measure visits or query frequency. A visible table relationship may omit its protected key. Missing links can reflect incomplete coverage.

Local answers use a set of common English questions, names, approved aliases and observed relationships. If a question has no clear match, search for the object or use a qualified name. This window reads metadata. It cannot calculate revenue for a date range, query rows, confirm a user's effective access, run DAX or decide that an object can safely be removed.

When **Ask with AI** is unavailable, read the message below your answer. The app keeps recognized questions about data values, rows or effective permissions local. It also stops unresolved matches before a prompt is created. Try **How much revenue did we make last month?** in Retail. To see the calculation instead, ask **What does Revenue depend on?**. The checks recognize common phrasing. Always inspect the prompt.

### Review an answer with AI

1. Start with a local answer and choose **Ask with AI**. The provider starts **Off**. Choose **Manual chat**, **Local model**, **OpenAI**, **Anthropic** or **Compatible HTTPS**. For connection details and local policy see **Optional AI description drafts**. The app supplies no hosted model. A selected service can charge for requests or retain data.
2. By default the prompt uses numbered objects, screened facts and your question. A recognized name such as **'Orders'[Margin]** can appear as **Object 1**. Bracketed IDs in the evidence are the citation key. Other text you type goes into the prompt. Never type secrets or private values. Check spelling variations and names before releasing anything.
3. **Include object names** enables additional choices where available. **Include approved wording** can add screened current approvals up to 500 characters. **Include screened DAX** can expose logic and identifiers. Drafts, raw source descriptions, role rules and earlier turns are excluded. The evidence panel can show local details that are absent from the prompt.
4. Choose **Preview request**. Check the exact text, destination and local evidence key. For manual chat, tick **I reviewed the prompt**, choose **Release prompt**, then **Copy prompt**. Use your approved chat and paste its complete reply, including the review code on its own first line. Choose **Check reply**. For a connected provider, approve one request and choose **Send once**. A preview or a tick by itself sends nothing.
5. Read **Check the citations**. A reply needs at least one available ID such as **[E1]** or an aggregate **[Model]**. Verify each claim against the facts. **Results without a citation** lists result rows the reply did not cite. Check whether they matter to the question. A summary can omit detail, and a valid ID alone cannot establish accuracy.
6. Choose **Edit answer** to correct a reply. **Available evidence** includes IDs the reply missed. Choose **Check changes**. Fix any missing or unknown IDs and review the updated evidence list. **Restore original** discards your changes. Editing never sends another request. Close to discard the proposal.
7. **Use answer** keeps the reviewed text beside the local answer. The **Edited** label identifies your correction. **Copy answer** includes the question, reviewed text, local answer and evidence key with visible names. Check the clipboard contents before sharing.

### Try a citation check without a provider

1. In **Samples → Retail**, ask **Which reports use Revenue?**. The local result includes West, East and Executive. Choose **Ask with AI → Manual chat → Preview request**. Review the prompt, tick **I reviewed the prompt** and choose **Release prompt**. Leave the prompt in the app.
2. For this exercise only, type the displayed review code on the first line of **Complete reply**. On a new line type **Revenue reaches West [E2].** Choose **Check reply**. Look for **[E3] East** and **[E4] Executive** under **Results without a citation**.
3. Choose **Edit answer** and enter **Revenue [E1] reaches West [E2], East [E3] and Executive [E4].** Choose **Check changes**, verify the IDs and choose **Use answer**. Confirm the **Edited** label. Choose **New session** to clear it. IDs belong only to the current question and may differ for other captures.

The last 20 questions in this window are available under **Earlier questions**. Each provider request stands alone. **New session**, **Refresh**, a saved review change or closing the window clears the answer history and AI advice. Refresh rechecks the open capture. If the source changed, reopen or reconnect from the main window. The private audit retains actions and fingerprints. Neither this conversation nor AI assessment advice is published, added to generated guides or sent by scheduled jobs.

## Documentation quality assessment

Choose **Quality assessment** in the sidebar, in **Ask Your Model** or in **AI wizard**. **Ctrl+Shift+Q** opens it from the main window. The score and list are calculated locally. You can complete a review without an AI provider.

### Understand the readiness score

The assessment counts one task for each eligible table, column, measure, hierarchy and calculation item, one summary for each visible model, and one description for each report and page. A separate DAX explanation or note about a quality issue does not add another scored item. Hidden or protected objects and unscreened names stay outside the denominator. Report-local measures can count separately from model measures with the same name.

- **Written** includes existing source text, earlier text, drafts and approvals. It describes coverage.
- **Approved** counts current verified approvals. A new draft can coexist with an older approval.
- **Readiness** is the number of ready tasks divided by the number of eligible tasks, rounded down to a whole percent. Ready requires a current approval, no pending draft and no open wording flag. Glossary definitions also require an owner. Each task counts once regardless of the number of flags. With no eligible tasks the display reads **N/A**.
- **High priority** includes stale or conflicting text, missing wording for referenced objects, and missing descriptions for measures, models or reports. Within a priority, items with more direct references come first. An unflagged pending draft has low priority. See **How it scores** for totals by type and the precise counts. A score cannot establish factual accuracy, full source coverage or access rights.

In a fresh **Retail** sample, 4 of 37 tasks have text, 2 are approved and 1 is ready. Readiness is 2%. Revenue needs review because the approved definition differs from the source. Check with the owner before changing intentionally different wording. The queue distinguishes **Missing**, **Draft**, **Review** and **Ready**.

### Fix a finding and reassess

1. Filter by **Missing**, **measure** and **High**. Retail shows ten items. Use **Ctrl+F** to search by name, path, source or concern. Select an item to see its location, priority, references and recommended checks. **Ask about this** explores the object's metadata.
2. Choose **Review definition** or **Review note**. Review the evidence in the existing wizard. **Use source description** starts an editable copy when suitable source text exists. **Reset** restores the original. You can also write your own text, use an outline or request a draft. Use the glossary for shared terms.
3. Enter the definition owner and choose **Approve text** when ready. A draft alone cannot make a task ready. Close the wizard to recalculate the score. The changed object stays in view. Choose **Reset** on the assessment to see all findings. If you started from the wizard, the review link returns you to its matching task. Reopen the assessment to see the new score.
4. Close the review windows and press **Ctrl+S** in the main window to save your private review. Only explicit approvals can change guide content, subject to the generation options. The semantic model and reports are unchanged.

### Get AI advice and save findings

**Assess with AI** starts with the selected item, followed by matching findings in priority order. Each group contains up to 16 items. The prompt labels the selection separately from the full capture totals. Names and approved wording are optional. Enable both to have the assistant assess the actual approved wording. Otherwise it receives the measured signals. The assessment never includes formulas, drafts or owner identities.

Review the request and citations as in **Ask Your Model**. Use **Edit answer** and **Check changes** to correct a claim or citation. Compare numbers with the local score and distinguish the filtered list from the entire capture. On Retail, ten measures lack documentation while one of 37 eligible items is ready. **Use answer** retains recommendations and their evidence for this session. The AI cannot set the score, mark a finding resolved or approve text. Choose **Assess next group** to prepare the next selection. Each group requires a separate approval. **Previous advice** and **Next advice** revisit reviewed groups. **AI advice** returns to the last assessment. Starting and accepting a new assessment replaces the previous advice. A filter change alone keeps the original evidence with its reply.

Choose **Save assessment** and select HTML or Markdown. Use a new local file outside the input folder. This saves all eligible findings, the scoring method, counts by type, reasons and next steps. Filters only affect the displayed queue and AI selection. The private file includes visible object names and paths. It omits definitions, owner identities, DAX and AI replies. Check your audience before sharing it. Saving an assessment is separate from generating or publishing a guide.

## Optional AI description drafts

Choose **Glossary → AI drafts** or **Draft with AI** beside an object. The provider starts **Off**. Searching, editing by hand and generating a guide never call a model.

1. Select measures, columns, tables, hierarchies or calculation items using the search field and type selector. An object with a pending edit or shared primary term is protected. Work on it in the regular term editor.
2. Choose **Manual chat**, **Local model**, **OpenAI**, **Anthropic** or **Compatible HTTPS**. Check data-handling rules before using any chat or provider. A provider may retain information or charge your account. The app has no bundled service or subscription.
3. By default the prompt identifies objects as E1, E2 and so on. It includes kinds, basic types and observed counts. The local key beside the prompt shows what each ID means. **Include object names** and **Include screened DAX** are separate choices. A formula can reveal related names. Verify every word in the preview. Glossary requests exclude role definitions, row data, Power Query and membership. **Power Query map → Explain** has a separate operation-only request.
4. Choose **Preview request**. Read the instructions and facts, then check the method, model and destination. More than 12 objects are split into batches. Each batch requires separate approval.

### Choose a transfer method

**Manual chat** uses **Release prompt**, then **Copy prompt**. Paste into a chat you trust. Paste back the complete reply with its unique review code on the first line, followed by one line such as [E1] | Gross profit before overhead. Choose **Check reply**. A different review code, missing ID or duplicated line fails the whole batch.

**Local model** requires a running OpenAI-compatible chat server on 127.0.0.1, its port and exact model ID. The default port is 11434. The app never starts or downloads a model. A local server might forward prompts. A local failure stays local.

Before using an unfamiliar model on your work, check the Retail reports question above. Then try **Business DAX** and **Technical DAX** on the model measure Margin with screened DAX enabled. The expression subtracts Cost of sales from Revenue. A percentage, a per-row result or a guaranteed filter behavior needs evidence. In **Samples → Orchard**, open **Power Query map → Dispatches → Explain**. Look for column selection and renaming. The four declared steps cannot prove that refresh succeeded. Verify each response even if the app accepts the format.

**Hosted providers** require the intended model ID. For compatible services supply the full HTTPS chat/completions address without a query string, credentials or fragment. Enter the key only in the one-time key box. Check the request and choose **Send once**. After a timeout or failure, prepare a fresh preview. There is no automatic retry.

### Keep or discard

Review the suggested text against its model object. Edit the wording, select individual **Keep** boxes and choose **Keep selected drafts**. The reply must contain plain definitions up to 500 characters each. Discarding keeps the prior wording. Any approved definition remains current until the new term and its link have been reviewed. Use **Review queue** for owners, approval and rejection. Close and press **Ctrl+S** to save the private glossary.

If a model repeats the task, adds headings, returns an incomplete batch or fails to cite an answer, check the requested format. Common instruction echoes are rejected. For **Manual chat**, request a fresh complete response for the same review code and replace the pasted reply. For **Local model** or a hosted service, prepare and review a new preview. A smaller selection can help. Close to return to the local evidence or write your own wording.

Saved draft history records the method, model, time, source revision, fact and reply fingerprints and review action. A separate audit under LocalAppData in Death2Documentation and Assistant records actions and digests. Keep both private. Prompts and keys are excluded from the audit. Administrators can restrict this session with D2DOCS_AI_POLICY set to **off** for no assistance, **local** for loopback only or **offline** for loopback and manual handoff. No setting is required to leave drafting off.

## Compare two revisions

Open **Samples → Retail**, approve the model Margin definition and choose **Changes → Compare with Revised**. The revised sample subtracts Shipping as well as Cost of sales. The comparison lists ten engine changes. The previous definition becomes stale.

For your own files, open another project revision with the same stable D2M project key and artifact keys. Choose **Changes**. Comparison is limited to the previous compatible capture in this window. An uncertain missing observation cannot prove deletion.

### Compare published guides

In **Generate guide**, choose **Add baseline** and open a previous guide's manifest.json. Keep the same project and audience. Choose **Clear baseline** to remove it. The generated changes.md describes additions and changed entries and marks uncertain absences without exposing earlier names or counts.

## Review practices

Open **Practices** for the current model and report checks. Each finding includes a rule, an affected object where available and a suggested investigation. Follow the row to inspect the related definition.

Use **Coverage** and the actual dependency links to interpret each result. A report outside the selected project, another client or a dynamic formula might still depend on an object. Filter by section, severity or search. Expand a rule to inspect the affected paths. **Export findings** writes every filtered finding to a private CSV. Review the CSV before handing it to a Measures user.

**Usage** includes fields (U01), tables (U02) and visual packages (U03) with no observed use or placement. A relationship, calculation or security rule counts as use. Unknown means the scope is incomplete. A result never authorizes deletion.

## Choose a best-practice profile

Open a model or a saved report layout. In **Practices**, choose **Measures review** for the active profile, or select another profile from the list. The review runs locally on the current capture. Inventory-only connections do not supply definitions for these checks.

**Death 2 Recommended** starts each capture with the 65 built-in Death 2 Measures rules. The enabled checks depend on the artifact and the available metadata. Use this profile for a general review across models and reports.

**Documenter Compatibility** checks calendars, unused fields, unused tables and custom visuals. It uses Death 2 Measures observations to distinguish missing visual placements from dependencies. The rules are independent. One point means one local finding. No vendor grade is calculated.

**Custom Enterprise** uses your applied rules for this capture. Otherwise it opens the Enterprise settings you chose to remember on this PC, or starts with the Measures defaults. Choose **Rules** to make changes. You can switch between profiles without losing the applied Enterprise settings for this capture.

> A new capture starts on Death 2 Recommended. Save or remember your Enterprise work before opening another source. None of these checks alters the model.

### Read the compatibility checks

Choose **Practices → Documenter Compatibility**. **All models and reports** opens with the four check families together. A check can appear once for each model or report. Select a name to focus on one. The totals at the top use the selected scope. **Action needed** shows checks with findings. **No findings** includes limited checks where nothing was confirmed. A check can have both findings and limited coverage.

- **DC01 · Auto date/time** looks for generated calendar markers or a recognized generated calculated calendar. Inspect the date hierarchies before changing Auto date/time in Desktop. A clear result cannot establish the original Desktop preference.
- **DC02 · Unused fields** counts visible model columns and measures without an observed consumer. The review checks the linked layouts together, including hidden pages, filters, model calculations, relationships, sort keys and security. A field used by another captured report stays protected. Report-local calculations belong to their report.
- **DC03 · Unused tables** checks each visible table and its members. A relationship, filter or calculation can protect a whole table. Its own storage partitions alone do not count as consumers. Private tables and generated calendars stay out of the visibility list.
- **DC04 · Unused custom visuals** checks verified imported packages against saved placements. Unverified declarations are separate. Check **Death 2 Recommended → R15** for those leads.

Expand a rule and choose an object to inspect it. **Show hidden and excluded** adds hidden candidates and explains why other objects stay in place. Searching by object or use category includes hidden and excluded matches, even when the box is clear. The complete matching rule stays available. **Unused fields CSV** and **Unused tables CSV** contain both visible and already-hidden candidates. **Visibility review CSV** adds the objects with no placement that were excluded, including their reasons. These three lists follow the matching rules and the chosen scope. A disabled download has no rows for this selection.

A visible candidate counts once. **Hidden by table** means the parent hides the object in the field list even when the field's own flag is clear. Already-hidden candidates and exclusions contribute zero points. **Limited** means some evidence is missing. With no linked layout the review cannot identify unused model fields or tables. Review external reports and ad hoc users before changing a copy.

Try **Samples → Atlas → Practices → Documenter Compatibility**. Expand **DC02**. Of 18 fields without a visual, 17 have other consumers. Only **Reconciliation adjustment** appears as a visible candidate. Turn on **Show hidden and excluded** and find **Review code** to see object security. The model has no table candidate. The report has two unplaced packages. Coverage is limited.

In the source project, open **test-inputs\Practice lab.pbit** for a positive example of each check. The metadata fixture includes one generated calendar, two visible field candidates, one visible table candidate and two unplaced packages. The two candidate downloads contain three fields and two tables when hidden items are included. Use this synthetic fixture in Death 2 Documentation. For a Desktop-authored file follow the procedure below.

Older technical guides can show visual-only results under the same DC codes. Rerun the review on the original source in 1.4.0 before comparing counts. **Field use → No visual found** still answers the direct-placement question.

### Compare a reference list or a PBIT copy

With a local PBIT open, choose **Practices → Documenter Compatibility → Compare practices**. This reads the whole template, independently of the current rule filters. Files stay local. Both protected and unprotected templates can be compared when the reader can access the model and report.

1. Choose **Unused fields CSV** or **Unused tables CSV**. **Save current CSV** adds a fingerprint to each data row. When there are no candidates, the export contains only headers. An empty reference cannot confirm a match or identify the source. Choose **Open reference** to load a UTF-8 comma-separated file. Fields match on **Table** and **Field**. Tables match on **Table**. Names must match exactly. A reference containing only the names can confirm presence. Missing properties stay unknown.
2. Compare **Kind**, **Visibility**, **Hidden** and **Next step** where available. **Kind** distinguishes measures, columns and calculated columns without exposing the formula. **Hidden** is the object's own flag. A reference without a fingerprint cannot prove its source. A conflicting fingerprint stops the comparison. A duplicate identity stays ambiguous. Choose **Save results** to keep the full comparison. Choose **Check before hiding** to see extra reference rows. A **Keep** label lists the local evidence, including relationships, measures, report filters and object security. Search **Find** for a reason. **No exact model match** means the name was absent locally. Check the version and spelling. Duplicate names remain ambiguous. A reference CSV never selects objects to hide.
3. For a before-and-after check, open the original PBIT first. Choose **PBIT visibility → Open reference** and select the other PBIT. Each model table, column and measure is matched by table, kind and name. **Current** is the original. **Reference** is the copy. Look for changes to **Hidden**, the effective **Field list**, and flags changed outside the original candidate list. Changed object names appear on one side only. Use **Check before hiding** to see protected fields hidden by their parent table as well as direct changes. The review reason describes how the original is used.
4. After the comparison, switch **Visibility** to **Template contents**. Choose **Differences**. The extra checks cover expressions, saved Power Query definitions, role definitions, relationship settings, report placements, fields, filters and more. Equal counts can contain changed definitions. A reference can change the logic while leaving every hidden flag alone. **Save results** includes all three views and omits raw expressions and role names.
5. Select **Object changes** to find individual differences. For example, look for a changed measure definition, a Power Query partition, the direction on a relationship or a card that moved. A definition can read **Captured** on both sides when the saved text differs. Repeated objects without a unique match stay ambiguous. A visual needs a unique page name and saved visual ID. When a field changes, compare the resolved field paths under the counts. Each side shows up to four paths. Search for a visual ID or one of these names. Missing identifiers, a failed binding on that visual or an unconfirmed omission stay uncertain. A changed file can contain properties beyond these details. The visual detail limit is 20,000 placements per template or 80,000 compared property changes. Check **Template contents** even when this view has no rows.
6. **Model schema** compares the saved schema after removing Boolean **isHidden** flags on model tables, columns and measures only. JSON property order is ignored. Array order and other saved metadata can cause differences. **Report layout** compares the saved layout or report definition JSON files byte for byte, so a formatting change can also show up. **Pending queries** checks the separate unapplied changes part. An unavailable or oversized part stays unknown. The extra comparison limits are 16 MiB each for the schema and pending queries, 128 MiB for layout files and 512 MiB per package. Structure counts cover captured metadata only. Check **Coverage**, refresh with trusted inputs and test the results in Desktop before distribution. The checks cannot establish effective permissions or prove who produced a file.

In the full local project, open **test-inputs\Practice lab.pbit** and compare with **examples\v140\Practice review\Visibility only.pbit**. With **Reconciliation adjustment** and **Renewal assumptions** hidden in the copy, expect two flag changes and three field list changes. **Annual uplift** inherits the third change.

For a counterexample compare the original with **test-inputs/Field review/Definitions changed.pbit**. Expect zero flag changes and five content differences, including the overall model schema. **Filters added.pbit** changes the report filters and layout. To try **Check before hiding** on a list, use **Check these fields.csv** from the same folder and search for **Object security**. The field **Review code** stays protected.

Try **test-inputs/Field review/One card moved.pbit**. In **Object changes** search for **object001**. Its X coordinate changed from 0 to 97. It now references **Margin** in place of **Net sales**, even though the field count stays at one. With **Sales hidden.pbit**, switch to **Visibility → Check before hiding** to find protected fields that inherit the hidden table.

Open **Before\index.html** and **After\index.html** under **examples\v130-practices\Practices**. In each technical guide choose **Measures review**. Compare the action counts and the two candidate downloads. Already-hidden objects still appear in the downloads. The **Visibility review CSV** also explains exclusions. The **Before review** and **After review** folders contain the separate handoffs, including **Compatibility.json** version 2.

### Save an improved template

1. Open **Samples → Atlas** or a trusted, unprotected PBIT with an embedded model and a saved report. Go to **Practices → Measures review → Documenter Compatibility → Improved PBIT**.
2. Search for **Reconciliation adjustment** in Atlas. Read the dependency note. Check the box and choose **Review selected**. Clearing a search leaves your choices intact. **Back** lets you change them.
3. Check the entire selection. Only the visible candidates from DC02 and DC03 qualify. **Visibility preview** counts explicit changes and additional fields hidden by a selected table. Each inherited field keeps its own flag. Hiding never removes data or enforces security. Other reports and unresolved bindings can still use the object.
4. Choose **Save new PBIT**. Use a new name in an existing local folder outside the source folder. The app rechecks the original, reopens the new package and verifies the selected visibility flags and every other package part. **New template verified** means those checks passed.
5. Choose **Review copy here** to reopen the saved copy locally. Select **Documenter Compatibility** again and compare the results. Keep the copy private. It still contains the source queries, connections, role definitions and report assets. Review it separately in Power BI Desktop. Desktop may prompt for parameters or run queries. Only open trusted files. To undo, discard the copy and return to the unchanged original.

Direct template export requires a metadata template under 512 MiB with a readable model schema. Binary models, protected or signed packages, and live connections cannot be rewritten here. For a supported local project, use the Desktop route below. **Findings CSV** is available for separate review.

### Export a native Desktop template

Power BI Desktop can include a security binding even in a template made entirely from inline data. In that case **Improved PBIT** explains how to continue in Desktop. The app leaves the original package intact.

1. Use the original local project if you have one. Otherwise, open the trusted template in Power BI Desktop and use **File > Save as** to save a Power BI project (.pbip) in its own folder. Stop if unexpected connections or permission prompts appear.
2. In Death 2 Documentation, use **Open local PBIP** or open the .pbip directly. Choose **Practices > Documenter Compatibility > Reviewed project**. Select just the items you want to hide and choose **Review selected**.
3. Choose **Save new project** and select a parent folder outside the source. A new folder ending in **- reviewed** holds the copy. An existing folder with that name is left alone. Choose **Review copy here** to inspect the result.
4. Open the reviewed PBIP in Power BI Desktop. Refresh only trusted sources. Check calculations, the report, relationships and role definitions. Use **File > Export > Power BI template** and give it a new name. Reopen that PBIT to confirm it behaves as expected.

Try **test-inputs\Fare review\City Fares.pbip** in the optional source project. Hide **Archive fare**. The other measures should still show 187 riders, $561 in fares, a $3.00 average and $527.34 net. The sample has two inline tables, a relationship, a West district row filter and a restricted audit column. These are synthetic examples.

The copy follows local **byPath** links to a single semantic model. It preserves supported report resources and checks the saved definitions before releasing the folder. Desktop caches, settings, identity files, script tabs and unrelated files stay behind. Treat the result as private because queries and role definitions remain. A verified project copy covers the saved definition. Check refresh separately in Desktop.

### Check a template with a file parameter

Use **Coverage > Source info** before testing a template. For a PBIT that contains pending query records, Documentation compares their names and lineage tags with the saved model. For a parameterized PBIP it checks for stable query identities. This review works offline and never applies queries.

- **Query identity mismatch** or **Missing query identities** means a refresh can disconnect fields, calculations or relationships. Keep the original. In Power BI Desktop, review the original PBIP, apply only trusted changes and save a separate project. Reopen that project and verify the model before exporting a new template. Check a fresh copy of the working original before reviewing visibility.
- **Query identities unavailable** means Documentation could not verify the pending metadata. The app sends the template to the Desktop workflow. No message about pending records means there was no such check to display.
- **Saved query identities match** confirms the metadata links. A successful refresh still needs a test. Do not rely on an old visual, a fallback measure or a successful export alone.

The following example uses an external CSV and two versions of a synthetic template from the optional source project. For your own template, use two known inputs and record expected totals before testing.

1. Open **test-inputs\Fare feeds\Original.pbit** in Power BI Desktop. Enter the full path to a disposable copy of **test-inputs\Fare feeds\Inputs\Week A.csv** as **TripsFile** and choose **Load**. Expect 200 riders, $680 revenue, a $3.40 average and $639.20 net.
2. Replace only that disposable CSV with the contents of **Week B.csv**, keeping its filename. Choose **Home > Refresh**. Expect 240 riders, $900 revenue, a $3.75 average and $846.00 net.
3. Close without saving. Repeat with **examples\v0127\Feed\Reviewed.pbit**. Reverse the inputs to check both directions. Enter a full file path without quotation marks. These CSV files require no cloud account. Stop at any unexpected credential prompt.
4. In Documentation, compare both templates. Only **Archive fare** should become hidden. **Load indicator** remains hidden. Check eight measures, the Trips to Routes relationship, the **West dispatch** row filter and the restricted **Audit tag** column.
5. To generate your own reviewed copy, start with **test-inputs\Fare feeds\Original\City Fares.pbip**. The placeholder produces an empty table until a file is selected. Choose only **Archive fare**, follow **Export a native Desktop template**, and repeat the checks above.

## Create custom rules

### Try a measure naming rule

1. Choose **Samples → Atlas → Practices → Rules**. The editor opens a Custom Enterprise draft. Use **Group** and **Search** to find built-in rules by title or code. Change a rule's checkbox, a severity from 1 to 3 or an available limit to adjust a rule.

2. Choose **New rule**. Enter **Keep measure names concise** as the title. Under **Objects** choose **Measure**, then choose **Visible**. Leave the optional table blank.

3. Choose **Name length** under **Property**, then **is above** under **Flag when**. Enter **10** for **Threshold**. Set severity to **3** and leave the rule enabled. The sentence below the fields describes which objects will be flagged.

4. Enter **Shorten the display name and explain the calculation in the description.** under Recommendation. Click **Add rule**. Check the preview in the Custom group. Use **Edit**, **Duplicate** or **Remove** to adjust the draft. The first new rule in a default profile is **U001**.

5. Choose **Apply rules**. In the model review, search for the rule title and expand it. In Atlas, 14 visible measures match. Each match adds three points, for 42 points. Select a result to inspect the object. Use Alt+Left to return.

**Cancel** in the condition editor returns to the draft. **Cancel** in the rule list discards the draft. **Restore defaults** resets the draft, including its custom rules. Apply to rescore. The Recommended and Compatibility profiles remain fixed.

### What conditions can I use?

The editor is shared with Death 2 Measures. Add up to 100 custom checks alongside the built-ins. Targets include models, tables, columns, measures, hierarchies, reports, pages and visuals. The list of properties and comparisons changes with the target. Use a table or page filter where offered. Choose case matching for supported text comparisons. Numeric thresholds are whole numbers from 0 through 1,000,000.

Describe a violation. For example, choose **does not start with** to require a prefix. Choose **DAX function** and **uses** to look for calls to a function. Enter only the function name. The check reads captured metadata. It runs no user scripts or DAX queries. Missing evidence can limit a result.

### Keep or share your rules

**Save profile** writes the current Recommended or Enterprise rules to a new local JSON file. Choose a new name for each revision. **Import profile** in the review applies a compatible Measures file immediately as Custom Enterprise. Inside **Rules**, importing replaces only the draft until you apply it.

**Remember** asks before replacing the one Enterprise profile kept on this PC. Select **Custom Enterprise** after opening another source to use it. **Forget saved** removes that preference. The applied review and copies on disk are unchanged. The two applications have separate private settings.

Keep names, conditions and recommendations suitable for private review. An exported profile can include comparison values. A technical guide can include custom titles, recommendations, thresholds, object names and finding details. It does not carry the reusable JSON settings. Business editions exclude the practice review.

## Export a practice review

### Check scores and prepare a Death 2 Measures review

1. Open **Samples** and choose **Atlas**. In **Practices**, choose **Measures review**. This option requires a technical model or saved report layout. A workspace inventory alone has no score.
2. Choose the **Atlas** report in **Model or report** and find **R03**. Expand **Visual density**. Executive overview has 25 eligible items against a limit of 20. Five excess items at severity 3 give 15 points. Product mix contributes another six points. Select an object to inspect its definition. Use Alt+Left to return.
3. Check the score card. A report score is the weighted points total. Model scoring also accounts for the number of objects. Lower scores mean fewer weighted issues. Even with all enabled rules checked, missing report bindings can leave the score **Provisional**. The card shows the observed result and the reason. **Limited** marks missing evidence for a specific rule. **Off** means the rule was disabled. Scores do not establish safety, performance or permission to delete.
4. Filter by status or search by rule, title or affected path. **Rules CSV** and **Findings CSV** include all matches for this scope. When an object matches, its rule retains all its findings. Clearing the filters restores the list. Filters never rescore the model.
5. **Import profile** applies a local Death 2 Measures **Profile.json** to the current capture. Choose **Death 2 Recommended** to return to the built-in settings.
6. **Export review** creates one private folder covering every model and report in this capture. Choose a local parent outside the original project and any published site. Confirm only when you are authorized to save the names, evidence and any custom rule text. The app rechecks the source and preserves previous folders.

Start with **Review.md**. **Rules.csv** lists each rule and any limits. **Findings.csv** lists scored objects. **Observations.csv** contains the separate Documentation and usage evidence. Do not combine these totals. **Verification.json** records checksums and the source revision. Keep these files together.

For Compatibility, **Compatibility.json** version 2 identifies the dependency checks. **Unused fields.csv**, **Unused tables.csv** and **Visibility review.csv** cover the whole capture in this folder, even if you filtered the screen. Use the individual CSV buttons for a narrower export. Technical guides with CSV enabled include **tables/practice-fields.csv**, **tables/practice-tables.csv** and **tables/visibility-review.csv**. The existing **tables/unused-fields.csv** is the separate Field use inventory. The HTML guide offers the downloads under **Measures review**. For Recommended or Enterprise, **Profile.json** contains the reusable rule settings.

Open the same authorized revision in Death 2 Measures. Open the **Best practices** rule settings, choose **Import profile** and select the exported **Profile.json**. Compare the object, rule and scope before acting. A saved bundle without query definitions can give different results from the original model. Use a separate copy for any remediation, check downstream consumers and test totals with the owner. The review contains no source model and applies no changes.

To add a review to a private technical guide, choose **Include practice review**, then check the selected profile. Apply or import an Enterprise profile in **Practices** before using that option. Business guides exclude the review.

### Run practice checks from the command line

The first command creates a full Recommended handoff. The second uses the fixed visual checks. The third applies a saved Measures profile. The last builds a private technical guide with Enterprise results. Use a fresh destination each time. Exit code 2 indicates partial source coverage or, for a review, a provisional result.

```powershell
.\d2docs.exe practices --sample Atlas --profile technical --practice-profile recommended --out C:\Private\Review1
```

```powershell
.\d2docs.exe practices --sample Atlas --profile technical --practice-profile documenter --out C:\Private\VisualReview
```

```powershell
.\d2docs.exe practices --sample Atlas --profile technical --practice-profile enterprise --rules C:\Private\Company.json --out C:\Private\Review2
```

```powershell
.\d2docs.exe build --sample Atlas --profile technical --practice-profile enterprise --rules C:\Private\Company.json --out C:\Private\AtlasGuide
```

For the default technical review, **--measures** still works with **build**. A rules file without a named practice profile implies Enterprise. Only Enterprise accepts **--rules**. The **--profile** option selects the audience.

## Generate a business guide

Choose **Generate guide** or press **Ctrl+E**. Business is the default. The built-in examples preselect ordinary eligible values. Links that omit hidden keys require an extra review. For your own file, use the type filter and search to review names, terms, folders, formats, source descriptions and individual relationships. Only selected values are authorized. A glossary definition takes precedence over an approved source description.

**Select matching** applies to the current search and value type, including results beyond the first screen. Choosing a child includes its parents. Choosing a relationship includes both endpoints. Clearing a parent also removes its dependent selections. Check the counts before you confirm.

### Review relationships before generating

1. Look at the selected and eligible relationship counts. If you see zero selected, choose **Review relationships** to clear the search and show only eligible connections.
2. Review the tables and direction. Check the individual rows you want, or use **Select matching** in this view after reviewing the list. A **tables only** row describes the connection without including the hidden key columns. You must approve these rows here, even if you previously selected all visible values.
3. Check that the selected count has changed. Save the review set if you want to reuse these decisions. Generate a new guide and choose **Relationships**. On the Retail sample, approving the tables-only row connects Region to Orders.
4. If no links are eligible, check that you opened a semantic model. A thin report alone may have no relationship metadata. Hidden tables, object-level security, incomplete security evidence and unresolved endpoints can exclude connections. For your own use, try a **technical** guide to see the resolved relationships available from the source. Keep private details local.

Updating the app leaves earlier guides unchanged. An HTML file with no saved relationships cannot supply missing joins. Reopen the original source, review the selection and generate again.

Choose an audience label and keep it consistent for comparison. **Generate locally** creates a private folder under LocalAppData in Death2Documentation and Guides. **Choose folder** allows a different private parent. Confirm the local generation, then choose **Open guide**. A new folder is created on every run.

### Name the report folder

In **Generate guide → Output**, enter a **Report folder name (optional)** such as **Retail – Board review**. The same field works for business and technical guides. Choose **Generate locally** to create that name under the app's Guides folder, or **Choose folder** to pick a parent location. The confirmation shows the exact destination. Open the named folder from **Local guides** later.

Leave the field blank for the usual dated Business or Technical name. Enter one folder name without a path. Windows reserved names, invalid characters, leading or trailing spaces and a trailing period are not accepted. If a file or folder already uses the name, change it or choose another parent. The app leaves existing contents untouched. The local name does not change the guide title, audience or GitHub destination.

**Markdown diagram images** adds a static SVG to each Markdown graph page with eligible links. The diagram centers on the object with the most links and shows up to eight links on each side. The full linked list follows it. Keep the assets folder with the Markdown, or uncheck the option for an all-text map. HTML has its own interactive diagrams.

### Repeat an approved build

Choose **Save review set** to write selection.json, glossary.json and reviewers.json to a new private folder. The signing key stays in memory. Independently verify the reviewer keys before trusting them. The selection can be loaded against the same source and glossary. A changed value requires review.

> Exported files have no Power BI sign-in or live access checks. Anyone with a copy can read it. Review the guide before sharing.

## Generate a technical guide

Choose **Private technical guide**. This edition contains hidden names, role metadata, source descriptions and dependency evidence. Use **Screened DAX**, **Screened Power Query**, **Role restrictions** and **Screened row predicates** independently where available. Membership is excluded. Disable any text the recipients should not see. Choose **Include practice review** to add results from the selected profile. Check custom rule text and finding details before handing over a technical edition. Set **Report folder name (optional)** before generating to choose the local folder name. **Approved guide notes** adds reviewed wizard content independently of the code options.

Keep technical guides in a separate, access-controlled directory. These guides do not qualify for GitHub deployment. If you cancel or the source changes, refresh and review the new capture. Previously completed releases remain intact.

## Branding and printed guides

In **Generate guide**, check **Word** or **PDF** to add those documents to the HTML, Markdown and CSV release. Both use the reviewed edition. Choose **Guide branding** to set the organization, title, two colors, font, footer, classification and A4 or Letter paper. The on-screen preview uses illustrative content. The app's light and dark settings leave print colors unchanged.

1. Choose **Load brand.json** for an existing profile or type the details. Use plain text. Do not put secrets, employee information or internal paths in the brand. These fields accompany the exported guide.
2. Enter colors as #RRGGBB. Both must have at least 4.5 to 1 contrast on white. **Use suggested colors** changes any failing values for your review.
3. Use **Choose logo** for a PNG or JPEG up to 2 MiB and 4096 pixels per side. The app resizes large images to fit 720 by 300 pixels and encodes a fresh PNG without location or camera metadata. A saved profile must reference a local image within its own directory. Linked folders and remote images are refused.
4. Check the preview. **Save a copy** creates a new reusable brand folder. **Use brand** applies the preview to this guide. **Reset to default** removes the custom theme. A brand changes the release files and the brand fingerprint. It does not alter the dictionary's edition fingerprint.
5. Generate the guide. Choose **Word** or **PDF** on the completion screen. Follow the linked contents or select a linked object in an edge table. In Word you may need Ctrl+click. The tables preserve every permitted relationship and dependency even for a large diagram.

The Word file is a native DOCX. Generation works without Office. PDF uses a new offline profile in installed Microsoft Edge or Google Chrome 154 or newer. If unavailable, leave **PDF** off and print the HTML guide from your browser. The print files stay local. Canceling a render discards the staged guide. Your last successful guide remains in its own folder.

## Deploy a guide to GitHub

For recurring delivery of every report in a workspace, see **Scheduled workspace documentation**. The steps below cover one individually reviewed guide.

For an approved complete business edition, select the GitHub formats under **After generation**. Alternatively generate locally, then choose **Deploy to GitHub**. The first file preview is entirely local.

1. Choose Markdown, HTML or both. Markdown includes a README, model, report and dependency indexes, linked pages, selected diagram images and the optional logo. The app regenerates diagrams from the reviewed edition and verifies their contents before delivery. HTML includes a self-contained index.html. The repository receives a small ownership inventory. Source files, private approvals, Word, PDF, local CSV and sidecars are excluded.
2. Enter owner/repository, an existing base branch and a dedicated folder such as docs/power-bi. Use an existing private GitHub.com repository. Supply a scoped token for repository contents, with pull request write access if requested. The app holds it in memory for the window.
3. Choose **Preview on GitHub** to read the repository. Check visibility, base revision, branch, paths, content and any proposed removals. Changing formats can remove previously generated files of an omitted format. A manually changed generated file stops deployment.
4. Check the confirmation box and choose **Deploy branch**. A final prompt identifies what will be sent. Leave **Open a pull request** checked to request review, or clear it for a branch alone. There is no automatic merge, default branch push or Pages activation. A repository stores HTML as a file. Open the local HTML to use the interactive guide.

### Retry and recovery

If the base changed, preview again. If a branch was created before a request failed, preserve the branch and commit shown. Retry the same reviewed change. The app checks the existing branch and request before reusing them. It never force-pushes. Review a revert through GitHub for any merged change. Prior Git history and copies remain.

This flow has been tested with simulated GitHub responses. No real repository was changed during qualification.

## Scheduled workspace documentation

Use **Schedules** in the sidebar or press **Ctrl+T**. A job reads every accessible report in the selected Power BI or Fabric workspaces, follows approved model links, generates a business guide per report and optionally publishes all the guides together. It includes newly added reports on the next run. You can keep working with the manual open.

### Try it in 30 seconds

1. Choose **Try offline sample**. The job uses Retail and Revised with no network access. Keep **On demand** for this test.
2. Choose **Review & save → Save job**. Choose **Dry run**. History should show **2 checked**. Dry runs leave the guide library, output directory and repository unchanged.
3. Choose **Run now**. In **History**, look for **2 generated** and choose **Open index** to see both guides. **Details** shows the result for each report. Choose **Run now** again. Look for **2 unchanged**.
4. Choose **Delete** when finished. This removes the job and credentials. Your guides and history remain.

### Check workspaces with your own sign-in

Use this optional test before configuring an application. Under **Schedules → New job → Source**, enter the exact names of up to ten shared workspaces, one per line. You can also use IDs and full Power BI or Fabric links. Include the workspaces containing thin reports in **Report workspaces**. Put a workspace in **Additional model workspaces** only when you need its models without processing its reports.

1. Select the intended formats and relationships under **Output**. Return to **Source → Check my access**. Confirm the scope and use the same Microsoft account as in **Connect**. The app checks exact names, reads definitions and renders temporary business guides. It skips branding, saved credentials, Task Scheduler and GitHub. No job, output guide or run history is saved.
2. Compare each numbered workspace with the order of your entries. A report that uses another selected workspace's model contributes to **linked across workspaces**. A model used by multiple reports counts once under **shared models**. If the same name matches several workspaces, supply the ID or link instead.
3. When the check succeeds, you can select **Require all checked reports**. This saves the expected report IDs with the job after review. It is available for up to 2,000 checked reports. A missing ID holds delivery even during the first publication or if a replacement has the same name. Additional reports are still included. Choose **Use these IDs** to fill in the source fields. **Close** leaves them alone. Only IDs are accepted when saving. Review the IDs before granting recurring access.
4. Under **Microsoft Entra application**, enter the tenant ID, application ID and your approved credential. Choose **Check app access**. If you selected a requirement in step 3, the application must find every required ID in its original workspace. Equal totals alone can hide a missing report. A successful Microsoft sign-in proves only your own access. A scheduled job never falls back to it.

If an expected report was deliberately retired, check the selection again and review which IDs will be dropped, or choose **Clear requirement** before reviewing and saving. **Allow removal of guides for missing reports** must be off while requiring a report list. Removing a requirement does not delete published guides.

### Connect an application identity

1. Use a Microsoft Entra application and service principal approved for your organization. This is separate from **Connect** and your interactive Death 2 sign-in. You do not need to add a redirect URI for scheduled jobs. The job uses application credentials to request Power BI and Fabric tokens. It never falls back to a personal sign-in. See [Microsoft's client credential flow](https://learn.microsoft.com/en-us/entra/msal/dotnet/acquiring-tokens/web-apps-apis/client-credential-flows).
2. Have your administrator check **Service principals can call Fabric public APIs** for the application's security group and authorize only the required workspaces and items. The principal must be able to list reports and read definitions. Fabric requires read and write permissions on the relevant items for its definition APIs even though this job makes no source changes. Review [Fabric tenant settings](https://learn.microsoft.com/en-us/fabric/admin/service-admin-portal-developer), [reports](https://learn.microsoft.com/en-us/rest/api/fabric/report/items/get-report-definition), [models](https://learn.microsoft.com/en-us/rest/api/fabric/semanticmodel/items/get-semantic-model-definition) and [paginated reports](https://learn.microsoft.com/en-us/rest/api/fabric/paginatedreport/items/get-paginated-report-definition).
3. In **Schedules → New job → Source**, enter a unique name such as **Nightly Documentation**. Paste workspace links or GUIDs into **Report workspaces**, one per line. Use a shared workspace. The workspace ID follows **/groups/** in a Power BI link. The app never searches the tenant for similarly named workspaces.
4. For a thin report, add the model's workspace under **Additional model workspaces** if it is outside the report list. The job checks the dataset ID before using a link. Additional workspaces supply model metadata only. Shared models can appear in more than one guide. Paginated reports use the available RDL layout metadata. Hidden, unsupported or ambiguous bindings can limit coverage.
5. Enter the directory (tenant) ID and application (client) ID. Prefer **Windows certificate**. Use the 40-character thumbprint of an unexpired RSA certificate in Current User › Personal whose private key this account can use without a prompt. Its public certificate must be registered with the Entra application. Alternatively choose **Application secret** and enter the secret value in the masked field. Replace credentials before expiry.
6. The available report set depends on the service principal, capacity, license and item type. An interactive user can see a different inventory. Check the expected report count in a **Dry run**, especially for Premium Per User workspaces. A successful dry run cannot establish whether additional items are invisible to this identity.

**Test without saving**. Choose **Check app access** and confirm the application, tenant and number of workspaces. The test uses the certificate or client secret entered on the Source page. It reads the selected definitions, renders temporary guides in the requested formats and rechecks the inventory after a complete read. It never registers a task, saves a credential, writes history, reads a saved secret or contacts GitHub. The output folder and corporate branding are skipped. Choose **Close** to return to your settings. A secret entered in the form stays there until the job is saved, reloaded or closed.

Compare the numbered workspace counts with **Check my access**. If **required missing** appears, check whether a report was moved, removed or hidden by permissions. A new report with the same name has a different ID. Keep the requirement until you understand the difference. If the application check fails, review the principal's existing access with your administrator. Keep credentials private.

**Test the saved job**. Choose **Local files only** and **On demand** first. Review and save, then choose **Dry run** to test the stored credential and branding. Choose **Run now** and **Open index** to inspect the guides. On an unchanged second run, look for **unchanged** in History. If a private repository is later approved, review its settings, save again and run a new dry run before enabling a schedule.

### Choose the output and GitHub destination

1. In **Output**, choose a protected local folder on a fixed drive and select **Markdown + HTML**, **Markdown only** or **HTML only**. Optionally include eligible relationships and choose a corporate brand file. Changes to the brand or its logo require a new review. Keep output outside the installation folder.
2. Jobs follow a recurring business policy. It includes eligible visible names, types and dependencies. Review these for confidential names before granting recurring access. Jobs exclude DAX and query text, role definitions, private review data, AI drafts and free-text descriptions. The job does not call an AI provider. Use the interactive guide generator for technical, editorial, PDF or Word output.
3. Keep **Local files only** for a local job. For GitHub, choose **Private GitHub repository**, enter **owner/repository**, a dedicated folder such as **docs/power-bi** and an existing base branch such as **main**. Use a separate folder for each job. An empty repository needs its initial commit first.
4. **Open a pull request** proposes a review branch for each distinct change. Review and merge in GitHub. Rerunning the same proposal reuses the verified open request. **Update a dedicated branch** publishes directly to a separate branch such as **published/guides**, creating it from the base on first use. Use this option when you want automatic delivery without a manual merge. The app never force-pushes or updates the base or default branch. [GitHub describes fast-forward updates](https://docs.github.com/en/rest/git/refs#update-a-reference).
5. Prefer a **GitHub App** installed on the destination repository. Enter its client ID, the numeric installation ID and the path to its RSA private key in PEM format. Authorize repository Contents read and write. Add Pull requests read and write for review delivery. The job requests a short-lived installation token for the selected repository each run. See [GitHub App installation authentication](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app). Alternatively use a fine-grained **Repository token** with matching permissions. Rotate it before it expires. The job checks the repository ID and the token’s granted permissions before publishing.
6. Leave **Allow removal of guides for missing reports** off initially. If an earlier report disappears, publication stops so you can check permissions. Turn it on only if a missing report should remove its managed files. A format change can remove previously generated files in the old format. Manual edits to managed files stop delivery. Other files are preserved.
7. The repository receives a linked index and guide files under stable report paths, plus **d2docs.generated.json** to track ownership. Markdown starts at **README.md**, HTML at **index.html**. GitHub stores the HTML files. To use the interactive site, open the downloaded folder locally or host it separately. The app does not enable Pages. Repository history and copies can persist after deletion.

### Review, schedule and monitor

1. Start with **Schedule → On demand**. Choose **Review & save**. Check the report and model workspace IDs, principal, local folder, brand, repository, branch and removal choice. **Save job** authorizes this scope for future runs, including new reports. Use an account and destination appropriate for that access.
2. Choose **Dry run**. The app reads definitions, renders in temporary storage and checks any repository. A GitHub App may request a temporary access token. No guides or Git changes are saved. **History** records the outcome. Use **Run now** when ready. Review the generated index, report count and any GitHub change.
3. In **Schedule**, set **Daily**, **Weekdays** or **Weekly**, enter a local 24-hour time such as **06:30** and choose a day for weekly runs. Choose **Review & save → Save & schedule**. Check the next run in **Schedule**. The desktop app can be closed.
4. The built-in Windows task runs under your signed-in Windows account, including when the screen is locked. It cannot run while you are signed out. It can catch up when Windows is next available. It uses the installed **d2docs.exe**, runs without elevation, stores no Windows password and does not overlap another run of the job. The Windows task has a six-hour limit. See [Windows interactive token tasks](https://learn.microsoft.com/en-us/windows/win32/taskschd/principal-logontype). For an existing unattended runner, choose **On demand** and run the CLI under its own configured Windows identity with that profile loaded.
5. **History → Refresh** shows recent runs. Choose **Details** for the build, trigger, identity type, counts per workspace, inventory recheck, report status, elapsed time, branch, commit, change count and the GitHub URL when available. **Open index** checks the local files first. Each run has its own index under the job's **runs** folder. Changed guides go in fresh folders under **guides**. An unchanged guide can be linked by several indexes. Keep these folders together.
6. Choose **Pause** to remove the automatic trigger while retaining manual access. To resume, select a frequency and save again. Before moving a portable copy or uninstalling, pause its jobs. Keep both executables together. Reopen the new version and save to register the new location. If **Schedule needs review** appears, the task command differs from this copy, the current revision or its working directory. Confirm the installation path before saving again.

### Verify a scheduled publication

1. With the intended application credentials, run **Dry run** on the approved private repository and compare the counts to the source. A workspace marked **Inventory unavailable** could not be read. A count of zero with a successful listing means the service returned no reports. Both conditions hold delivery.
2. Choose **Run now**. Check the local index and the destination branch. For a dedicated branch, compare its commit with **History → Details**. For a pull request, inspect the proposed branch without merging it during testing. Check both HTML and Markdown links.
3. Let Windows start a run while you are signed in and the app is closed. Check the last run in Windows Task Scheduler and match the time with **Scheduled request** in History. This label records the invocation passed to the CLI. A person can also invoke that command, so the label alone cannot prove that Windows fired the trigger.
4. On an unchanged dedicated branch, look for **Already current**, zero file changes and zero changed report folders. With one approved test report changed, check that only its folder and any shared index or ownership files differ. A shared model change may legitimately affect several reports. A repeated open pull request can say **Reused** and still show differences against its base.
5. After a failed job, inspect the issue codes and the last verified branch before retrying. Resolve the cause and run **Dry run** again. Confirm that missing reports, unavailable permissions or changed inventory held publication. Check that a retry reused any verified commit or created only the expected change. After rotating credentials, save again and repeat the checks.

### Understand results

- **Generated** means a new guide was saved. **Unchanged** means the approved edition, brand, formats and existing guide files matched. A damaged guide is left intact and rebuilt in a new folder. Each run still reads current metadata.
- **Checked** is a dry run. **Partial** means some evidence could not be verified. **Failed** means the report could not be processed. The job continues with other readable reports. A missing model, empty workspace, permission failure or inventory change can hold the entire GitHub delivery. Check workspace and model access, then run again.
- **JOB_REQUIRED_REPORT** means an expected report ID is missing from the application inventory. Compare access and the source list before revising the requirement. A job can generate local guides for the reports it can see while holding the entire GitHub delivery.
- Temporary Microsoft throttling, timeout or service responses can trigger up to two retries on read requests. A requested wait over 30 seconds ends that attempt. Credentials and GitHub writes are never retried by this read handler. For repeated failures, wait for the service to recover before trying again.
- **Already current** means no repository update was necessary. **Review requested** identifies a pull request. **Published** confirms the dedicated branch. **Branch ready**, **Commit prepared** or **Unconfirmed** after an interrupted run means you should inspect GitHub before retrying. An interrupted request can have succeeded remotely.
- If the workspace is too large, try one format or split the workspace selection across separate jobs and repository folders. GitHub delivery is bounded to 20,000 files and 128 MiB per batch, 32 MiB per guide and 16 MiB per file. A truncated repository tree or invalid ownership record stops publication.
- The job, its credentials and run history are protected for this Windows account on this computer. Local guide files are ordinary files. Choose a restricted output folder. Keep secrets out of job names, arguments, JSON files, logs and source control. To rotate credentials, edit and save. A blank field keeps a matching stored credential. Save a job under the account that will run it. An active trial or perpetual license is required for both dry runs and generation.

### Use the CLI

The desktop and command line share the same jobs. Run these examples from PowerShell in the installed program folder, or add the full path to the executable. Choose a writable working folder for the JSON file. Job files contain settings only. **jobs template** creates a new file and refuses to overwrite an existing file.

For an application check before saving, use a local workspace specification like **test-inputs/Automation/check-app.json** in the source project. Replace the sample IDs with approved IDs. Set **certificateThumbprint** to a current Windows certificate thumbprint or supply just **clientSecret** through a trusted process using **--credentials-stdin**. Never put the secret in JSON on disk, command arguments or a shell history. Use a local, on-demand specification without a brand, schedule, repository or GitHub credentials.

```powershell
.\d2docs.exe jobs check-app --file ".\check-app.json"
```

The command above uses a certificate. This check requires the same license as a run. It returns a summary with the credential type, counts for each workspace, missing required counts, recheck status and issue codes. It does not save a job or run. Use **automate --dry-run** for a job already saved with protected credentials.

To try a local job without any application credentials, use the offline template.

```powershell
.\d2docs.exe jobs template --offline --out "$env:TEMP\d2d-example.json"
```

```powershell
.\d2docs.exe jobs preview --file "$env:TEMP\d2d-example.json"
```

Inspect **result.permissions** and **result.job**. Copy **result.approval** from this preview to replace PREVIEW_DIGEST below. A changed or superseded preview must be reviewed again.

```powershell
.\d2docs.exe jobs save --file "$env:TEMP\d2d-example.json" --approve PREVIEW_DIGEST
```

```powershell
.\d2docs.exe automate --job "Offline preview" --dry-run
```

```powershell
.\d2docs.exe automate --job "Offline preview"
```

```powershell
.\d2docs.exe jobs list
```

```powershell
.\d2docs.exe jobs show --job "Offline preview"
```

```powershell
.\d2docs.exe jobs history --job "Offline preview"
```

```powershell
.\d2docs.exe automate --job "Offline preview" --dry-run --summary
```

```powershell
.\d2docs.exe jobs audit --job "Offline preview"
```

Use **--summary** for a counts-only run result. It works with or without **--dry-run** and keeps the run's exit code. The default command still returns detailed report information. **jobs audit** reads up to 30 recent history entries and returns summaries for the current save, newest first. Saving again, even with only a replacement credential, starts a new comparison period. The **earlierOrLegacyRuns** count includes entries outside the current save and older entries without summaries. **jobs history** still shows those details. Reading an audit does not run the job. Check each entry's **exitCode**.

The summary omits job and report names, IDs, file paths, URLs, credential values and branch or commit identifiers. It includes timestamps, counts, diagnostic codes, the credential type, and the comparison with the repository base when one finished. Missing change counts indicate that a comparison was not completed. Review even aggregate information before sharing it.

For a live job, omit **--offline** and replace every example ID, repository and folder before preview. Set **formats** to **both**, **md** or **html**. Use **certificateThumbprint** for a Windows certificate. Omit **gitHub** for local-only runs. In **gitHub**, omit **branch** for a pull request. Add **branch** to publish directly. For a GitHub App, set **appId** to its client ID and **installationId** to its numeric installation ID. Omit **schedule** for manual runs. Here is a weekly schedule field.

The optional **requiredReports** field is an array. Each report workspace must appear exactly once with its **workspace** ID and a nonempty **reports** array of distinct IDs. The on-demand example in **test-inputs/Automation/required-reports.json** uses synthetic IDs. For a job without a verified inventory, omit the field.

```json
{ "schedule": { "frequency": "weekly", "time": "06:30", "day": "Thursday" } }
```

For other schedules use **daily** or **weekdays** without **day**. A saved schedule registers a task right away. A custom **D2DOCS_STATE_DIR** requires an external runner because a Windows trigger may inherit a different profile.

When credentials are needed, append **--credentials-stdin** to **jobs save** and redirect one compact JSON line from a trusted secret provider. Supply only the fields needed for this job. Use **clientSecret** for a Microsoft secret and either **gitHubPrivateKey** for PEM text with JSON-escaped newlines or **gitHubToken** for a repository token. The masked desktop fields are an alternative. Never pass a secret as an argument.

For example, after saving **Nightly Documentation** under the correct account, run the following command from an existing scheduler. Add **--approve SAVED_DIGEST** to pin a particular saved configuration.

```powershell
.\d2docs.exe automate --job "Nightly Documentation"
```

For **pause** and **delete**, replace SAVED_DIGEST with the current **result.approval** from **jobs show**. Pausing changes the saved configuration, so use **show** again before deleting.

```powershell
.\d2docs.exe jobs pause --job "Nightly Documentation" --approve SAVED_DIGEST
```

```powershell
.\d2docs.exe jobs delete --job "Nightly Documentation" --approve SAVED_DIGEST
```

Exit 0 means success, 2 an incomplete run with some readable results, 3 a failed run or an invalid job, 4 a license or local access failure, and 130 cancellation. Check **result.publication**, **result.issues** and **result.reports** before treating a delivery as successful. The most recent 30 runs are displayed. The CLI output can contain report titles and local paths. Store it privately.

## Read the offline guide

Open **index.html** in a current browser. It works offline. The overview shows the audience, scope, coverage, source objects and six totals. Choose a total to browse that object type. Use the top buttons to return, change appearance or print the current view. At a narrow width, use the menu button to reveal navigation.

Press **Ctrl+K** or **/** and type a name, synonym, folder or owner. Exact object names rank first. Use the down arrow to enter the results, then the arrows and Enter to open an entry. The address bar now holds a link to the object in this edition. Back restores your results and filters. Use **Reset** to clear the filters or **Export CSV** for the current results.

**Glossary** links definitions to their objects. **Reports** has linked chart filters, pages and report measures. Technical editions also include the inspected packages. **Relationships** and **Dependencies** have separate diagrams and paged tables. Print uses the complete edge list for the selection. A partial status means the guide cannot account for all source references.

### Explore every dependency

**Dependencies** opens with every permitted link in this guide. Each arrow runs from a consumer to an input. Select the count of entries without dependency links to see the other objects. An entry without a link here may still be in use in the source.

Choose **+ Focus** after selecting an entry. Pick **Inputs** to see what the entry uses or **Impact** to see what uses it. **Direct** shows one hop and **Transitive** follows all reachable links. Use **Show all dependencies** or **Reset** to clear a focus, report or link filter. **Relationships** can show **Active only**. Dashed lines indicate inactive relationships. A disconnected table has no connection in the current selection.

Hover over a card or tab to it to highlight connected lines. Drag an empty part of the diagram to pan. Use **+**, **−**, **100%** or Ctrl and the mouse wheel to zoom. **Fit** shows the full drawing. On wide screens, click or drag the **Map** alongside a tall diagram to move to another part of it.

For more than 1,600 nodes or 4,000 links, use **Draw all links** to expand the preview. The complete selection stays available in the edge list and **Export CSV**. Use **Show all rows** to read more than 40 links on one page and **Use pages** to switch back. Large drawings may take a few moments.

On an entry, use **Lineage** to follow direct links and **Show details** to switch back. Where **Field use** is available, filter by report, table, use, field type and search text. A business guide counts only the fields, placements and consumers included for that audience. Screened formulas in **Report measures** and **Field use** require a technical guide with DAX enabled.

Open **Table details** in a technical guide to filter storage modes or export the matching inventory. Choose a table to follow its links. Browser Back restores your filters. The technical files also include **tables/model-tables.csv** and a model summary in **markdown/models.md** when you select those formats.

**Changes** compares permitted entries with a baseline when selected. **Coverage** shows the digest and known limitations. A technical guide can also show **DAX & queries**, **Security** and **Practices**. A technical entry may include a source path, screened listing and a link to its source mapping.

**markdown/index.md** links to individual object pages and changes. Keep the relative folders together. **tables** contains CSV files for the dictionary, pages, visual placements, dependencies and relationships. The page list is **tables/pages.csv**. With a report and fields, look for the full placement list in **tables/field-use.csv** and the summary in **markdown/reports.md**.

**catalog.json** contains the permitted edition. **manifest.json** lists content digests and generated files. **diagnostics.json** contains safe edition notes. Keep the manifest for your next build.

## Use the command line

Run **d2docs.exe** from a private local working folder. Replace the paths in these examples with your own. For individual builds, use a new destination each time. See **Scheduled workspace documentation** for **jobs** and **automate**.

Check the license or the latest stable release without starting a trial. License status reports the kind, days left and expiration date where applicable. Verification never prints a key.

```powershell
.\d2docs.exe license
```

```powershell
.\d2docs.exe updates
```

```powershell
.\d2docs.exe --version
```

For unattended activation, direct one key from a trusted secret provider to **d2docs.exe license --activate-stdin**. Never put the key on the command line. Analysis, builds, practice reviews, comparisons and publishing require an active trial or a perpetual key. **validate** remains available for existing guides.

```powershell
.\d2docs.exe inspect --sample Retail
```
```powershell
.\d2docs.exe inspect --sample "Linked reports"
```
```powershell
.\d2docs.exe build --sample "Route capacity" --profile technical --formats html,md,csv --out C:\D2Guides\RouteCapacity
```

Add **--info** to inspect the source category, model compatibility and available dates. Only request these details for a private review.

```powershell
.\d2docs.exe inspect --root "C:\D2Guides\Atlas.pbit" --info
```

```powershell
.\d2docs.exe build --sample Retail --out C:\D2Guides\First
```

To build all five formats, place the brand folder on a local drive and point to its JSON file.

```powershell
.\d2docs.exe build --sample Retail --brand C:\Brands\Sales\brand.json --formats html,md,csv,docx,pdf --diagrams --out C:\D2Guides\Branded
```

Include **--diagrams** when you want static images in the Markdown edition. This option requires **md** in the selected formats. It is optional with the default set of HTML, Markdown and CSV.

Use the same **--brand** and **--baseline** files for a later deployment. GitHub takes only **md**, **html** or both.

```powershell
.\d2docs.exe build --sample Revised --baseline C:\D2Guides\First\manifest.json --out C:\D2Guides\Second
```

```powershell
.\d2docs.exe diff --before C:\D2Guides\First\manifest.json --after C:\D2Guides\Second\manifest.json --out C:\D2Guides\Comparison.md
```

Keep **catalog.json** beside the second **manifest.json** to include current names in the comparison. The command verifies its identity and contents first. A detached manifest gives an ID-only comparison. Earlier private names stay out of both versions.

```powershell
.\d2docs.exe validate --manifest C:\D2Guides\First\manifest.json
```

```powershell
.\d2docs.exe build --root C:\Model\project.json --policy C:\Review\selection.json --reviewers C:\Trusted\reviewers.json --glossary C:\Review\glossary.json --out C:\D2Guides\Approved
```

```powershell
.\d2docs.exe build --bundle C:\Capture --profile technical --include-code dax,m,roles --formats html,csv --out C:\Private\Review
```

Run **d2docs.exe --help** for publish and diff options. The one-guide **publish** command requires the signed policy and source, a repository preview and a separate digest confirmation. Supply the token via redirected standard input from a trusted credential provider. Keep secrets out of command arguments and files.

Exit 0 indicates success. Exit 2 means a partial guide. Exit 3 indicates input, scope or approval errors. Exit 4 indicates a license, file, verification or service failure. Exit 130 means cancellation. Commands return one JSON result.

## Trial and shared perpetual license

### Check your license

Choose the shield in the lower-right corner of the workspace or press **F1 → License**. You can see the remaining days and local end time, a perpetual license confirmation or an explanation of what Windows could not verify.

1. On opening, Documentation checks for a valid shared production key saved by **Death 2 Measures** or **Death 2 Tabular 3** under the same Windows account on this computer. If it finds one, you are licensed immediately. There is no need to re-enter it.
2. Without a valid shared key, the first ordinary desktop launch or analysis command starts a **60-day** Documentation trial. It lasts 60 consecutive 24-hour periods. The last partial day displays as one day. A Measures trial is separate.
3. If you activated in another app while Documentation is running, choose **Recheck license**. Installing another app by itself does not grant a perpetual license.
4. When the trial ends, activate a valid key to continue authoring. If the project was already open, you can still save outstanding glossary changes. Your previously generated files remain usable. You can open the manual, check for updates and validate a guide without starting a new trial.

### Activate once for all three apps

Choose **License**. Paste one perpetual key beginning with **D2T3-K1-** in the masked field, or choose **Open file** and select a text or key file containing one key. Select **Activate**. A successful check shows **Perpetual license active**. Activation in Documentation writes the same Windows-protected record used by Measures and Tabular 3. Reopen those apps to pick up the key.

> Verification is local. Keep the original key in a secure location. It is never part of a profile, guide, connection, update request or GitHub publication. Do not paste a key into a command argument, support message, screenshot or repository.

If you see **Trial ended**, check your Windows account and choose **Recheck license**. If the clock has moved back, correct the time and try again. If protected storage is unavailable, use the normal Windows profile where the key was saved. A different Windows account or computer may require the original key. Reinstalling, switching between portable and setup copies, changing the library folder or updating does not reset the trial.

## Check for software updates

1. Press **F1 → Updates**. Confirm **Installed version**. Choose **Check for updates** when you want to contact GitHub. No check runs automatically.
2. The app requests the latest public stable release of **gdeckler/Death2Documentation**. No Microsoft sign-in, publishing token or license key is required. The check sends the product name and installed version. GitHub receives normal network request information.
3. If a newer version is available, choose **View release** to read the notes or **Later** to dismiss the offer without downloading. For an installer with a published SHA-256 digest, choose **Download and install on exit**. Leave the Updates tab open until verification completes. You can then close help and keep working.
4. To change your mind, return to **Updates** and choose **Cancel installation on exit**. This clears the scheduled download. Save your work before closing Documentation.
5. When the app asks whether to open setup, choose **Yes** to start the installer after exit, **No** to quit without updating, or **Cancel** to keep working with the update still scheduled. Closing just the manual while the main window is open keeps the app running.
6. With **Yes**, the helper waits for the app to exit, checks the public release again and verifies the installer size, hash, version and Death 2 Software signature. Keep the network available. If verification fails, your existing copy remains unchanged. Open Updates and try again.
7. Review the installation scope and terms in setup. The helper preselects **All users** for the shared installed copy. Setup asks for administrator approval when required. Close other copies of the desktop and command line before applying an update.

### Save a download for later

**Save setup** saves the installer without scheduling it. **Save ZIP** downloads the portable package when available. Choose a local folder with no file of that name. The app rechecks the release, file size, digest and package details. Extract a ZIP into a fresh folder. Updating an installed copy leaves portable folders unchanged.

Keep the matching **d2docs.exe** next to the desktop executable for installation on exit. If it is missing, use the complete installer or portable package. Version 1.0.0 supports saving a download. The exit choice starts in 1.0.1.

**No public stable release** can mean the project is private or no stable release has been published. If GitHub limits requests, wait until the displayed reset time or open **Release history**. If a release changes during download, check again. For a failed verification, keep the earlier installation. For a manually saved installer, also check the publisher before you run it.

[Release history](https://github.com/gdeckler/Death2Documentation/releases)

> Software updates and guide publishing are separate. Update checks never use the private repository or token configured for deploying guides.

## Optional setup and rollback

The **1.4.0** setup file (**Install-1.4.0.exe**) includes the desktop app, command line, offline manual, example guide and notices. Save setup outside the application folder. Use Windows x64 with .NET Framework 4.8. The app includes its own runtime. If you have a portable ZIP, extract it into a fresh folder.

Download **Install-1.4.0.exe** from the [1.4.0 release on GitHub](https://github.com/gdeckler/Death2Documentation/releases/tag/v1.4.0). Compare its SHA-256 and the signing certificate fingerprint with the release notes before running setup.

### Choose who can use the app

1. Start setup normally. **Just me** is selected by default. It uses **%LOCALAPPDATA%\Programs\Death 2\Documentation\Current** and the **Death 2 Documentation** Start menu shortcut. The personal installation itself needs no administrator approval. The optional Power BI button has a separate administrator review.
2. For a shared PC, select **All users**. Review **%ProgramFiles%\Death 2\Documentation\Current**. Windows may ask for administrator approval when you install, update, restore or remove. Complete the terms or confirmation in the administrator window. The Start menu shortcut is **Death 2 Documentation (all users)**.
3. Choose **Install 1.4.0** or **Update to 1.4.0**. After accepting the terms and completing setup, choose **Open app**. If a shortcut could not be created, open **Death 2 Documentation.exe** in the displayed folder.
4. Keep setup for maintenance. Choose the original scope to see its active and saved versions. Changing the selection alone leaves the installation alone. A shared installation makes the program available across accounts. Each account retains its own project library, trial or license and settings.

If both copies exist, check the shortcut name. Installers before 1.0.0 created a personal copy. Choose **Just me** to update that copy in place. A second installation in **All users** leaves it intact. Close the app and CLI in every affected session before updating. A canceled Windows prompt makes no changes.

### Check the installer

The Death 2 Software self-signed certificate covers **Install-1.4.0.exe**. Windows can show an unknown publisher or an untrusted certificate chain. In PowerShell, open the folder containing setup. Run **Get-FileHash .\Install-1.4.0.exe -Algorithm SHA256** for the file hash and **(Get-AuthenticodeSignature .\Install-1.4.0.exe).SignerCertificate.GetCertHashString("SHA256")** for the certificate fingerprint. If either value differs from the release notes or a policy blocks setup, stop and ask your administrator. The app requires no change to Windows trust settings. The individual desktop and command-line executables are unsigned.

Use **"Death 2 Documentation.exe" --manual** to open help without starting a trial. Use **--license** or **--updates** to open those settings directly. The setup and help windows open on the primary display. You can always open a running Power BI Desktop instance through **Connect**.

### Add the Power BI External Tools button

1. In setup, choose the installation scope. **All users** starts with **Add to Power BI External Tools** checked. Leave it checked for a shared button.
2. For **Just me**, select **Add a personal Power BI button (administrator approval)** if desired. Windows stores ribbon registrations in a shared folder, so an administrator must approve the button even for a personal copy. Declining that request leaves the personal application installed.
3. Close and restart Power BI Desktop. Open a report with a local semantic model and choose **External Tools → Death 2 Documentation** or **Death 2 Documentation (Just me)**. The personal launcher opens the copy belonging to the account running Desktop. Run Desktop normally, without elevation.
4. Confirm the model in Documentation. The app checks the Desktop process, local port and database. A matching saved report can also supply the layout. Save changes in Desktop and reopen the tool to refresh the layout. If the window has closed, the database has changed or the report has no local model, use **Connect** and choose the appropriate source.
5. To change the button later, rerun the matching setup, select the same scope, then choose **Add button** or **Remove button**. Restart Desktop. Removing the personal ribbon entry affects every account on the PC. Removing just one personal installation leaves that shared registration available to other accounts. If you restore a pre-1.0.1 release, use **Connect**. Check the registration again after restoring a supported version.

If a registration has been manually customized, setup preserves it. Ask the administrator who manages External Tools to review the entry. The portable ZIP adds no registration.

### Review terms before setup

When you choose **Install** or **Update**, setup opens **Terms and conditions**. You can read the entire agreement and select **Third-party notices** to read the bundled notices. Choose **Return to terms** to go back. If you agree, check **I accept the terms and conditions for Death 2 Documentation** and choose **Install or update**. Choose **Back** to review the installation or **Cancel** to leave it unchanged. Going back or reading the notices clears the checkbox. You can remove an existing release without accepting new terms.

The application folder contains **Terms.txt** and **THIRD-PARTY.txt**. You can review the terms in a portable copy from **F1 → License → Terms and conditions**. Setup does not start a trial or activate a key.

### Switch versions

Close the app and CLI before updating. **Update** retains the earlier installed version. To switch back, select a saved version and choose **Restore**. Keep the matching installer for each version. Its **Remove** command checks the installed files before removing that release. The portable copy is independent. Keep your projects, glossary files and generated guides outside the installation folder. The included **RECOVERY.md** covers migration rollback, checksums, interrupted guides and version switching.

## Project library

Choose **Project library** in the sidebar or press **Ctrl+L**. Use **Ctrl+F** to focus the search box. Clearing search restores the list. The library is stored in your Windows profile. Opening it does not read the listed sources, sign in or check cloud access.

### Recent files

After a successful local file open, return here to find it by name, path or type. Use **Open** to read a fresh copy. The list includes the 30 most recent distinct local paths. Built-in samples stay in **Samples**. **Pin** keeps a shortcut at the top, with one pinned location per project identity. **Unpin** leaves a recent entry if it is still in the list.

**Remove** forgets the selected shortcut and its recent entry. **Clear recent** keeps pins. Turn **Remember opens** off and confirm to clear recent paths and stop recording new ones. You can still pin a source deliberately in **Local guides**. New guide receipts use a source type in place of a filename while the option is off. Prior history, output paths, pins and files on disk are preserved.

If a source moves, use **Open file** to select it at its new location. After it opens, remove the old shortcut. File and connection shortcuts never include a copy of your unsaved glossary.

### Saved connections

1. Choose **New connection**, or choose **Connect** on the main window. Select a source type. Enter only an address, workspace names or an authorized directory selection. You may save an address before connecting.
2. Choose **Save connection**. Check the summary, give the shortcut a unique descriptive name and choose **Save**. Choose names without passwords, account information or tokens. Up to 100 shortcuts can be kept locally.
3. In **Saved connections**, choose **Review connection**. Check the restored scope, then perform the appropriate listing step. Opening a shortcut makes no network request. Sign in when you deliberately request a directory or an item.
4. Choose **Save connection** again to **Update connection** or **Save as new**. Switching the source type starts a new shortcut. **Remove** forgets a shortcut and leaves the live resource alone.

**Power BI Desktop** always requires a new instance selection. A saved shortcut never reuses a process ID or attaches a layout automatically.

**Analysis Services** remembers a server, named instance or supported online endpoint, and optionally the catalog. Select **List models**. The app can highlight one exact catalog match. You choose whether to open it.

**Power BI Service** accepts exact shared workspace names separated by semicolons. For **Fabric capacity**, first choose **List capacities** to check a saved capacity ID. Then choose **List workspaces** and **List items**. Confirm the returned workspace, item and mode. Missing selections require review. Recheck linked models and reports each time.

### Reopen a set of linked reports

1. In **Power BI Service**, specify every relevant workspace by exact name. List workspaces and select the model workspace. List semantic models. Choose a model, then **Fabric definition** or **XMLA model**.
2. Use **Review linked reports**. Add up to 16 layouts. Choose **Save connection** before you open the selection. The shortcut keeps the model ID and the exact workspace and report IDs. If you start at a report in a named Power BI scope and include its verified model, the pair reopens from the model.
3. Reopen the saved connection. **List workspaces**, **List items** and **Review linked reports** perform fresh lookups. A matching report can change its title. A title match cannot replace a missing ID. Check the selected list before **Open selection**. The review itself reads no layouts.
4. If a link is missing, reassigned or inaccessible, the app selects none of the group. Check the workspace names and access, or choose **Choose reports manually** to set this saved list aside. Opening a different list does not alter your shortcut. Save the revised selection explicitly to keep it.
5. After opening, choose **Coverage → Source info → Check source** to verify the selection again. A changed binding requires a fresh review.

Addresses, scope names, IDs, item filters and read mode can be stored. Keep the local database private. No credentials, process IDs, report contents or sign-in sessions are stored in a shortcut.

## Documentation history

Press **Ctrl+L** and choose **Documentation history**. Search by project name, output folder, practice profile, date or digest. Filter to the current project, an audience or finished and unfinished runs. **Show more** expands the list. The history comes from local build receipts. Older guides can be listed without a project name or recorded profile.

**Verify** checks the original receipt, manifest, catalog and recorded files. **Open guide** verifies the files before opening the HTML edition. **Folder** opens the output location after verification. You can use these actions without an active connection to the source. Canceled and failed builds have no completed output.

Moved an intact guide? Choose **Locate folder** and select the directory containing its original manifest.json. The library updates its location only after the manifest and all recorded files match. This operation never moves or deletes files. A modified or newly generated guide needs its own receipt.

### Compare two guides

1. Choose **Set baseline** on the earlier saved guide. Keep the same project, authorization scope and audience. Choose **Compare** on the other guide. The app verifies both editions and checks that they use comparable identities.
2. Review the timestamps, profiles and changed properties. A different profile may change results without any model edit. Technical results can include individual rule changes with current finding counts and points. A missing earlier object or rule does not prove deletion. Names and rule text no longer present in the current edition are withheld.
3. Choose **Export CSV** or **Export Markdown** to save a new private comparison outside the guide folders. Close the comparison and use **Clear baseline** to choose another starting point.

If a comparison is unavailable, check the audience label, project identity, scope and source coverage. A different set of report or model identities may require separate documentation. Use **Changes** for the built-in sample comparison or **Add baseline** when generating a guide with a change summary.

## Local guides and recovery

**Local guides** shows builds for the active project. **Verify and open** checks the recorded manifest, catalog and file hashes. Optionally pin a local source path for later. Pinned locations, theme and private receipts are stored in the Windows user profile. No source rows or account tokens are stored there.

An interrupted release can be removed only if the complete stage still matches the saved checksums and the creating process has ended. Modified or unknown folders are left alone. A failed or canceled build never becomes a completed guide.

## Appearance and shortcuts

Select **Dark mode** or **Light mode** in the sidebar. Your choice is stored separately from Death 2 Measures. Press **F1** and choose **Appearance** for preview cards. The guide has its own browser theme.

**F1** opens this manual in a separate window. In the rule editor, connection picker, generator, Schedules and library, F1 opens the related chapter. Keep the manual open beside the app and switch back to your work. Press F1 again in the same window to reuse the reader. Closing that window also closes its reader. **Ctrl+F** in the manual searches chapter titles and text. Use **Previous** and **Next chapter** to move through matching chapters. **Esc** closes help.

**Ctrl+Q** opens Ask Your Model. **Ctrl+Shift+Q** opens Documentation quality assessment. **Ctrl+J** opens the AI wizard.

**Ctrl+T** opens Schedules. **Ctrl+L** opens the project library. **Ctrl+O** opens a file. **Ctrl+K** or **Ctrl+F** searches the dictionary. **Alt+Left** returns through object links. **F5** reopens the current source. **Ctrl+S** saves a private glossary copy. **Ctrl+E** opens the generator.

## Troubleshooting

**The app will not start.** Open **Death 2 Documentation.exe** from the product folder or extract the current Windows x64 ZIP into a fresh local folder. Older copies depended on neighboring files. The new executable includes its runtime and needs a writable Windows temporary directory. Allow time for the first launch. If Windows blocks the application, follow your organization's software policy. Keep any startup error code for diagnosis.

**Access denied.** Confirm local authorization and choose a non-linked local working directory. Save output in a different directory from the source. The reader rejects network roots and reparse points.

**No eligible objects.** Inspect model security, hidden parents and project coverage. A technical bundle has to match the default local authorization boundary. A generated guide manifest is a baseline, not a capture.

**No comparison.** Confirm that both inputs have the same project key, identity boundary and normalization. Unstable path-based captures do not carry definitions to a new project automatically.

**A file already exists.** Choose a new name. The previous file is protected. For a canceled export, check the prior successful guide folder.

**The PDF option is unavailable.** Check the installed version of Edge or Chrome. Leave PDF unchecked if neither browser is available. Choose HTML or Word for an offline guide.

## Snapshots and evidence

A D2M snapshot is a captured set of definitions. Use **Open file** and select the snapshot's **manifest.json**. A business snapshot has already been filtered and cannot be turned into a technical guide. Approvals for the original objects cannot be transferred by matching names.

### Queries and custom visuals

A snapshot by itself has no original M scripts or visual package files. Opening a project, compatible template or report directly lets the reader verify those facts against the captured definitions. Two models can have tables with the same name. Each query is attached to its own model and table.

A missing or conflicting visual manifest leaves the visual on the page. It can prevent the tool from showing a version. The reader never executes the package. A reported version or publisher is a claim in that file and does not prove certification.

Choose **Reports** and **Custom visuals** to review available descriptions and addresses. In the Atlas sample, **Channel heatmap** includes example metadata links for illustration. Select an address and press Ctrl+C to copy it. Check the address and publisher independently before visiting. The application never fetches package content or executes visual code.

Enable **Package descriptions and support addresses** in a private technical guide, or use **--package-details** with a technical CLI build. The ordinary package inventory remains available when you leave this off. The option adds screened plain text, simple HTTPS GitHub repository addresses and support paths on GitHub, Microsoft Learn, Microsoft Support or AppSource. Other domains, redirects with query strings, file locations, email addresses and conflicting claims are omitted. HTML offers copy controls. Addresses in the other outputs are text. Business guides omit the package inventory.

> If the source changes while a guide is being prepared, reopen the input and review the new revision before trying again.

## Review shared definitions

A glossary term has a stable identity, a definition and a steward alias. A primary link supplies the definition shown on the dictionary entry. A secondary link supplies another relevant term. One term may be linked to multiple calculations. Reusing a term leaves each calculation in its own report or model.

### Approvals and drafts

Keep a draft to propose new wording. If the term is already approved, the prior approved wording remains available until you approve or reject the proposal. Approving a changed term makes its other links stale. Check the objects before approving those links again. A changed formula or source description also requires review. A display folder move alone does not invalidate the definition.

An orphan is a glossary link whose object is missing. Reassign it only to a single unlinked object of the same kind. The new link requires approval. An owner shown as unknown has no verified owner alias.

### Private files

Glossary format 2 is UTF-8 JSON, also valid as a YAML document. Load old JSON copies or simple YAML lists with two-space indentation and one field per line. Migration creates drafts requiring renewed review. Save a separate copy to keep the original. A conflict file preserves the second editor's version when the original has changed.

Use a project-controlled list of reviewer public keys for verification. New approvals are signed locally. Another machine must receive the trusted reviewer list independently of a glossary and selection. Never treat a file offered alongside untrusted material as proof of the reviewer. The list contains public verification keys only. Do not distribute review files as part of a business guide.

## Connect to a running model

Choose **Connect**. Listing a source is a separate action. No sign-in or Desktop discovery runs when you open the sample.

### Power BI Desktop

1. Open a local model in Power BI Desktop and let it finish loading. To limit discovery to one window, enter its process ID from Task Manager. Leave **Process ID** empty to find all running local models.

2. Choose **Find running instances** and check the name, process and port. With multiple instances, select one from **Desktop window**.

3. For just the live semantic model, choose **Open instance**. For visuals and pages too, check **Include saved layout** first. This option is available only when Desktop confirms the saved report. You can also use **Choose saved report** to identify its exact PBIX, PBIP or definition.pbir. The tool checks that it belongs to the selected window.

4. Check the dictionary, then choose **Reports**. A model-only read has no report layout. If edits are unsaved, save the report in Desktop and repeat discovery. If a live-only report has no local database, use its saved thin report or the service.

**Coverage** shows when the app read the model and when it read the saved layout. These are separate local observation times. A model-only session shows **Not read** for the layout.

**Disconnect** closes the read session and returns to Retail. A read never refreshes the model or queries its rows.

### Analysis Services

On this PC, choose **Find local instances**. This lists installed 64-bit Analysis Services registrations from Windows without starting a service. Select **localhost** for the default instance or **localhost\NAME** for a named instance, then choose **List models**. A registration can still appear when the service is stopped. If you do not see the address, enter it directly.

For a manual connection, enter a server name, named instance, host and port, Azure AS address or Power BI XMLA workspace endpoint. Leave credentials out. Choose **List models**, select a Tabular catalog at compatibility level 1200 or newer and choose **Open model**. Windows authentication is used for SSAS. A verified local Desktop endpoint such as localhost followed by a colon and its current port also opens here as a model only. Use the Power BI Desktop tab to include the report. Online roles may be incompletely visible, which can restrict business output.

## Power BI Service and Fabric

Choose **Connect** and then **Power BI Service** or **Fabric capacity**. Use a work or school account that already has access. Both routes have been tested on two live workspaces with existing permissions. Each workspace can expose a different set of items.

For unattended jobs, choose **Schedules** and use a service principal. See **Scheduled workspace documentation**. Interactive sign-in and job credentials are independent.

### Windows sign-in

This build uses the same Microsoft registration and Windows Web Account Manager as Death 2 Measures and Death 2 Tabular 3. Select your account in the Microsoft window. If the broker is unavailable, MSAL can use its in-app dialog. A normal connection does not need a new browser tab. Leave the original Microsoft registration and its redirect addresses in place.

Choose **Check sign-in** in the left column to check the installed MSAL version, broker configuration, in-app dialog and shared client. This checks local configuration without contacting Microsoft. After an interactive sign-in, look for **Signed in** and the last method reported by MSAL. **Windows broker** confirms that the Windows account manager supplied the result. This label contains no account name.

### Open an item

1. For Fabric you can use **List capacities** and pick one capacity. Alternatively keep all accessible workspaces to avoid requesting the capacity list.
2. For a specific scope, enter the exact workspace names separated by a semicolon. Limit this to ten names. Choose **List workspaces**. Start with Power BI Service if a workspace is on Premium Per User or you do not know its capacity. Power BI looks up each name directly. Fabric filters the accessible workspace directory locally. A blank input shows the shared directory. Personal workspaces are excluded.

3. Select a workspace, choose an item type, then **List items**. The text box next to item type filters the picker. Choose one item or the whole listed inventory. A paginated report offers inventory or its saved RDL layout. Lakehouses and other Fabric items outside reports and semantic models are listed by name and type.

4. For a semantic model choose a Fabric definition or XMLA. A standalone report reads the available layout. For a thin report, set **Model workspace** first. If its model lives elsewhere, include both names in the workspace list and explicitly select the other workspace. Choose **Review model link**, verify the ID and check **Include this model**. Conflicting identities stop the read.

5. Choose **Open selection**. Definition reads use an existing Fabric Item.ReadWrite.All grant or the applicable Report.ReadWrite.All, PaginatedReport.ReadWrite.All or SemanticModel.ReadWrite.All grant. They never request these grants interactively. If a sign-in would change permissions, cancel. Without definition access, try inventory or an authorized XMLA model.

### Check both services

In **Power BI Service**, type one to ten exact workspace names in the order you want to check. Choose **Check both services**. This button remains unavailable when the box is empty. Selecting a workspace name never grants permission. Pick your authorized work account, check the organization and cancel any prompt for new permissions. Choose **End Microsoft session** to change accounts.

The check uses the Power BI name filter first. It checks the Power BI models and reports for each unique match. It then verifies the same ID, name and shared workspace type with Fabric before listing items, including items in folders. This check never lists the entire directory or requests capacities, definitions, XMLA connections, data rows or edits. Fabric may include other item types, so the totals can differ.

- A zero is an accessible empty list. No match and multiple matches skip the affected workspace. Access denied, timed out and skipped have no count. A throttle stops remaining checks.
- Each position shows how many Power BI models and reports match Fabric by ID and type. Successful requests can still return different items. Review any difference before interpreting coverage.
- **Power BI links within this selection** separates interactive reports, missing links and paginated reports. A cross-workspace link requires a matching model in a different selected workspace. A shared model here has two or more linked interactive reports. These counts appear only when every required Power BI list returned. A missing list never becomes a zero.
- Power BI includes paginated reports in its report total without a semantic model ID. In **Workspace links**, use the **Paginated** filter to see those rows separately. Use **Unresolved** for interactive reports whose model could not be matched.
- **Save access receipt** writes a new JSON file with input positions, status, counts, timing and any observed capacity assignment. All positions share the directory lookup time. Matching counts require the same item ID and type. The file omits names, identifiers and sign-in details. Keep it private.
- Inventory access does not establish definition or XMLA access. Changing the names or starting a new lookup clears the receipt. It is never saved automatically.

### Recover from a sign-in timeout

If you see **Waiting for Microsoft sign-in**, look for the Windows account picker or the in-app Microsoft dialog. Follow your organization's sign-in steps there. Do not enter credentials in the workspace names box. Cancel a request to grant new permissions.

The app allows five minutes for the Microsoft authentication request. If it times out before the inventory appears, verify the names and choose **Check both services** again. This is different from a timeout while reading an item. A sign-in timeout gives no information about whether the workspace is accessible. A smaller selection can help with a slow metadata read after sign-in.

### Continue after the check

1. For a Fabric inventory, choose **Open checked Fabric inventory**. This option appears when both services returned all requested lists. It reads all item types and checks Power BI report links for these workspaces only. No full Fabric directory or capacity listing is required. This works for a single workspace too.
2. For a combined Power BI inventory, choose **Open combined inventory** with at least two exact matches. The **Item type** filter applies to this Power BI inventory. Both inventory actions recheck their selection. The resulting **Workspace links** page can be filtered and exported.
3. For one report or model, select its workspace and choose **List items**. Use the item picker, choose a read mode and select **Open selection**. Saving a connection records the selected item type. If its ID returns a different type later, choose the item again after checking it.
4. Press **Esc** to cancel a read. If you choose two or more workspaces, check the names before starting. **Check both services** compares Power BI and Fabric for the selection.

**Verify a saved selection.** Open a report and its connected model, check **Coverage**, then use **Check source** to repeat the read. Review report and partition counts for each route separately. You do not need to refresh the model or grant write access.

### Combine two or more inventories

Enter multiple exact names and choose **List workspaces**. When each name matches one accessible workspace, select the item type and choose **Open combined inventory**. The app lists only that type within the named workspaces. The result has one root per workspace. **Coverage** lists denials, timeouts and unavailable definitions. Open a single report or model separately for details. If a family was unavailable, reconnect explicitly to retry it.

### Workspace items

Open an inventory and choose **Workspace items** for one row per listed item. The workspace folders themselves are excluded. Filter by workspace and item type, then search by name or status. Click an item to read its dictionary entry. **Export CSV** saves all matching items on all pages. **Reset** clears the filters.

The HTML overview and Word and PDF titles cover the whole inventory. A combined guide is headed by the number of workspaces. The overview counts the items included in this edition, with interactive and paginated reports shown separately. In a private technical guide, click a model or report count to open **Workspace items** with that type selected. Choose **Reset** for the full list. A business guide counts only approved entries and omits the technical link and inventory tables.

Use **Workspace links** for relationships between reports and models. Its row count can differ from the item count. A shared model can have several rows, and items such as notebooks and lakehouses appear only in the inventory. **Inventory only** confirms a listing. It provides no details about notebook code, table contents, refresh results or permissions. Select a supported model or report separately to open its definition.

Try **Samples → Workspaces → Workspace items**. Filter to **Lakehouse** to find **Order details**. Reset to see all 12 items across three workspaces. A private technical guide includes **Workspace items** in HTML, **workspace-items.md**, **workspace-items.csv** and a chapter in Word or PDF when selected.

### Workspace links

Choose **Samples → Workspaces** to try this offline. The sample has three shared workspaces. Two semantic models are called Sales. Only the one in Data products has three linked reports. Filter to **Across workspaces**, choose **3 · Impact** and follow each report back to its workspace. Use Alt+Left to return to the filtered list. The two Regional review reports have different owners. Under **Unresolved**, one report has no model ID and another points outside the selection.

An inventory containing reports or semantic models opens **Workspace links**. The Power BI combined inventory uses model IDs returned with the reports. In Fabric, choose at least two exact workspaces and **All items**, then explicitly select **Include Power BI report links in combined inventory**. This requests the Power BI report directory for only the chosen workspaces with reports. Without this option the Fabric list does not establish report bindings.

- An explicit workspace and model ID must match together. With only a model ID, one matching model in the selection is required. A name match alone never links two objects. No link authorizes an extra workspace read.
- Use the workspace, model and scope filters together. Search for report names, model names or evidence. **Export CSV** saves the matching rows. **Impact** always counts the whole selected inventory, including reports hidden by the current filter. Zero means that no matching report was observed here.
- Technical guides include a linked workspace table, dependency edges and coverage limits. Business guides omit these inventory bindings. Report layouts, field dependencies, activity and a complete tenant inventory require separate evidence.

### Open one model with several reports

1. In **Power BI Service**, enter only the exact names of the workspaces containing the model and the reports. Choose **List workspaces**. All names must resolve uniquely. An unfiltered directory cannot start this review.
2. Select the model's workspace. Choose **Semantic models**, **List items**, then the model. Keep **Fabric definition** or choose **XMLA model**. XMLA covers the model only. Layouts still require existing Fabric definition access.
3. Choose **Review linked reports** to check the model IDs. No layout is read yet. Search by workspace or report name. Choose **Add report** for one layout or **Add all matches** for every remaining match. You can select up to **16 reports**, including an original and 15 thin reports. The list shows up to 300 results at once. If all matches would exceed the available slots, narrow the filter. The app never takes just the first 16.

   **Remove** drops one selection. **Clear selection** drops every pick and keeps the filter. **Review linked reports** starts a fresh review. Choose **Save connection** before opening to keep the exact IDs for the next session.
4. Review the numbered list in read order and choose **Open selection**. With no reports added, this opens the model alone. Each included layout must confirm the model ID in its definition. A denied, changed, oversized or conflicting layout stops the batch. If a message identifies **Linked layout 16 of 16**, look for number 16 in the current list. The app keeps your selection and stops without a partial result. A model access failure stops the definition read before any attached layout is requested. A missing item can also mean that it moved or is no longer visible. Review the workspace list and current access. You may explicitly narrow the selection and retry. A failure during the final check blocks the guide. Combined report payloads are limited to 96 MiB.
5. In **Reports**, filter by report to review pages, visuals and field references. In **Dependencies**, select a measure and use **Impact**. The counts refer to the selected reports. Other consumers can exist elsewhere. Each guide build repeats the selected reads.

### Review 15 thin reports and their original

Choose **Add all matches** with the filter cleared if all 16 reports fit. Verify the selected count before opening. In **Field use → Compare reports**, select the original and choose **Used elsewhere only**. Pick another reference to check the reverse direction. Use **Export CSV** to save every matching field.

If **Selected reports only** or **SELECTED_CONSUMERS** appears, the named workspaces contained other linked reports. A field with no placement here may still be used there. The check covers only the workspaces you listed. To review a larger model, make several named selections and include the original in each. A field used in any group requires review. A missing or inaccessible group leaves overall usage unknown.

If a link changes while layouts are opening, review the list again. If the read exceeds 96 MiB, choose fewer layouts. A failed read cannot silently return a smaller set.

For example, a set of 16 layouts can include an original Atlas report and 15 thin reports. In the synthetic comparison, only Route 15 places **Reconciliation adjustment**. Choose Atlas as the reference and select **Used elsewhere only** to locate that placement. Selecting Route 15 as the reference removes it from that filter. To check that report directly, use **Report coverage** and choose the **1** in its **Only here** column. In the full project, open **examples → v130-coverage-reports → Sixteen → index.html**, then **Field use → Compare reports**. The Coverage column in the CSV describes the whole guide. The layout status explains limits on individual rows.

### Session limits

The selection expires after 15 minutes or sooner if the Microsoft session ends. **Disconnect** returns to the sample and ends the in-app session. Windows and other applications keep their own sign-ins. **End Microsoft session** in Connect lets you choose another account.

To recheck a connected selection without exporting it, go to **Coverage** > **Source info** > **Check source**. This reads the original selection again. **Source unchanged** means the captured revision still matches, including any attached report layouts. A failure leaves the existing view intact. Reconnect to the same items if the session expired or the source changed, then review any changes. Generation rechecks the source independently.

Fabric definitions describe the saved model. XMLA reads the model exposed by the engine to the signed-in account. Partition, source and expression counts can differ between these routes even for the same saved report. Compare the same route and selection across revisions. Check **Source info** for the read mode and times, and **Coverage** for gaps.

### Compare Fabric and XMLA

To compare the read modes, open a model with **Fabric definition**, then choose **Connect** and open that model with **XMLA model**. The reverse order also works. Keep the same Microsoft session and open the two reads consecutively. You can include report layouts. Go to **Coverage → Source info → Fabric and XMLA** after the second open.

The comparison shows differences first. **Internal model links** counts only links with both endpoints inside the model. These totals exclude report bindings, report-local measures and visuals. The number of differing counts is not a count of changed objects. For example, an extra column can change the object total and the column total. Role coverage is shown separately. It appears only for the same model and workspace IDs in the same active session. Opening another source or disconnecting clears the comparison. The app makes no extra service calls for this table, keeps the two reads separate and builds a guide from the current selection only. Matching counts cannot establish that formulas or security settings agree.

The XMLA route can show **partial** coverage even when the same model's Fabric definition is complete. In particular, the app cannot establish that every role or hidden restriction is visible to the XMLA caller. Check Coverage before interpreting a missing role. No method establishes a person's effective access.

### Why 24 and 28 can both be right

In a live check of one interactive report, both reads included the same 14 report entries by kind. Those were one report, two pages and 11 visuals. **Source info** compares just the model, so look for 10 and 14 model objects there.

- **Fabric definition** showed one Import partition with a Power Query expression. Its 10 model entries plus 14 report entries made 24.
- **XMLA model** showed the engine's five incremental refresh ranges on that table. Four used Import and one used DirectQuery. Its 14 model entries plus the same 14 report entries made 28.
- Every partition contributes a link from its table. Four more partitions explained all four additional links. The model had 2 versus 6 internal links, and the combined catalog had 17 versus 21.
- The three columns and two measures were present in both reads. The DAX formulas and refresh policy source matched in the separate diagnostic. The app compares counts and source categories. It does not certify matching formulas or partition contents.

**Why five counts differ.** The first three are model objects, internal links and partitions. The other two describe query evidence. Fabric exposed three M listings and three source field mappings. XMLA exposed two named M expressions and zero field mappings because the range partitions had no individual M expressions. The table still had its refresh policy. A zero mapping count means this route could not establish a field mapping. It does not establish that the model has no source.

Use **Fabric definition** to document saved Power Query steps and field mappings. Use **XMLA model** to inspect the engine's partition structure. The comparison explains each total only when the remaining counts support it. It reports a policy expansion only for matched tables with an explicit refresh policy and the observed source types. Unspecified storage modes stay unknown. Each guide uses just the current selection. Use the same route on both dates when tracking changes.

In the optional source project, open **test-inputs → Refresh policy → Definition.bim**, then **Engine.bim** separately. Review **Coverage → Table details** and the dictionary for each file. The invented models have one and five partitions. Local files have no shared Microsoft session, so they do not activate the live comparison panel.
