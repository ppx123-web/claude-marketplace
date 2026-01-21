---
description: Diagnose Claude Code configuration - display all config files, settings, MCP servers, plugins, and environment
---

# Claude Code Configuration Diagnostic

Run comprehensive diagnostics on Claude Code configuration.

## Checking all configuration scopes

### 1. Managed Settings (System-level)

```bash
echo "=== Managed Settings ==="
echo "macOS: /Library/Application Support/ClaudeCode/managed-settings.json"
echo "Linux/WSL: /etc/claude-code/managed-settings.json"
if [[ "$OSTYPE" == "darwin"* ]]; then
  if [ -f "/Library/Application Support/ClaudeCode/managed-settings.json" ]; then
    echo "✅ Found managed settings:"
    cat "/Library/Application Support/ClaudeCode/managed-settings.json" 2>/dev/null | head -50
  else
    echo "❌ No managed settings found"
  fi
fi
echo ""
```

### 2. User Settings (`~/.claude/`)

```bash
echo "=== User Settings (~/.claude/) ==="
echo "Locations:"
echo "  - ~/.claude/settings.json"
echo "  - ~/.claude/CLAUDE.md"
echo "  - ~/.claude.json (MCP, preferences, OAuth)"
echo ""

if [ -f ~/.claude/settings.json ]; then
  echo "✅ ~/.claude/settings.json:"
  cat ~/.claude/settings.json 2>/dev/null
else
  echo "❌ No ~/.claude/settings.json"
fi
echo ""

if [ -f ~/.claude/CLAUDE.md ]; then
  echo "✅ ~/.claude/CLAUDE.md exists ($(wc -l < ~/.claude/CLAUDE.md) lines)"
  echo "First 10 lines:"
  head -10 ~/.claude/CLAUDE.md
else
  echo "❌ No ~/.claude/CLAUDE.md"
fi
echo ""

if [ -f ~/.claude.json ]; then
  echo "✅ ~/.claude.json exists (contains MCP servers, preferences)"
  echo "MCP Servers configured:"
  jq '.mcpServers // {}' ~/.claude.json 2>/dev/null || echo "  (Could not parse)"
else
  echo "❌ No ~/.claude.json"
fi
echo ""

echo "Subagents in ~/.claude/agents/:"
ls -1 ~/.claude/agents/ 2>/dev/null || echo "  (none)"
echo ""

echo "Commands in ~/.claude/commands/:"
ls -1 ~/.claude/commands/ 2>/dev/null || echo "  (none)"
echo ""

echo "Skills in ~/.claude/skills/:"
ls -1 ~/.claude/skills/ 2>/dev/null || echo "  (none)"
echo ""
```

### 3. Project Settings (Current directory)

```bash
echo "=== Project Settings ==="
echo "Locations:"
echo "  - .claude/settings.json"
echo "  - .claude/settings.local.json (gitignored)"
echo "  - .claude/CLAUDE.md"
echo "  - CLAUDE.md or .claude/CLAUDE.md"
echo "  - .mcp.json (project MCP servers)"
echo ""

if [ -f .claude/settings.json ]; then
  echo "✅ .claude/settings.json:"
  cat .claude/settings.json 2>/dev/null
else
  echo "❌ No .claude/settings.json"
fi
echo ""

if [ -f .claude/settings.local.json ]; then
  echo "✅ .claude/settings.local.json:"
  cat .claude/settings.local.json 2>/dev/null
else
  echo "❌ No .claude/settings.local.json"
fi
echo ""

if [ -f .mcp.json ]; then
  echo "✅ .mcp.json (project MCP servers):"
  cat .mcp.json 2>/dev/null
else
  echo "❌ No .mcp.json"
fi
echo ""

if [ -f CLAUDE.md ]; then
  echo "✅ CLAUDE.md exists ($(wc -l < CLAUDE.md) lines)"
elif [ -f .claude/CLAUDE.md ]; then
  echo "✅ .claude/CLAUDE.md exists ($(wc -l < .claude/CLAUDE.md) lines)"
else
  echo "❌ No CLAUDE.md or .claude/CLAUDE.md"
fi
echo ""

echo "Project subagents in .claude/agents/:"
ls -1 .claude/agents/ 2>/dev/null || echo "  (none)"
echo ""
```

