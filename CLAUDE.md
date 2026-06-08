# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Docker-based automation for China Telecom's "Tianyi Cloud Computer" (天翼云电脑). Keeps the cloud PC alive, auto-completes daily point-earning tasks, and supports automatic reward redemption (~300 points/day). The keep-alive core comes from the `CtYun` project (base image `su3817807/ctyun:latest` running `dotnet CtYun.dll`); this repo adds cron-scheduled point tasks and a 24-hour restart mechanism.

## Build & Run

```bash
# Build image
docker build -t ctyun-auto-sign:v1 ./app

# Interactive deploy (prompts for username, password, data dir)
bash deploy.sh

# Parameterized deploy with custom cron expressions
bash deploy_cron.sh <user> <pass> "<pc_cron>" "<login_cron>" [-y]

# View logs
docker logs -f ctyun_sign_<APP_USER>

# Configure auto-redeem
docker exec -it ctyun_sign_<APP_USER> python3 /app/pc_login.py --config-redeem
```

No test suite, linter, or CI/CD pipeline exists.

## Architecture

**Two Python scripts** run as cron jobs inside the container:

- **`login_script.py`** — AI Chat point task. Logs into `eaichat.ctyun.cn` via DrissionPage (headless Chromium), solves numeric captchas with `ddddocr`, sends a random pre-set message to earn points. Cookie persistence at `/app/data/ctyun_cookies_<user>_.json`.

- **`pc_login.py`** — Cloud PC hang-up task + auto-redeem. Logs into `pc.ctyun.cn`, injects `localStorage.authData` and `web_device_code`, navigates to cloud PC, hangs for 80 minutes while monitoring point progress via network interception. After hang completes, triggers auto-redeem if configured. Redeem config stored in `/app/redeem_config.json` with schedule strategies (daily, interval, monthly). On successful redemption, writes restart timestamp to `/tmp/ctyun_restart_at`. Supports `--config-redeem` CLI flag for standalone config mode.

**`entrypoint.sh`** — Process manager. Generates/loads persistent `DEVICECODE` from `/app/data/.devicecode_<user>`, starts cron daemon, runs `dotnet CtYun.dll` in an infinite loop (2-min timeout on first run, 24-hour timeout after), monitors `/tmp/ctyun_restart_at` for scheduled restarts.

**Cron schedule** (in Dockerfile): `login_script.py` at 03:00 and 20:00; `pc_login.py` at 04:00 and 06:00 (Beijing time). Cron output redirected to PID 1's stdout for `docker logs` visibility.

## Shared Patterns

- Both Python scripts use `DrissionPage` (ChromiumPage) for headless browser automation
- Both implement `NumericOcrSolver` as a thread-safe singleton for captcha OCR
- Both read `APP_USER`, `APP_PASSWORD`, `RUNNING_IN_DOCKER` from environment variables
- Session data persisted to `/app/data/` (mounted volume)
- Python deps: `DrissionPage==4.0.4.19`, `ddddocr` (installed via pip in Dockerfile)
