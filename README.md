# DSH Live Stats

Private `dsh-external` plugin for DSH Web. It keeps the built-in session status row, updates its input and output token totals while a response streams, and adds a second row for generation throughput:

```text
Input ~7.9K tok · Output ~12 tok
TPS 31.4 tok/s
```

`~` marks a heuristic estimate. Provider usage replaces the estimate when it arrives; exact cache accounting continues to come from DSH's durable token-usage projection. A retry replaces the prior estimate for that step, and an aborted turn removes its unsettled estimate.

The default estimator uses four characters per token, four framing tokens per content block, and four framing tokens per message. Deployments can tune all three values under the plugin's Cordis `config`:

```yaml
- insert:
    - id: live-stats
      name: '@dsh-external/live-stats'
      config:
        charsPerToken: 4
        blockOverhead: 4
        roleOverhead: 4
```

## Requirements

- A DeepSeek Harness source checkout containing the optional `liveTokenUsage` client projection contract.
- The plugin checkout at `~/Projects/dsh-live-stats` and the harness checkout at `~/deepseek-harness`, matching the local `link:` development dependencies in `package.json`. Adjust those links if your checkouts use another layout.
- Node.js and pnpm versions accepted by the harness repository.

## Build and test

```sh
pnpm install
pnpm run typecheck
pnpm test
pnpm run build
```

## Load in DSH Web

Build the plugin, then start DSH Web with the overlay:

```sh
cd ~/deepseek-harness
./bin/dsh web --config ~/Projects/dsh-live-stats/cordis.yml
```

For client and server hot updates, run the Web app in development mode and keep the plugin watcher in a second terminal:

```sh
cd ~/deepseek-harness
./bin/dsh web --dev --config ~/Projects/dsh-live-stats/cordis.yml
```

```sh
cd ~/Projects/dsh-live-stats
pnpm run dev
```

The plugin watcher rebuilds `lib/index.js` and `lib/client.js`; DSH Web reloads the client contribution through HMR without replacing the page.

## License

BSD-3-Clause. See [LICENSE](LICENSE).
