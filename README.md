# Cloudflare prayers

Cloudflare agent skills and Workers rules packaged for pray.

Unofficial GitHub fork of [cloudflare/skills](https://github.com/cloudflare/skills), converted into [pray](https://github.com/kiskolabs/pray) packages. This repository is not affiliated with or endorsed by the upstream authors.

Upstream skills are Apache-2.0. Keep the Cloudflare license and notices.

Standing rules render into `AGENTS.md`. Situational procedures render as skills under `.agents/skills/`.

## Install pray

```sh
cargo install pray-cli --locked
```

Use pray 1.33.0 or newer.

## Use from a git source

```prayfile
prayfile "1"

source "cloudflare", git: "https://github.com/Prayfile/cloudflare-prayers.git", path: "prayers"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "prayfile/getting-started", "~> 0.1", export: "guidance"
  pray "prayfile/overview", "~> 0.1", export: "guidance"
  pray "prayfile/cloudflare-workers-rules", "~> 0.1", export: "guidance"
  pray "prayfile/agents-sdk", "~> 0.1", export: "guidance"
  pray "prayfile/artifacts", "~> 0.1", export: "guidance"
end

tree ".agents/skills" do
  pray "prayfile/cloudflare-workers-rules", "~> 0.1", export: "skill"
  pray "prayfile/agents-sdk", "~> 0.1", export: "skill"
  pray "prayfile/artifacts", "~> 0.1", export: "skill"
  pray "prayfile/basin", "~> 0.1", export: "skill"
  pray "prayfile/cf-cli", "~> 0.1", export: "skill"
  pray "prayfile/cloudflare", "~> 0.1", export: "skill"
  pray "prayfile/cloudflare-app-bootstrap", "~> 0.1", export: "skill"
  pray "prayfile/cloudflare-email-service", "~> 0.1", export: "skill"
  pray "prayfile/cloudflare-one", "~> 0.1", export: "skill"
  pray "prayfile/cloudflare-one-migrations", "~> 0.1", export: "skill"
  pray "prayfile/durable-objects", "~> 0.1", export: "skill"
  pray "prayfile/flagship", "~> 0.1", export: "skill"
  pray "prayfile/frameworks-on-cloudflare", "~> 0.1", export: "skill"
  pray "prayfile/gateway-workers", "~> 0.1", export: "skill"
  pray "prayfile/k2", "~> 0.1", export: "skill"
  pray "prayfile/nextjs-on-cloudflare", "~> 0.1", export: "skill"
  pray "prayfile/programmable-flow-protection", "~> 0.1", export: "skill"
  pray "prayfile/sandbox-migrate-to-next", "~> 0.1", export: "skill"
  pray "prayfile/sandbox-next", "~> 0.1", export: "skill"
  pray "prayfile/sandbox-stable", "~> 0.1", export: "skill"
  pray "prayfile/turnstile-spin", "~> 0.1", export: "skill"
  pray "prayfile/web-perf", "~> 0.1", export: "skill"
  pray "prayfile/workers-best-practices", "~> 0.1", export: "skill"
  pray "prayfile/workers-development", "~> 0.1", export: "skill"
  pray "prayfile/workers-profiling", "~> 0.1", export: "skill"
  pray "prayfile/wrangler", "~> 0.1", export: "skill"
end
```

## Use from a path checkout

```prayfile
prayfile "1"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "prayfile/getting-started", path: "../cloudflare-prayers/prayers/getting-started", export: "guidance"
  pray "prayfile/overview", path: "../cloudflare-prayers/prayers/overview", export: "guidance"
  pray "prayfile/cloudflare-workers-rules", path: "../cloudflare-prayers/prayers/cloudflare-workers-rules", export: "guidance"
  pray "prayfile/agents-sdk", path: "../cloudflare-prayers/prayers/agents-sdk", export: "guidance"
  pray "prayfile/artifacts", path: "../cloudflare-prayers/prayers/artifacts", export: "guidance"
end

tree ".agents/skills" do
  pray "prayfile/cloudflare-workers-rules", path: "../cloudflare-prayers/prayers/cloudflare-workers-rules", export: "skill"
  pray "prayfile/agents-sdk", path: "../cloudflare-prayers/prayers/agents-sdk", export: "skill"
  pray "prayfile/artifacts", path: "../cloudflare-prayers/prayers/artifacts", export: "skill"
  pray "prayfile/basin", path: "../cloudflare-prayers/prayers/basin", export: "skill"
  pray "prayfile/cf-cli", path: "../cloudflare-prayers/prayers/cf-cli", export: "skill"
  pray "prayfile/cloudflare", path: "../cloudflare-prayers/prayers/cloudflare", export: "skill"
  pray "prayfile/cloudflare-app-bootstrap", path: "../cloudflare-prayers/prayers/cloudflare-app-bootstrap", export: "skill"
  pray "prayfile/cloudflare-email-service", path: "../cloudflare-prayers/prayers/cloudflare-email-service", export: "skill"
  pray "prayfile/cloudflare-one", path: "../cloudflare-prayers/prayers/cloudflare-one", export: "skill"
  pray "prayfile/cloudflare-one-migrations", path: "../cloudflare-prayers/prayers/cloudflare-one-migrations", export: "skill"
  pray "prayfile/durable-objects", path: "../cloudflare-prayers/prayers/durable-objects", export: "skill"
  pray "prayfile/flagship", path: "../cloudflare-prayers/prayers/flagship", export: "skill"
  pray "prayfile/frameworks-on-cloudflare", path: "../cloudflare-prayers/prayers/frameworks-on-cloudflare", export: "skill"
  pray "prayfile/gateway-workers", path: "../cloudflare-prayers/prayers/gateway-workers", export: "skill"
  pray "prayfile/k2", path: "../cloudflare-prayers/prayers/k2", export: "skill"
  pray "prayfile/nextjs-on-cloudflare", path: "../cloudflare-prayers/prayers/nextjs-on-cloudflare", export: "skill"
  pray "prayfile/programmable-flow-protection", path: "../cloudflare-prayers/prayers/programmable-flow-protection", export: "skill"
  pray "prayfile/sandbox-migrate-to-next", path: "../cloudflare-prayers/prayers/sandbox-migrate-to-next", export: "skill"
  pray "prayfile/sandbox-next", path: "../cloudflare-prayers/prayers/sandbox-next", export: "skill"
  pray "prayfile/sandbox-stable", path: "../cloudflare-prayers/prayers/sandbox-stable", export: "skill"
  pray "prayfile/turnstile-spin", path: "../cloudflare-prayers/prayers/turnstile-spin", export: "skill"
  pray "prayfile/web-perf", path: "../cloudflare-prayers/prayers/web-perf", export: "skill"
  pray "prayfile/workers-best-practices", path: "../cloudflare-prayers/prayers/workers-best-practices", export: "skill"
  pray "prayfile/workers-development", path: "../cloudflare-prayers/prayers/workers-development", export: "skill"
  pray "prayfile/workers-profiling", path: "../cloudflare-prayers/prayers/workers-profiling", export: "skill"
  pray "prayfile/wrangler", path: "../cloudflare-prayers/prayers/wrangler", export: "skill"
end
```

Then:

```sh
pray install
pray verify
```

## Package catalog

- `prayfile/agents-sdk` - Cloudflare agents-sdk skill packaged for pray
- `prayfile/artifacts` - Cloudflare artifacts skill packaged for pray
- `prayfile/basin` - Cloudflare basin skill packaged for pray
- `prayfile/cf-cli` - Cloudflare cf-cli skill packaged for pray
- `prayfile/cloudflare-app-bootstrap` - Cloudflare cloudflare-app-bootstrap skill packaged for pray
- `prayfile/cloudflare-email-service` - Cloudflare cloudflare-email-service skill packaged for pray
- `prayfile/cloudflare-one-migrations` - Cloudflare cloudflare-one-migrations skill packaged for pray
- `prayfile/cloudflare-one` - Cloudflare cloudflare-one skill packaged for pray
- `prayfile/cloudflare-workers-rules` - Cloudflare cloudflare-workers-rules skill packaged for pray
- `prayfile/cloudflare` - Cloudflare cloudflare skill packaged for pray
- `prayfile/durable-objects` - Cloudflare durable-objects skill packaged for pray
- `prayfile/flagship` - Cloudflare flagship skill packaged for pray
- `prayfile/frameworks-on-cloudflare` - Cloudflare frameworks-on-cloudflare skill packaged for pray
- `prayfile/gateway-workers` - Cloudflare gateway-workers skill packaged for pray
- `prayfile/k2` - Cloudflare k2 skill packaged for pray
- `prayfile/nextjs-on-cloudflare` - Cloudflare nextjs-on-cloudflare skill packaged for pray
- `prayfile/programmable-flow-protection` - Cloudflare programmable-flow-protection skill packaged for pray
- `prayfile/sandbox-migrate-to-next` - Cloudflare sandbox-migrate-to-next skill packaged for pray
- `prayfile/sandbox-next` - Cloudflare sandbox-next skill packaged for pray
- `prayfile/sandbox-stable` - Cloudflare sandbox-stable skill packaged for pray
- `prayfile/turnstile-spin` - Cloudflare turnstile-spin skill packaged for pray
- `prayfile/web-perf` - Cloudflare web-perf skill packaged for pray
- `prayfile/workers-best-practices` - Cloudflare workers-best-practices skill packaged for pray
- `prayfile/workers-development` - Cloudflare workers-development skill packaged for pray
- `prayfile/workers-profiling` - Cloudflare workers-profiling skill packaged for pray
- `prayfile/wrangler` - Cloudflare wrangler skill packaged for pray

## Develop this repository

```sh
pray install
pray verify
pray package
```

Source prayers live under `prayers/<name>/`. Git install reads that path source. This repository does not publish a `prayers/v1/` catalog yet.
