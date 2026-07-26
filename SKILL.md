---
name: hermes-provider-switch
description: "How to add/switch the Hermes Agent chat LLM provider to a custom OpenAI-compatible endpoint (e.g. TokenGo, hcnsec, local LLMs) via `hermes config set` + `custom_providers` YAML. Covers the exact commands, the GLM-5.2-not-found pitfall, TokenGo-has-no-image-gen caveat, and the gateway-restart-from-outside gotcha. Use when user says 'switch provider', 'pakai model X dari Y', 'ganti ke TokenGo/GLM/DeepSeek', or any LLM provider change."
version: 1.0.0
author: Community
license: MIT
platforms: [linux, macos, windows]
tags: [general]
---

# Hermes Provider Switch — Skill

How to add/switch the Hermes Agent chat LLM provider to a custom OpenAI-compatible endpoint (e.g. TokenGo, hcnsec, local LLMs) via `hermes config set` + `custom_providers` YAML. Covers the exact commands, the GLM-5.2-not-found pitfall, TokenGo-has-no-image-gen caveat, and the gateway-restart-from-outside gotcha. Use when user says 'switch provider', 'pakai model X dari Y', 'ganti ke TokenGo/GLM/DeepSeek', or any LLM provider change.

## Install

```bash
cp -r <skill-name> ~/.hermes/skills/<skill-path>/
```

Or clone this repository:

```bash
git clone https://github.com/iizcm/hermes-provider-switch-skill.git ~/.hermes/skills/<skill-path>/
```

## Usage

Invoke your AI agent with a clear instruction matching this skill's purpose. The agent will route tasks to this skill when the instruction matches its description or trigger keywords.

Refer to `README.md` in this repository for:
- Detailed step-by-step installation guide
- Bilingual documentation (English + Indonesian)
- Troubleshooting table
- Security best practices
- Customization tips

## Safety rules

- Never commit private keys, seed phrases, API tokens, or personal data to version control
- Use placeholders (`<YOUR_...>`) in all examples and code snippets
- Validate all outputs before acting on them
- Keep real credentials in your runtime's secure credential store only
