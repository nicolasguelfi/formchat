# FormChat - Dynamic Form Chatbot

## 🎯 Overview

FormChat is an intelligent chatbot system that guides users through dynamic form completion using advanced AI agents. The system leverages JSON Schema configuration with custom extensions to create sophisticated, conditional forms with real-time validation and calculations.

## 🏗️ Architecture

### **Technology Stack**
- **Backend**: LangGraph + LangChain (Multi-agent orchestration)
- **Frontend**: LobeChat (Modern chat interface with custom plugins)
- **Database**: PostgreSQL + Redis (Data persistence and caching)
- **Deployment**: Railway (Cloud deployment)
- **Configuration**: JSON Schema + Pydantic (Dynamic validation)

### **Key Features**
- 🤖 **Multi-Agent System**: Specialized agents for orchestration, validation, calculation, and file processing
- 📝 **Dynamic Forms**: JSON Schema-driven forms with conditional logic and calculations
- 🔌 **Plugin Architecture**: Modular LobeChat plugins for enhanced functionality
- ⚡ **Real-time Communication**: WebSocket integration for instant feedback
- 🌍 **Multi-language Support**: Internationalization with dynamic translation
- 🔒 **RGPD Compliance**: Built-in data protection and privacy controls
- 📊 **Google Integration**: Automatic export to Google Sheets and Drive

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- Node.js 18+ (for LobeChat frontend)
- PostgreSQL 14+
- Redis 6+

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/your-username/formchat.git
cd formchat
```

2. **Backend Setup**

#### Option A: Script Automatique (Recommandé pour débuter)
```bash
./setup-dev.sh
```

#### Option B: Installation Manuelle avec requirements.txt
```bash
# Using uv (recommended)
uv venv
uv pip install -r requirements.txt
uv pip install -r requirements-dev.txt

# Or using pip
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

#### Option C: Installation Moderne avec pyproject.toml
```bash
# Installation complète en mode développement
uv pip install -e ".[dev]"
```

3. **Frontend Setup**
```bash
cd frontend
npm install
```

4. **Database Setup**
```bash
# Start PostgreSQL and Redis
# Configure database connection in config/database.yaml
uv run python scripts/setup_database.py
```

5. **Run the Application**
```bash
# Start backend
uv run python backend/main.py

# Start frontend (in another terminal)
cd frontend
npm run dev
```

## 📋 Project Structure

```
formchat/
├── backend/                    # LangGraph + LangChain backend
│   ├── agents/                # Multi-agent system
│   ├── config/                # JSON Schema parser and validation
│   ├── models/                # Data models and schemas
│   ├── services/              # Business logic services
│   └── api/                   # FastAPI endpoints + WebSocket
├── frontend/                   # LobeChat frontend
│   ├── plugins/               # Custom FormChat plugins
│   ├── themes/                # UI themes and personas
│   └── integrations/          # LangGraph connectors
├── config/                     # Configuration files
│   ├── forms/                 # JSON Schema form definitions
│   ├── schemas/               # Validation schemas
│   ├── locales/               # Translation files
│   └── lobechat/              # LobeChat configuration
├── storage/                    # File storage and sessions
├── deployment/                 # Docker and Railway configs
└── docs/                      # Documentation
```

## 🔧 Configuration

### JSON Schema Extensions

FormChat extends JSON Schema with custom properties:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Registration Form",
  "properties": {
    "email": {
      "type": "string",
      "format": "email",
      "title": "Email Address"
    },
    "age": {
      "type": "integer",
      "minimum": 18,
      "maximum": 100,
      "title": "Age"
    }
  },
  "x-calculations": {
    "eligibility_score": {
      "formula": "age >= 18 ? 100 : 0",
      "description": "Calculate eligibility based on age"
    }
  },
  "x-conditional": {
    "additional_info": {
      "condition": "age >= 65",
      "action": "show",
      "message": "Additional information required for seniors"
    }
  },
  "x-persona": {
    "name": "Marie",
    "avatar": "professional_woman",
    "tone": "friendly_professional",
    "language": "fr"
  }
}
```

### Environment Variables

Create a `.env` file in the root directory:

```bash
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/formchat
REDIS_URL=redis://localhost:6379

# AI Models
OPENAI_API_KEY=your_openai_key
ANTHROPIC_API_KEY=your_anthropic_key
GOOGLE_AI_API_KEY=your_google_key

# Google Integration
GOOGLE_SHEETS_CREDENTIALS=path/to/credentials.json
GOOGLE_DRIVE_FOLDER_ID=your_folder_id

# Security
SECRET_KEY=your_secret_key
ENCRYPTION_KEY=your_encryption_key

