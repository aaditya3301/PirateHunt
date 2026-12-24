# PirateHunt

An experimental sports-broadcast piracy-detection dashboard and backend, combining fingerprint matching, candidate discovery, model-assisted verification, and draft notice tracking.

## Stack

Python / FastAPI, PostgreSQL, Redis, SQLAlchemy, Next.js dashboard and optional FFmpeg. The repository includes synthetic/mock discovery data, scripts and unit tests.

## Local development

Create an isolated Python environment, install project dependencies using the instructions in `pyproject.toml`, and configure a local test database and Redis. Run the backend on loopback. In the `dashboard/` directory run `npm ci` and `npm run dev`.

Use authorized test media and synthetic data. The API and WebSocket routes require authenticated access controls, rate limits and tenant review before any public deployment; the Next.js 14 dashboard needs a planned major-version upgrade.

Detection results are preliminary and do not establish infringement. Any notices are drafts requiring human verification of ownership and authorization, and legal review before sending; do not activate automatic outreach or upload third-party protected recordings. Original project documentation identifies an MIT license; confirm before redistribution.
