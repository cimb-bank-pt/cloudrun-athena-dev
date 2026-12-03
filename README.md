# cloudrun-athena-dev

GitOps config for the Athena dev environment (`devx-cimb-ct-poc`,
`asia-southeast2`). One folder per app. `deploy-athena-cloudrun.sh dev`
walks every folder; `deploy-athena-cloudrun.sh dev <app>` deploys one.

| Path | Content |
| --- | --- |
| `env.conf` | Project, region, CREMA image location, Day-0 names (connector, Cloud SQL, buckets) |
| `aix-infra-litellm/service.yaml` | LiteLLM gateway |
| `aix-agent-financial-advisor/service.yaml` | Ofin agent |
| `aix-agent-financial-advisor/agentengine.yaml` | Session store spec (Day-0 only) |
| `aix-agent-financial-advisor/ragengine.yaml` | RAG corpus spec (Day-0 only) |

Rules:

- Manifests are applied as-is, so every value is concrete. Keep them in line
  with `env.conf`.
- Do not edit agent images by hand. The BUILD pipeline opens an image PR
  that pins the digest; the Platform Engineer merges it, and the merge starts
  the DEPLOY pipeline. The account and key secret come from the agent's
  Terraform (the IaC pipeline commits them with `[skip ci]`).
- `AGENT_ENGINE_ID` and `RAG_CORPUS_ID` are empty until the Day-0 bootstrap
  writes them. With empty values the agent uses in-memory sessions and
  reports the knowledge base as "not configured".
- `LITELLM_BASE_URL` uses the fixed Cloud Run URL form
  `https://aix-infra-litellm-<project number>.<region>.run.app`.

The pack lists 57 apps here; this repo has the two that ran in
`devx-cimb-ct-poc` on 24 Nov 2026. A new app = a new folder with any of
`listener.yaml`, `workerpool.yaml`, `service.yaml`, `job.yaml`, `crema.yaml`,
`trigger.yaml`, `scheduler.yaml`.
