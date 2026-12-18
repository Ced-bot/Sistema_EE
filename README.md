# Sistema EE — Building Thermal Assessment Dashboard

Sistema EE is a React research prototype for reviewing the thermal performance of building envelopes. It brings building inputs, material measurements, and assessment results into one interface so they can be inspected without switching between spreadsheets and separate tools.

## What it does

- Records general building information and envelope inputs, including dimensions, thermal properties, and openings.
- Presents separate views for envelope indicators, energy demand, and reporting.
- Imports spreadsheet data in the HFM-100 material measurement workflow and provides a separate view for sample details.
- Uses tables and charts to inspect the input data and results.

The application is a research prototype, not a standalone simulation engine or a certification tool. Some measurement workflows call an external API. This repository does not include that service or a verified public demo dataset.

## Technology and architecture

| Area | Implementation |
|---|---|
| Interface and routing | React, React Router, Material UI, and Ant Design |
| Shared state | Recoil |
| Charts and maps | Chart.js and Leaflet |
| Data and integrations | SheetJS for Excel parsing; Axios for HTTP requests |

Project-specific screens live under `src/layouts/`: `dashboard/` for general information, `dashboard2/` for envelope inputs, `resultados/` for results, and `HFM100/` and `HFM100Detalles/` for material measurements. The interface is built on Creative Tim’s [Argon Dashboard 2 MUI](https://github.com/creativetimofficial/argon-dashboard-material-ui). The template supplies the interface shell; the domain-specific workflows are organized in the screens listed above.

## Local development

The manifest declares Create React App scripts. In a checkout with dependencies installed, the development and build commands are:

```sh
npm start
npm run build
```

The current manifest lists Node.js 14–16 and npm 6 or later. Those Node.js releases are [end-of-life](https://nodejs.org/en/about/previous-releases). A clean installation on a supported Node.js version has not been verified, and this repository does not supply a dependency lockfile in its default branch. Treat the commands above as the project's declared entry points, not a verified clean-install recipe. The HFM-100 integrations also need an authorized data source or a local mock for a self-contained demo.

## Example workflow

From the application's navigation, open **Datos generales** for the building, then **Datos de la envolvente** to review dimensions, thermal properties, and openings. The **Resultados** screen is where envelope and demand indicators are presented. The **HFM-100** screens are a separate workflow for viewing or importing material measurements; use only a compatible dataset you are authorized to use.

No verified project screenshots are included in this draft.

## Next improvements

- Update and pin the dependencies on a supported Node.js release.
- Replace hard-coded service addresses with explicit configuration and supply a local mock.
- Add a synthetic building case and an example HFM-100 workbook, then test the import and the assessment workflow.
- Add screenshots of the project-specific screens using synthetic data and retain attribution for the dashboard template and third-party assets.

## Third-party attribution

Argon Dashboard 2 MUI: copyright 2022 [Creative Tim](https://www.creative-tim.com?ref=readme-admui). See the original [Creative Tim license notice](https://www.creative-tim.com/license?ref=readme-admui).
