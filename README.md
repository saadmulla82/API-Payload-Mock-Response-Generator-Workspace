# API Payload Mock Response Generator Workspace

A frontend-only React application that lets developers generate realistic mock JSON data instantly in the browser — no server, no database, no internet required.

---

## What is this?

When building a frontend app, you often need fake data to test your UI before the backend API is ready. Writing dummy JSON by hand is slow and repetitive. This tool lets you define a schema (field names + data types), set how many records you want, and generates a complete JSON payload in milliseconds — all client-side.

---

## Features

- Define custom JSON schemas with field names and data types
- Supported types: `UUID`, `Name`, `Email`, `Username`, `IPv4`, `Integer`, `Float`, `Timestamp`, `String`
- Set min/max boundaries for Integer and Float fields
- Generate 1 to 500 records instantly using a range slider
- Copy generated JSON payload to clipboard
- Export schema blueprint as a JSON config file
- Download compiled mock payload as a file asset
- Schema persists across browser refreshes via localStorage
- Real-time telemetry — bytes generated, latency, field count, memory usage
- Zero dependencies on external mock libraries (no Faker.js)

---

## Tech Stack

| Tool | Purpose |
|---|---|
| React 18 | UI component framework |
| Vite | Build tool and dev server |
| Zustand | Global state management |
| localStorage | Schema persistence |
| Web Crypto API | UUID generation |
| Performance API | Latency measurement |

---

## Project Structure

```
src/
├── main.jsx                          # App entry point
├── App.jsx                           # Root component
├── store.js                          # Zustand global store
├── utils.js                          # Data generation logic
└── components/
    ├── GeneratorConsole.jsx          # Main console wrapper
    ├── EndpointActionStrip.jsx       # Action buttons + slider
    ├── SchemaBlueprintsColumn.jsx    # Left panel - field list
    ├── FieldConfigurationRow.jsx     # Individual field row
    ├── PayloadWorkspaceStage.jsx     # Dual pane layout
    ├── MockOutputTerminalSnippet.jsx # JSON output terminal
    └── GeneratorTelemetryHUD.jsx     # Bottom stats bar
```

---

## Getting Started

**Prerequisites:** Node.js installed on your machine.

```bash
# Clone the repository
git clone https://github.com/your-username/api-mock-generator.git

# Navigate into the project
cd api-mock-generator

# Install dependencies
npm install

# Start development server
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## How to Use

1. **Add fields** — Click `Add Property Row` to add a new schema field
2. **Configure** — Set the JSON key name and select a data type from the dropdown
3. **Set boundaries** — For Integer or Float types, enter optional min and max values
4. **Set record count** — Use the slider to choose how many records to generate (1–500)
5. **Generate** — Click `Execute Mock Generation` to produce the JSON payload
6. **Export** — Copy to clipboard, download the payload, or export the schema config

---

## Component Overview

| Component | What it does |
|---|---|
| `store.js` | Holds all app state — schema, records, telemetry. Uses Zustand |
| `utils.js` | Pure data generation logic. No UI. Generates values per type |
| `EndpointActionStrip` | Top bar with entity name input, 3 action buttons, record slider |
| `FieldConfigurationRow` | One row per schema field — key input, type dropdown, min/max |
| `SchemaBlueprintsColumn` | Left panel — renders all field rows |
| `MockOutputTerminalSnippet` | Right panel — displays generated JSON, copy button |
| `GeneratorTelemetryHUD` | Bottom bar — bytes, latency, field count, memory, download buttons |

---

## Data Types Reference

| Type | Example Output |
|---|---|
| UUID | `a453dd2b-32f3-403d-b7df-0dafcf24ada6` |
| Name | `Arjun Sharma` |
| Email | `nova42@gmail.com` |
| Username | `orbit_247` |
| IPv4 | `192.168.45.12` |
| Integer | `74` (respects min/max) |
| Float | `0.83` (respects min/max) |
| Timestamp | `2023-07-14T08:32:11.000Z` |
| String | `alpha_56` |

---

## Academic Context

Built as Case Study 166 for the React JS — Semester II module,
B.Tech CSE 2025–29, ITM Skills University.

---

## License

MIT
