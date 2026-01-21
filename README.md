# Claude Code Plugins Marketplace

Domain-focused plugins for Claude Code organized by purpose.

## Quick Start

Add this marketplace to Claude Code:

```bash
/plugin marketplace add ppx123-web/claude-marketplace
```

## Install Plugins

```bash
# Development - Architecture, code design, git workflows
/plugin install development

# Research - Paper analysis, arXiv search
/plugin install research

# Productivity - Config management, note-taking
/plugin install productivity
```

## What's Included

### Development Plugin

Architecture advisors, code design agents, and development tools.

**Agents:**
- `architecture-advisor` - Expert software architecture guidance
- `code-design-attacker` - Ruthless code design critic
- `code-design-defender` - Loyal design advocate

**Commands:**
- `code-design` - Orchestrate adversarial debate between attacker and defender
- `commit` - Conventional commits with emoji prefixes

### Research Plugin

Paper analysis, arXiv search, and academic research tools.

**Agents:**
- `paper-defender` - Defends research papers
- `paper-reviewer` - Top-tier conference paper reviewer

**Commands:**
- `paper.helper` - Debate between critic and defender
- `paper.reader` - Analyze CS paper backgrounds
- `paper.review` - Comprehensive paper review tool

**Skills:**
- `arxiv-daily-paper-reader` - Search and retrieve arXiv papers
- `talk-dig` - Analyze academic talk posters
- `wechat-article-fetcher` - Fetch WeChat articles

### Productivity Plugin

Configuration management, note-taking, and productivity utilities.

**Skills:**
- `config-backup` - Backup Claude Code configuration
- `config-restore` - Restore Claude Code configuration
- `idea` - Record ideas to Obsidian vault
- `notebooklm` - Query Google NotebookLM notebooks
- `photo-clipper` - Crop photos with AI
- `photo-color` - Adjust photo colors

## Architecture

This marketplace uses **local references** - plugins are embedded directly in this repository.

```
marketplace.json
    ↓
Claude Code reads catalog
    ↓
User installs plugin
    ↓
Claude Code loads from local path
```

## Directory Structure

```
.
├── .claude-plugin/
│   └── marketplace.json
├── plugins/
│   ├── development/       # Architecture, code design, git
│   │   ├── agents/
│   │   └── commands/
│   ├── research/          # Paper analysis, arXiv
│   │   ├── agents/
│   │   ├── commands/
│   │   └── skills/
│   └── productivity/      # Config, notes, utilities
│       └── skills/
├── .gitignore
├── LICENSE
└── README.md
```

## License

MIT License - See [LICENSE](LICENSE) for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
