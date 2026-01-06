# CLAUDE.md Template for Windows

Copy this to your repository root and customize as needed.

---

## Environment

- Running on Windows
- Default shell is Git Bash (not PowerShell)
- To use PowerShell, invoke it explicitly: `powershell -NoProfile -Command "..."`
- Path formats: Git Bash uses `/` (e.g., `/c/git/repo`), Windows uses `\` (e.g., `C:\git\repo`)

## PowerShell

Always use the `-NoProfile` flag when running PowerShell commands.

## Project Structure

<!-- Describe your project layout -->
```
/src          - Source code
/tests        - Test files
/docs         - Documentation
```

## Build Commands

<!-- Add your common commands -->
```bash
# Build
npm run build

# Test
npm test

# Lint
npm run lint
```

## Key Files

<!-- Point Claude to important files -->
- Configuration: `config/settings.json`
- Main entry: `src/index.ts`
- Logs: `logs/app.log`

## Conventions

<!-- Document your team's patterns -->
- Use TypeScript strict mode
- Follow ESLint rules
- Write tests for new features

## ADO Integration

<!-- If using Azure DevOps -->
- Project: `YourOrg/YourProject`
- Default branch: `main`
- PR template: `.azuredevops/pull_request_template.md`
