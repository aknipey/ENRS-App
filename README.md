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

## Updating the guidelines

Edit the standards as needed in src/Standards.
If you add new standards as opposed to editing old ones, you must also update the src/Standards/standardsStructure.tsx to include
the new standards. Do not change the order of the old standards, as selected standards are stored as a path of indices into that structure.

Guideline values were collected with [ESDAT_Scraper](https://github.com/aknipey/ESDAT_Scraper).
