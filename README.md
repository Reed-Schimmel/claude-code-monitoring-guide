# Claude Code ROI Measurement Guide

A comprehensive guide to measuring the return on investment for Claude Code implementation in your development organization.

## Overview

This repository contains a complete walkthrough for setting up telemetry, measuring costs, tracking productivity, and calculating ROI for Claude Code usage. Whether you're an individual developer or managing a large engineering team, this guide provides the tools and metrics needed to make data-driven decisions about AI coding assistance.

## What's Included

- **Telemetry Setup**: Complete Prometheus and OpenTelemetry configuration
- **LiteLLM Proxy**: API proxy for routing requests through AWS Bedrock with logging and spend tracking
- **Cost Analysis**: Real usage patterns and pricing breakdowns across different plans
- **Productivity Metrics**: Key indicators for measuring developer efficiency
- **ROI Calculations**: Framework for calculating return on investment
- **Automated Reporting**: Integration with Linear for comprehensive productivity reports

## Key Metrics Tracked

- **Cost Metrics**: Total spend, cost per session, cost by model
- **Token Usage**: Input/output tokens, cache efficiency
- **Productivity**: PR count, commit frequency, session duration
- **Team Analytics**: Usage by developer, adoption rates

## Contents

- [`claude_code_roi_full.md`](claude_code_roi_full.md) - Complete implementation guide
- [`docker-compose.yml`](docker-compose.yml), [`prometheus.yml`](prometheus.yml), [`otel-collector-config.yaml`](otel-collector-config.yaml) - Docker Compose and metrics collection setup
- [`litellm_config.yaml`](litellm_config.yaml), [`litellm.Dockerfile`](litellm.Dockerfile) - LiteLLM proxy configuration
- [`sample-report-output.md`](sample-report-output.md) - Example automated reports
- [`report-generation-prompt.md`](report-generation-prompt.md) - Prompt template for generating productivity reports

## Getting Started

Read the complete guide in [`claude_code_roi_full.md`](claude_code_roi_full.md) for detailed setup instructions, real-world examples, and actionable insights for your organization.

## LiteLLM Proxy Setup

The stack includes a [LiteLLM](https://docs.litellm.ai/) proxy that routes API requests through AWS Bedrock. This gives you a single endpoint with request logging, spend tracking, and a web UI for inspecting traffic.

### Prerequisites

- An AWS SSO profile configured locally (run `aws sso login --profile <your-profile>` to authenticate)
- Docker Compose v2.17+ (required for `additional_contexts` in the build)

### Configuration

1. **Set your AWS profile** in `docker-compose.yml` under the `litellm` service:
   ```yaml
   environment:
     - AWS_PROFILE=<your-aws-sso-profile>
     - AWS_REGION=us-east-1
   ```

2. **Customize models** in `litellm_config.yaml`. The default config uses a wildcard to pass through all Bedrock models:
   ```yaml
   model_list:
     - model_name: "bedrock/*"
       litellm_params:
         model: "bedrock/*"
         custom_llm_provider: bedrock
   ```

3. **Build and start** the services:
   ```bash
   docker-compose up -d --build litellm
   ```

### How It Works

The LiteLLM container copies your `~/.aws` directory into the image at build time (via `litellm.Dockerfile`). This gives the container its own isolated copy of your AWS credentials — it won't interfere with boto3/CLI sessions on your host.

### Access

| Service | URL |
|---------|-----|
| LiteLLM Proxy API | `http://localhost:4000` |
| LiteLLM UI | `http://localhost:4000/ui` |

Default API key: `sk-litellm-master-key` (set in `litellm_config.yaml` under `general_settings.master_key`)

### Refreshing AWS Credentials

SSO tokens are copied at build time and will eventually expire. To refresh:

```bash
aws sso login --profile <your-aws-sso-profile>
docker-compose up -d --build litellm
```

### Wiping and Rebuilding

To start fresh (reset the database and rebuild the image):

```bash
docker-compose down litellm litellm-db
docker volume rm claude-code-monitoring-guide_litellm_db_data
docker-compose up -d --build litellm
```

## Contributing

This guide is based on real-world implementation experience. If you have additional insights or improvements, please feel free to create an issue / PR.

This guide was written by [Kashyap Coimbatore Murali](https://www.linkedin.com/in/kashyap-murali/)
