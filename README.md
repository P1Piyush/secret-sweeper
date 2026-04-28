# 🧹 Secret Sweeper

<p align="center">
  <img src="https://img.shields.io/badge/Security-Pre--Commit-red.svg">
  <img src="https://img.shields.io/badge/DevSecOps-Ready-green.svg">
</p>

A blazing-fast, language-agnostic pre-commit hook that uses high-performance regular expressions to prevent hardcoded API keys, tokens, and passwords from ever making it into your Git history.

## 🚀 Usage
Add it to your `.pre-commit-config.yaml`:
```yaml
repos:
  - repo: https://github.com/P1Piyush/secret-sweeper
    rev: v1.0.0
    hooks:
      - id: secret-sweeper
```

## 🛡️ Supported Detections
- AWS Access Keys
- Stripe / PayPal API Keys
- Slack Bot Tokens
- Generic High-Entropy Passwords
