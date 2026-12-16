This guide covers the `stingy-mouse-nextjs` Worker. Use [Deployments](Deployments) to find the production release and PR previews. Open the Worker in **Cloudflare → Workers & Pages → stingy-mouse-nextjs** to inspect its settings and deployments.

## Preview a merged PR

1. Merge the PR into `master`. The [Cloudflare Preview workflow](https://github.com/stingymouse/stingy-mouse-nextjs/actions/workflows/deploy-cloudflare-preview.yml) starts on the resulting push and matches the commit to the merged PR.
2. GitHub Actions builds the Worker with `npm run cf-build` and publishes it with Wrangler as `pr-<number>`.
3. Open the run summary for the preview links. The staging and `workers.dev` addresses for a PR serve the same preview. Rerunning that PR's preview updates those addresses. Each new PR gets a separate preview under the same Worker. [Cloudflare Preview URLs](https://developers.cloudflare.com/workers/previews/#urls)

[PR #43](https://github.com/stingymouse/stingy-mouse-nextjs/pull/43) switches automatic updates to [Deployments](Deployments) and adds a comment with the preview URLs and limits after the Wiki update succeeds. Until it merges, automated preview entries go to [Preview Deployments](Preview-Deployments).

## Deploy to production

1. Open [Cloudflare Production in GitHub Actions](https://github.com/stingymouse/stingy-mouse-nextjs/actions/workflows/deploy-cloudflare-production.yml).
2. Select **Run workflow**, choose `master`, and select **Run workflow** again.
3. Check the **Deploy to Cloudflare** step and the deployed commit in the run summary. Open [stingymouse.com](https://stingymouse.com) to check the release.

Production is a manual release of the selected `master` commit. The workflow builds the Worker and runs `wrangler deploy --keep-vars`. Successful runs also update the production entry in [Deployments](Deployments) once the workflow change in [PR #43](https://github.com/stingymouse/stingy-mouse-nextjs/pull/43) is live. [GitHub manual workflow instructions](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)

## Preview version bumps

[PR #49](https://github.com/stingymouse/stingy-mouse-nextjs/pull/49) introduces automatic versioning. Once it merges, a PR gets a patch bump by default. To request a minor or major bump, generate a changeset and commit it with the PR.

```sh
npm run changeset -- minor "Add saved searches"
npm run changeset -- major "Remove the legacy search route"
```

The command creates a uniquely named file in `.changeset/`. The description is optional. The workflow reads only changesets added by that PR. If the PR adds several, the highest bump wins. Rerunning a preview reuses its assigned version. Manual production builds use the latest existing version for the `master` commit they check out.

### Changesets and a shared changelog

A single `CHANGELOG.md` could also carry version declarations, but parallel PRs can conflict when they both insert an entry in the same section. With changesets, each PR adds a separate file, so its version declaration can merge independently. Those files can later be collected into one readable changelog.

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
| `NEXT_PUBLIC_BACKEND_ORIGIN` | Repository variable. For production, use a backend URL reachable from visitors' browsers. |
| `NEXT_PUBLIC_FIREBASE_*` | Repository variables. Production requires the API key, auth domain, project ID, and app ID. |

[Cloudflare GitHub Actions setup](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/) · [Cloudflare Workers permissions](https://developers.cloudflare.com/workers/authorization/workers/)

## Troubleshoot a run

Open the [Actions run](https://github.com/stingymouse/stingy-mouse-nextjs/actions) and check the first failed step.

- **Build Worker bundle with OpenNext** should produce `.open-next/worker.js`. If configuration is missing, check the variable named in the build log.
- **Deploy to Cloudflare** and **Deploy Worker Preview** use Wrangler. For authentication errors, check the account ID, token scope, and Worker access.
- **Publish preview URLs** requires at least one preview hostname. If it reports an empty URL list, check the Worker's custom preview domain and `workers.dev` settings. [Cloudflare preview domains](https://developers.cloudflare.com/workers/previews/custom-domains/)
