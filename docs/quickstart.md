# Quick Start Guide

Get up and running with MAESTRO Dev API in under 5 minutes.

## Option 1: Direct API Call (Fastest)
```bash
curl -X POST https://api.ai2nlp.com/api/samantha/consult \
  -H "Content-Type: application/json" \
  -d '{
    "user_query": "How do I fix a Python import error?",
    "error_log": "ModuleNotFoundError: No module named requests",
    "machine_id": "my-laptop"
  }'
```

## Option 2: Setup Script (Recommended)

### 1. Download Setup Script
```bash
curl -O https://ai2nlp.com/downloads/samantha_setup.py
```

### 2. Run Setup
```bash
python3 samantha_setup.py
```

This will:
- Install the `samantha` command globally
- Generate your unique machine ID
- Configure the API endpoint

### 3. Use from Terminal
```bash
samantha "How do I fix this error?"
```

With error log:
```bash
samantha "Debug this error" --error "ModuleNotFoundError: No module named requests"
```

## Your First Query

Try asking MAESTRO for help:
```bash
curl -X POST https://api.ai2nlp.com/api/samantha/consult \
  -H "Content-Type: application/json" \
  -d '{
    "user_query": "What is MAESTRO and how can it help me?",
    "error_log": "",
    "machine_id": "test-001"
  }'
```

## Understanding the Response
```json
{
  "status": "success",
  "response": "AI-generated assistance...",
  "assist_count": 1,          // How many assists you've used
  "assists_remaining": 2,     // Free assists remaining
  "has_unlimited": false,     // Unlimited tier status
  "ai_provider": "Claude"     // Which AI answered (Claude or Gemini)
}
```

## Usage Limits

- **Free Tier:** 3 assists per machine
- **Unlimited Tier:** $99/year, unlimited assists
- **Rate Limit:** 10 requests per minute per IP

## Next Steps

- [API Reference](api-reference.md) - Complete API documentation
- [Examples](examples.md) - Code samples in various languages
- [Pricing](pricing.md) - Usage limits and upgrade options

## Support

Questions? Email: devs@ai2nlp.com
