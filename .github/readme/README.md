# CI/CD Pipeline

Optionix uses a single GitHub Actions workflow, [`cicd.yml`](../workflows/cicd.yml), to validate every change. It contains nine jobs: one formatting gate followed by eight jobs that run in parallel and cover the backend, AI models, web app, mobile app, smart contracts, documentation, infrastructure, and shell scripts. See the [root README](../../README.md) for the project overview.

## Triggers

| Trigger             | Scope                          | Purpose                                         |
| :------------------ | :----------------------------- | :---------------------------------------------- |
| `push`              | `main` and `develop`           | Validate every commit that lands on a main line |
| `pull_request`      | Targeting `main` and `develop` | Block merges that fail any check                |
| `workflow_dispatch` | Any branch, run manually       | On-demand execution                             |

## Pipeline Overview

```mermaid
flowchart LR
    cq["1. Code Quality Checks"] --> be["2. Backend Test & Build"]
    cq --> ai["3. AI Models Test & Validation"]
    cq --> web["4. Web-Frontend Test & Build"]
    cq --> mob["5. Mobile-Frontend Test & Build"]
    cq --> sc["6. Smart Contract Compile & Test"]
    cq --> docs["7. Docs Validation"]
    cq --> infra["8. Infrastructure Validation"]
    cq --> scripts["9. Scripts Validation"]
```

| #   | Job ID                        | Display name                  | Depends on     | Timeout    | Runtime                              |
| :-- | :---------------------------- | :---------------------------- | :------------- | :--------- | :----------------------------------- |
| 1   | `code_quality`                | Code Quality Checks           | None           | Default    | Python 3.11, Node 20                 |
| 2   | `backend_test_build`          | Backend Test & Build          | `code_quality` | Default    | Python 3.11, Docker                  |
| 3   | `ai_models_test`              | AI Models Test & Validation   | `code_quality` | 45 minutes | Python 3.11                          |
| 4   | `web-frontend_test_and_build` | Web-Frontend Test & Build     | `code_quality` | Default    | Node 20                              |
| 5   | `mobile_frontend`             | Mobile-Frontend Test & Build  | `code_quality` | Default    | Node 20                              |
| 6   | `blockchain_tests`            | Smart Contract Compile & Test | `code_quality` | Default    | Node 20                              |
| 7   | `docs_validation`             | Docs Validation               | `code_quality` | 10 minutes | Node 20, Python 3.11                 |
| 8   | `infrastructure_validation`   | Infrastructure Validation     | `code_quality` | 30 minutes | Python 3.11, Terraform, Helm, Docker |
| 9   | `scripts_validation`          | Scripts Validation            | `code_quality` | 10 minutes | Python 3.11                          |

If Code Quality Checks fails, none of the other eight jobs start, so formatting problems fail the run before any heavy dependencies are installed.

## Job 1: Code Quality Checks

| Stage                 | Control area          | Detail                                                                                               |
| :-------------------- | :-------------------- | :--------------------------------------------------------------------------------------------------- |
| Source integrity      | Checkout              | Full repository checkout with complete Git history (`fetch-depth: 0`)                                |
| Python runtime        | Standardization       | Python 3.11 with `autoflake` and `black==25.11.0` (pinned so a new release cannot change formatting) |
| Python hygiene        | Unused code           | `autoflake --remove-all-unused-imports --remove-unused-variables --recursive --check .`              |
| Python style          | Formatting            | `black . --check` across the whole repository                                                        |
| Node runtime          | Standardization       | Node.js 20 with `prettier` and `prettier-plugin-solidity` installed globally                         |
| Repository formatting | Prettier              | Checks `js`, `jsx`, `ts`, `tsx`, `json`, `html`, `css`, `md`, `sol`, `yml`, and `yaml` files         |
| Compliance gate       | Fail on any deviation | Both checks are non-mutating, so a formatting difference fails the job instead of rewriting code     |

The repository's `.prettierignore` excludes `infrastructure/kubernetes/templates/`, because Helm templates contain Go template actions that are not valid YAML. The Infrastructure Validation job renders and validates them instead.

## Job 2: Backend Test & Build

