# Taskflow Workspace

Taskflow Workspace is the original Laravel task-management project with a separate, polished static demo. The GitHub Pages site is an **experimental preview only**: it is not the original application, does not replace the Laravel backend, and should be treated as a presentation build rather than a production service.

> **Experimental demo:** [Open Taskflow on GitHub Pages](https://mahmoudalmodalal.github.io/taskflow-workspace/). This is an independent preview and is separate from the original Laravel project.

## What changed

The repository keeps the original Laravel application and its domain models, while adding a separate `demo/` workspace for an experimental public-facing preview. The demo is intentionally client-only: tasks are persisted to `localStorage`, can be filtered and searched, and can be exported as JSON without needing a running PHP server. **The demo data and interface are not connected to the original Laravel database or authenticated routes.**

| Area | Current setup |
| --- | --- |
| Product name | Taskflow Workspace |
| Core application | Laravel task and category management |
| Experimental demo | React + Vite under `demo/` |
| Styling direction | Quiet Command Center: warm paper, ink, moss, and Saffron Signal |
| Demo persistence | Browser `localStorage` |
| Deployment | GitHub Pages via `.github/workflows/deploy-pages.yml` |

## Run the public demo locally

```bash
cd demo
npm ci
npm run dev
```

To create the same production artifact used by GitHub Actions:

```bash
cd demo
npm ci
npm run build
npm run preview
```

The Pages workflow builds only `demo/`, so the experimental preview remains deployable even when the Laravel backend is not available in the hosting environment.

## Run the Laravel application

The original backend includes task and category management and a PDF export. From the repository root, use PHP 8.1+, Composer, and a supported local database:

```bash
cp .env.example .env
composer install
php artisan key:generate
```

Set the database connection in `.env` before running `php artisan migrate`, then start the development server with `php artisan serve`. See [the installation notes](INSTALLATION.md) for more on required extensions and configuration. The independent Pages demo does not use these steps or connect to this database.

## Repository structure

```text
app/                    Laravel domain and HTTP layers
database/               Migrations, factories, and seeders
resources/              Existing Laravel views and assets
routes/                 Web and API routes
demo/                   Standalone React + Vite Taskflow demo
.github/workflows/      GitHub Pages deployment automation
```

## Deployment notes

GitHub Pages must be configured to use **GitHub Actions** as its build and deployment source. After a push to `main`, the workflow installs the demo dependencies, builds `demo/dist`, uploads that folder as a Pages artifact, and deploys it. The workflow is also available for manual runs from the repository’s Actions tab.

## Brand direction

Taskflow uses a warm editorial workspace rather than a generic dashboard treatment. The interface keeps the open loops central, uses Saffron Signal (`#E7A928`) for momentum, and gives secondary insight cards a quieter visual role. The full rationale is documented in [`ideas.md`](ideas.md).

## License

The repository retains its existing licensing and application conventions. Add a license file if this project is intended for public redistribution.
