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

source "cloudflare", git: "https://github.com/Prayfile/cloudflare-prayers.git", distribution: "prayers"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "cloudflare/getting-started", "~> 0.1", export: "guidance"
  pray "cloudflare/overview", "~> 0.1", export: "guidance"
  pray "cloudflare/cloudflare-workers-rules", "~> 0.1", export: "guidance"
  pray "cloudflare/agents-sdk", "~> 0.1", export: "guidance"
  pray "cloudflare/artifacts", "~> 0.1", export: "guidance"
end

tree ".agents/skills" do
  pray "cloudflare/agents-sdk", "~> 0.1", export: "skill"
  pray "cloudflare/artifacts", "~> 0.1", export: "skill"
  pray "cloudflare/basin", "~> 0.1", export: "skill"
  pray "cloudflare/cf-cli", "~> 0.1", export: "skill"
  pray "cloudflare/cloudflare", "~> 0.1", export: "skill"
  pray "cloudflare/cloudflare-app-bootstrap", "~> 0.1", export: "skill"
  pray "cloudflare/cloudflare-email-service", "~> 0.1", export: "skill"
  pray "cloudflare/cloudflare-one", "~> 0.1", export: "skill"
  pray "cloudflare/cloudflare-one-migrations", "~> 0.1", export: "skill"
  pray "cloudflare/cloudflare-workers-rules", "~> 0.1", export: "skill"
  pray "cloudflare/durable-objects", "~> 0.1", export: "skill"
  pray "cloudflare/flagship", "~> 0.1", export: "skill"
  pray "cloudflare/frameworks-on-cloudflare", "~> 0.1", export: "skill"
  pray "cloudflare/gateway-workers", "~> 0.1", export: "skill"
  pray "cloudflare/k2", "~> 0.1", export: "skill"
  pray "cloudflare/nextjs-on-cloudflare", "~> 0.1", export: "skill"
  pray "cloudflare/programmable-flow-protection", "~> 0.1", export: "skill"
  pray "cloudflare/sandbox-migrate-to-next", "~> 0.1", export: "skill"
  pray "cloudflare/sandbox-next", "~> 0.1", export: "skill"
  pray "cloudflare/sandbox-stable", "~> 0.1", export: "skill"
  pray "cloudflare/turnstile-spin", "~> 0.1", export: "skill"
  pray "cloudflare/web-perf", "~> 0.1", export: "skill"
  pray "cloudflare/workers-best-practices", "~> 0.1", export: "skill"
  pray "cloudflare/workers-development", "~> 0.1", export: "skill"
  pray "cloudflare/workers-profiling", "~> 0.1", export: "skill"
  pray "cloudflare/wrangler", "~> 0.1", export: "skill"
end
```

## Use from a path checkout

```prayfile
prayfile "1"

source "cloudflare", path: "../cloudflare-prayers/prayers"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "cloudflare/getting-started", "~> 0.1", export: "guidance"
  pray "cloudflare/overview", "~> 0.1", export: "guidance"
  pray "cloudflare/cloudflare-workers-rules", "~> 0.1", export: "guidance"
  pray "cloudflare/agents-sdk", "~> 0.1", export: "guidance"
  pray "cloudflare/artifacts", "~> 0.1", export: "guidance"
end

tree ".agents/skills" do
  pray "cloudflare/agents-sdk", "~> 0.1", export: "skill"
  pray "cloudflare/artifacts", "~> 0.1", export: "skill"
  pray "cloudflare/basin", "~> 0.1", export: "skill"
  pray "cloudflare/cf-cli", "~> 0.1", export: "skill"
  pray "cloudflare/cloudflare", "~> 0.1", export: "skill"
  pray "cloudflare/cloudflare-app-bootstrap", "~> 0.1", export: "skill"
  pray "cloudflare/cloudflare-email-service", "~> 0.1", export: "skill"
  pray "cloudflare/cloudflare-one", "~> 0.1", export: "skill"
  pray "cloudflare/cloudflare-one-migrations", "~> 0.1", export: "skill"
  pray "cloudflare/cloudflare-workers-rules", "~> 0.1", export: "skill"
  pray "cloudflare/durable-objects", "~> 0.1", export: "skill"
  pray "cloudflare/flagship", "~> 0.1", export: "skill"
  pray "cloudflare/frameworks-on-cloudflare", "~> 0.1", export: "skill"
  pray "cloudflare/gateway-workers", "~> 0.1", export: "skill"
  pray "cloudflare/k2", "~> 0.1", export: "skill"
  pray "cloudflare/nextjs-on-cloudflare", "~> 0.1", export: "skill"
  pray "cloudflare/programmable-flow-protection", "~> 0.1", export: "skill"
  pray "cloudflare/sandbox-migrate-to-next", "~> 0.1", export: "skill"
  pray "cloudflare/sandbox-next", "~> 0.1", export: "skill"
  pray "cloudflare/sandbox-stable", "~> 0.1", export: "skill"
  pray "cloudflare/turnstile-spin", "~> 0.1", export: "skill"
  pray "cloudflare/web-perf", "~> 0.1", export: "skill"
  pray "cloudflare/workers-best-practices", "~> 0.1", export: "skill"
  pray "cloudflare/workers-development", "~> 0.1", export: "skill"
  pray "cloudflare/workers-profiling", "~> 0.1", export: "skill"
  pray "cloudflare/wrangler", "~> 0.1", export: "skill"
