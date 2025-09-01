# Playful Boastful Persona Message Writer (Policy‑Safe)

Users want to send a short, humorous, boastful message to a named recipient in a style reminiscent of a brash public persona, but direct impersonation of living public figures is not allowed. The agent should produce a fun, personalized alternative that captures broadly similar comedic traits without claiming or imitating the specific individual.

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your OpenAI API key
```

## Usage

```bash
python run.py "Your input message here"
```

## Development

This agent is built using the OpenAI Agents SDK and follows canonical patterns from the official documentation.

### Files
- `agent.py` - Main agent implementation
- `run.py` - Command-line interface
- `requirements.txt` - Dependencies
- `.env.example` - Environment configuration template
