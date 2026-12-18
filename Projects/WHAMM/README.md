# WHAMM: Waste Hazard Automated Manifest Manager

Manifest-generation software I built as a Professional Intern at Argonne National Laboratory (Nuclear Waste Services). WHAMM is an Excel workbook driven by VBA and Python. It replaces a manual, multi-tool process for preparing radioactive and hazardous waste shipment manifests.



All screenshots use test data only.

## Impact

<!-- Keep these in sync with the resume. Add measured numbers only when you can back them up. -->
- Projected ~$24K saved over 2 years by removing the need for a $250-$500/hr third-party broker.
- Saves specialists 48+ hours per year (2+ hours on each of ~24 manifests) by combining Keller Soft and a second tool into one app.

## What it does

- Guided entry forms for generator, transporter and receiving-facility details, plus a line-item form for DOT shipping descriptions.
- Builds DOT descriptions and radiation fields, with isotope, activity and unit handling.
- Exports a selected manifest to Word.
- Generates the .MC import file used by LowTrack for NRC Forms 540/541 from sheet inputs.
- Converts units automatically (lb/g/kg, Ci/MBq/mCi) and totals special nuclear material and source material.
- Keeps reference tables (hazard codes, nuclides, container and waste codes) in a shared OneDrive folder, rebuilt from a Python script.

## Screenshots

| # | Screenshot | Shows |
|---|---|---|
| 1 | [Workbook dashboard](screenshots/01-whamm-workbook-dashboard-and-reference-tables.png) | Main workbook and the reference tables it reads |
| 2 | [Add line item](screenshots/02-add-line-item-form.png) | DOT description, containers and waste code entry |
| 3 | [Export prompt](screenshots/03-export-to-word-prompt.png) | Choosing a saved manifest to export to Word |
| 4 | [Generated manifest](screenshots/04-generated-manifest-continuation-page.png) | Output page from a test manifest |
| 5 | [.MC generator: containers](screenshots/05-mc-generator-container-sheet.png) | Container inputs |
| 6 | [.MC generator: waste](screenshots/06-mc-generator-waste-description-sheet.png) | Waste description inputs |
| 7 | [.MC generator: nuclides](screenshots/07-mc-generator-nuclide-sheet.png) | Nuclide inputs and generate button |
| 8 | [Unit conversions](screenshots/08-automatic-unit-conversions-and-totals.png) | Automatic conversions and totals |
| 9 | [Legacy tool](screenshots/09-legacy-tool-before-whamm.png) | The earlier process WHAMM replaced |

Blank government forms WHAMM produces data for are in [reference-forms](reference-forms/).

## Tech

Excel, VBA, Python, JSON, Word export. Built with an agentic AI workflow (Claude Code): I defined requirements, directed code generation and tested the outputs.