| Stage                | Control area       | Detail                                                                                                                                                                                                     |
| :------------------- | :----------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Environment          | Dependencies       | Python 3.11 with pip caching keyed on `code/backend/requirements.txt`; installs `pytest`, `pytest-cov`, and `pytest-asyncio` separately                                                                    |
| Tests                | Backend suite      | `pytest tests/ --tb=short --strict-markers -v --cov=. --cov-report=xml:coverage.xml` from `code/backend`                                                                                                   |
| Reporting            | Coverage           | Uploads `backend-coverage-report` (`coverage.xml`) on every run, even when tests fail, kept for 30 days                                                                                                    |
| Image build          | Backend image      | Builds `code/backend/Dockerfile` with `code` as the context (so `ai_models` is bundled and its artifacts are generated), tagged `optionix-backend:ci`, with a GitHub Actions layer cache                   |
| Container security   | Non-root check     | Fails if the image runs as user id 0                                                                                                                                                                       |
| Runtime verification | Model artifacts    | Inside the image (in testing mode, with a temporary SQLite database and CI-only secrets), the model service must report a model available with no fallback active, loading from `/app/ai_models/artifacts` |
| Runtime verification | Pricing engine     | A Black-Scholes call for spot 100, strike 100, one year, 5% rate, and 20% volatility must price within 0.001 of 10.4506                                                                                    |
| Runtime verification | Route registration | The app must register `/analytics/price`, `/analytics/calibrate`, `/market/volatility`, `/market/model-info`, `/risk/var`, and `/health`                                                                   |
| Reporting            | Image artifact     | Exports the image with `docker save`, compresses it to `backend-image.tar.gz`, and uploads `backend-image` on success, kept for 7 days                                                                     |

## Job 3: AI Models Test & Validation

| Stage             | Control area        | Detail                                                                                                                                                                                                                                     |
| :---------------- | :------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Environment       | Import path         | `PYTHONPATH` points at `code/`, because `ai_models` is imported as a top-level package                                                                                                                                                     |
| Dependencies      | Development extras  | Installs `code/ai_models/requirements-dev.txt`, which extends the pinned `requirements.txt` with matplotlib, pytest, and pyflakes, plus `pytest-cov`, with pip caching                                                                     |
| Static validation | Byte-compile        | `python -m compileall -q code/ai_models` over models, quantitative, volatility, training, and tests                                                                                                                                        |
| Static validation | Import verification | Resolves every name in `ai_models.__all__` and imports 22 modules (including `quantitative.black_scholes`, `quantitative.advanced.calibration_engine`, `volatility.inference`, and `training.generate_artifacts`), then prints the version |
| Tests             | AI model suite      | `pytest tests/` from `code/ai_models` with `--cov=ai_models`, a terminal report that skips fully covered files, and an XML report                                                                                                          |
| Reporting         | Coverage            | Uploads `ai-models-coverage-report` on every run (a missing file is tolerated), kept for 30 days                                                                                                                                           |

## Job 4: Web-Frontend Test & Build

| Stage        | Control area   | Detail                                                                                                              |
| :----------- | :------------- | :------------------------------------------------------------------------------------------------------------------ |
| Environment  | Node runtime   | Node.js 20 with npm caching keyed on `web-frontend/package-lock.json`, running in the `web-frontend` directory      |
| Dependencies | Locked install | `npm ci --legacy-peer-deps`, which installs exactly what the lock file pins and tolerates peer dependency conflicts |
| Tests        | Jest           | `CI=true npm test`                                                                                                  |
| Build        | Production     | `CI=false npm run build` (Webpack, which writes to `dist/`)                                                         |
| Reporting    | Artifact       | Uploads `frontend-dist` (`web-frontend/dist/`) on success, kept for 7 days                                          |

## Job 5: Mobile-Frontend Test & Build

| Stage        | Control area   | Detail                                                                          |
| :----------- | :------------- | :------------------------------------------------------------------------------ |
| Environment  | Node runtime   | Node.js 20 with npm caching keyed on `mobile-frontend/package-lock.json`        |
| Dependencies | Locked install | `npm ci --legacy-peer-deps` in `mobile-frontend`                                |
| Tests        | Jest           | `npm run test:ci` (coverage, no watch mode, forced exit)                        |
| Build        | Expo web       | `CI=false npm run build:web`, which runs `expo export --platform web`           |
| Reporting    | Artifact       | Uploads `mobile-web-dist` (`mobile-frontend/dist/`) on success, kept for 7 days |

## Job 6: Smart Contract Compile & Test

| Stage        | Control area   | Detail                                                                                                 |
| :----------- | :------------- | :----------------------------------------------------------------------------------------------------- |
| Environment  | Node runtime   | Node.js 20 with npm caching keyed on `code/blockchain/package-lock.json`, running in `code/blockchain` |
| Dependencies | Locked install | `npm ci`                                                                                               |
| Compile      | Hardhat        | `npm run compile` compiles every contract                                                              |
| Tests        | Hardhat        | `npm test` runs the contract test suite                                                                |
| Linting      | solhint        | `npm run lint` checks every Solidity file under `contracts/`                                           |
| Export       | ABI            | `npm run export-abi` writes the contract ABIs to `code/blockchain/abi/`                                |
| Reporting    | Artifact       | Uploads `blockchain-contract-abi` (`code/blockchain/abi/`) on every run, kept for 30 days              |

