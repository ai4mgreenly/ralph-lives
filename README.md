# ralph-lives

Always-on Google Chat agent. Polls for messages, processes each through Claude, and streams responses back.

## Requirements

- Ruby
- `google-apis-chat_v1` and `googleauth` gems
- A Google service account with Google Chat API access

## Setup

```bash
export GOOGLE_CHAT_SPACE="spaces/XXXXXXXXX"
export GOOGLE_APPLICATION_CREDENTIALS="~/.secrets/your-key.json"
export GOOGLE_CHAT_USER="your-service-account@project.iam.gserviceaccount.com"
```

## Usage

```bash
./ralph-lives
./ralph-lives --reset-cursor   # set cursor to now and exit
```

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `GOOGLE_CHAT_SPACE` | *(required)* | Google Chat space name |
| `GOOGLE_APPLICATION_CREDENTIALS` | `~/.secrets/ikigai-dev-1982.iam.gserviceaccount.com` | Service account key path |
| `GOOGLE_CHAT_USER` | `ikigai@logic-refinery.com` | Service account email |
