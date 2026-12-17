Open the Worker in **Cloudflare → Workers & Pages → stingy-mouse-nextjs** to inspect its settings and deployment history. The deployment log on this wiki lists the latest successful production deployment and individual PR previews. [Deployments](Deployments)

## Preview a merged PR

1. Choose the version bump using the PR labels below, then merge into `master`. The Cloudflare Preview workflow starts automatically and matches the merge commit to its PR. [Cloudflare Preview workflow](https://github.com/stingymouse/stingy-mouse-nextjs/actions/workflows/deploy-cloudflare-preview.yml)
2. The workflow commits the version bump to `package.json` and `package-lock.json` on `master`. It builds the PR's merge commit with that assigned version and deploys a Cloudflare preview named `pr-<number>`.
3. Find the deployed version and preview links in the Actions run summary and on the Deployments page. After the wiki update succeeds, the workflow also posts the preview links in a PR comment. [Deployments](Deployments)

Each merged PR gets its own preview. Its staging and `workers.dev` addresses point to the same preview, and rerunning the deployment updates those addresses. The Actions run also keeps a build artifact for inspection. [Cloudflare Preview URLs](https://developers.cloudflare.com/workers/previews/#urls)

## Deploy to production

1. Open **Actions → Cloudflare Production**. [Cloudflare Production workflow](https://github.com/stingymouse/stingy-mouse-nextjs/actions/workflows/deploy-cloudflare-production.yml)
2. Select **Run workflow**, choose `master`, and select **Run workflow** again. The branch is the only selection. [GitHub manual workflow instructions](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)
3. Check the **Deploy to Cloudflare** step and the version and commit in the run summary. A successful run updates the production row on the Deployments page. [stingymouse.com](https://stingymouse.com) · [Deployments](Deployments)

The workflow checks out the current `master` when the deploy job starts, builds with the version already committed in `package.json`, and deploys using `wrangler deploy --keep-vars`. To deploy immediately after a merge with its assigned version, wait for the preview workflow's version step to finish before starting production.

## Preview version bumps

Apply the label before merging. If both labels are present, `version:major` takes precedence.

| PR label | Bump | Example from `1.2.3` |
| --- | --- | --- |
| Neither version label | Patch | `1.2.4` |
| `version:minor` | Minor | `1.3.0` |
| `version:major` | Major | `2.0.0` |

The committed package files store the version. The version commit records the PR number and merge SHA so a rerun reuses the same version. It includes `[skip ci]` to avoid duplicate push checks.

## What the workflow retries

| Retry | What it handles | Example |
| --- | --- | --- |
| Find merged pull request | The first lookup runs immediately. If GitHub has yet to associate the pushed commit with its PR, the workflow waits and checks again for up to 60 seconds. A push with no match skips the preview. | [PR #39's initial run](https://github.com/stingymouse/stingy-mouse-nextjs/actions/runs/49732790035/attempts/1) skipped the preview when the lookup came back empty. |
| Publish to the Wiki | If the Wiki changes before the push succeeds, the workflow clones the latest Wiki, reapplies its update, and pushes again. It makes up to three attempts. | [PR #41's Wiki job](https://github.com/stingymouse/stingy-mouse-nextjs/actions/runs/49737726846/job/153219307960) had a rejected first push and succeeded on its second attempt. |

The Cloudflare deployment step runs once per workflow attempt. If the lookup skips a preview for a known merge, use **Re-run all jobs** after GitHub shows the merged PR. If the deploy succeeded and a later Wiki or comment job failed, use **Re-run failed jobs** to resume the reporting steps. [GitHub rerun instructions](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs)

## Preview retention

- **Free** allows 100 named previews per Worker. **Paid** allows 500. Both allow 100 deployments per preview.
- When Cloudflare needs room for a new preview, it removes the one that was deployed to least recently. When a preview's deployment limit is reached, Cloudflare removes that preview's oldest deployment.
- You can delete a preview manually. Its links can stop working while its row is still visible in the Wiki. [Cloudflare preview limits](https://developers.cloudflare.com/workers/previews/#limits)

## GitHub Actions configuration

Open **Settings → Secrets and variables → Actions** in the frontend repository.

| Setting | Where it goes |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | Repository secret. Give it Workers Editor access to the deployment Worker. Route or custom-domain changes also require Workers Routes Write for the affected zone. |
| `CLOUDFLARE_ACCOUNT_ID` | Repository variable. The workflow also accepts it as a secret and gives the variable precedence. |
| `GH_TOKEN` | Repository secret. The preview workflow uses it to push version commits. It needs Contents write access and permission to bypass the `master` ruleset. |
| `NEXT_PUBLIC_BACKEND_ORIGIN` | Repository variable used by both workflows. Use a backend URL reachable from visitors' browsers. |
| `NEXT_PUBLIC_FIREBASE_*` | Repository variables used by both workflows. Builds require the API key, auth domain, project ID, and app ID. |

[Cloudflare GitHub Actions setup](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/) · [Cloudflare Workers permissions](https://developers.cloudflare.com/workers/authorization/workers/)

## Troubleshoot a run

Open the [Actions run](https://github.com/stingymouse/stingy-mouse-nextjs/actions) and check the first failed step.

- **Build Worker bundle with OpenNext** should produce `.open-next/worker.js`. If configuration is missing, check the variable named in the build log.
- **Deploy to Cloudflare** and **Deploy Worker Preview** use Wrangler. For authentication errors, check the account ID, token scope, and Worker access.
- **Publish preview URLs** requires at least one preview hostname. If it reports an empty URL list, check the Worker's custom preview domain and `workers.dev` settings. [Cloudflare preview domains](https://developers.cloudflare.com/workers/previews/custom-domains/)
