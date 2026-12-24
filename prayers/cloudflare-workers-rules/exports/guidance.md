## Cloudflare Workers rules

- Prefer retrieval of current Cloudflare documentation over pre-training;
- Use the project's installed versions, generated types, and compatibility settings as the baseline;
- Keep compatibility dates current; use today's date for new Workers and review compatibility changes before updating existing Workers;
- Enable `observability.enabled` and `observability.traces.enabled` for production Workers; the top-level setting alone does not enable traces;
- Run `wrangler types` after changing bindings in Wrangler configuration;
- Use the `workers-best-practices` skill for runtime patterns and the `wrangler` skill for CLI and deployment configuration;

Related: procedures, examples, and source rationale live in the `cloudflare-workers-rules` skill.
