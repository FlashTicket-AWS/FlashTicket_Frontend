# FlashTicket Frontend

FlashTicket is an event ticketing platform being developed for a student AWS workshop. Its goal is to support high-concurrency flash sales, prevent duplicate seat bookings, provide real-time seat availability, and authenticate users securely using a fully serverless architecture.

## Current status

**Under Development.**

- **FE-01: Completed.** React welcome screen, responsive global styles, feature and shared-module directories, environment template, and working Vite/ESLint configuration.
- **FE-02: Cognito infrastructure configured.** Manually configured through AWS Console; registration, email verification, and Hosted UI login success are developer-reported. Setup is documented in [Amazon Cognito setup](docs/cognito-setup.md).
- **FE-03: Pending.** React authentication integration is not implemented.

Business features are not implemented. The `infra/` and `realtime/` directories remain placeholders; this repository does not currently provision AWS resources.

## Authentication

Amazon Cognito configuration, local environment instructions, and manual test procedures are recorded in [Amazon Cognito setup (FE-02)](docs/cognito-setup.md). The React application has no Login/Register UI or Cognito SDK integration yet. Hosted UI testing does not yet validate React SRP integration or JWT handling. Codex has not independently tested the AWS configuration or Hosted UI flows.

## Technology stack

- Implemented frontend tooling: React, JavaScript/JSX, ES modules, Vite, ESLint, and npm.
- Planned realtime runtime: AWS Lambda with Node.js, maintained under `realtime/` in future tasks.
- Planned backend services: C# .NET, maintained in the separate backend repository.
- AWS region: Asia Pacific (Singapore), `ap-southeast-1`.

## Planned AWS architecture

The architecture below is planned except for the manually configured Cognito setup reported by the developer:

- Amazon S3 hosts the built frontend; Amazon CloudFront distributes it over HTTPS.
- Amazon Cognito is configured for authentication; React integration is pending.
- Amazon API Gateway exposes seat and order APIs backed by serverless C# .NET services.
- API Gateway WebSocket and Node.js Lambda functions deliver seat availability updates.
- Amazon DynamoDB stores booking data; backend conditional writes are intended to prevent duplicate seat bookings. Frontend state alone cannot guarantee seat uniqueness.
- Amazon EventBridge supports asynchronous booking workflows.
- Amazon CloudWatch provides logs and monitoring.

## Directory structure

```text
FlashTicket_Frontend/
|-- docs/                         # Project documentation
|   `-- cognito-setup.md           # FE-02 configuration and manual tests
|-- infra/                        # Future infrastructure definitions
|-- realtime/                     # Future WebSocket Lambda functions
|-- web/
|   |-- public/                   # Static assets
|   |-- src/
|   |   |-- assets/               # Imported assets
|   |   |-- components/           # Shared UI components
|   |   |-- config/               # Shared configuration
|   |   |-- constants/
|   |   |-- contexts/             # Shared React contexts
|   |   |-- features/             # Business modules (placeholders)
|   |   |   |-- auth/
|   |   |   |-- events/
|   |   |   |-- seats/
|   |   |   |-- booking/
|   |   |   |-- checkout/
|   |   |   |-- orders/
|   |   |   `-- tickets/
|   |   |-- hooks/                # Shared hooks
|   |   |-- layouts/
|   |   |-- pages/
|   |   |-- routes/
|   |   |-- services/             # Future shared service clients
|   |   |-- styles/
|   |   |   `-- global.css
|   |   |-- utils/
|   |   |-- App.jsx
|   |   `-- main.jsx
|   |-- .env.example
|   |-- eslint.config.js
|   |-- index.html
|   |-- package.json
|   |-- package-lock.json
|   `-- vite.config.js
|-- .gitignore
`-- README.md
```

Empty directories contain `.gitkeep` files. Keep feature-specific components, hooks, and logic inside their feature; put reusable modules in the shared directories. Use functional React components, PascalCase component filenames, and camelCase functions and variables. Add abstractions and dependencies only when needed.

## Local development

Use Node.js 24 LTS and npm. Run application commands from `web/`:

```bash
git clone https://github.com/FlashTicket-AWS/FlashTicket_Frontend.git
cd FlashTicket_Frontend/web
npm ci
```

Create your local environment file:

```bash
# macOS / Linux
cp .env.example .env.local
```

```powershell
# Windows PowerShell
Copy-Item .env.example .env.local
```

```bash
npm run dev
npm run lint
npm run build
npm run preview
```

`dev` prints the local development URL. `build` writes production assets to `web/dist/`. `preview` serves that build locally for inspection. The welcome screen runs without AWS configuration.

## Environment configuration

The template `web/.env.example` contains:

| Variable | Intended use |
| --- | --- |
| `VITE_AWS_REGION` | AWS region; defaults in the template to `ap-southeast-1` |
| `VITE_COGNITO_USER_POOL_ID` | Configured Cognito user pool identifier (set locally) |
| `VITE_COGNITO_CLIENT_ID` | Configured public Cognito application client identifier (set locally) |
| `VITE_SEAT_API_URL` | Future seat API base URL |
| `VITE_ORDER_API_URL` | Future order API base URL |
| `VITE_WEBSOCKET_URL` | Future API Gateway WebSocket URL |

Follow the [Cognito environment instructions](docs/cognito-setup.md#local-environment-configuration) to set the region and Cognito identifiers locally. Leave API and WebSocket values empty until those services are available. The application does not read these variables yet. Restart Vite after changing local environment files. Vite embeds `VITE_` variables in browser code: never put AWS credentials, client secrets, access tokens, or private keys in them. Local environment files are ignored; `.env.example` is versioned.

## Git workflow

Integration flow: `feature/*` -> `develop` -> `main`.

- `feature/*`: focused feature work, reviewed into `develop`.
- `fix/*`: focused bug fixes, reviewed into `develop`.
- `develop`: integration branch for ongoing development.
- `main`: stable, reviewed production releases from `develop`.

FE-01 is performed on the existing `develop` branch. Changes require review before merging; commits and pushes are manual. Commit `web/package-lock.json` together with dependency changes and prefer `npm ci` for reproducible installs.

Use Conventional Commits: `type(scope): description`, for example:

```text
chore(frontend): initialize FE-01 project foundation
feat(events): add event list
fix(seats): correct seat selection state
```

Common types: `feat`, `fix`, `chore`, `refactor`, `docs`, and `test`.

## Related backend repository

[FlashTicket Backend](https://github.com/FlashTicket-AWS/FlashTicket_Backend) contains the C# .NET backend services and is maintained separately.
