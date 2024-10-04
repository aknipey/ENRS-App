# ENRS-App

A web app I built as a contractor for ENRS. It takes the lab results from a site investigation and builds the exceedance tables for the report: every sample against the chosen soil or water guidelines, written to a formatted Excel file.

## What it does

- Imports the lab's chemistry and sample files (CSV).
- Lets you pick screening criteria from NEPM 2013, ANZECC, ANZG, ADWG, CRC CARE, PFAS, NSW and Defence guidelines.
- Exports the samples, results and criteria as styled Excel tables, laid out like ENRS's soil table template.

Built with React, TypeScript, MUI, Jotai, Papa Parse and ExcelJS.

## Running it

```bash
npm install
npm start
```

Then open http://localhost:3000.

## Example

The [example](example) folder has a made-up sample file and chemistry file in the ESDAT format the lab sends.

1. Open the app and tick the quick-select tables you need (here "A Res (S)").

   ![App on start](docs/screenshots/1-open.jpg)

2. Drop in the SAMPLE CSV.

   ![Sample file selected](docs/screenshots/2-sample-file.jpg)

3. Drop in the CHEMISTRY CSV. Download Results turns green.

   ![Chemistry file selected](docs/screenshots/3-chemistry-file.jpg)

4. Click Download Results. You get one sheet per quick-select table, plus a "Custom" sheet for standards picked below them. The criteria are across the top, followed by the lab LOR, the units and a row for each sample.

   ![Result sheet](docs/screenshots/4-result.jpg)

   Results below the LOR are plain, detections are bold, and results over a criterion are shaded in that criterion's colour (lead 450, arsenic 120 and benzo(a)pyrene 1.2 here).

   ![Result rows](docs/screenshots/5-result-rows.png)

## Updating the guidelines

Edit the standards as needed in src/Standards.
If you add new standards as opposed to editing old ones, you must also update the src/Standards/standardsStructure.tsx to include
the new standards. Do not change the order of the old standards, as selected standards are stored as a path of indices into that structure.

Guideline values were collected with [ESDAT_Scraper](https://github.com/aknipey/ESDAT_Scraper).
