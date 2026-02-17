# OpenClaw WhatsApp + Antigravity Integration

This repository contains the configuration and custom patches to run OpenClaw with WhatsApp and Google Antigravity (Claude Opus via Google).

## Setup

1.  **Clone OpenClaw**:
    ```bash
    git clone https://github.com/openclaw/openclaw.git
    cd openclaw
    pnpm install
    pnpm build
    ```

2.  **Apply Patch**:
    Copy `google.ts` to `src/agents/pi-embedded-runner/google.ts` in the OpenClaw directory to fix the JSON Schema compatibility issue with Google's API.

3.  **Configuration**:
    Copy `openclaw.json` to `~/.openclaw/openclaw.json`.

4.  **Run**:
    ```bash
    pnpm openclaw gateway --port 18789
    ```

## Features

-   **WhatsApp Integration**: Messages from authorized numbers are processed.
-   **Google Antigravity**: Uses Claude Opus models hosted on Google infrastructure.
-   **Local Gateway**: Runs securely on `localhost:18789`.
