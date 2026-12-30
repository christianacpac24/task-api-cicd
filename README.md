# Task API with CI/CD

A small REST API for managing tasks, built with Node.js 22 and no external packages.

## Tools

| Purpose | Tool |
|---|---|
| CI/CD platform | GitHub Actions |
| Deployment target | Render (Docker image service) |
| Artifacts | Docker image in GitHub Container Registry, plus a zipped `dist/` |
| Tests | Node.js built-in test runner |

## API

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Status and deployed version |
| GET | `/tasks` | List tasks |
| POST | `/tasks` | Create a task: `{"title": "Study"}` |
| GET | `/tasks/:id` | Get one task |
| PATCH | `/tasks/:id` | Update `title` or `done` |
| DELETE | `/tasks/:id` | Delete a task |

Tasks are stored in memory, so they reset when the service restarts.

## Run locally

    npm run build
    npm test
    npm start

Then open http://localhost:3000/health. Settings are the environment variables `PORT` (default 3000) and `APP_VERSION` (default `dev`).

## Pipeline walkthrough

Push to main → Build → Test → Build Docker image → Push image → Deploy to Render → Health check

1. **Trigger:** a push to `main` or `feature/**`, a pull request to `main`, or a manual run.
2. **Build:** `npm run build` checks syntax and creates `dist/`.
3. **Test:** unit tests, then integration tests. Any failure stops the pipeline.
4. **Package:** builds the Docker image, starts it and calls `/health`, then uploads `dist/`.
5. **Publish (main only):** pushes the image to GitHub Container Registry.
6. **Deploy gate:** the deploy job runs only for `main`, and only after the CI job succeeds.
7. **Deploy:** calls the Render deploy hook with the image for this commit.
8. **Verify:** calls `/health` until it reports this commit's ID. It fails after 30 attempts.

## One-time setup

1. Create a GitHub repository with a `main` branch and push all files, including the `.github` folder.
2. Open the **Actions** tab. The first run builds and publishes the image. Its deploy job fails because Render is not set up yet. This is expected.
3. On your GitHub profile, open **Packages**, select this image, and in **Package settings** change the visibility to **Public** so Render can download it.
4. In Render, choose **New > Web Service > Existing Image** and enter `ghcr.io/<username>/<repository>:latest` in lowercase.
5. In the Render service settings, set the health check path to `/health` and copy the **Deploy Hook** URL.
6. In GitHub, open **Settings > Secrets and variables > Actions**:
   - Secret `RENDER_DEPLOY_HOOK_URL`: the deploy hook URL
   - Variable `APP_URL`: the service address, such as `https://your-service.onrender.com`
7. Run the workflow again.

## Trigger the pipeline manually

Open **Actions > CI/CD > Run workflow**, choose `main`, and click **Run workflow**.

## Demonstration

1. Open `/health` on the live service and note the `version`.
2. Make a small change, for example change `status: 'ok'` to `status: 'healthy'` in `src/app.js`, and update the matching check in `tests/integration/api.test.js`.
3. Commit and push to `main`.
4. Show the pipeline running in the **Actions** tab.
5. Refresh `/health` to show the new status and version.

To show that failing tests block deployment, change the code without updating the test. The CI job fails and the deploy job is skipped.
