

## Runbook

**What it does:** loads yesterday's weather for Accra from Open-Meteo into Supabase
(`weather_daily` for Silver, `weather_features` for Gold).
**Schedule:** every day at 06:30 UTC, Prefect deployment `weather-pipeline/daily-weather`.
**Releases:** merge a pull request into `main`; GitHub Actions tests and deploys it.

| Task | How |
| --- | --- |
| See recent runs and logs | Prefect Cloud → Runs, filter by `weather-pipeline` |
| Run now | `uv run prefect deployment run 'weather-pipeline/daily-weather'` |
| Backfill a range | `uv run prefect deployment run 'weather-pipeline/daily-weather' -p start=YYYY-MM-DD -p end=YYYY-MM-DD` |
| Pause the schedule | Toggle the schedule off on the deployment page, or `uv run prefect deployment schedule pause 'weather-pipeline/daily-weather' SCHEDULE_ID` (find the ID with `schedule ls`) |
| Rotate the database password | Change it in Supabase, then update the `my-pipeline-database` Secret block. No code change |
| Run locally | `cp .env.example .env`, `uv sync`, `uv run my-pipeline` (SQLite) |

**Common failures**

| Error in the logs | Meaning | Action |
| --- | --- | --- |
| `TemporarySourceError` after 3 retries | The API is down | Nothing; the next run catches up |
| `missing fields: …` | The source changed shape | Check Bronze/the API docs, update the contract in a PR |
| `password authentication failed` | The credential changed | Update the Secret block |

**Known limitations:** the 7-day average counts rows, not calendar days, so it spans gaps.
Bronze isn't kept in production.