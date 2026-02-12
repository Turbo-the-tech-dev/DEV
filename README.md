# DEV Workspace: A Multi-AI Integrated Termux Development Hub

This repository serves as a comprehensive personal workspace within a Termux (Android) environment, designed to facilitate a wide range of development, knowledge management, and content generation activities. It integrates multiple AI agents (Claude Code, Gemini CLI, Qwen, Grok, opencode) to streamline workflows, assist with coding tasks, and provide intelligent context.

## Project Overview

The `DEV` workspace is a dynamic hub for various ongoing digital projects, personal notes, development configurations, and categorized data. It acts as a central repository for technical explanations, daily logs, learning journals, and specialized content, with a strong emphasis on leveraging AI for enhanced productivity and exploration. The workspace is structured to manage numerous sub-projects, many of which are prefixed with `DEV.` (e.g., `DEV.ELECTRICIAN/`, `DEV.GROK/`).

## Features

This workspace is characterized by its diverse set of integrated projects and functionalities:

*   **Integrated AI Assistance**: Configured to work in parallel with Claude Code (primary), Gemini CLI, Qwen (local model), Grok (session archives), and Opencode, enabling AI-driven development and content generation.
*   **Modular Project Structure**: Contains numerous subdirectories for distinct projects, including:
    *   **`DEV.S/Turbo-the-tech-dev/`**: A primary portfolio repository encompassing React Native apps, Python CLIs, dotfiles, LLM tutorials, and security monitoring tools.
    *   **`DEV.hexstrike-ai/`**: A Python-based MCP Cybersecurity Framework for advanced security operations.
    *   **`DEV.prompt-genie/`**: An Electrician Prompt Generation System designed for AI content creation.
    *   **`ELECTRICIAN/`**: A master project for electrical professionals, featuring various tools, ebooks, calculators, and reference materials across different roles (Apprentice, Foreman, etc.).
    *   **`MEP/`**: A collection of Bash scripts for Mechanical, Electrical, and Plumbing (MEP) trade workflow management.
    *   **`DEV.THREATS/`**: A comprehensive threat intelligence knowledge base.
    *   **`DEV.SNEAKY/`**: A library dedicated to prompt engineering techniques and strategies.
    *   **`DEV.PRIVATE_REPOS/` & `DEV.PUBLIC_REPOS/`**: Centralized locations for cloned private and public GitHub repositories.
*   **Custom Scripting & Automation**: A collection of utility scripts for tasks such as file backups, content analysis, ASCII art generation, and PDF processing.
*   **Extensive Knowledge Management**: Utilizes various `.txt` and `.md` files for scratch notes, reference documentation, daily summaries, and learning journals.
*   **Localization Support**: Features extensive multilingual content and language-specific directories (e.g., `DEV.international/`, `DEV.EN_LANGUAGES/`, `DEV.ES_LANGUAGES/`).
*   **Backup & Restore Utilities**: Includes dedicated directories and scripts for personal configurations and workspace backups.

## Installation

This workspace operates within a **Termux (Android)** environment.

1.  **Termux Setup**: Ensure Termux is installed and properly configured on your Android device.
2.  **System Dependencies**: Install necessary system packages using `pkg install <package>` as required by specific sub-projects (e.g., `python`, `nodejs`, `git`).
3.  **Project-Specific Dependencies**: Navigate into individual sub-project directories and install their respective dependencies (e.g., `pip install -r requirements.txt` for Python projects, `npm install` for Node.js/JavaScript projects). Refer to the local `README.md` or `CLAUDE.md` within each sub-project for detailed instructions.

## Usage

The `DEV` workspace is designed for flexible use:

*   **Development & Scripting**: Execute custom shell scripts (located in the root `DEV/` directory), run Python applications, and manage Node.js projects.
    *   **Common Scripts**:
        ```bash
        cd DEV
        ./DEV.1.sh                                        # Backup all .txt files to a timestamped directory
        ./DEV.analyze.sh -p "Summarize key points" file.txt  # Pipe files through Claude for analysis
        ./ascii.make.sh "Hello"                            # Generate ASCII art
        python pdf_to_l33tspeak.py                         # Convert PDF pages to l33tspeak
        ```
*   **Knowledge Management**: Browse `notes/`, `txtfiles/`, and `DEV.N.txt` files for reference. Utilize `DAILY_SUMMARY_TODOS_YYYY-MM-DD.md` and `LEARNING_JOURNAL_YYYY-MM-DD.md` for daily tracking.
*   **AI Interaction**: Engage with configured AI tools. Refer to `CLAUDE.md` for specific guidance on Claude Code interactions and `GEMINI.md` for Gemini CLI context.
*   **Project-Specific Guidance**: Many subdirectories contain their own `CLAUDE.md` or `GEMINI.md` files, which provide detailed, project-specific instructions and context. Always refer to these local documentation files when working within a particular sub-project.

## Contribution

This repository is primarily a personal workspace. While direct external contributions are not actively solicited, suggestions and feedback are always welcome.

If you are considering contributing to any of the specific projects within this workspace (especially those in `DEV.PUBLIC_REPOS/`), please refer to their individual repository guidelines. Some projects, like those in `DEV.S/Turbo-the-tech-dev/`, follow conventional commit message standards (e.g., `feat:`, `fix:`, `docs:`, `chore:`).

## License

This workspace is currently unlicensed. All rights are reserved by the author. Please contact the author for permission regarding reuse or distribution of content.
