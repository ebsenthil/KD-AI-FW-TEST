# my-1st-kyndryl-strands-agent

A powerful AI agent built with the **[AWS Strands SDK](https://github.com/strands-agents/sdk-python)** and created using the Kyndryl Agent Builder CLI. This agent implements the **A2A (Agent-to-Agent) protocol** for seamless integration with other agents and services.

**Configuration:**
- **Cloud Provider**: local
- **Deployment Target**: local
- **Region**: localhost
- **Model**: gpt-4o

## Overview

This agent is built using AWS Strands - a lightweight yet powerful SDK that takes a model-driven approach to building AI agents. From simple conversational assistants to complex autonomous workflows, Strands scales with your needs.

### Key Features

‚ú® **Lightweight & Flexible** - Simple agent loop that just works and is fully customizable  
üåê **Multi-Model Support** - Built-in support for Amazon Bedrock, Anthropic, OpenAI, Gemini, Ollama, and more  
üõ†Ô∏è **Python-Based Tools** - Easy tool creation using `@tool` decorator  
üîå **MCP Integration** - Native Model Context Protocol (MCP) server support  
üì° **Streaming Support** - Real-time streaming responses  
üîÑ **Hot-Reload Tools** - Automatically reload tools from `./tools/` directory  
üåç **A2A Protocol** - Full Agent-to-Agent communication protocol support  
üìä **Observability** - Built-in Langfuse and OpenTelemetry support  

## Architecture

This agent uses:
- **AWS Strands SDK** - For agent runtime and execution
- **LiteLLM Proxy** - Unified gateway to 100+ LLM providers
- **FastAPI** - For HTTP API and A2A protocol endpoints
- **Uvicorn** - High-performance ASGI server

## Quick Start

### Prerequisites

- Python 3.10 or higher
- Access to a LiteLLM proxy server
- API credentials for your chosen model provider

### Installation

1. **Clone or download this project**

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**:
   ```bash
   cp .env.example .env
   # Edit .env with your AWS credentials and configuration
   ```

4. **Run the agent**:
   ```bash
   python run.py
   ```

   The agent will start on port 8000 by default. Customize the port:
   ```bash
   AGENT_PORT=8080 python run.py
   ```

### Environment Configuration

Configure your `.env` file:

```bash
# LiteLLM Proxy Configuration
LITELLM_PROXY_BASE=http://localhost:4000
LITELLM_MASTER_KEY=your-litellm-master-key

# Model Configuration
# Model ID to use via LiteLLM proxy - supports 100+ providers
# See: https://docs.litellm.ai/docs/providers
BEDROCK_MODEL_ID=gpt-4o
BEDROCK_MAX_TOKENS=4096
BEDROCK_TEMPERATURE=0.7

# Agent Configuration
AGENT_PORT=8000
LOG_LEVEL=INFO

# Optional: Enable hot-reload of tools from ./tools/ directory
LOAD_TOOLS_FROM_DIRECTORY=false
```

## Testing the Agent

### Health Check

```bash
curl http://localhost:8000/health
```

### Agent Card (A2A Discovery)

The agent card is now **defined programmatically** in `app/__main__.py` using the A2A SDK for better protocol compliance and dynamic configuration.

```bash
curl http://localhost:8000/.well-known/agent-card.json
```

The agent card includes:
- Dynamic base URL (adapts to deployment environment)
- Agent capabilities (streaming support)
- Skills and tags for agent discovery
- Version and metadata

> **Note:** The static `agent_card.json` file is kept for reference but is no longer used at runtime.

### Standard Invocation

```bash
curl -X POST http://localhost:8000/invoke \
  -H "Content-Type: application/json" \
  -d '{"prompt": "What time is it? Also, calculate 15 * 7 for me."}'
```

### Streaming Invocation

```bash
curl -X POST http://localhost:8000/invoke-streaming \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Tell me a story about AI agents."}'
```

### A2A Protocol

```bash
curl -X POST http://localhost:8000/a2a \
  -H "Content-Type: application/json" \
  -d '{
    "message": {
      "role": "user",
      "parts": [
        {"type": "text", "text": "Hello, can you help me?"}
      ]
    }
  }'
```

## Available Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Root endpoint with agent information |
| `/` | POST | **A2A JSON-RPC 2.0 endpoint (primary A2A endpoint)** |
| `/health` | GET | Health check endpoint |
| `/.well-known/agent-card.json` | GET | Agent card for A2A discovery (programmatic) |
| `/invoke` | POST | Standard synchronous invocation |
| `/invoke-streaming` | POST | Streaming invocation with SSE |
| `/a2a` | POST | A2A protocol endpoint (legacy, for backward compatibility) |

### A2A Protocol Compliance

This agent is fully compliant with **Google's A2A Open Protocol** specification:

- **JSON-RPC 2.0**: All A2A messages use JSON-RPC 2.0 format
- **Standard Endpoint**: POST requests to `/` (root) handle `message/send` method
- **Agent Card**: Published at `/.well-known/agent-card.json` for discovery
- **Metadata Support**: Context and metadata passed through message parameters
- **Error Handling**: Standard JSON-RPC error codes and messages
- **Flexible Message Parts**: Supports multiple message part formats for compatibility

#### Supported Message Part Formats

The agent accepts message parts in any of these formats:

1. **Simplified format** (used by internal A2A client):
   ```json
   {"text": "Your message here"}
   ```

2. **Type-annotated format** (A2A standard):
   ```json
   {"type": "text", "text": "Your message here"}
   ```

3. **Kind-annotated format** (alternative):
   ```json
   {"kind": "text", "text": "Your message here"}
   ```

#### A2A Protocol Examples

**Standard A2A Message (JSON-RPC 2.0) - Simplified Format:**
```bash
curl -X POST http://localhost:8000/ \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "method": "message/send",
    "id": "req-123",
    "params": {
      "message": {
        "messageId": "msg-456",
        "role": "user",
        "parts": [
          {"text": "What time is it?"}
        ],
        "metadata": {
          "workflow_id": "wf-789",
          "context": "additional context"
        }
      }
    }
  }'
```

**With Type Annotation:**
```bash
curl -X POST http://localhost:8000/ \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "method": "message/send",
    "id": "req-123",
    "params": {
      "message": {
        "messageId": "msg-456",
        "role": "user",
        "parts": [
          {"type": "text", "text": "What time is it?"}
        ],
        "metadata": {
          "workflow_id": "wf-789",
          "context": "additional context"
        }
      }
    }
  }'
```

**Legacy A2A Endpoint:**
```bash
curl -X POST http://localhost:8000/a2a \
  -H "Content-Type: application/json" \
  -d '{
    "message": {
      "role": "user",
      "parts": [
        {"type": "text", "text": "Hello, can you help me?"}
      ]
    }
  }'
```

## Built-in Tools

This agent comes with two example tools:

1. **get_current_time** - Returns the current UTC time (custom tool)
2. **calculator** - Performs mathematical calculations (from strands_tools package)

### Adding Custom Tools

Create tools using the `@tool` decorator in `app/agent.py`:

```python
from strands import tool

@tool
def my_custom_tool(param: str) -> str:
    """
    Description of what your tool does.
    This docstring is used by the LLM to understand the tool.
    
    Args:
        param: Description of the parameter
        
    Returns:
        Description of the return value
    """
    # Your tool implementation
    return f"Processed: {param}"
```

### Hot-Reload Tools from Directory

Enable automatic tool loading from the `./tools/` directory:

1. Set `LOAD_TOOLS_FROM_DIRECTORY=true` in your `.env` file
2. Create Python files in the `./tools/` directory
3. Define functions with the `@tool` decorator
4. The agent will automatically detect and load them

Example (`./tools/weather.py`):
```python
from strands import tool

@tool
def get_weather(city: str) -> str:
    """Get the current weather for a city."""
    # Implementation
    return f"Weather data for {city}"
```

## Model Configuration

### LiteLLM Proxy Setup

This agent requires a LiteLLM proxy server for model access. The proxy provides:

‚úÖ **Unified Interface** - Access 100+ LLM providers with a single API  
‚úÖ **Model Fallbacks** - Automatic failover between models  
‚úÖ **Load Balancing** - Distribute requests across multiple deployments  
‚úÖ **Cost Tracking** - Monitor and analyze API usage  
‚úÖ **Rate Limiting** - Control request rates per user/model  
‚úÖ **Caching** - Reduce costs with intelligent response caching  

Configure your LiteLLM proxy:

```bash
LITELLM_PROXY_BASE=http://localhost:4000
LITELLM_MASTER_KEY=your-master-key
BEDROCK_MODEL_ID=claude-3-haiku
```

### Supported Model Providers (via LiteLLM)

Strands with LiteLLM supports 100+ providers:

- **Amazon Bedrock** - AWS managed AI service
- **Anthropic Claude** - Direct API access
- **OpenAI** - GPT-4, GPT-3.5, and more
- **Google Gemini** - Vertex AI and direct API
- **Azure OpenAI** - Microsoft's OpenAI service
- **Cohere** - Command models
- **AI21 Labs** - Jurassic models
- **Hugging Face** - Open source models
- **Ollama** - Local model deployment
- **Together AI** - Open source model platform
- And 90+ more providers

See the [LiteLLM documentation](https://docs.litellm.ai/docs/providers) for the complete list.

### Example Model Configurations

```python
# Amazon Bedrock via LiteLLM
BEDROCK_MODEL_ID=us.anthropic.claude-sonnet-4-20250514-v1:0

# Anthropic Direct
BEDROCK_MODEL_ID=anthropic/claude-3-7-sonnet-20250219

# OpenAI
BEDROCK_MODEL_ID=openai/gpt-4

# Google Gemini
BEDROCK_MODEL_ID=gemini/gemini-2.0-flash-exp

# Azure OpenAI
BEDROCK_MODEL_ID=azure/gpt-4

# Ollama (local)
BEDROCK_MODEL_ID=ollama/llama3
```

### Changing the Model

Edit `app/agent.py` to use a different model provider:

```python
# Example: Using LiteLLM Proxy (supports 100+ providers)
from strands.models.litellm import LiteLLMModel

model = LiteLLMModel(
    model_id="bedrock/claude-3-haiku",
    client_args={
        "base_url": "http://localhost:4000",
        "api_key": "your-litellm-master-key"
    }
)

# Example: Using Anthropic directly
from strands.models import AnthropicModel

model = AnthropicModel(
    client_args={"api_key": "your-api-key"},
    model_id="claude-3-7-sonnet-20250219"
)

# Example: Using OpenAI
from strands.models import OpenAIModel

model = OpenAIModel(
    client_args={"api_key": "your-api-key"},
    model_id="gpt-4"
)

# Example: Using Ollama (local)
from strands.models.ollama import OllamaModel

model = OllamaModel(
    host="http://localhost:11434",
    model_id="llama3"
)
```

## MCP (Model Context Protocol) Integration

Strands has native support for MCP servers, enabling access to thousands of pre-built tools.

### Using MCP Tools

```python
from strands import Agent
from strands.tools.mcp import MCPClient
from mcp import stdio_client, StdioServerParameters

# Create MCP client
mcp_client = MCPClient(
    lambda: stdio_client(
        StdioServerParameters(
            command="uvx",
            args=["awslabs.aws-documentation-mcp-server@latest"]
        )
    )
)

# Use MCP tools in your agent
with mcp_client:
    agent = Agent(
        model=model,
        tools=mcp_client.list_tools_sync()
    )
    response = agent("Tell me about Amazon Bedrock")
```

## Deployment

### Local Development

```bash
python run.py
```

### Docker Deployment

```bash
# Build the Docker image
docker build -t my-1st-kyndryl-strands-agent .

# Run the container
docker run -p 8000:8000 \
  -e LITELLM_PROXY_BASE=http://litellm-proxy:4000 \
  -e LITELLM_MASTER_KEY=your-key \
  my-1st-kyndryl-strands-agent
```

**Cloud Deployment:**

All cloud deployments require a LiteLLM proxy:

**Azure (Web Apps):**
- Deploy LiteLLM proxy as a separate Azure Web App or Container Instance
- Use the GitHub Actions workflow in `.github/workflows/`
- Configure `LITELLM_PROXY_BASE` to point to your proxy
- Deploy agent as a containerized web app

**GCP (Cloud Run):**
- Deploy LiteLLM proxy to Cloud Run
- Build and push agent to Google Container Registry
- Set environment variables for proxy connection
- Deploy to Cloud Run

**AWS (ECS/Fargate):**
- Deploy LiteLLM proxy as an ECS service
- Use the provided `Dockerfile.template`
- Configure service discovery or direct proxy URL
- Deploy agent as a Fargate task

## Observability

### Langfuse Integration

Enable Langfuse for tracing and monitoring:

```bash
# In .env file
LANGFUSE_HOST=https://cloud.langfuse.com
LANGFUSE_PUBLIC_KEY=your-public-key
LANGFUSE_SECRET_KEY=your-secret-key
```

### OpenTelemetry

Configure OpenTelemetry for distributed tracing:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
OTEL_SERVICE_NAME=my-1st-kyndryl-strands-agent
```

## Project Structure

```
my-1st-kyndryl-strands-agent/
‚îú‚îÄ‚îÄ app/                          # Agent application code
‚îÇ   ‚îú‚îÄ‚îÄ __main__.py              # FastAPI app with A2A endpoints (agent card defined here)
‚îÇ   ‚îú‚îÄ‚îÄ agent.py                 # Strands agent configuration
‚îÇ   ‚îî‚îÄ‚îÄ agent_card.json          # DEPRECATED: Reference schema only
‚îú‚îÄ‚îÄ tools/                       # Hot-reload tools directory (optional)
‚îú‚îÄ‚îÄ tests/                       # Test files
‚îÇ   ‚îî‚îÄ‚îÄ test_agent.py           # Agent tests
‚îú‚îÄ‚îÄ .github/workflows/          # CI/CD workflows
‚îÇ   ‚îî‚îÄ‚îÄ azure-webapp-deploy.yml # Azure deployment
‚îú‚îÄ‚îÄ agent.yaml                  # Project configuration
‚îú‚îÄ‚îÄ Dockerfile.template         # Container configuration
‚îú‚îÄ‚îÄ requirements.txt            # Python dependencies
‚îú‚îÄ‚îÄ run.py                      # Main entry point
‚îú‚îÄ‚îÄ .env.example               # Environment template
‚îî‚îÄ‚îÄ README.md                  # This file
```

## Troubleshooting

### Common Issues

**1. LiteLLM Proxy Connection Error**
```
Connection refused to LiteLLM proxy
```
**Solution:** Ensure LiteLLM proxy is running at the configured `LITELLM_PROXY_BASE` URL. Verify with:
```bash
curl http://localhost:4000/health
```

**2. Authentication Error**
```
Invalid API key or authentication failed
```
**Solution:** Verify `LITELLM_MASTER_KEY` is correct and matches your proxy configuration.

**3. Model Not Found**
```
Model not found or not configured in proxy
```
**Solution:** Check that your `BEDROCK_MODEL_ID` is configured in the LiteLLM proxy. Review proxy logs and model configuration.

**4. Port Already in Use**
```
Address already in use
```
**Solution:** Change the port using `AGENT_PORT=8080 python run.py`

**5. Import Errors**
```
ModuleNotFoundError: No module named 'strands'
```
**Solution:** Install dependencies with `pip install -r requirements.txt`

## Development

### Running Tests

```bash
# Install test dependencies
pip install pytest pytest-asyncio

# Run tests
pytest tests/
```

### Adding New Features

1. Create new tools in `app/agent.py` using `@tool` decorator
2. Update the agent configuration in `app/agent.py`
3. Modify the system prompt to guide behavior
4. Test locally before deploying

## Resources

- **Strands Documentation**: https://strandsagents.com/
- **GitHub Repository**: https://github.com/strands-agents/sdk-python
- **Examples**: https://github.com/strands-agents/samples
- **LiteLLM Documentation**: https://docs.litellm.ai/
- **LiteLLM Providers**: https://docs.litellm.ai/docs/providers
- **Model Context Protocol**: https://modelcontextprotocol.io/

## Support

For issues and questions:
- Check the Strands and LiteLLM documentation
- Review example implementations
- Verify LiteLLM proxy is running and accessible
- Check logs for detailed error messages

---

**Built with ‚ù§Ô∏è using AWS Strands SDK, LiteLLM, and Kyndryl Agent Builder CLI**
![Uploading image.png…]()
