## Shiny App to Code Qualitative ESM data


[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21043127.svg)](https://doi.org/10.5281/zenodo.21043127)


Here we provide a shiny app that can be used by other researchers to
code qualitative ESM data using deductive or inductive coding. The app
shows selected columns from the raw data alongside coding fields for
each concept you add. Depending on the coding activity, these are
`Code_<concept name>` fields for selecting existing codes and/or
`Proposed_<concept name>` fields for proposing new codes. Deductive
coding includes general and depth comment fields, while inductive
coding includes beep and day familiarization notes. Codebooks can
optionally include hierarchical levels, which are displayed in different
colors. The screenshots below illustrate an earlier version of the app.

This app was originally build in 2025 as part of the project “Assessing Daily Life
Activities: Comparing Predefined Categories with the Qualitative
Analysis of Open-Ended Responses in Experience Sampling Methodology
(ESM)” Marie Stadel, Anna M. Langener, Katie Hoemann, Laura Bringmann.

It was further developed in 2026 for the project "Open-Ended Items in 
Experience Sampling Methodology: A Qualitative Approach" Marie Stadel,
Leonie Schorrlepp, Yong Zhang, Jennifer Chen, Eeske van Roekel, & Dominique Maciejewski.


![](Images/Example_app1.jpg)

To facilitate the coding process, a list of codes appears when clicking
on a `Code_<concept name>` field, and matching codes are suggested
interactively while typing. You can select more than one code for each
concept and observation.

<img src="Images/Example_app2.png" width="326" />

## Setup

To use this app, install R and RStudio
(<https://posit.co/download/rstudio-desktop/>), download the repository,
and open `QualitativeCodingApp.Rproj` in RStudio. 

The project uses `renv` to manage its R packages. Before you can run the app for the first time, you first need to install it and install the dependencies recorded in `renv.lock`.

Install `renv` by running

```r
install.packages("renv")
```

Then restore the dependencies by running

```r
renv::restore()
```

Once the packages are installed, open the file `app.R`. On its start screen, the
consolidated app lets you select the data and mode-specific codebook
files for each coding session.

The app runs locally, so no data is shared with third parties.

## Start a coding session

All three coding activities are available from one start screen. Open `app.R` in RStudio, click **Run App**, and make the following selections:

Optionally, use **Load session settings** at the very top to select a JSON settings file from an earlier session. See [Continue coding or reuse settings](#continue-coding-or-reuse-settings).

1. **Coding activity.** Choose **Deductive coding**, **Inductive
   coding: Phase 1**, or **Inductive coding: Phase 2**. This determines
   which codebook and coding fields are shown.
2. **Coder (user).** Enter a name or coder ID. This becomes part of the
   coded-data filename so different coders get separate files.
3. **Data file.** Select the CSV or Excel file containing the ESM data.
4. **Participant.** Choose the column containing participant IDs, then
   choose the participant to code from the IDs found in that column.
   Only that participant's observations are loaded into the coding
   table.
5. **Display columns.** After selecting the data file, choose which of
   its columns should appear in the coding table. The columns normally
   used by the selected coding activity are selected by default.
6. **Concepts to be coded and codebooks.** Enter
   a name for a concept to be coded and click **Add concept to be coded**;
   repeat for as many concepts as needed. Add at least one concept. Deductive coding
   and inductive Phase 2 require one codebook file per concept.
   See [Create a codebook for a concept](#create-a-codebook-for-a-concept)
   for the required format and examples.
   Concept names must be unique; spaces and punctuation are converted
   to dots in saved column names. Inductive Phase 1 uses free-text fields
   and thus does not require codebooks.
7. Click **Start Coding**. The coded CSV and its JSON settings file are
   saved automatically in the same folder as the selected data file.
   If the filename is already taken, the app proposes a numbered name
   (`_1`, `_2`, etc.) and asks for confirmation before creating the new session.

At least one display column must be selected. Coding-entry columns are
always included in the table and are not affected by this selection.

Both the coder and participant ID are required. Leading and trailing
spaces are ignored. Because these values are used in file names, they
cannot contain `< > : " / \ | ? *`.

Use **Change coding activity** above the coding table to return to the
start screen. This reloads the app, so the activity, coder, participant,
and input files can be selected again.

## Prepare the input files

Input files may be stored in any folders and may have any names. CSV
(`.csv`) and Excel (`.xls` or `.xlsx`) files are supported. The app
reports missing required columns before starting the coding table.

The selected data file must contain a participant ID column. If it is
named `Participant_ID`, the app selects it by default; otherwise, the
first data column is selected initially and can be changed. The app
orders the selected data by the chosen participant ID column and `Obs`.

All activities require a selected participant ID column plus `Day`,
`Obs`, and `Time1`. Concepts to be coded do not require matching input columns
or translations; choose the data to show using **Display columns**.

The selected activity determines which codebooks are required:

- **Deductive coding** requires one codebook file per manually added
  concept to be coded.
- **Inductive coding: Phase 1** does not load a codebook.
- **Inductive coding: Phase 2** requires one codebook file per manually
  added concept to be coded, just like deductive coding.

Codebooks must contain a column named `Code`. For all codebooks,
`Level` is optional. Levels are displayed in different colors when supplied.

### Create a codebook for a concept

Create a spreadsheet with a column headed exactly `Code` and enter one
selectable code per row. For example, a codebook for a concept
named **Emotion** could contain:

```csv
Code
Happiness
Sadness
Anger
```

If your codes have a hierarchy, add an optional column headed exactly
`Level`, using `1`, `2`, or `3` to give each level a distinct display
color. For example:

```csv
Code,Level
Positive emotion,1
Happiness,2
Excitement,2
Negative emotion,1
Sadness,2
```

Save the codebook as a comma-separated CSV (`.csv`) or an Excel file
(`.xls` or `.xlsx`). For Excel, put the codebook on the first worksheet,
with the column headers in the first row. On the app's start screen,
choose **Deductive coding** or **Inductive coding: Phase 2**, enter
**Emotion** under **Name of concept to be coded**, and click
**Add concept to be coded**.
Then select your file in the
**Emotion codebook** picker. Create and supply a separate codebook for
each concept you add.

## Files created as the output

The app creates one CSV result file per per coding session in the same folder as the selected data file.

The output file name combines the input file's name, the activity code, the coder, and the participant ID:

``` text
<original_name>_<activity>_<coder>_<participant_id>.csv
```

Activity codes are:

- `DC` – Deductive coding
- `ICP1` – Inductive coding: Phase 1
- `ICP2` – Inductive coding: Phase 2

Every session also creates a JSON settings file that is stored in the same folder as the results CSV. The settings JSON has the the same stem (for example, `observations_DC_Alex_12.json` and `observations_DC_Alex_12.csv`). The JSON settings files contain metadata of the coding session and can be used to reuse the settings of the respective session. Keep these two files together when moving or copying the data associated with a session.

> [!NOTE]
> Both the CSV result file and the JSON settings file are stored in the same location as the selected data file.

Each result file contains the selected participant's ID column, the selected display columns and the coding columns.
New sessions start with empty (`NA`)
coding values. An existing result is never loaded automatically or
overwritten when starting a new session. If either the CSV or its JSON
settings file already exists, the app offers the first available numbered name,
such as `<original_name>_<activity>_<coder>_<participant_id>_1.csv`, for confirmation.

Deductive and inductive Phase 2 results include a `Code_<concept name>`
column for each selected concept. Deductive coding also includes general
and depth comment columns. Inductive Phase 2 keeps the beep and day
familiarization notes and adds a `Proposed_<concept name>` field for each
concept to record proposed new codes. Inductive Phase 1 includes the
same familiarization notes and a free-text `Proposed_<concept name>`
field for each concept, without codebook-based coding fields.

When multiple codes are selected for one concept and observation, they
are saved in a single CSV cell separated by ` ; ` (a semicolon with a
space on each side), for example `Happiness ; Excitement`.

### Continue coding or reuse settings

Select the JSON using **Load session settings** at the top of the start
screen. If its named output CSV exists beside it, choose between:

- **Continue coding.** The output's content hash must match the JSON.
  Select the original source data file, then click **Continue Coding**; its
  content hash is checked too. Existing concepts to be coded and codebooks
  are kept. You may **add concepts to be coded**, supplying new codebooks
  where required. These get empty columns, while all existing codes and
  notes remain intact. Removing or renaming existing concepts, replacing
  their codebooks, or changing other session settings requires a new session.
  The original start time is retained, and the JSON settings file records the
  updated display selection and any added concepts.
- **Edit settings for a new session.** The JSON fills the entire form
  except the data file, which you select yourself. You can change settings,
  remove concepts, and add concepts. Imported codebook fields show
  `[using codes from json settings file]`; **Browse** replaces a codebook
  with a newly selected file. Starting creates a fresh CSV and JSON pair.

If no matching output CSV exists beside the JSON, the settings are loaded
as a template.

Continuation is refused if either the source or output data has changed
since the recorded hashes. Load the settings as a template to start a new
session instead. CSV files without these JSON settings files cannot be resumed;
the previous automatic restart behavior and old-file compatibility have
been removed.

### What the JSON contains

The JSON settings file records its schema and hash format, coding activity, coder,
UTC start time, source filename and SHA-256 hash, output filename and
SHA-256 hash, participant column and ID, display columns, and ordered
concepts to be coded. Each concept that uses a codebook includes the original
codebook filename and its complete tabular content as CSV text.

Hashes cover tabular content in a consistent UTF-8 CSV representation,
including column and row order. They exclude file timestamps, spreadsheet
formatting, and other file metadata. For Excel, the source is the first
worksheet, matching the data the app loads. The output hash is refreshed
on every saved coding change and when display columns or concepts are updated
on continuation.

No source observations, responses, or saved coding values are written
to the JSON. The CSV remains the only output containing participant observations
and coded responses.

## Questions/Problems?

Write an email to langener95\[at\]gmail.comor m.stadel\[at\].tilburguniversity.edu