### 4. Environment Variables

```bash
echo "=== Claude Code Environment Variables ==="
env | grep -E "^(ANTHROPIC_|CLAUDE_|DISABLE_|ENABLE_|MCP_|MAX_|BASH_|HTTP|NO_|IS_DEMO|VERTEX_|AWS_)" | sort || echo "  (none set)"
echo ""

echo "Shell: $SHELL"
echo "Config Dir: ${CLAUDE_CONFIG_DIR:-~/.claude}"
echo ""
```

### 5. Plugin Status

```bash
echo "=== Plugins ==="
if [ -f ~/.claude/settings.json ]; then
  echo "Enabled plugins:"
  jq -r '.enabledPlugins // {}' ~/.claude/settings.json 2>/dev/null || echo "  (none or could not parse)"
else
  echo "  (no user settings found)"
fi
echo ""
```

### 6. Permission Summary

```bash
echo "=== Permissions Summary ==="
if [ -f ~/.claude/settings.json ]; then
  echo "User permissions (allow):"
  jq -r '.permissions.allow[] // empty' ~/.claude/settings.json 2>/dev/null || echo "  (none)"
  echo ""
  echo "User permissions (deny):"
  jq -r '.permissions.deny[] // empty' ~/.claude/settings.json 2>/dev/null || echo "  (none)"
else
  echo "  (no user settings found)"
fi
echo ""

if [ -f .claude/settings.json ]; then
  echo "Project permissions (allow):"
  jq -r '.permissions.allow[] // empty' .claude/settings.json 2>/dev/null || echo "  (none)"
  echo ""
  echo "Project permissions (deny):"
  jq -r '.permissions.deny[] // empty' .claude/settings.json 2>/dev/null || echo "  (none)"
else
  echo "  (no project settings found)"
fi
echo ""
```

### 7. MCP Servers Summary

```bash
echo "=== MCP Servers ==="
if [ -f ~/.claude.json ]; then
  echo "User MCP servers:"
  jq -r '.mcpServers | keys[]' ~/.claude.json 2>/dev/null || echo "  (none)"
else
  echo "  (no ~/.claude.json found)"
fi
echo ""

if [ -f .mcp.json ]; then
  echo "Project MCP servers:"
  jq -r 'keys[]' .mcp.json 2>/dev/null || echo "  (none)"
else
  echo "  (no .mcp.json found)"
fi
echo ""
```

### 8. Settings Precedence Check

```bash
echo "=== Settings Precedence (Highest to Lowest) ==="
echo "1. Managed settings (cannot be overridden)"
if [ -f "/Library/Application Support/ClaudeCode/managed-settings.json" ]; then
  echo "   ✅ Present"
else
  echo "   ❌ Not present"
fi
echo "2. Command line arguments (session-specific)"
echo "3. Local project settings (.claude/settings.local.json)"
if [ -f .claude/settings.local.json ]; then
  echo "   ✅ Present"
else
  echo "   ❌ Not present"
fi
echo "4. Shared project settings (.claude/settings.json)"
if [ -f .claude/settings.json ]; then
  echo "   ✅ Present"
else
  echo "   ❌ Not present"
fi
echo "5. User settings (~/.claude/settings.json)"
if [ -f ~/.claude/settings.json ]; then
  echo "   ✅ Present"
else
  echo "   ❌ Not present"
fi
echo ""
```

---

## Summary

This diagnostic shows:
- All configuration files across all scopes
- Current permission settings (allow/deny lists)
- MCP servers configured at user and project levels
- Plugin status
- Environment variables affecting Claude Code behavior
- Settings precedence hierarchy

**Key locations to remember:**
| Scope | Location |
|-------|----------|
| Managed | `/Library/Application Support/ClaudeCode/` (macOS) |
| User | `~/.claude/` |
| Project | `.claude/` in repository |
| MCP (user) | `~/.claude.json` |
| MCP (project) | `.mcp.json` |