## Job 7: Docs Validation

| Stage             | Control area             | Detail                                                                                                                                                                                                                        |
| :---------------- | :----------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Markdown linting  | markdownlint-cli2 0.24.0 | Lints `docs/**/*.md` and the root `README.md`. Line length (MD013) is left to Prettier, repeated headings are only errors between siblings (MD024), and a short list of inline HTML elements is allowed for badges and images |
| Link integrity    | lychee 0.24.2 (offline)  | Checks internal links and heading anchors in `docs/**/*.md`, `README.md`, `scripts/README.md`, `infrastructure/README.md`, and `.github/readme/README.md`                                                                     |
| Code samples      | Syntax validation        | Parses fenced `python` blocks with `ast`, checks `bash`, `sh`, and `shell` blocks with `bash -n`, and parses `json` blocks in `docs/` and the root `README.md`                                                                |
| Script docs       | Consistency              | Every `scripts/*.sh` must be named in `docs/CLI.md`, and every script named there must exist                                                                                                                                  |
| Docs index        | Consistency              | Every page in `docs/` must be linked from `docs/README.md`, which must also link the `examples/` directory, and each example must be referenced from at least one other docs page                                             |
| Repository weight | Size warning             | Warns (does not fail) about files in `docs/` larger than 5 MB, which currently includes the BMP hero image                                                                                                                    |
| External links    | Advisory                 | Checks external links with 2 retries and a 20 second timeout, accepting `2xx` and `429`; marked `continue-on-error`, so it never fails the job                                                                                |

## Job 8: Infrastructure Validation

Tool versions are pinned in the job: Terraform 1.6.6, TFLint v0.65.0, Kubernetes schemas 1.28.0, kubeconform 0.8.0, Helm v3.19.0, and hadolint 2.15.1. Python tooling comes from `infrastructure/requirements-ci.txt`, and `ANSIBLE_CONFIG` points at `infrastructure/ansible/ansible.cfg`.

| Stage      | Control area        | Detail                                                                                                                                                                                                                                                       |
| :--------- | :------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Terraform  | Formatting          | `terraform fmt -check -recursive -diff` in `infrastructure/terraform`                                                                                                                                                                                        |
| Terraform  | Validation          | `terraform init -backend=false -input=false`, then `terraform validate`                                                                                                                                                                                      |
| Terraform  | Toggle wiring       | Every `enable_*` variable declared in `variables.tf` must be used in `main.tf`, otherwise the job fails                                                                                                                                                      |
| Terraform  | Linting             | `tflint --recursive --minimum-failure-severity=error` fails on errors and prints warnings                                                                                                                                                                    |
| Kubernetes | Helm lint           | `helm lint . --strict` with the `dev`, `staging`, and `prod` values files, because the templates are Go templates and cannot be checked as plain YAML                                                                                                        |
| Kubernetes | Render and validate | `helm template` for each environment, then `kubeconform -strict` against the 1.28.0 schemas plus the CRDs catalog (kinds with no published schema are skipped)                                                                                               |
| Kubernetes | Consistency checks  | Every namespace a resource uses must be created by the chart, the `optionix-config` ConfigMap must carry the environment being validated, every Ingress backend must name an existing Service and port, and every Service selector must match a pod template |
| Ansible    | Syntax              | Installs collections from `requirements.yml`, then `ansible-playbook --syntax-check playbooks/main.yml` (using the example inventory when `hosts.yml` is not tracked)                                                                                        |
| Ansible    | Host matching       | `ansible-playbook --list-hosts` must show at least one host for every play                                                                                                                                                                                   |
| Ansible    | Linting             | `ansible-lint --offline --profile min`, which requires content to load but does not enforce full style rules                                                                                                                                                 |
| Ansible    | References          | Every `template` source and every `include_tasks` or `import_tasks` file named in a role must exist                                                                                                                                                          |
| Ansible    | Template rendering  | Renders every role's templates with Ansible's own engine, using the example group variables, the example vault, and the role's own variables, then runs ShellCheck on the generated scripts                                                                  |
| YAML       | yamllint            | Lints the chart's `Chart.yaml`, `values.yaml`, and `environments`, plus `ansible`, `docker-compose.yml`, and `docker-compose.override.yml`, with the `relaxed` ruleset, line length and truthy checks disabled                                               |
| Docker     | Compose validation  | Copies `.env.example` to `.env`, then runs `docker compose config --quiet` for the base file and for the base plus `docker-compose.override.yml`                                                                                                             |
| Docker     | Dockerfile linting  | `hadolint --failure-threshold error` on `infrastructure/Dockerfile`, `infrastructure/Dockerfile.frontend`, and `code/backend/Dockerfile`                                                                                                                     |
| Docker     | Image builds        | Builds the two images the infrastructure Compose file uses, neither pushed, tagged `optionix/backend-infra:ci-<sha>` and `optionix/frontend:ci-<sha>`; the application backend image is built in job 2                                                       |
| Secrets    | Hard-coded secrets  | Scans `terraform`, `kubernetes`, and `ansible` for password, secret, API key, and private key patterns, ignoring `.example` files, placeholders, template expressions, and comment lines                                                                     |

