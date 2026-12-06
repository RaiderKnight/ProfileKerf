# ProfileKerf — User Manual

**Reference Version: 1.0.0.1**  
**Windows Application — English Guide**

This manual describes the commands and behaviors present in the ProfileKerf project. It is intended for the person preparing cut lists, the operator executing them, and the person handling purchasing. The examples are indicative: dimensions, angles, tolerances, machine capacities, and actual available lengths must always be confirmed against shop drawings and specifications.

> **Important — validation before fabrication.** The result is a layout proposal calculated from the information entered or extracted from the drawing. Verify units, designation, angles, actual profile width, offcuts, machine constraints, and unplaced parts before ordering or cutting. In particular, an imported STEP drawing must be checked in the review window.

## Table of Contents

1. [What ProfileKerf Is Used For](#1-what-profilekerf-is-used-for)
2. [Getting Started and Understanding the Main Window](#2-getting-started-and-understanding-the-main-window)
3. [Preparing a Profile Cut List](#3-preparing-a-profile-cut-list)
4. [Profile Settings](#4-profile-settings)
5. [Entering Lengths and Units](#5-entering-lengths-and-units)
6. [Angles, Orientation, and Shared Cuts](#6-angles-orientation-and-shared-cuts)
7. [Specific Stock Lengths](#7-specific-stock-lengths)
8. [Calculating and Reading the Profile Results](#8-calculating-and-reading-the-profile-results)
9. [Importing and Exporting Profile Data](#9-importing-and-exporting-profile-data)
10. [Importing a STEP Drawing](#10-importing-a-step-drawing)
11. [Previewing, Printing, and Exporting to PDF](#11-previewing-printing-and-exporting-to-pdf)
12. [Part Labels](#12-part-labels)
13. [Sheet / Plate Cutting](#13-sheet--plate-cutting)
14. [Final Report: Weight, Costs, and Statistics](#14-final-report-weight-costs-and-statistics)
15. [Offcut Stock Management](#15-offcut-stock-management)
16. [Project, Preferences, and Data Files](#16-project-preferences-and-data-files)
17. [Language, Colors, and Display](#17-language-colors-and-display)
18. [Keyboard Shortcuts](#18-keyboard-shortcuts)
19. [Troubleshooting](#19-troubleshooting)
20. [Pre-Shop Checklist](#20-pre-shop-checklist)

## 1. What ProfileKerf Is Used For

ProfileKerf is a Windows desktop application that prepares cutting plans for:

- linear bars and profiles (for example angles, beams, channels, tubes, solid bars, and lumber);
- rectangular plates/sheets, arranged by material and thickness.

The application groups identical requirements, accounts for declared stock lengths, kerf width, end trim, and certain part orientations, and then provides a list to print or export. Results can also flag parts that could not be placed.

The calculation optimizes a layout according to the program's rules and options; do not interpret it as a mathematical guarantee that the number of bars or sheets is the absolute minimum. Any displayed error or estimated data must be reviewed.

## 2. Getting Started and Understanding the Main Window

At startup, the application opens in French and metric units, unless a language preference has been saved. From top to bottom, the main window contains:

1. **Menu**: file commands (including **Recent Files**), edit, units, view, calculate, and help. The language menu appears on the right.
2. **Settings**: project number/name, units, default bar length, kerf, end trim, plan options, drawing, comments, labels, and final report.
3. **Action Buttons**: Calculate, Print Preview, and Print.
4. **Parts to Cut**: one row per part definition.
5. **Bar Lengths by Profile**: optional rows for specific stock.
6. **Cut List**: text result after calculation.

The splitters between areas can be dragged with the mouse. If the window is too small, scroll through the content or resize the window. The **+ Add Cut** button copies the material, type, and designation from the last row whenever possible. The new requirement receives a default quantity of 1. The **Duplicate** and **Delete Selection** buttons act on selected rows; select an entire row via its left row header, or select a cell.

You can also paste cells copied from a spreadsheet using **Ctrl+V**. Check the columns after pasting: an unexpected column layout or ambiguous number formats may produce incorrect values.

## 3. Preparing a Profile Cut List

### Recommended Procedure

1. Enter a **Project** or work order number. It is required for saving, printing, and exporting.
2. Choose **Units** before entering or importing dimensions. Values already recognized by the application are converted when the unit changes.
3. Check the **default bar length**, **kerf**, and **end trim**.
4. In **Parts to Cut**, create one row per combination of material, type, designation, length, angles, and mark. Enter the total required quantity.
5. If a profile is in stock in a length or quantity different from the general settings, add it to the specific lengths table.
6. Click **Calculate** or press **F5**.
7. Review warnings and unplaced parts. Visually confirm dimensions and the layout plan, especially for miter cuts and flipped parts.
8. Use **Print Preview** to inspect pages, then print or export the result.
9. Save the project with **File → Save…** (`Ctrl+S`) so you can resume work later.

### "Parts to Cut" Columns

| Column | Usage |
|---|---|
| **Material** | Steel (default value), Aluminum, Stainless, or Wood. Different materials do not share the same bar. |
| **Type** | Choose the appropriate geometric type: square bar, hexagonal bar, flat bar, round bar, angle iron, H beam, I beam, C channel, U channel, pipe/round tube, square tube, rectangular tube, lumber, or other. |
| **Designation** | A designation recognizable by the shop and consistent across rows of the same profile, such as `L50x50x5`, `W150x24`, `IPE200`, or `HSS100x50x4`. Material, type, and designation are used to distinguish stock groups. |
| **Tip-to-Tip Length** | Maximum finished length of the part, measured between the farthest tips, not necessarily between the short faces. |
| **Qty** | Number of identical parts to produce. Enter a positive quantity. |
| **Left Angle / Right Angle** | Cutting angle at each end. An empty cell equals 90° (square cut). Angles must be between 1° and 179°. |
| **Profile Width** | Dimension crossed by the bevel/miter. Essential for calculating miter loss and shared cuts. If left blank, ProfileKerf attempts to deduce it; an automatic value appears in gray and can be overridden. |
| **Mark** | Useful shop identifier, such as `A1` or `Post 3`. It appears alongside cuts and drawings. |

An active row must have a type, designation, length greater than zero, and positive quantity. A completely blank row is ignored.

### Strict Value Validation

ProfileKerf rejects questionable values rather than silently correcting them: a result that looks valid but relies on misread data would be hazardous on the shop floor. The error message indicates the row, column, value read, and allowed range, and selects the first offending cell.

| Field | Rule |
|---|---|
| **Qty** | Integer from 1 to 100,000. A decimal quantity (e.g., `2.5`) is rejected; it is not rounded. |
| **Angles** | From 1° to 179°. Empty or `90` = square cut. Unreadable text is rejected; it is not interpreted as 90°. |
| **Length** | Number greater than 0, in the chosen unit. |
| **Profile Width** | 0 or greater; empty = width deduced from profile. |
| **Type, Designation** | Required. |

The same checks apply to the review window of a STEP or CSV import (see sections 9 and 10).

### Add, Duplicate, Delete

- **+ Add Cut** creates a new row and places the cursor in the length cell.
- **Duplicate** copies selected rows, including material and profile details. Adjust length, angles, mark, and quantity afterward as needed.
- **Delete Selection** removes selected rows. Multiple rows can be selected using `Ctrl` or `Shift`.
- The **Edit** menu also provides add, duplicate (`Ctrl+D`), and delete.

## 4. Profile Settings

General settings apply to profile calculations.

### Project

The entered name is printed on the list and identifies the job. It is required for saving, printing, or exporting. It is not required to run an on-screen calculation.

### Default Bar Length

This is the length used for profiles without a specific stock row. The initial value is **6000 mm**. In imperial, enter e.g. `20'`. The length must be positive.

The actual usable length is reduced by the end trim at each end:

`usable length = bar length − 2 × end trim`

A part that does not fit within the usable length cannot be placed on that bar.

### Kerf

Initial value: **3 mm**. This is the material removed by the blade at each cut. If the cutting process removes no material, enter `0`. The calculation accounts for increased loss when miter geometry requires it, as well as savings from detected shared cuts.

The kerf must be zero or positive. Use a value matching the blade and process actually used.

### End Trim

Initial value: **0**. This length is removed from each end of each bar to eliminate damaged, irregular, or unusable ends. It therefore reduces the available length twice. Do not enter blade kerf loss here: that belongs in the "Kerf" field.

### Print and Plan Options

- **Allow flipping also for angle irons / channels**: allows additional orientations for non-symmetrical profiles (angle irons, C/U channels, and "Other" types). Only check this option if flipping is acceptable for the part, material, finish, and work method. Symmetrical profiles can be flipped without this option.
- **Detailed plan (layout positions)**: adds "from … to …" positions measured from the left end of the bar, along with indicators for shared cuts, flipping, or end reversal.
- **Draw each bar when printing**: includes a bar diagram in preview and printouts. Length is drawn to scale; profile cross-section is visually exaggerated. Written angles govern, not the apparent slope in the drawing.
- **Comment lines per cut**: reserves 0 to 3 lines where the operator can note progress. Setting 0 removes these boxes.
- **Print labels**: enables separate preview and printing of part labels according to the selected format. See [Part Labels](#12-part-labels).
- **Final report (weight, costs, statistics)**: appends an administrative report at the end of the printed list. Prices and weights are configured via **Prices and Weights…**. See [Final Report](#14-final-report-weight-costs-and-statistics).

## 5. Entering Lengths and Units

Lengths are stored internally in millimeters; changing units modifies display and expected input without successive rounded conversions of known values.

### Metric

Enter millimeters, for example `840`, `840.5` (or `840,5`), or `840 mm`. Both comma and dot decimals are accepted. The `mm` suffix is optional.

### Imperial

Without a symbol, a number is interpreted as inches. Accepted examples:

- `42 1/2`;
- `42-1/2`;
- `42.5`;
- `1/2`;
- `3' 6 1/2"`;
- `3'-6 1/2"`;
- `6'`.

Imperial lengths are displayed rounded to the nearest sixteenth of an inch. For plates, imperial dimensions are also displayed to the sixteenth. A value entered differently may therefore appear in equivalent fractional form.

Use the **Units** menu or the **Units** dropdown in settings. Cells that cannot be parsed as lengths remain unchanged when switching units: correct them before calculating. Quantities, angles, and designations are not treated as convertible dimensions.

## 6. Angles, Orientation, and Shared Cuts

### Angle Convention

Angles are measured on the reference face of the profile, between the bar axis and the cut line. A value of **90°** represents a square cut. Length remains a **tip-to-tip** measurement.

- `90° / 90°`: two square cuts.
- `45° / 45°`: opposite-direction bevel ends, yielding a trapezoidal part.
- `45° / 135°`: same-direction bevel ends, yielding a parallelogram.

Angle fields may be left blank for a square cut. Always verify the convention used on shop drawings; displayed angles are not a universal machine setup instruction for all saws.

### Shared Cuts

When the angles of two adjacent parts are complementary under the application's convention (their sum equals 180°, e.g., `45°` and `135°`), a single cut line can separate both parts. The detailed plan identifies this situation with `*`. The savings depend on the actual width crossed by the bevel and the kerf.

### Flipped Part or Reversed Ends

The detailed plan may mark:

- **R**: part placed in flipped orientation; if a bar contains both normal and flipped parts, the list splits their execution into two steps. The operator must flip the bar or adjust the cut direction as indicated.
- **I**: ends reversed relative to initial entry.

Flipped parts may appear in light red in the drawing. Confirm that this orientation does not affect visible faces, finish direction, grain, holes, or any drawing requirement.

### Profile Width and Catalog

Width affects bevel and shared-cut calculations. The value is obtained in this order:

1. value explicitly entered in the grid;
2. matching entry in `profils.csv`;
3. estimation from the designation, when the type and naming format allow it.

An estimate derived from a beam designation may be nominal. Check the supplier datasheet and replace the grayed-out value with the relevant dimension if necessary. To edit `profils.csv`, use one line per designation formatted as `Designation;Width in mm`. Lines starting with `#` are comments. The file must remain next to the executable; restart the application after editing.

## 7. Specific Stock Lengths

The **Bar Lengths by Profile** table is optional. It specifies one or more specific bar lengths by material, type, and designation.

| Column | Function |
|---|---|
| Material, Type, Designation | Exactly identify the profile group concerned. Use the same values as in the parts grid. |
| Bar Length | Length of each variant actually in stock or orderable. |
| Available Qty | Number of bars available. A blank cell means **unlimited** (e.g., an orderable length); `0` means no bars of this variant are available. |

Add one row per length. Finite stock bars are used before unlimited bars to be ordered. Profiles with no entry in this table use the default length. If all lengths are limited and insufficient, some parts may remain unplaced: the result must be treated as incomplete.

Do not enter the required quantity of parts to cut in this table: this table describes bar supply, not part demand.

## 8. Calculating and Reading the Profile Results

Click **Calculate** or press **F5**. Grid edits are validated before calculation. The result appears in **Cut List**; Preview and Print buttons also re-run the calculation before generating output.

### List Organization

- Profiles are grouped by material, type, designation, and bar length.
- Each header indicates the number of bars in that family and their length. A note identifies bars taken from stock where applicable.
- Each bar has a number, an estimated offcut, and a **[ ] cut** checkbox for paper tracking.
- Similar parts are grouped into cut lines with quantity, length, both angles, and associated marks.
- The final summary separates items to order from bars to pull from stock, where applicable.
- Total offcut includes calculated effects of kerf and end trim; it does not replace an actual measurement of leftover material after fabrication.

### Messages and Incomplete Results

Messages starting with `!!` and shown in red indicate an error or an unplaced part. Common causes are a part longer than the usable bar length, insufficient stock quantity, or unparseable data. Fix the source, then recalculate.

A list containing errors is not a complete list: do not infer total bars to order until errors are resolved. Notes regarding offcut stock may specify which offcuts to pull.

### Comparing Bar Lengths to Order

**Calculate → Compare Bar Lengths…** helps choose which stock size to order from the supplier. The calculation is re-run across multiple bar lengths assuming unlimited new bars. Stock entered in "Bar Lengths by Profile" and offcut stock are **not** used here; kerf, end trim, and allowed flipping remain as configured in settings.

1. Enter the lengths to compare in the top box, separated by `;` (maximum 12; beyond that, input is rejected rather than truncated). The default list starts with the default bar length followed by common sizes: 3000, 6000, 7500, 9000, and 12000 mm, or 10', 12', 16', 20', 24', and 40' in imperial.
2. Click **Compare**. Calculation runs in the background with progress; previous results are cleared meanwhile. Closing the window stops the calculation.
3. Read the **top table**: one row per length, showing bars to order, ordered material, expected waste/offcut (length and percentage), and largest offcut. The **green** row orders the least material (tie-breaker: fewest bars). A **red** row is impossible: at least one profile does not fit in that bar; it is excluded from the verdict.
4. The **verdict** gives the best single length and indicates whether choosing different lengths per profile would save material.
5. The **bottom table** details each profile: "N bar(s) · X% waste" for each length, with the best in green.
6. **Copy Tables** copies both tables to the clipboard (for pasting into Excel). **Use This Default Length** transfers the selected row's length into settings and recalculates.

Comparison is based on ordered material and waste, not pricing: a supplier who bills per bar or charges a premium on certain lengths may change the best choice. Lengths not stocked by your supplier should not be selected.

### Detailed Plan and Drawing

The detailed plan provides sequence and layout positions relative to the start of the bar. `*` marks a shared cut, `R` a flipped part, and `I` reversed ends. The drawing helps locate parts and offcuts; it does not constitute a standalone dimensioned fabrication drawing.

## 9. Importing and Exporting Profile Data

### CSV Import of Parts

In **File → Import CSV File…**, select a `.csv` or `.txt` file. A **review window** opens before anything is added (see below). Accepted parts are **appended** to existing rows; they do not replace them.

Headerless format, one part per line, separated by semicolons (tabs are also accepted):

```text
Type;Designation;Length;Quantity;Left Angle;Right Angle;Width;Mark;Material
Fer angle;L50x50x5;1250;6;45;45;;A1;Acier
H beam;W150x24;3400;4;;;;P1;Acier
```

- Length and width are in the unit currently selected in ProfileKerf.
- The first four columns are required: type, designation, length, and quantity.
- Missing angles default to 90°; provided angles must be from 1° to 179°.
- Missing width is deduced if possible; a provided value must be zero or positive.
- Mark and material are optional; missing material defaults to Steel (`Acier`).
- A header row is ignored if it cannot be parsed as a valid part. Blank lines and lines starting with `#` are ignored.
- A file saved by French/Windows Excel (Windows ANSI encoding) is read properly; a note indicates this.

**CSV Review Window.** Each line from the file is displayed with its original line number, values, and a note. Values rejected by strict validation (section 3) are highlighted in red. You can edit them directly, uncheck **Add** to exclude a line, and then click **Add to List**. The bottom counter shows how many rows will be added and how many still need fixing. **Cancel** adds nothing. No line is silently dropped.

### CSV Export of Results

In **File → Export to CSV…**, the application recalculates the list and saves placement details. Exported dimensions are numeric values in millimeters regardless of display units. The file includes material, profile, bar number, sequence, length, angles, start/end positions, mark, flip, reversal, and offcut.

The export represents the result calculated at that moment; if you modify inputs, export again. Text fields such as marks containing the CSV delimiter should be verified in your spreadsheet software.

### Load Sample

**Help → Load Sample** replaces current rows after confirming loss of unsaved changes. It is a way to explore angles, marks, varying lengths, and specific stock. Save your actual work first if you need to keep it.

## 10. Importing a STEP Drawing

**File → Import STEP Drawing…** reads a `.step` or `.stp` file, extracts recognized profiles, and opens a review window before modifying the list.

### Steps

1. Choose the STEP file.
2. Wait for analysis to complete; a large assembly may take several seconds.
3. In the review window, verify **Add**, material, type, designation, length, quantity, angles, width, and note.
4. Uncheck parts to exclude and fix names or values that do not match requirements.
5. Click **Add to List**. Validated rows are appended to existing cuts; they do not replace the current list.
6. Recalculate, then validate the report and layouts before fabrication.

### What the Importer Deduces

The program analyzes solids in the file, uses their longest direction as the profile axis, inspects end faces to estimate angles, and uses assembly occurrences for quantities. Type and designation may be suggested from part names. Default material is Steel in the review window; change it if necessary.

Import requires recognized STEP solids. A file containing only surfaces or meshes may yield no profiles. Generic names may fail to identify the cross-section. Notes flag ignored or uncertain shapes. Geometric import is an input aid, not a drawing certification: verify angles, dimensions, quantities, and orientation in the review window and against the original drawing.

## 11. Previewing, Printing, and Exporting to PDF

### Preview and Paper Printing

- **Print Preview** opens the list preview. Check order, legibility, pages, drawings, and comment boxes.
- **Print** (`Ctrl+P`) opens the Windows print dialog. Select the printer and settings, then confirm.
- In the main window, printing may subsequently offer separate label printing if that option is enabled.

These commands are also under **File**. They require a project number and re-run the calculation: displayed messages and data must be reviewed before official printing.

### Profile PDF Export

Use **File → Export to PDF…**. After calculation and choosing a filename, the PDF is generated and a message confirms its location or reports an error.

The PDF is **vector-based** and uses the same layout as preview and print: cut lines, bar drawings (if enabled), comment boxes, colors, and final report. Text remains true text: it can be selected, copied, and searched, and the file remains lightweight even for large projects. Fonts are standard PDF fonts (Courier and Helvetica); characters outside the Latin-1 character set are replaced with `?`. The project name is stored in the document properties. The PDF must not be confused with a CAD file or machining blueprint.

### Plate Cutting

The plate window has its own **Preview**, **Print**, and **Export to PDF…** commands. Plate PDF export is also vector-based (selectable text, crisp drawings, not page bitmaps) and includes the report and sheet layouts. There is no CSV export command for plate results in this window; CSV import of plate parts is available.

Screen colors may reproduce differently on a printer or in PDF. Black-and-white printing converts colors to grayscale. Verify text and annotation legibility in the preview.

## 12. Part Labels

The **Print labels (mark for each part)** checkbox is located in Settings and in the Plate window. Check it to reveal the format dropdown and the **Format and Content…** button. After printing the cut list, the program offers preview and printing of one label per part in the cut sequence of the result.

### Choosing Paper

The list includes:

- Avery-style sheets: 5160 (30 per page), 5161, 5162, 5163 (10 per page), 5164, 5167 (80 per page, 1/2 × 1 3/4 in), and 5195;
- A4 Avery-style sheets: L7160, L7163, and L7165;
- roll printers: 4 × 2 in, 4 × 6 in (shipping), 3 × 2 in, and 2 1/4 × 1 1/4 in.

Each format displays its details (count per page, Letter or A4 paper, dimensions in inches and millimeters). Format choice and checkbox state are saved in user preferences, not in the project file.

### Format and Content…

This window displays a **live preview that updates with every change**. It has two tabs.

**Paper Format**

- The format list, with details of the selected format.
- **New Format…** creates a custom format: columns and rows count, label dimensions, margins, and pitch/spacing, in inches or millimeters. **Copy / Edit…** starts from an existing format; **Delete** removes a custom format. Built-in formats are never altered. An inconsistent format (e.g., labels overflowing the page) is rejected with an explanation.
- Tip: print a test page on plain paper first and hold it against the label sheet in front of a window.
- Custom formats are saved in `etiquettes-formats.txt`. If saving fails, a message warns you: the format remains usable during the session, but will be lost upon closing.

**Content and Text Size**

- Lines printed on the label: project name, part mark, length and angles (profiles) or dimensions (plates), material and profile (or thickness), origin (bar or sheet), sequence number among identical parts ("2 of 6"). A label must retain at least one line.
- Text size (50 to 200%) and mark size (50 to 300%).
- Layout: left-aligned or centered text, border around label.
- **Reset Defaults** restores all default settings.
- For offcut labels: code choice (None, QR Code, Barcode), see section 15.

Selected content is saved in `etiquettes-contenu.txt`; it applies to both part and offcut labels. Overflowing text is scaled down to fit inside the label.

### Printing

Previewing or printing labels occurs separately from the cut list document. Before printing, confirm the selected format, actual label stock, feed orientation, and printer.

## 13. Sheet / Plate Cutting

Open **Calculate → Plate Cutting…** or press **Ctrl+L**. This window prepares layouts of rectangular parts on sheets/plates. Calculations are separate from linear profiles, but plate data is stored inside the same `.coupes` project file.

### Plate Settings

- **Project**: carried over from the main window; project number changes stay synchronized.
- **Shear, max cutting width**: choose a preset capacity (4, 5, 6, 8, 10, or 12 ft) or enter a value. A unitless number up to 24 is interpreted in feet; larger numbers follow the active unit or explicit unit suffix.
- **Default sheet size (width × length)**: common sizes provided, or custom input. Two unitless numbers up to 20, such as `4 x 8`, are read in feet. Dimensions like `48 x 96` in imperial or `1220 x 2440` in metric follow the active unit. Explicit feet (`4 ft`, `4'`) are accepted.
- **Kerf, metal**: material loss for metal cutting; default is zero for shearing. Enter a non-negative value in the current unit if your process removes material.
- **Kerf, wood**: default 3.2 mm; used for wood parts.
- **Shear limits (metal)**: enables maximum backgauge depth and smallest shearable part fields. Leave a limit at zero or blank if no such constraint applies. These limits do not apply to wood.
- **Rotation allowed** in the parts grid: uncheck to respect grain direction, surface finish, or fixed orientation.

Preset sizes include several metal and wood sizes, including 4 × 8 ft. Metric dimensions displayed for wood may be rounded relative to nominal foot sizes. Verify your actual sheet dimensions before calculating.

### Parts to Cut Grid

Each row describes a rectangular part:

| Column | Usage |
|---|---|
| Material | Steel, Aluminum, Stainless, or Wood. |
| Thickness | Free text, such as `3 mm`, `1/8`, `16 ga`, or `19 mm`. Parts of different materials or thicknesses are separated. Keep naming consistent with available sheets. |
| Width / Length | Positive dimensions of the part, in the chosen unit. |
| Qty | Strictly positive integer. |
| Rotation Allowed | Indicates whether width/length orientation can be swapped. Disable if orientation must be preserved. |
| Mark | Identifier carried into layouts, reports, and labels. |

**+ Add Part** copies material and thickness from the current part if possible. **Duplicate** copies selected rows. Parts imported from CSV are appended to the existing list.

### Available Sheets

The **Sheets by Material and Thickness** table allows entering sizes actually in stock or available to order. Each row must specify material, thickness, width, and length. A blank quantity means unlimited (to order); a numeric quantity represents available stock. Enter multiple rows to offer different sheet sizes.

The size selector at the bottom of the table allows clicking **Add This Size**. Material and thickness are copied from the selected part; choosing a wood sheet size selects Wood as the material. Sheets of a different material or thickness are never pooled together.

### CSV Import of Plate Parts

In **File → Import CSV File…** inside the plate window, select a `.csv` or `.txt` file. Semicolon, tab, or comma delimiters are recognized. With a header row, column order may vary; Width and Length headers must be identifiable.

Headerless format:

```text
Width;Length;Quantity;Thickness;Material;Mark;Rotation
300;600;6;3 mm;Acier;A1;oui
400;1200;3;19 mm;Bois;C2;non
```

Width and length are required and positive. Blank quantity defaults to 1. Blank material defaults to Steel (`Acier`). Blank/`yes`/`oui` rotation allows rotation; use `no`/`non` to forbid it. Recognized headers include `Width`, `Length`, `Qty`, `Thickness`, `Material`, `Mark`, and `Rotation`, as well as their French equivalents. Errors are reported after import.

### Reading Plate Calculation Results

Click **Calculate** or press **F5**. Results are organized into lists of compatible part groups. The list selector switches material/thickness; **◀ / ▶** arrows step through the summary and individual layouts. When there are no errors or notes, the application may display the first layout directly.

- The summary shows layout/sheet counts and helpful notes.
- The drawing shows the calculated layout; red numbers correspond to the drop-off order of sheared parts.
- **BACKGAUGE (`BUTÉE`)** indicates a stop setting to interpret alongside your shear and the diagram orientation.
- The calculation flags incompatible constraints or parts that do not fit; inspect the summary of each list.
- The layout is a cutting proposal, not a guarantee of the theoretical optimal nesting.

**Preview** displays pages for printing. **Print** opens the Windows print dialog. **Export to PDF…** creates a PDF. Plate settings, parts, and sheets are saved with the main project; use **File → Save Project…** in the plate window or save from the main window.

## 14. Final Report: Weight, Costs, and Statistics

In the main or plate window, check **Final report (weight, costs, statistics) on last page**, then click **Prices and Weights…**. This option is shared between profiles and plates. Price and density data are application-wide preferences shared across projects; they are not stored inside `.coupes` project files.

### "By Material" Settings

- **Density**: material density, in kg/m³ (metric) or lb/ft³ (imperial).
- **Price**: cost per kg or per lb depending on displayed unit. Leave blank if no weight-based pricing should be applied.

Standard densities are pre-filled for Steel, Aluminum, Stainless, and Wood; wood density is approximate and varies by species and moisture content. Estimates should be replaced or confirmed with supplier figures when accuracy is required.

### Settings per Calculated Item

After calculating, **Items in Calculated List** displays the profiles or plate sizes used:

- **Weight**: weight per bar length or per sheet area (in imperial, weight per foot or square foot). A value entered for a profile or thickness is reused across its length/size variants.
- **Weight Source**: "entered", "estimated", or "to enter". Clearing an entered value reverts to the available estimate.
- **Price**: item-specific price. Blank means no item-specific price is set; the application then tries the shared profile price, followed by the material's weight-based price.
- **Price Per**: by weight, by length/area, or per bar/sheet. A per-piece price overrides shared rates.

Unreadable values or non-positive weights are rejected. Click **Save** to keep changes, or **Cancel** to discard edits made in this window. Amounts are before tax.

The printed report distinguishes **Summary to Order** and, where applicable, items **To Pull from Stock**. It shows weights, costs where determinable, and utilization/waste statistics. "Incomplete" or "weight to enter" means data is missing; do not treat a partial total as a complete estimate. The cost report does not alter the cutting layout.

## 15. Offcut Stock Management

Offcut stock is shared across projects and stored separately from `.coupes` files. Commands are located under **Calculate**:

- **Offcut Stock…** views or edits the inventory list and retention thresholds.
- **Update Offcut Stock…** calculates offcuts resulting from the cut plan and offers to record them after shop execution, then print their labels.

### Using Offcuts in a Calculation

**Use offcuts in stock during calculations** is enabled by default. Available offcuts matching material and profile (or matching material/thickness and dimensions for plates) are prioritized. An offcut originating from a given project cannot be reused by that same project as newly added stock.

Reports indicate which offcuts to pull when used by the calculation. An offcut is not a prime full-length bar/sheet: verify its condition, actual length or dimensions, and any needed end trim before using it.

### Updating After Shop Execution

After physically cutting the list:

1. reopen the project and recalculate if needed;
2. select **Calculate → Update Offcut Stock…**;
3. verify consumed offcuts (they will be marked as used);
4. among proposed new offcuts, uncheck any that should be scrapped;
5. confirm **Update**.

The window warns if the list is incomplete. Do not update stock from an incomplete or unexecuted calculation: inventory reflects the real shop floor. If an update is repeated for the same project, the window warns that the previous update will be overwritten.

### Offcut Codes and Labels (QR or Barcode)

When saved to stock, each offcut receives a **short code**: `CH-0001`, `CH-0002`… It is shown in the read-only **Code** column of the stock window. Numbers are never reused, even after an offcut is deleted: an old label will therefore never refer to a different offcut. Offcuts created prior to this feature receive codes upon first save. If a project is recalculated and an offcut remains identical, it **keeps its code**: an already affixed label remains valid.

**Printing Labels**

- After **Update Offcut Stock…**, the program offers to print labels for **new** offcuts (offcuts keeping an existing code are not re-queued).
- In **Offcut Stock…**, select rows (click the row header) then click **Labels for Selection…**. Stock is saved first so new rows receive their codes.
- The print window lets you choose the **paper format** (saved separately from part labels, often a roll printer), open **Format and Content…**, view **preview**, and print.
- Each label shows the code, length or dimensions, profile (or thickness), material, origin project, and date added. The code is printed as a **QR code** (to the right of text) or **Code 128 barcode** (below text); configure this in **Format and Content…**, under **Offcut Label Code** (None, QR Code, Barcode).

The QR code or barcode encodes only the short code: all other details live in the stock database. Always test-scan a printed label with your scanner before printing a large batch, especially on very small label sizes.

**Finding an Offcut and Returning It to Stock**

In **Offcut Stock…**, the **Scan or Type a Code** box accepts a barcode scanner (which types the code followed by Enter) or keyboard input: `CH-0012`, `ch-0012`, or simply `12`. The offcut is selected in the grid and its status is shown below the field. If marked **Used by** a project, the program offers to **return it to stock**: accepting clears the tag; click **Save** to confirm. An unknown code is flagged.

### Editing Inventory

The stock window allows adding, editing, or deleting rows. A row describes either a bar (material, profile, designation, length) or a plate/sheet offcut (material, thickness, width, length). Each row's code is system-assigned and non-editable. **Origin Project** records provenance; **Used By** indicates it is reserved/consumed. Clearing "Used By" makes an offcut available again. Buttons allow deleting selected rows or used offcuts.

Thresholds set minimum dimensions worth keeping: by default, a bar must be at least 609.6 mm (24 in) and a plate at least 304.8 × 304.8 mm (12 × 12 in). Adjust these to match shop policy. Inventory is saved in the Windows user profile; ProfileKerf reports read/write errors rather than treating a failed edit as saved.

## 16. Project, Preferences, and Data Files

### `.coupes` Project File

**File → Save…** (`Ctrl+S`) saves a working copy. **File → Open…** (`Ctrl+O`) reloads a project. Saved data includes cutting parameters, parts, specific lengths, units, and Plate window contents.

The selected unit is restored upon opening. Dimensions are preserved accurately across display unit switches. Projects can also be opened as JSON `.json` files via the file dialog filter.

**File → New** (`Ctrl+N`) clears cutting data and resets general parameters. If unsaved changes exist, ProfileKerf asks whether to save, discard, or cancel. The same prompt appears when closing the application. Choose **Cancel** to stay in the current project without replacing or closing it.

### Recent Files

**File → Recent Files** lists the last 10 opened or saved projects; clicking opens the project, and hovering displays the full path. **Clear List** empties it. If a listed file has been moved or deleted, the program notifies you and removes it from the list.

### Backup Copy (Auto-Save)

Every minute, if work has changed since the last backup, ProfileKerf writes a **backup copy** to `recuperation.coupes` (user folder). It never overwrites your project file: it is a separate recovery copy. It is deleted as soon as you save or exit normally.

If the program closed unexpectedly (crash, power outage), it detects this on next startup and offers to **restore** the work, showing the project name and backup timestamp. Answering **Yes** reloads the work as **unsaved**: save it with **Ctrl+S**. Answering **No** deletes the backup. Writes go to a temporary file first and are then swapped into place so a power cut cannot leave a truncated file.

### Data Stored Outside the Project File

The following items are standalone preferences or files:

- language choice, color settings, and label format/activation: user preferences (`etiquettes.txt` for parts, `etiquettes-chutes.txt` for offcuts, `etiquettes-contenu.txt` for content, `etiquettes-formats.txt` for custom formats);
- recent files list (`recents.json`) and recovery backup (`recuperation.coupes`);
- weights, densities, and prices for the final report: `couts.json` in ProfileKerf's user folder;
- offcut inventory: `chutes.json` in ProfileKerf's user folder;
- profile width catalog: `profils.csv`, located alongside the executable.

On Windows, user cost and offcut data are normally stored under `%APPDATA%\ProfileKerf`. They are not automatically bundled when sending a project file to another workstation. Back up these files if your costs or inventory carry operational value. Do not edit them while the application is writing to them.

### Unsaved Work and Samples

CSV and STEP imports append rows to the current table; the profile sample replaces content after confirmation. Changes made in the Plate window are saved alongside the main project when saved. Save regularly, especially before loading a sample, creating a new project, or exiting.

## 17. Language, Colors, and Display

### Language

The right-hand menu lets you switch between **Français** and **English**. The selection is remembered for future sessions. User-entered data values and designations are not translated. If saving the preference fails, the application warns that the choice will only persist for the current session.

### Colors

**View → Colors…** lets you pick a base theme (Light, Dark, or High Contrast) and customize Application, Menu, Tables, Buttons, and List/Print categories. **Apply** previews changes without closing; **OK** keeps them; **Cancel** discards changes made in the dialog. **Default** and **Reset All to Default** restore original colors. Low-contrast warnings help identify hard-to-read combinations.

Screen, printer, and PDF colors may differ. Always inspect the document in Print Preview, especially after customizing a theme.

## 18. Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+N` | New profile project |
| `Ctrl+O` | Open project |
| `Ctrl+S` | Save project |
| `Ctrl+P` | Print current list |
| `F5` | Calculate profile cut list or plate layout (depending on active window) |
| `Ctrl+L` | Open Plate Cutting window |
| `Ctrl+D` | Duplicate selected rows (profiles or plate parts) |
| `F1` | Open built-in manual; from the Plate window, opens directly to the Plate chapter |
| `Alt+F4` | Close window or exit application |
| `Alt` + underlined letter | Open a menu or trigger a command where a mnemonic letter is underlined |
| `Ctrl+V` | Paste copied cells into a compatible grid |
| `Tab` | Move to the next cell when editing a grid |

Available commands depend on the active window: the Plate window has its own import, print, and PDF menus.

## 19. Troubleshooting

### "Enter project number…"

Enter a name or number in the Project field before saving, printing, or exporting.

### "Add at least one part to cut"

The grid contains no valid parts. Add a part with type, designation, positive length, and positive quantity, then recalculate.

### Invalid Data or Incomplete Row

Check the indicated cells: type, designation, length unit/format, quantity, and angles. For stock quantity, leave blank if unlimited; otherwise enter zero or a positive integer. Blank profile angles equal 90°.

### Part Exceeds Usable Length

Check part length, bar length, and unit. Account for two end trims if trimming both ends. Add a suitable stock length or correct erroneous input data.

### Parts Remain Unplaced

Verify that an available or unlimited stock row exists for the same material, type, and designation. Zero quantity means no stock. Also verify that parts fit within usable length and that limited bar counts are sufficient.

### Miter Loss or Bevel Cuts Look Wrong

Check kerf, end trim, angles, and profile width. A grayed-out width was auto-deduced; verify it, especially for beams or unusual designations, and enter the exact width if needed.

### Bar Count Seems High

Confirm settings, repeated profile identifiers, and specific stock lengths. Check whether usable offcuts exist and are enabled. Enable flipping for asymmetric profiles only if the shop can actually perform it. Parts sharing a cut must have compatible angles and accurate width.

### CSV Import Adds No Rows

Check delimiter, column order, active unit, type/designation, and numeric values. For a profile CSV, include at least Type, Designation, Length, and Quantity. In the review window, rejected values appear in red with a note: fix them or uncheck the row. For plates, Width and Length are mandatory. The import message displays row errors and expected format.

### "Quantity: is not an integer" or "Angle rejected"

Strict validation rejects decimal quantities and unreadable or out-of-range angles outside 1°–179° (section 3). Correct the highlighted cell, which is selected automatically.

### Program Closed Unexpectedly

On next launch, accept the recovery prompt, then save your work (section 16, Backup Copy).

### Offcut Label Will Not Scan

Verify that **Offcut Label Code** is not set to "None" and that label size is large enough: a QR code on a tiny label requires a high-resolution printer. Try a Code 128 barcode on a wide, short label, or use a larger label size. If necessary, type the code (`CH-0012`) into the stock search box.

### Compare Lengths: "Impossible" or "Too Many Lengths"

A red length is too short for at least one profile (part longer than bar). Remove it or pick a longer bar. Comparison accepts up to 12 lengths.

### STEP Drawing Finds No Profiles

Verify that the file contains STEP solids (not just surfaces or meshes). Generic part names may also prevent section inference. Check notes, the review window, and the originating CAD software.

### Plate Layout Ignores Material Grain / Direction

Uncheck **Rotation Allowed** for the affected parts, verify width/length dimensions, and recalculate. Also confirm that shear width, backgauge, minimum part size, and kerf match real machine capabilities.

### Unknown or Incomplete Weights / Costs

In **Prices and Weights…**, verify densities, estimated/entered unit weights, and rates. An unrecognized designation or unparseable thickness may prevent estimation. Replace estimates with supplier data when a purchasing report must be exact.

### Unreadable Colors

Load the Light or High Contrast theme, click **Reset All to Default**, or adjust background and text colors individually. Check Print Preview.

### Cannot Read or Save Offcut Stock

The application displays the file path and error when it cannot open inventory. Check user folder permissions and disk space. Do not manually overwrite the inventory file with a blank file if you need to preserve stock; make a backup copy before attempting repairs.

## 20. Pre-Shop Checklist

Before releasing a cut list to the shop floor, verify at minimum:

- [ ] correct project number/name;
- [ ] selected units and imported values interpreted accurately;
- [ ] material, type, and designation match drawings and inventory;
- [ ] tip-to-tip length and quantity verified;
- [ ] angles, reference face, orientation, and profile width verified;
- [ ] bar length, specific stock lengths, kerf, and end trim are realistic;
- [ ] flipped or reversed parts are acceptable and execution steps are understood;
- [ ] all red errors resolved and no unexplained missing parts;
- [ ] offcuts to pull identified, labeled (scannable code), and inventory updated only after physical cutting;
- [ ] bar length to order selected (use length comparison if multiple sizes are available);
- [ ] plate layout, rotation, shear limits, and backgauges verified;
- [ ] print preview and printed documents are legible;
- [ ] project saved to a known location.

---

**End of manual.** For any shop-specific question, always cross-check results against approved drawings, material datasheets, and equipment safety rules.