# Deployment
RAILWAY_ENVIRONMENT=production
```

## 🤖 Agent System

### Available Agents

1. **Form Orchestrator**: Manages conversation flow and form progression
2. **Field Validator**: Validates user input with real-time feedback
3. **Calculation Engine**: Performs dynamic calculations based on form data
4. **File Processor**: Handles file uploads and processing
5. **Export Manager**: Manages data export to Google services

### Adding Custom Agents

```python
from backend.agents.base_agent import BaseAgent

class CustomAgent(BaseAgent):
    def __init__(self, config: Dict[str, Any]):
        super().__init__("custom_agent", config)
    
    async def process(self, message: Dict[str, Any]) -> Dict[str, Any]:
        # Custom processing logic
        return {"result": "processed"}
```

## 🔌 LobeChat Plugins

### Plugin Structure

```python
from frontend.plugins.base_plugin import BaseFormChatPlugin

class MyCustomPlugin(BaseFormChatPlugin):
    def __init__(self, **kwargs):
        super().__init__("my_custom_plugin", **kwargs)
    
    async def process_message(self, message: Dict[str, Any]) -> Dict[str, Any]:
        # Plugin logic
        return {"type": "response", "content": "Plugin response"}
```

### Available Plugins

- **FormChat Agent**: Main conversation handler
- **File Upload**: File processing and validation
- **Real-time Validation**: Instant field validation
- **Progress Tracker**: Form completion tracking
- **Calculation Display**: Dynamic calculation results

## 🌍 Multi-language Support

### Adding New Languages

1. Create translation file in `config/locales/`
2. Update language configuration in `config/lobechat/persona_configs.yaml`
3. Test with different language personas

### Example Translation

```json
{
  "chat": {
    "welcome": "Bonjour ! Je suis {name}, votre assistante pour ce formulaire.",
    "field_success": "Parfait ! Passons à la question suivante.",
    "validation_error": "Il semble y avoir une erreur. Pouvez-vous vérifier ?"
  },
  "validation": {
    "required": "Ce champ est obligatoire",
    "email_format": "Veuillez entrer une adresse email valide"
  }
}
```

## 🚀 Deployment

### Railway Deployment

1. **Connect to Railway**
```bash
railway login
railway link
```

2. **Configure Environment Variables**
```bash
railway variables set DATABASE_URL=your_production_db_url
railway variables set REDIS_URL=your_production_redis_url
# ... other variables
```

3. **Deploy**
```bash
railway up
```

### Docker Deployment

```bash
# Build and run with Docker Compose
docker-compose up --build
```

## 📊 Performance

### Target Metrics
- **3000 concurrent users**
- **< 200ms API response time**
- **99.9% uptime**
- **Multi-language support (5+ languages)**
- **File upload up to 10MB**

### Monitoring

The application includes comprehensive monitoring:
- Application logs via structured logging
- Performance metrics via Prometheus
- Health checks for all services
- Error tracking and alerting

## 🔒 Security & Compliance

### RGPD Compliance
- Data encryption at rest and in transit
- User consent management
- Right to be forgotten implementation
- Data anonymization for exports
- Audit trail for all data operations

### Security Features
- Input validation and sanitization
- Rate limiting and DDoS protection
- Secure file upload handling
- API authentication and authorization

## 📚 Documentation

- [Development Guide](docs/development.md)
- [API Documentation](docs/api.md)
- [Plugin Development](docs/plugins.md)
- [Deployment Guide](docs/deployment.md)
- [Contributing Guidelines](CONTRIBUTING.md)

## 📚 Documentation

- **Migration Guide** : [MIGRATION_GUIDE.md](./MIGRATION_GUIDE.md) - Guide pour passer de requirements.txt à pyproject.toml
- **Development Guide** : [docs/development.md](./docs/development.md) - Guide de développement
- **API Documentation** : [docs/api.md](./docs/api.md) - Documentation de l'API
- **Plugin Development** : [docs/plugins.md](./docs/plugins.md) - Développement de plugins

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- 📧 Email: support@formchat.ai
- 💬 Discord: [FormChat Community](https://discord.gg/formchat)
- 📖 Documentation: [docs.formchat.ai](https://docs.formchat.ai)
- 🐛 Issues: [GitHub Issues](https://github.com/your-username/formchat/issues)

## 🙏 Acknowledgments

- [LangGraph](https://github.com/langchain-ai/langgraph) for multi-agent orchestration
- [LobeChat](https://github.com/lobehub/lobe-chat) for the modern chat interface
- [FastAPI](https://fastapi.tiangolo.com/) for the high-performance API framework
- [Railway](https://railway.app/) for seamless deployment

---

**FormChat** - Making form completion intelligent and conversational 🤖✨