## Job 9: Scripts Validation

| Stage        | Control area      | Detail                                                                                                                                                              |
| :----------- | :---------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Static check | ShellCheck        | `shellcheck --severity=warning` on every tracked `*.sh` file; warnings and errors fail the job (`shellcheck-py==0.11.0.1`)                                          |
| Static check | Stricter findings | Advisory: `shellcheck --severity=info`, marked `continue-on-error`                                                                                                  |
| Syntax       | `bash -n`         | Parses every tracked shell script and requires a `bash` or `sh` shebang on the first line                                                                           |
| Repository   | Executable bit    | Every tracked `*.sh` file must be mode `100755` in Git; the error message shows the `git update-index --chmod=+x` fix                                               |
| Runtime      | `--help` smoke    | Runs `--help` with a 30 second timeout on `ci_cd_pipeline`, `db_manager`, `doc_generator`, and `performance_monitor`, and requires exit code 0 with a usage message |
| Safety       | Clean tree        | Fails if any `--help` run modifies the working tree                                                                                                                 |
| Scope note   | Excluded scripts  | Scripts such as `run_optionix` and `test_backend` are not smoke tested, because they start services or run test suites instead of printing usage                    |

## Artifacts

| Artifact                    | Produced by                   | Contents                      | Retention |
| :-------------------------- | :---------------------------- | :---------------------------- | :-------- |
| `backend-coverage-report`   | Backend Test & Build          | `code/backend/coverage.xml`   | 30 days   |
| `backend-image`             | Backend Test & Build          | `backend-image.tar.gz`        | 7 days    |
| `ai-models-coverage-report` | AI Models Test & Validation   | `code/ai_models/coverage.xml` | 30 days   |
| `frontend-dist`             | Web-Frontend Test & Build     | `web-frontend/dist/`          | 7 days    |
| `mobile-web-dist`           | Mobile-Frontend Test & Build  | `mobile-frontend/dist/`       | 7 days    |
| `blockchain-contract-abi`   | Smart Contract Compile & Test | `code/blockchain/abi/`        | 30 days   |

## Advisory Steps

These steps report problems without failing the pipeline (`continue-on-error: true`):

| Job                | Step                               |
| :----------------- | :--------------------------------- |
| Docs Validation    | External link check                |
| Scripts Validation | ShellCheck stricter style findings |

## Reproducing the Checks Locally

```bash
# Job 1: formatting (from the repository root)
pip install autoflake black==25.11.0
autoflake --remove-all-unused-imports --remove-unused-variables --recursive --check .
black . --check
npm install -g prettier prettier-plugin-solidity
prettier --plugin="$(npm root -g)/prettier-plugin-solidity/dist/index.js" \
  --check "**/*.{js,jsx,ts,tsx,json,html,css,md,sol,yml,yaml}"

# Job 2: backend tests (from code/backend)
pytest tests/ --tb=short --strict-markers --cov=.

# Job 3: AI model tests (from code/ai_models, with requirements-dev.txt installed)
PYTHONPATH=.. pytest tests/ --cov=ai_models

# Job 4: web frontend (from web-frontend)
npm ci --legacy-peer-deps && CI=true npm test && npm run build

# Job 5: mobile frontend (from mobile-frontend)
npm ci --legacy-peer-deps && npm run test:ci && npm run build:web

# Job 6: smart contracts (from code/blockchain)
npm ci && npm run compile && npm test && npm run lint && npm run export-abi

# Job 8: Helm and Compose checks (from infrastructure)
(cd kubernetes && for env in dev staging prod; do helm lint . --strict --values "environments/$env/values.yaml"; done)
cp .env.example .env
docker compose config --quiet

# Job 9: shell scripts (from the repository root)
git ls-files -z '*.sh' | xargs -0 shellcheck --severity=warning
```
