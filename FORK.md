# Plane fork — AI chat module

This fork adds a self-hosted AI chat assistant (Twenty CRM style) to Plane CE.

## Branches

- `ai-chat` — our feature branch. This is what production builds from.
- The current security-update branch is based on release tag `v1.5.1`.
- When upgrading Plane: create a new branch from the new release tag,
  cherry-pick (or merge) the AI chat commit(s) onto it, build, deploy.

## Our changes (all additive — keep it that way)

### Backend (`apps/api`)
| File | Change |
|---|---|
| `plane/db/models/ai_chat.py` | NEW — `AIChatThread`, `AIChatMessage` |
| `plane/db/models/__init__.py` | +1 export line |
| `plane/db/migrations/0126_ai_chat.py` | NEW — hand-written migration (renumber when rebasing!) |
| `plane/db/migrations/0127_ai_chat_message_meta.py` | NEW — `meta` JSONField (tools_used/mutated flags) |
| `plane/app/views/ai_chat.py` | NEW — 5 workspace-scoped endpoints |
| `plane/app/views/__init__.py` | +1 re-export line |
| `plane/app/urls/ai_chat.py` | NEW — routes under `workspaces/<slug>/ai-chat/` |
| `plane/app/urls/__init__.py` | +2 lines (import + splat) |
| `plane/bgtasks/ai_chat_task.py` | NEW — Celery agent loop + 10 Plane tools (incl. `create_project`) |
| `plane/settings/common.py` | +1 line in `CELERY_IMPORTS` |
| `plane/utils/instance_config_variables/core.py` | +3 config keys (`AI_CHAT_API_KEY`, `AI_CHAT_BASE_URL`, `AI_CHAT_MODEL`) |

### Frontend (`apps/web`, `packages/services`)
| File | Change |
|---|---|
| `packages/services/src/ai/ai-chat.service.ts` | NEW — `AIChatService` |
| `packages/services/src/ai/index.ts` | +1 export line |
| `apps/web/store/ai-chat.store.ts` | NEW — mobx store (polling 2s while `processing`) |
| `apps/web/store/root.store.ts` | registration in constructor and sign-out reset |
| `apps/web/hooks/store/use-ai-chat.ts`, `index.ts` | NEW / +1 export |
| `apps/web/components/ai-chat/*` | NEW — dock panel, thread list, message list, composer |
| `apps/web/components/common/modal/global.tsx` | +8 lines (lazy mount `AIChatDock`) |
| `apps/web/caddy/Caddyfile` | gzip, immutable hashed assets, no-cache index |

## Merge rules for future updates

1. Never edit existing files beyond single registration lines (see tables above).
2. On rebase to a new Plane release:
   - re-check the touched `__init__.py` / `root.store.ts` / `global.tsx` / `core.py` files for upstream changes;
   - renumber the DB migrations to be the latest + fix their `dependencies`;
   - verify `CELERY_IMPORTS` still lists `plane.bgtasks.ai_chat_task`;
   - preserve the Caddy cache/compression rules when the web server configuration changes.
3. Build application images: `apps/api/Dockerfile.api` → backend (api, worker, beat-worker, migrator),
   `apps/web/Dockerfile.web` → frontend, `apps/live/Dockerfile.live` → live,
   `apps/space/Dockerfile.space` → space. Production uses hardened local tags for these
   services; admin/proxy remain on official images unless separately hardened.

## Runtime config

Set via env (or god-mode instance config — keys are registered):
- `AI_CHAT_API_KEY` — LLM API key (Kimi Code key works)
- `AI_CHAT_BASE_URL` — e.g. `https://api.kimi.com/coding/v1` (OpenAI-compatible)
- `AI_CHAT_MODEL` — e.g. `kimi-for-coding-highspeed`

## License

Upstream is AGPL-3.0; these changes inherit it.
