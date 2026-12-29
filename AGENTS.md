# ClutchD-Backend — Ride-hailing & roadside marketplace backend

## OVERVIEW
FastAPI + PostGIS + Redis + Celery backend for ClutchD (on-demand mechanic/garage dispatch, fleet management, spare-parts marketplace, partner billing, payments, chat, and FCM push notifications). Production API runs on the host via systemd (`clutchd-api.service`, `:8000`) behind Caddy (`:8080`); `docker-compose.yml` manages PostGIS and Redis by default.

## STRUCTURE
```
backend/
├── app/
│   ├── api/
│   │   ├── audit.py, deps.py
│   │   └── v1/          # 27 route modules aggregated by router.py (admin, auth, billing, card,
│   │                    # device_tokens, faq, favorites, fleet, garage_routes, jobs, marketplace,
│   │                    # matching_routes, notifications, offers, payments, profile, providers,
│   │                    # referral, reviews, safety, service, settings, tickets, token, uploads, vehicles)
│   ├── core/            # config.py (pydantic-settings), firebase.py, limiter.py (slowapi), redis_client.py, security.py
│   ├── db/              # async SQLAlchemy session.py, base.py
│   ├── models/          # 19 modules (user, mechanic, garage, seller, vehicle, fleet, job, provider_offer,
│   │                    # marketplace, payment, billing, review, dispute, chat, notification, device_token, audit_log, enums, new_models)
│   ├── schemas/         # 20 Pydantic schema modules
│   ├── services/        # auth_service, billing_service, job_service, mail_service, matching, offer_service,
│   │                    # payout_service, push_service, user_payload
│   ├── tasks/           # Celery worker (Redis broker; idle in prod while host API runs tasks inline)
│   ├── ws/              # WebSocket connection manager
│   ├── main.py          # FastAPI app, lifespan, middleware, /health, /api/chat/history/{job_id}, /ws, /ws/tracking/{job_id}
│   └── seed_admin_data.py
├── migrations/versions/ # 17 Alembic revisions
├── scripts/             # bootstrap_db.py, e2e_suite.py, makemigration.sh, migrate.sh
├── tests/               # 20 pytest modules (offers, matching, push, device tokens, chat, billing, fleet, admin, marketplace, PostGIS)
├── Dockerfile           # API image
├── Dockerfile.worker    # Celery worker image
└── requirements.txt
deploy/                  # api-watchdog, backup-cron, funnel-watchdog, ssh-lifeline scripts & systemd units
docs/BILLING_ROLLOUT.md  # Partner billing rollout & rollback runbook
docker-compose.yml       # Default: db (postgis:16-3.4 on :5434), redis (:6380). Profile `docker-api`: api (:8001->:8000), worker
render.yaml              # Render.com deploy config
Procfile                 # web + worker process types
```

## WHERE TO LOOK
| Need | File |
|------|------|
| App entry & WebSockets | `backend/app/main.py` |
| Route aggregation | `backend/app/api/v1/router.py` |
| Auth & tokens | `backend/app/core/security.py`, `backend/app/services/auth_service.py`, `backend/app/api/v1/auth.py`, `backend/app/api/v1/token.py` |
| Job dispatch & offers | `backend/app/services/job_service.py`, `matching.py`, `offer_service.py`, `backend/app/api/v1/{jobs,offers,matching_routes}.py` |
| Push notifications (FCM) | `backend/app/core/firebase.py`, `backend/app/services/push_service.py`, `backend/app/api/v1/device_tokens.py` |
| Partner billing | `backend/app/services/billing_service.py`, `backend/app/api/v1/billing.py`, `docs/BILLING_ROLLOUT.md` |
| Config & env flags | `backend/app/core/config.py` |
| Migrations | `backend/migrations/versions/` |
| Tests | `backend/tests/` |

## CONVENTIONS
- Async SQLAlchemy 2.0 with `asyncpg` (`config.py` auto-rewrites `postgresql://` to `postgresql+asyncpg://`)
- PostGIS via `geoalchemy2` for geospatial queries (`SEARCH_RADIUS_KM`, default 25 km)
- JWT auth (`python-jose` + `passlib`/`bcrypt<4.1`); Google OAuth via `authlib` (supports `GOOGLE_OAUTH_EXTRA_CLIENT_IDS` for native Android tokens)
- WebSocket auth uses `Sec-WebSocket-Protocol` carrying the JWT; `MECHANIC_LOCATION` relays live and throttles DB writes to 30s
- Static uploads served from `/static/uploads` with `Cache-Control: public, max-age=31536000, immutable`
- Rate limiting via `slowapi`; request body limit 10 MB; standardized JSON error format with `request_id`
- Payments: Stripe + Razorpay (supports `USE_MOCK_PAYMENTS`)
- Partner billing is gated behind `BILLING_ENABLED` (default `False`)
- `JWT_SECRET_KEY` in `docker-compose.yml` is required (`${JWT_SECRET_KEY:?...}` — no hardcoded fallback)

## KNOWN ISSUES / HYGIENE
1. **Minimal CI** — `.github/workflows/ci.yml` only checks install/compile; run `pytest` locally before merging.
2. **Orphaned function** — `job_service.assign_job_auto` has zero callers (check before refactoring or removing).
3. **Untracked media** — do not commit ad-hoc media archives/zips at repo root.
4. **Never commit secrets** — keep `.env`, Firebase service account JSON, and signing keys out of git.

## COMMANDS
```bash
# Start Postgres (PostGIS) + Redis
docker compose up -d

# Optionally run containerized API + worker
docker compose --profile docker-api up --build

# Run API locally (outside Docker)
cd backend && uvicorn app.main:app --reload --port 8000

# Run tests
cd backend && pytest -q

# Alembic migrations
cd backend && bash scripts/makemigration.sh "<message>"
cd backend && bash scripts/migrate.sh

# Celery worker
cd backend && celery -A app.tasks.worker.celery_app worker --loglevel=info

# Bootstrap DB
cd backend && python scripts/bootstrap_db.py
```
