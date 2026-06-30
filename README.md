# Game Development Using AI Agents

## Overview
This project demonstrates how to build a multi-agent game development workflow using **CrewAI** and **Google Gemini**. Multiple AI agents collaborate to transform a user's game idea into a complete 2D game implementation.

The notebook uses specialized agents for:
- Designing the game concept
- Writing Python/Pygame code
- Reviewing and improving the generated code

## Architecture

### 1. Creative Game Designer Agent
Responsible for:
- Expanding the user's game idea
- Defining objectives, controls, and game mechanics
- Designing entities, win/lose conditions, and gameplay flow

### 2. Senior Python Game Developer Agent
Responsible for:
- Generating clean and structured Python code
- Implementing the game using Pygame
- Researching game-development best practices when required

### 3. QA Engineer & Code Reviewer Agent
Responsible for:
- Reviewing generated code
- Identifying bugs and missing features
- Suggesting improvements for playability and completeness

## Technologies Used
- Python
- CrewAI
- Google Gemini 2.5 Flash
- Pygame
- Serper API
- Google Colab

## Installation

```bash
pip install -U crewai
pip install "crewai[google-genai]"
pip install "crewai[tools]"
```

## Required API Keys
Create and configure the following API keys:

- GEMINI_API_KEY
- SERPER_API_KEY

In Google Colab:

```python
from google.colab import userdata

gemini_api_key = userdata.get("GEMINI_API_KEY")
serper_api_key = userdata.get("SERPER_API_KEY")
```

## Workflow

1. User provides a game idea.
2. Game Designer Agent creates a game design document.
3. Software Engineer Agent generates Pygame code.
4. QA Agent reviews and improves the implementation.
5. Final game code is produced.

## Example Input

```text
Create a simple space shooter game.
```

## Future Enhancements
- Add memory between agents
- Integrate MCP tools
- Support multiplayer game generation
- Automatic deployment of generated games

## Project Structure

```text
Game_development_using_Agents.ipynb
README.md
```

## Deployment

This project currently runs as a Jupyter/Google Colab notebook and does not include a deployed web application.

Deployment Link: Not available yet.

You can deploy future versions using:
- Streamlit Community Cloud
- Hugging Face Spaces
- Render

## Author
Meghana K R
