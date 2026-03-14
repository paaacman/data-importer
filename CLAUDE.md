# CLAUDE.md — AI Assistant Guide for Firefly III Data Importer

## Project Overview

**Firefly III Data Importer** is a self-hosted financial data import tool that imports transactions into [Firefly III](https://www.firefly-iii.org/) from multiple sources. It is built as a standalone Laravel 12 application (PHP 8.5+) and supports 8+ import providers: CSV, CAMT.052/053, SimpleFIN, Spectre, GoCardless (Nordigen), Enable Banking, LunchFlow, and Sophtron.

License: AGPL-3.0-or-later

---

## Repository Structure

```
/
├── app/
│   ├── Api/Controllers/        # API controllers (ImportFlow, ImportJob, Connection)
│   ├── Console/                # Artisan CLI commands
│   ├── Enums/                  # Typed enumerations (AuthenticationStatus, ExitCode)
│   ├── Events/                 # Event classes (ImportedTransactions, CompletedConfiguration)
│   ├── Exceptions/             # Custom exception classes
│   ├── Handlers/               # Event handlers
│   ├── Http/
│   │   ├── Controllers/        # 21 web controllers for import workflow steps
│   │   ├── Middleware/         # HTTP middleware
│   │   └── Request/            # Form request classes
│   ├── Jobs/                   # Queue jobs (ProcessImportSubmissionJob)
│   ├── Mail/                   # Mailable classes
│   ├── Models/                 # Eloquent models (ImportJob is the core state machine)
│   ├── Providers/              # Laravel service providers
│   ├── Repository/             # Data access layer (ImportJobRepository)
│   ├── Rules/                  # Validation rules (IBAN)
│   ├── Services/               # Core business logic (~215 files), organized by provider:
│   │   ├── Camt/               # CAMT.052/053 processing
│   │   ├── CSV/                # CSV processing
│   │   ├── SimpleFIN/          # SimpleFIN integration
│   │   ├── Spectre/            # Spectre integration
│   │   ├── Nordigen/           # GoCardless/Nordigen integration
│   │   ├── EnableBanking/      # Enable Banking integration
│   │   ├── LunchFlow/          # LunchFlow integration
│   │   ├── Sophtron/           # Sophtron integration
│   │   └── Shared/             # Shared: authentication, conversion, import, validation
│   └── Support/                # Helper utilities
├── config/                     # 28 config files (app, auth, importer, per-provider)
├── database/
│   ├── migrations/             # Database migrations
│   └── seeds/                  # Database seeders
├── resources/
│   ├── js/v2/                  # Frontend source (Vite, Alpine.js, Bootstrap)
│   ├── views/v2/               # Blade templates
│   ├── lang/                   # Translation files
│   ├── sass/                   # SCSS stylesheets
│   └── schemas/v3.json         # JSON schema definitions
├── routes/
│   ├── web.php                 # 12 web routes (import workflow steps)
│   ├── api.php                 # 3 API endpoints
│   ├── console.php             # Console routes
│   └── channels.php            # Broadcasting channels
├── tests/
│   ├── Unit/                   # Unit tests for services
│   └── Feature/                # Feature/integration tests
├── .ci/                        # CI scripts: phpstan.sh, phpcs.sh, phpmd.sh, rector.sh
├── .github/workflows/          # GitHub Actions: release.yml, cleanup.yml
├── agents.md                   # AI agent commit requirements (read this!)
├── mago.toml                   # PHP linter/formatter configuration
├── phpunit.xml                 # PHPUnit test configuration
├── composer.json               # PHP dependencies
└── package.json                # Node.js dependencies
```

---

## Tech Stack

### Backend
| Component | Technology |
|-----------|-----------|
| Framework | Laravel 12.x |
| Language | PHP 8.5+ (strict types required) |
| HTTP Client | Guzzle |
| CSV Parsing | league/csv |
| CAMT Parsing | genkgo/camt |
| JSON Schema | swaggest/json-schema |
| JWT | firebase/php-jwt |
| UUIDs | ramsey/uuid |
| Enums | spatie/enum |
| Safe stdlib | thecodingmachine/safe |

### Frontend
| Component | Technology |
|-----------|-----------|
| Build Tool | Vite 7 |
| CSS Framework | Bootstrap 5.3 |
| JS Framework | Alpine.js 3 |
| Icons | FontAwesome 7 |
| Styles | SCSS |
| Templates | Blade |

### Dev/Quality Tools
| Tool | Purpose |
|------|---------|
| PHPUnit 12 | Testing |
| PHPStan 2 | Static analysis |
| PHP-CS-Fixer | Code style |
| Rector 2.3 | Code modernization |
| Mago 0.8+ | Linting and formatting |
| PHPMD | Mess detection |

---

## Core Architecture

### Import Workflow (State Machine)

The `ImportJob` model (`app/Models/ImportJob.php`) is the central state machine. It progresses through these states:

```
new
  → contains_content
  → needs_connection_details
  → is_parsed
  → is_configured
  → configured_and_roles_defined
  → configured_roles_map_in_place
  → ready_for_conversion
  → ready_for_submission
```

The model serializes to JSON for session persistence across HTTP requests.

### Service-Oriented Architecture

Business logic lives exclusively in `app/Services/`. Controllers are thin and delegate to services. Each provider (CSV, CAMT, Nordigen, etc.) has its own isolated service subdirectory typically containing:

- Authentication components
- Model classes
- Request/Response handling
- Validation (`NewJobDataCollector`)
- Conversion logic

### Key Patterns

- **Repository Pattern**: `ImportJobRepository` abstracts database access for `ImportJob`
- **Factory Pattern**: `ConversionRoutineFactory`, `TransactionFactory` instantiate provider-specific implementations
- **Configuration Objects**: Immutable `Configuration` objects passed through the workflow
- **Status Objects**: `ConversionStatus`, `SubmissionStatus` track async progress
- **Event-Driven**: Loose coupling via `Events/` and `Handlers/` (e.g., `ImportedTransactions`, `CompletedConfiguration`)

### API Endpoints

| Route | Purpose |
|-------|---------|
| `GET /api/import-flows` | List available import flows with validation |
| `GET /api/firefly-iii/validate` | Validate Firefly III connection |
| `GET /api/import-jobs` | List import jobs |

---

## Development Workflows

### Setup

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
```

For frontend assets:
```bash
cd resources/js/v2
npm install
npm run dev   # development
npm run build # production
```

### Running Tests

```bash
php artisan test
# or directly:
./vendor/bin/phpunit
```

Tests are split into `tests/Unit/` and `tests/Feature/`. The `phpunit.xml` configures test environments (array cache, sync queue, array sessions).

### Code Quality Checks

Run individual checks:
```bash
.ci/phpstan.sh   # Static analysis
.ci/phpcs.sh     # Code style
.ci/phpmd.sh     # Mess detection
.ci/rector.sh    # Code modernization suggestions
.ci/all.sh       # Run all checks
```

Or use Mago:
```bash
mago lint        # Lint PHP files
mago format      # Format PHP files
```

### Environment Configuration

Copy `.env.example` to `.env`. Key environment variables include:

```dotenv
FIREFLY_III_URL=           # URL of your Firefly III instance
FIREFLY_III_ACCESS_TOKEN=  # Personal access token

# Provider-specific (set as needed)
NORDIGEN_ID=               # GoCardless/Nordigen app ID
NORDIGEN_KEY=              # GoCardless/Nordigen secret
SPECTRE_APP_ID=            # Spectre app ID
SPECTRE_SECRET=            # Spectre secret
ENABLE_BANKING_CLIENT_ID=  # Enable Banking client ID
```

---

## Code Conventions

### PHP Standards

- **Strict types mandatory**: Every PHP file must begin with `declare(strict_types=1);`
- **License headers**: Every PHP file must include the AGPL-3.0 copyright header
- **PSR-4 autoloading**: Root namespace is `App\`
- **Type hints**: Comprehensive parameter, return, and property type declarations required
- **Line length**: 160 characters maximum (configured in Mago)
- **Indentation**: 4 spaces (no tabs)
- **No trailing commas** in function calls/definitions (Mago enforces this)

### Naming Conventions

- Classes: `PascalCase`
- Methods/variables: `camelCase`
- Config keys: `snake_case`
- Database columns: `snake_case`
- Routes: `kebab-case` for URI segments

### Adding a New Provider

To add a new import provider, follow this pattern:

1. Create `app/Services/{ProviderName}/` with:
   - Authentication service
   - Model classes
   - `NewJobDataCollector` for validation
   - Conversion logic
2. Register the provider in `app/Enums/` (provider enum)
3. Add provider config in `config/{providername}.php`
4. Add environment variables to `.env.example`
5. Add routes in `routes/web.php` if the provider needs OAuth or bank selection steps
6. Add a factory case in `ConversionRoutineFactory`

---

## AI Agent Commit Requirements

> **Important**: Read `agents.md` before making commits.

All AI-assisted commits **must** include:

1. An `Assisted-by` footer disclosing the model and tool used:
   ```
   Assisted-by: [Model Name] via [Tool Name]
   ```

2. **Two lines from a Bruce Springsteen song**, for example:
   ```
   I'm ten years burnin' down the road
   Nowhere to run, ain't got nowhere to go
   ```

Both requirements must appear in every commit message footer.

---

## Testing Guidelines

- Place unit tests in `tests/Unit/` — test individual service classes in isolation
- Place feature/integration tests in `tests/Feature/` — test full HTTP flows
- Use `tests/TestCase.php` as base class
- Use `tests/CreatesApplication.php` for application factory
- Mock external HTTP calls (Firefly III API, provider APIs) — never make real network calls in tests
- Test environment uses: array cache, sync queue, array sessions, log mail driver

---

## CI/CD

### GitHub Actions

- **release.yml**: Manual or scheduled (Tuesdays 3 AM UTC) release pipeline — validates, lints, tests, packages, signs with GPG
- **cleanup.yml**: Prunes workflow runs older than 3 days (runs daily)
- **dependabot.yml**: Automated dependency update PRs

### Release Process

Releases are automated via `release.yml`. The workflow:
1. Validates inputs and imports GPG signing key
2. Sets up PHP and installs dependencies
3. Lints PHP files
4. Runs full test suite
5. Packages and signs the release artifact

---

## Security Notes

- Report security vulnerabilities via the process described in `.github/security.md`
- Never commit secrets, tokens, or credentials
- The `.env.example` documents all required variables — use it as the template
- Providers use OAuth or API key authentication — credentials are stored in `.env`, never in code
- AGPL-3.0 license: any modifications distributed publicly must also be open-sourced