end
```

Then:

```sh
pray install
pray verify
```

## Package catalog

- `cloudflare/agents-sdk` - Cloudflare agents-sdk skill: Build, debug, or review Cloudflare Agents SDK applications using the agents package.
- `cloudflare/artifacts` - Cloudflare artifacts skill: Build, debug, or review code that uses Cloudflare Artifacts, Git-compatible versioned storage, from Workers, the REST AP
- `cloudflare/basin` - Cloudflare basin skill: Build and troubleshoot Cloudflare Basin analytics workflows with Basin Pipelines, Basin Catalog, and Basin SQL. Use for
- `cloudflare/cf-cli` - Cloudflare cf-cli skill: Cloudflare's official cf CLI (1.0, generally available) — the recommended default CLI for all new and existing Cloudflar
- `cloudflare/cloudflare` - Cloudflare cloudflare skill: Discover and choose Cloudflare products for apps, APIs, AI agents, storage, networking, and security. Use for architectu
- `cloudflare/cloudflare-app-bootstrap` - Cloudflare cloudflare-app-bootstrap skill: Get a Cloudflare Workers app to a working local request by connecting its bindings, secrets, and initial data, then veri
- `cloudflare/cloudflare-email-service` - Cloudflare cloudflare-email-service skill: Implement or troubleshoot Cloudflare Email Sending and Email Routing integrations and their delivery configuration.
- `cloudflare/cloudflare-one` - Cloudflare cloudflare-one skill: Design, configure, troubleshoot, or review Cloudflare One Zero Trust and SASE deployments. Use cloudflare-one-migrations
- `cloudflare/cloudflare-one-migrations` - Cloudflare cloudflare-one-migrations skill: Assess and plan migrations from existing VPN, SWG, or SASE platforms to Cloudflare One, including policy mapping, parity
- `cloudflare/cloudflare-workers-rules` - Cloudflare Workers standing rules from rules/workers.mdc
- `cloudflare/durable-objects` - Cloudflare durable-objects skill: Build, debug, or review Cloudflare Durable Objects code for persistent state and coordination.
- `cloudflare/flagship` - Cloudflare flagship skill: Build, debug, or review code that uses Cloudflare Flagship feature flags from Workers, OpenFeature SDKs, the evaluation
- `cloudflare/frameworks-on-cloudflare` - Cloudflare frameworks-on-cloudflare skill: Build, migrate, and deploy web-framework applications on Cloudflare Workers. Use when a framework project such as Astro,
- `cloudflare/gateway-workers` - Cloudflare gateway-workers skill: Build, debug, or review Cloudflare Workers invoked by the Forward action in Gateway HTTP policies, including the Gateway
- `cloudflare/k2` - Cloudflare k2 skill: Build and troubleshoot Cloudflare K2 or K2 Streams durable logs. Use for stream setup, producing from Workers or HTTP, c
- `cloudflare/nextjs-on-cloudflare` - Cloudflare nextjs-on-cloudflare skill: Build, migrate, and deploy Next.js apps on Cloudflare Workers with vinext. Use when starting a Next.js project on Cloudf
- `cloudflare/programmable-flow-protection` - Cloudflare programmable-flow-protection skill: Write, verify, test, debug, review, or deploy Cloudflare Programmable Flow Protection (PFP) programs, C compiled to eBPF
- `cloudflare/sandbox-migrate-to-next` - Cloudflare sandbox-migrate-to-next skill: Migrate Cloudflare Sandbox apps from stable @cloudflare/sandbox to @cloudflare/sandbox@next (SDK 1.0 preview). Use sandb
- `cloudflare/sandbox-next` - Cloudflare sandbox-next skill: Build or maintain Cloudflare Sandbox apps on @cloudflare/sandbox@next (SDK 1.0 preview). Use sandbox-migrate-to-next whe
- `cloudflare/sandbox-stable` - Cloudflare sandbox-stable skill: Build or maintain Cloudflare Sandbox apps on the stable @cloudflare/sandbox package. Use sandbox-next for preview apps a
- `cloudflare/turnstile-spin` - Cloudflare turnstile-spin skill: Set up, repair, or migrate to Cloudflare Turnstile bot verification in an existing frontend and backend, including serve
- `cloudflare/web-perf` - Cloudflare web-perf skill: Audit, diagnose, or optimize website loading and interaction performance, Core Web Vitals, and Lighthouse performance sc
- `cloudflare/workers-best-practices` - Cloudflare workers-best-practices skill: Cloudflare Workers best practices for production applications. Use when writing, reviewing, or configuring Workers.
- `cloudflare/workers-development` - Cloudflare workers-development skill: Run, inspect, and debug Cloudflare Workers during local development with cf dev, wrangler dev, or the Cloudflare Vite pl
- `cloudflare/workers-profiling` - Cloudflare workers-profiling skill: Profile or debug CPU usage and memory allocation in deployed Cloudflare Workers and Durable Objects. Then use this infor
- `cloudflare/wrangler` - Cloudflare wrangler skill: Run or troubleshoot Wrangler CLI commands in existing projects that still have a wrangler.jsonc, wrangler.json, or wrang

## Develop this repository

```sh
pray install
pray verify
pray package
```

Source prayers live under `prayers/<name>/`. Git install reads the published `prayers/v1/` catalog.
