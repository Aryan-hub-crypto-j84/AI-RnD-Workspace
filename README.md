# MSAR AI — Research Workspace

MSAR AI is a React and Java web workspace for organizing research projects and recording dataset, model, experiment, and note information.

## What works today

- Researcher account registration and sign-in against MySQL.
- Project and dataset record management.
- Real UTF-8 CSV upload, server-side storage, validation, row/column profiling, and a 50-row preview.
- Dataset comparison for schema, missing values, distinct-value counts, and numeric min/mean/max.
- Dataset download and deletion, scoped to the uploader or project collaborators.
- A browser-only sample workspace for exploring the interface.

CSV uploads are limited to 50 MB, 500 columns, and 1,000,000 data rows. Quoted cells, escaped quotes, and embedded line breaks are supported. Dataset files are stored in the `dataset-files` Docker volume; file bytes are not stored in MySQL.

The sample workspace contains illustrative metadata, not real files. Upload, preview, comparison, and download require a signed-in backend account. Model records do not run a training job, experiment metrics are not generated from training, and the complete administrator/resource-management UI and research-result charts are not implemented yet.

## Run locally

Requirements: Docker with Compose, Node.js 22.23.5 (pinned in `.node-version`), and npm.

1. Start MySQL and the Java/Tomcat backend:

   ```sh
   docker compose up --build -d
   ```

   On a new database volume, Compose applies the SQL files in `backend/src/main/resources/db/migration` in filename order. Local default DB passwords are intentionally for development only.

2. Start the frontend in another terminal:

   ```sh
   cd frontend
   npm ci
   npm run dev
   ```

3. Open `http://localhost:5173`, create a researcher account, and sign in. The backend is available at `http://localhost:8080/AI-RnD-Workspace`.

The frontend defaults to this local API URL in development. Override it with `VITE_API_BASE_URL` when using a different backend. The backend reads `DB_URL`, `DB_USER`, and `DB_PASSWORD`; `FRONTEND_ORIGINS` is a comma-separated allowlist of exact origins; and `DATASET_STORAGE_DIR` sets the directory used for uploaded CSV files.

The database and uploaded files persist in named Docker volumes. `docker compose down` stops the services without deleting data. **Do not run `docker compose down -v` unless you intend to permanently delete the local database and uploaded files.**

To explore without Docker or an account, choose **Explore sample workspace** on the sign-in screen. It is intentionally separate from real file upload.

## Existing database

On an existing MySQL database, back it up and apply these migrations in order:

1. `000_core_schema.sql` — creates any missing workspace tables; it does not rewrite existing tables.
2. `001_password_hash_storage.sql` — expands the password column for PBKDF2 hashes. Existing plaintext passwords upgrade at successful sign-in.
3. `002_dataset_files.sql` — adds CSV storage and profiling metadata to the dataset table.

The migration files are initialization scripts for a fresh Compose volume, not an automatic migration runner. Apply them once to existing databases, and test against a backup before production.

## Temporary free-cloud demo (no Azure)

`render.yaml` deploys the frontend and Java API to Render Free. TiDB Cloud Starter offers a quota-limited [free plan with no credit card](https://docs.pingcap.com/tidbcloud/select-cluster-tier/?plan=starter); the Blueprint asks for `DB_URL`, `DB_USER`, and `DB_PASSWORD` and does not put credentials in the repository.

1. Create a TiDB cluster, create a database (for example, `msar_ai`), and configure its network allowlist for the Render service's [outbound IP range](https://render.com/docs/outbound-ip-addresses). Use the provider's connection details and enable TLS. For TiDB Cloud Starter, `DB_URL` should use the JDBC form `jdbc:mysql://<host>:4000/msar_ai?sslMode=VERIFY_IDENTITY`; see [TiDB's JDBC guide](https://docs.pingcap.com/developer/dev-guide-sample-application-java-jdbc/) for connection details.
2. Apply `000_core_schema.sql`, `001_password_hash_storage.sql`, and `002_dataset_files.sql` in that order to the new database. The app targets MySQL 8.4; verify the migrations and basic sign-in flow against TiDB before relying on it.
3. Push this repository to GitHub. In Render, create a [Blueprint](https://render.com/docs/blueprint-spec) from the repository root and use `render.yaml`. Enter the TiDB credentials when prompted and deploy both services.
4. Keep the Render service names `msar-ai-web` and `msar-ai-api`; the frontend API URL and backend CORS origin are wired to those names. If you change either name, update the corresponding URLs in `render.yaml`.
5. After deployment, open the static-site URL, create an account, and test CSV upload, preview, comparison, and download.

This is a disposable demo, not durable hosting: Render Free services can sleep and have ephemeral filesystems. Uploaded CSV files may disappear after sleep or redeployment while their database records remain. Do not upload important or sensitive data. Durable uploads require object-storage integration, which is not implemented.

### Vercel frontend preview

For a frontend-only preview, connect the repository in Vercel, set the project root to `frontend`, and use `npm ci`, `npm run build`, and `dist`. The browser-only sample workspace works without a backend. Pointing this frontend at the Render API also requires matching CORS configuration, and the separate `vercel.app` and `onrender.com` sites can block session cookies; use the Render Blueprint for the authenticated dataset workflow unless same-site proxy/cookie handling is configured.

## Checks

```sh
cd frontend
npm test
npm run lint
npm run build

cd ../backend
mvn test
mvn package
```

## Stack and structure

- **Frontend:** React, Vite, JavaScript, CSS
- **Backend:** Java 21, Jakarta Servlet 6, Apache Tomcat 10.1
- **Database:** MySQL 8.4
- **Files:** persistent local Docker volume in development

```text
frontend/    React workspace and API client
backend/     Java servlets, DAOs, CSV processing, migrations
aiml/        Reserved for future ML execution work
docs/        Project documentation
compose.yaml Local MySQL + backend stack
```

## Production caveats

The Compose passwords and local filesystem storage are for development, not public deployment. A production deployment needs managed secret configuration, HTTPS, durable access-controlled object storage, backups, quotas, and a reviewed tenant/project authorization model. This repository does not yet execute ML training or provide model-result analysis and should not be presented as a complete AI-training platform.

**Team Echelon · Galgotias University**
