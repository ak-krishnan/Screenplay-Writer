# 🎬 Screenplay Writer

An AI crew that converts text, emails, or discussion threads into professional screenplay format. Features spam filtering, content analysis, scriptwriting, formatting, and quality scoring.

## ✨ Features

- Spam/vulgar content filtering
- Discussion thread analysis
- Professional screenplay formatting
- Dialogue quality scoring (1-10 scale)
- YAML-based agent/task configuration
- 5-agent pipeline (filter → analyze → write → format → score)

## 📋 Prerequisites

- **Python** 3.10 or higher (recommended: 3.10–3.12)
- **UV** package manager ([install guide](https://docs.astral.sh/uv/getting-started/installation/)) — or use `pip`
- API keys as listed below

## 🚀 Installation

1. **Clone or download** this project:
   ```bash
   git clone <repo-url>
   cd screenplay_writer
   ```

2. **Create environment file**:
   ```bash
   cp .env.example .env
   ```

3. **Set your API keys** in the `.env` file (see Configuration below)

4. **Install dependencies**:
   ```bash
   pip install crewai python-dotenv pyyaml
   ```

## ⚙️ Configuration

Create a `.env` file with the following variables:

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | Your OpenAI API key (https://platform.openai.com/api-keys) |

## ▶️ Usage

Run the project:
```bash
python screenplay_writer.py
```

## 📁 Project Structure

```
screenplay_writer/
├── .env.example          # Environment variables template
├── .gitignore            # Git ignore rules
├── README.md             # This file
├── screenplay_writer.py  # Main script (single file)
└── config/
    ├── agents.yaml       # Agent configurations (spamfilter, analyst, etc.)
    └── tasks.yaml        # Task configurations
```

## 🔍 How It Works

1. **Spam Filter**: Checks if the input is spam or vulgar content
2. **Analysis**: The analyst breaks down the discussion into key points
3. **Scriptwriting**: The scriptwriter converts analysis into dialogue
4. **Formatting**: The formatter applies professional screenplay format
5. **Scoring**: The scorer rates the dialogue quality (1-10)
6. **Output**: Professionally formatted screenplay with quality score

## 🤖 Model

This project uses **GPT-4o / OpenAI** by default. You can modify the model in the configuration files.

## 🛠️ Troubleshooting

| Issue | Solution |
|-------|----------|
| `ModuleNotFoundError` | Run `pip install crewai python-dotenv pyyaml` to install dependencies |
| API key errors | Check your `.env` file has valid API keys |
| Rate limiting | Add delays or switch to a different model |
| Python version error | Use Python 3.10–3.12 |
| `uv` not found | Install UV: `curl -LsSf https://astral.sh/uv/install.sh \| sh` |

## 📄 License

This project is released under the MIT License.

---

*Built with [CrewAI](https://github.com/crewAIInc/crewAI) — Platform for Multi AI Agents Systems*
