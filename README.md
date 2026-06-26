# Brahma AI - Lite

Source-available desktop AI assistant for Windows, built and maintained by **Suryaansh Tiwari**.

Brahma AI - Lite is a local-first assistant for voice commands, desktop automation, browser control, document generation, and screen-aware workflows. It is designed to help users interact with their computer in a natural way while keeping the experience lightweight and extensible.

## What It Does

- Voice input and spoken responses
- Text chat and command execution
- App launching and desktop control
- Browser automation and web search
- Screen analysis and visual understanding
- File handling and document workflows
- Presentation, spreadsheet, Word, and PDF creation
- Notifications and meeting assistant workflows
- Discord chat bridge for remote interaction

## Key Features

### Assistant

- Gemini-first conversation flow
- OpenRouter fallback for resilience
- Voice and text interaction
- Multi-step task execution

### Automation

- Open apps and control Windows tasks
- Manage files and folders
- Run browser actions with Playwright
- Analyze screenshots and camera input
- Handle reminders, weather, and utility workflows

### Office Tools

- Create PowerPoint presentations
- Create spreadsheets
- Create and edit Word documents
- Generate PDFs

### Integrations

- Discord bot support
- Optional startup launch on Windows
- Local configuration files for API keys and settings

## Getting Started

### Requirements

- Windows 10 or Windows 11
- Python 3.11 or 3.12
- Gemini API key
- Optional OpenRouter API key

### Install

```bash
pip install -r requirements.txt
playwright install
```

### Run

```bash
python main.py
```

On Windows, you can also use the startup launcher:

```bash
start_brahma.bat
```

## Configuration

API keys are stored locally in:

- `config/api_keys.json`

Discord bot settings are stored locally in:

- `config/discord_bot.json`

## Project Structure

- `main.py` - assistant runtime and tool routing
- `ui.py` - desktop interface
- `actions/` - automation and content-generation tools
- `config/` - local settings and API key storage
- `bootstrap_launcher.py` - dependency and launch bootstrapper

## License

This project is distributed under the custom Brahma Source-Available License.
See the [LICENSE](LICENSE) file for the full terms and the [Trademark Notice](TRADEMARK.md).

Summary:

- You may use and modify the software for personal or internal use.
- You may share unmodified copies with notices intact.
- You may not rebrand, rename, or republish the software as your own product.

## Maintainer

**Suryaansh Tiwari**

If you build on top of Brahma AI - Lite, please preserve attribution and keep secrets out of the repository.
