# CI/CD

## CI

`.github/workflows/ci.yml` runs on pull requests only. A new push cancels the older run for the same PR, and merging to `main` does not repeat it.

The single `test` job installs with `npm ci` on the Node version in `.nvmrc`, then runs the dependency audit, formatting check, lint, typecheck, build and tests.

## CD

No deploy job. This is a template — downstream product repos wire up their own CD.

## When forking this template into a product service

Deploy by hand, or add a `deploy` job to `ci.yml`. Automatic deploys need a `push` trigger for `main`, because CI runs on pull requests only. Gate the job on `needs: [test]`. With that trigger, set the `concurrency` group to `ci-${{ github.event.pull_request.number || github.sha }}` so each merge keeps its own group. Typical shapes:

**Fly.io:**

```yaml
deploy:
  needs: [test]
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  runs-on: ubuntu-latest
  concurrency:
    group: deploy-production
    cancel-in-progress: false
  steps:
    - uses: actions/checkout@v7
    - uses: superfly/flyctl-actions/setup-flyctl@master
    - run: flyctl deploy --remote-only
      env:
        FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

**Cloudflare Workers (e.g., for a Worker-flavoured fork):**

```yaml
deploy:
  needs: [test]
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v7
    - uses: actions/setup-node@v7
      with:
        node-version-file: ".nvmrc"
        cache: "npm"
    - run: npm ci
    - uses: cloudflare/wrangler-action@v3
      with:
        apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
        command: deploy
```

Use a `concurrency` group so overlapping deploys queue rather than race. Always have tests gate the deploy.
