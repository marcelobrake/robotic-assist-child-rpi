# AGENT.md — Robotic Assist Child Raspberry Pi Client

## Repository purpose

This repository contains the Raspberry Pi client for the Robotic Assist Child project.

The Raspberry Pi client will eventually support:

- local display;
- local microphone;
- local speaker;
- robot face rendering;
- backend HTTP communication;
- backend WebSocket communication;
- appliance mode.

The backend server owns business logic, prompts, memory, authentication, model calls, safety rules and orchestration.

Do not put business logic in the Raspberry Pi client.

---

## Current project state

The project has four repositories:

- `robotic-assist-child-prompts`
- `robotic-assist-child-server`
- `robotic-assist-child-mobile`
- `robotic-assist-child-rpi`

Work must be done on the `develop` branch unless explicitly instructed otherwise.

---

## Mandatory stack

Use:

```text
Python 3.13+
```

All dependencies must use stable pinned versions.

Do not use dependency ranges.

Correct:

```text
httpx==x.y.z
websockets==x.y.z
python-dotenv==x.y.z
```

Incorrect:

```text
httpx
httpx>=x.y.z
```

---

## Client responsibility

The Raspberry Pi client may:

- connect to the API Gateway;
- call backend healthcheck;
- authenticate or use a configured device token;
- open WebSocket session;
- send client events;
- render placeholder display;
- expose audio/display placeholders for future phases.

The Raspberry Pi client must not:

- call OpenRouter directly;
- call ElevenLabs directly;
- access PostgreSQL;
- access MongoDB;
- access Redis;
- load prompt files;
- implement safety rules;
- implement memory logic;
- decide model behavior;
- store API provider keys.

---

## Backend access

The RPI client must call the API Gateway.

Default environment:

```env
API_BASE_URL=http://localhost:8080
WS_BASE_URL=ws://localhost:8080
```

Do not call the backend server directly unless explicitly configured for local development.

---

## Expected structure

```text
.
├── README.md
├── pyproject.toml
├── requirements.txt
├── requirements-dev.txt
├── .env.example
└── src/
    └── robotic_assist_child_rpi/
        ├── main.py
        ├── display/
        ├── audio/
        ├── client/
        └── config/
```

Suggested files:

```text
src/robotic_assist_child_rpi/config/settings.py
src/robotic_assist_child_rpi/client/http_client.py
src/robotic_assist_child_rpi/client/websocket_client.py
src/robotic_assist_child_rpi/display/renderer.py
src/robotic_assist_child_rpi/audio/microphone.py
src/robotic_assist_child_rpi/audio/speaker.py
```

---

## Phase 1 features

Implement only:

- config loading from `.env` and environment variables;
- HTTP client for `/v1/health/live`;
- HTTP client for `/v1/health/ready`;
- basic WebSocket client for `/v1/ws/sessions/{session_id}`;
- placeholder display renderer;
- placeholder microphone;
- placeholder speaker;
- simple CLI entrypoint.

Do not implement real audio capture unless explicitly requested.

Do not implement real audio playback unless explicitly requested.

Do not implement real display rendering unless explicitly requested.

Do not implement image generation UI unless explicitly requested.

---

## Environment variables

Create `.env.example`:

```env
APP_NAME=robotic-assist-child-rpi
APP_ENV=dev
LOG_LEVEL=INFO

API_BASE_URL=http://localhost:8080
WS_BASE_URL=ws://localhost:8080

DEVICE_ID=rpi_local
SESSION_ID=session_rpi_local
CLIENT_TYPE=raspberry

AUTH_TOKEN=
```

---

## API contracts

Use snake_case payloads.

Text interaction request, when implemented:

```json
{
  "session_id": "session_rpi_local",
  "client_type": "raspberry",
  "input_text": "Olá, Cubinho!",
  "metadata": {
    "device_id": "rpi_local",
    "locale": "pt-BR"
  }
}
```

WebSocket event example:

```json
{
  "type": "state",
  "session_id": "session_rpi_local",
  "value": "thinking",
  "created_at": "2026-06-07T20:00:00Z"
}
```

---

## Logging

Use structured logs when possible.

Do not log:

- tokens;
- passwords;
- API keys;
- audio;
- sensitive child data.

---

## Future compatibility

Keep the client prepared for:

- Raspberry Pi OS;
- small HDMI display;
- USB microphone;
- USB speaker;
- I2S amplifier;
- kiosk/appliance mode;
- local face rendering;
- audio capture;
- audio playback.

Do not make hardware-specific choices in Phase 1 unless explicitly requested.

Use abstractions for display and audio.

---

## Code quality

Use:

- typed Python;
- clear modules;
- small functions;
- isolated client classes;
- environment-based configuration;
- no business logic in display/audio modules.

---

## Tests and validation

Create tests for:

```text
config loading
HTTP client construction
WebSocket client construction
```

If tests are not implemented in Phase 1, document manual validation clearly.

---

## Change policy

Do not commit automatically.

Before finishing, report:

- files created;
- files modified;
- commands run;
- tests run;
- known limitations.

---

## Expected commands

Install:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run:

```bash
python -m robotic_assist_child_rpi.main
```

---

## Final reminder

The Raspberry Pi client is an appliance interface.

The backend is the brain.

Keep this repository thin, hardware-aware, replaceable and safe.
