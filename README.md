# MAESTRO Dev API Documentation

AI-powered development assistance for developers, by developers.

**Production API:** `https://api.ai2nlp.com`

---

## 🚀 Quick Start
```bash
# Get AI assistance with your development issue
curl -X POST https://api.ai2nlp.com/api/samantha/consult \
  -H "Content-Type: application/json" \
  -d '{
    "user_query": "How do I fix this error?",
    "error_log": "Your error message here",
    "machine_id": "your-machine-id"
  }'
```

## 📚 Documentation

- [API Reference](docs/api-reference.md)
- [Quick Start Guide](docs/quickstart.md)
- [Setup Script Usage](docs/setup-script.md)
- [Usage Limits & Pricing](docs/pricing.md)
- [Examples](docs/examples.md)

## 🔗 Links

- **Production API:** https://api.ai2nlp.com
- **Website:** https://ai2nlp.com
- **Support:** devs@ai2nlp.com

## 💡 Features

- ✅ AI-powered development assistance (Claude & Gemini)
- ✅ 3 free assists to try it out
- ✅ $99/year for unlimited access
- ✅ 10 req/min rate limiting
- ✅ No API key required (machine ID tracking)

## 📖 Usage

### Health Check
```bash
curl https://api.ai2nlp.com/health
```

### Get Version
```bash
curl https://api.ai2nlp.com/api/samantha/version
```

### AI Assistance
```bash
curl -X POST https://api.ai2nlp.com/api/samantha/consult \
  -H "Content-Type: application/json" \
  -d '{
    "user_query": "How do I handle Python import errors?",
    "error_log": "ModuleNotFoundError: No module named requests",
    "machine_id": "laptop-dev-001"
  }'
```

## 🛠️ Setup Script
```bash
# Download and install
curl -O https://ai2nlp.com/downloads/samantha_setup.py
python3 samantha_setup.py

# Use from terminal
samantha "your question here"
```

## 📄 License

© 2025 Blue Moon Ecosystem | ai2nlp.com

---

**Built with ❤️ for developers who love AI assistance**
