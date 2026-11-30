# Deploy MarkTrail with Vercel and Render

This deployment uses:

- **Vercel** for the public website files in `MarkTrail/web`.
- **Render** for MarkTrail's existing Python API and SQLite database.

The split is intentional. MarkTrail's backend runs as a Python web server and
stores data on disk. A Vercel static deployment alone cannot run that server or
preserve SQLite and uploaded files. The Vercel rewrite keeps API requests on
the same website origin, so the existing session cookie works without browser
cross-origin configuration.

> **Free demo only:** The selected Render plan has an ephemeral filesystem.
> Database records can disappear when the free service restarts or redeploys.
> Do not use real student records.

## 1. Check in the project to GitHub

Push the whole repository, including the root `render.yaml` and the `MarkTrail`
directory, to a GitHub repository that both Vercel and Render can access.

## 2. Create the Render API service

1. In Render, create a **Web Service** from
   `Kimani-12/Smart-contract-development-journey`.
2. Configure it with:
   - **Name:** `marktrail-api`
   - **Branch:** `main`
   - **Root Directory:** `MarkTrail`
   - **Runtime:** Python
   - **Plan:** Free
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `python run.py`
   - **Health Check Path:** `/api/health`
3. Add these environment variables:
   - `MARKTRAIL_HOST` = `0.0.0.0`
   - `MARKTRAIL_PORT` = `10000`
   - `MARKTRAIL_DB_PATH` = `data/marktrail.db`
   - `MARKTRAIL_COOKIE_SECURE` = `1`
   - `MARKTRAIL_SEED_DEMO` = `0`
4. Wait for the service health check to pass. If Render assigns a different
   `onrender.com` hostname, use that hostname in the Vercel rewrite below. The
   health endpoint should return:

   ```json
   {"ok": true, "service": "MarkTrail"}
   ```

The Free plan does not provide a service Shell, so set the initial
administrator through Render's **Environment** settings instead. Add:

- `MARKTRAIL_BOOTSTRAP_ADMIN_USERNAME` = the username you choose
- `MARKTRAIL_BOOTSTRAP_ADMIN_FULL_NAME` = your name
- `MARKTRAIL_BOOTSTRAP_ADMIN_PASSWORD` = a unique password of at least 12
  characters

Keep the password private; do not send it in chat or commit it to the
repository. On startup, MarkTrail creates this administrator only if the
database has no users. It does not change an existing account. Because the
Free plan's database is ephemeral, leave these settings in Render so the
administrator can be recreated if the database is lost. Other user and demo
data will still be lost when that happens. Do not enable `MARKTRAIL_SEED_DEMO`
on a public deployment.

## 3. Point Vercel at the full MarkTrail interface

Create a Vercel project from the same GitHub repository, with these settings:

- **Root Directory:** `MarkTrail`
- **Framework Preset:** `Other`
- **Build Command:** leave blank
- **Output Directory:** `web`
- **Install Command:** leave blank

The checked-in `MarkTrail/vercel.json` also sets the output directory. It serves
the current full interface and forwards `/api/*` calls to the Render API.

The older demo under `MarkTrail/prototype` is not the application to deploy.
Do not set the Vercel root directory or output directory to `prototype`.

If Render assigned the backend a different `onrender.com` hostname, update the
API rewrite destination in `MarkTrail/vercel.json` to that exact HTTPS origin,
push the change, and let Vercel redeploy.

## 4. Confirm the deployment

1. Open the Vercel deployment URL and confirm you see the MarkTrail landing
   page—not the older prototype mockup.
2. Select **Sign in**. The first administrator account should be able to sign
   in through the Render API.
3. Create synthetic test users, a course, enrollments, and assessments from the
   administrator workspace.
4. Test one harmless workflow from submission through publication.
5. Confirm that refreshes and a Render redeploy retain the database. Test an
   evidence upload only after confirming the encryption key is configured.

The API health endpoint is public by design and reports service health only.
Application data and workflows still require an authenticated account.

## Evidence scanning and OCR

The free demo has no persistent disk or evidence-encryption key, so evidence
uploads are disabled. ClamAV, Tesseract, and Poppler are also not installed on
the Python service. To enable evidence features, move to an appropriately
configured paid service with persistent storage, preserve a private encryption
key, and install the scanning/OCR tools. Do not treat an unscanned file as safe.

## Important limitations

- The selected Render Free plan has no persistent disk; the database is
  ephemeral and can be lost on restart or deploy.
- Free services can sleep when idle and may take time to wake up.
- SQLite is suitable only for this small pilot and a single backend instance.
- Use only synthetic data. This deployment is not approved for real academic
  records.
- Blockchain integration remains off unless a contract and chain credentials
  are deliberately configured.
- The portal handoff is manually recorded; this deployment does not connect to
  or upload to a university portal.
- Protect the admin account, encryption key, and Render account. Never use
  public demo credentials on this deployment.
