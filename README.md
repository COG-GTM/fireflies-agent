# fireflies-agent

A FastAPI service that turns finished [Fireflies.ai](https://fireflies.ai) meeting transcripts into draft follow-up emails and posts them to a Slack channel. When Fireflies sends a `Transcription completed` webhook, the service fetches the transcript from the Fireflies GraphQL API, asks Claude (Anthropic) to write a follow-up email, and posts the draft to Slack. It does not send email.

## Prerequisites

- Python 3.11 or newer (Render pins 3.11.0) with the `venv` module. On Debian/Ubuntu: `sudo apt install python3 python3-venv`.
- For a real run: a Slack bot token (`chat:write`, `channels:read`, `groups:read`, bot invited to the channel), an Anthropic API key and a Fireflies API key.

## Configuration

Copy `.env.example` to `.env` and fill it in. The app reads these at import time and stops with `KeyError: '<NAME>'` if a required one is missing.

| Variable | Required | Notes |
| --- | --- | --- |
| `SLACK_BOT_TOKEN` | yes | Slack bot token (`xoxb-...`) |
| `ANTHROPIC_API_KEY` | yes | Anthropic API key |
| `FIREFLIES_API_KEY` | yes | Fireflies API key |
| `TARGET_CHANNEL_NAME` | no | Channel to post to; defaults to `granola-mena-apac` (`render.yaml` sets `fireflies-mena-apac`) |
| `TARGET_CHANNEL_ID` | no | Channel ID; skips the channel-name lookup when set |

`SLACK_APP_TOKEN` (listed in `PLAN.md`) is no longer used.

## Run locally

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # then replace the placeholder keys
python app.py          # serves on http://localhost:8000
```

`uvicorn app:app --port 8000` also works. With the placeholder keys from `.env.example` the server starts and `/health` answers, but processing a meeting fails at the Fireflies call.

Check it from another terminal:

```bash
curl localhost:8000/health
# {"status":"healthy","service":"fireflies-slack-agent"}

curl -X POST localhost:8000/webhook/fireflies \
  -H 'Content-Type: application/json' \
  -d '{"meetingId": "<fireflies transcript id>", "eventType": "Transcription completed"}'
```

The second call uses the real Fireflies, Anthropic and Slack APIs and posts to the configured channel. Events other than `Transcription completed` return `{"status":"ignored",...}`. A `"status":"success"` response does not prove the Slack post went through: Slack errors are only logged, so check the server output for `Posted email draft to Slack channel` (or `Error posting to Slack`).

To receive real webhooks locally, expose port 8000 with a tunnel and set the Fireflies webhook URL to `https://<tunnel>/webhook/fireflies` (`POST /` is handled the same way). The app does not verify who sent a webhook, so anyone who has the URL can trigger Fireflies lookups and Slack posts: keep the tunnel up only while testing.

## Run with Docker

The build copies the whole checkout into the image, including `.env` if it exists (there is no `.dockerignore`). Keep the keys outside the checkout and pass them at run time:

```bash
[ -f .env ] && mv .env ../fireflies-agent.env   # reuse the keys from the local setup
cp -n .env.example ../fireflies-agent.env       # or start from the template, then fill in the keys
docker build -t fireflies-agent .
docker run --rm --env-file ../fireflies-agent.env -p 8000:8000 fireflies-agent
```

## Deploy

`render.yaml` defines the Render web service (`uvicorn app:app --host 0.0.0.0 --port $PORT`). Set `SLACK_BOT_TOKEN`, `ANTHROPIC_API_KEY` and `FIREFLIES_API_KEY` in the Render dashboard, then point the Fireflies webhook at `https://<service>.onrender.com/webhook/fireflies`. As with a tunnel, the public URL accepts webhooks from any caller, since the app does not verify the sender.

## Tests

The repository has no automated tests.
