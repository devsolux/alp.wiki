# Deployment

ALP supports multiple deployment strategies for different environments
and scales.

## Docker

The recommended way to deploy ALP in production. Multi-stage builds
with CPU and GPU (NVIDIA CUDA, AMD ROCm) variants.

[Docker deployment](https://github.com/devsolux/alp/wiki/Deployment-Docker)

## systemd (Linux)

Run ALP as a managed system service on Linux servers.

[systemd setup](https://github.com/devsolux/alp/wiki/Deployment-Systemd)

## launchd (macOS)

Register ALP as a launch agent on macOS.

[launchd setup](https://github.com/devsolux/alp/wiki/Deployment-Launchd)

## API Server

Run ALP as an OpenAI-compatible HTTP server via `alp serve`.

[API server guide](https://github.com/devsolux/alp/wiki/Deployment-Api-Server)
