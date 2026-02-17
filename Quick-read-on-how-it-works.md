This Action turns the Umbraco Cloud v2 CI/CD flow into a single GitHub Action step: it **uploads a `.cloudsource` zip, starts a deployment to a chosen environment, and waits for the result**. [\[docs.umbraco.com\]](https://docs.umbraco.com/umbraco-cloud/build-and-customize-your-solution/handle-deployments-and-environments/umbraco-cicd/umbraco-cloud-api)

***

## What it does (at a glance)

*   **Upload**: Packages your repository into a `.cloudsource` zip, honoring `excluded-paths`, optionally swapping in `.cloud_gitignore`, and injecting a private NuGet feed if configured. 
*   **Deploy**: Triggers a deploy to the target environment (e.g., `dev`, `stage`, `live`). [\[docs.umbraco.com\]](https://docs.umbraco.com/umbraco-cloud/build-and-customize-your-solution/handle-deployments-and-environments/umbraco-cicd/umbraco-cloud-api)
*   **Monitor**: Polls Umbraco Cloud for deployment completion and surfaces status in the job log.
*   **Recovery help** (on failure): Tries to fetch a diff/patch and can open a GitHub PR with those changes.

***

## Inside the Action

*   **Single-step orchestration**: One composite step coordinates **upload → deploy → poll** via the Action’s entry point defined in `action.yml`. 
*   **Handlers & utilities** (TypeScript, under `src/`): modules for artifact prep, API calls, status polling, NuGet config injection, and PR creation (e.g., `add-artifact`, `pull-request`, polling utilities).
*   **API client**: Centralizes authentication and request handling against `https://api.cloud.umbraco.com` with the `Umbraco-Cloud-Api-Key` header. [\[docs.umbraco.com\]](https://docs.umbraco.com/umbraco-cloud/build-and-customize-your-solution/handle-deployments-and-environments/umbraco-cicd/umbraco-cloud-api)

***

## Minimal inputs required

| Input                                              | What it’s for                                                                                                                                                                                                                                                                                                                    |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `projectId`, `apiKey`                              | Your Umbraco Cloud project credentials. [\[docs.umbraco.com\]](https://docs.umbraco.com/umbraco-cloud/build-and-customize-your-solution/handle-deployments-and-environments/umbraco-cicd/umbraco-cloud-api)                     |
| `filePath`                                         | Path to the `.cloudsource` zip to upload.                                                                                                                                                                                    |
| `targetEnvironmentAlias`                           | Where to deploy (`dev`, `stage`, `live`).                                                                                                                                                                                     |
| `excluded-paths` (optional)                        | Comma‑separated paths to strip from the artifact.                                                                                                                                                                            |
| `noBuildAndRestore`, `skipVersionCheck` (optional) | Toggle Umbraco build/restore and version checks on Cloud.                                                                                                                                                                    |
| `nuget-source-*` (optional)                        | Inject a private NuGet feed for Cloud’s build.                                                                                                                                                                               |
| `baseUrl` (optional)                               | API base URL (defaults to `https://api.cloud.umbraco.com`). [\[docs.umbraco.com\]](https://docs.umbraco.com/umbraco-cloud/build-and-customize-your-solution/handle-deployments-and-environments/umbraco-cicd/umbraco-cloud-api) |

**Selected outputs:** `artifactId`, `deploymentId`, `deploymentState`, `changes`, and `pr-url` (when a PR is created).

***

## Minimal usage example

```yaml
- name: Deploy to Umbraco Cloud
  uses: mattou07/Our.UmbracoCloudAction@v1
  with:
    projectId: ${{ vars.UMBRACO_CLOUD_PROJECT_ID }}
    apiKey: ${{ secrets.UMBRACO_CLOUD_API_KEY }}
    filePath: ./cloudsite.zip
    targetEnvironmentAlias: dev
    # optional but handy:
    excluded-paths: '.git/,.github/'
    nuget-source-name: github
    nuget-source-url: ${{ vars.PACKAGE_FEED_URL }}
    nuget-source-username: USERNAME
    nuget-source-password: '%PACKAGE_VIEW_TOKEN%'
```
***

## API endpoints (v2) the Action calls

*   **Upload artifact:** `POST /v2/projects/{projectId}/deployments/artifacts`
*   **Start deployment:** `POST /v2/projects/{projectId}/deployments`
*   **Check status:** `GET /v2/projects/{projectId}/deployments/{deploymentId}`
*   **Fetch diff/patch:** `GET /v2/projects/{projectId}/deployments/{deploymentId}/diff?...`
*   **Apply patch:** `POST /v2/projects/{projectId}/changes/{changeId}/apply`  
    (Authenticated via `Umbraco-Cloud-Api-Key` against `https://api.cloud.umbraco.com`.) [\[docs.umbraco.com\]](https://docs.umbraco.com/umbraco-cloud/build-and-customize-your-solution/handle-deployments-and-environments/umbraco-cicd/umbraco-cloud-api)

***

## Success & failure behaviour

*   **On success**: The Action reports a completed state and (when available) exposes a diff/patch via outputs.
*   **On failure**: It surfaces Cloud messages, tries to fetch a patch, and can raise a PR with proposed changes. (The action will do its best to provide relevant logging to help you work out other failures that may occur.)

***

## Practical tips

*   Include `actions/checkout@v4` so PR creation and diffs have the repo context.
*   Use `.cloud_gitignore` when Cloud’s artifact needs different ignore rules than your local `.gitignore`.
*   Keep `excluded-paths` tight (e.g., `bin`, `obj`, unbuilt front‑end) to avoid inflated Cloud repos.

***