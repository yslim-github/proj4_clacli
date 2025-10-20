# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Status

**Current State**: New project awaiting initialization
**Project Name**: clacli (likely Claude CLI tool)
**Working Directory**: `/home/yslim/project/proj4_clacli`

This file should be updated as the project progresses through initialization and development phases.

---

## Getting Started - Project Initialization

Before development can begin, the following must be set up:

### 1. Initialize Version Control
```bash
git init
git config user.name "Your Name"
git config user.email "your.email@example.com"
```

### 2. Choose Technology Stack
Determine the primary language and framework:
- **Python**: Use `pyproject.toml` for configuration
- **Node.js**: Use `package.json` for configuration
- **Go/Rust**: Use language-specific manifests

### 3. Create Basic Project Structure
```
proj4_clacli/
├── .github/              # GitHub workflows and templates
├── docs/                 # Documentation
├── src/                  # Source code (or language-specific dir)
├── tests/                # Test suite
├── .gitignore
├── README.md             # Project overview
├── CLAUDE.md             # This file (update as needed)
└── [config files]        # package.json, pyproject.toml, etc.
```

### 4. Create Core Documentation
- `README.md`: Project description, installation, usage examples
- `.gitignore`: Language-specific ignores
- Configuration file: `package.json` or `pyproject.toml`

---

## Architecture & Design Patterns

*To be added once project type and architecture decisions are made*

Key sections to add:
- **High-level system architecture**: How major components interact
- **Design patterns**: Key architectural decisions and their rationale
- **Module relationships**: Dependencies between major components
- **External interfaces**: API design, CLI command structure

---

## Development Commands

*To be populated based on chosen tech stack*

Once the project is initialized, document:

### Build
```bash
# Example:
npm run build
# or
python -m build
```

### Testing
```bash
# Example:
npm test
# Single test:
npm test -- --testNamePattern="specific test"
# or
pytest tests/test_specific.py
```

### Linting & Formatting
```bash
# Example:
npm run lint
npm run format
```

### Development Server/REPL
```bash
# Example:
npm run dev
# or
python -m clacli
```

### CI/CD
Document any GitHub Actions, pre-commit hooks, or deployment processes.

---

## Important Files & Their Roles

*To be added as files are created*

- **Configuration files**: What each config does and when it's used
- **Entry points**: Main CLI commands or application entry points
- **Core modules**: Key architectural components
- **Test configuration**: How tests are organized and run

---

## Common Pitfalls & Notes

*Add project-specific guidance as development progresses*

Examples to add:
- Environment setup requirements
- Common build issues and solutions
- Performance considerations
- Security considerations specific to the tool

---

## Next Steps for Future Claude Instances

1. Check this file for the latest project status
2. Review the README.md for project purpose and setup
3. Examine package.json (or equivalent) for dependencies and scripts
4. Read the main entry point to understand the CLI structure
5. Review key architectural documents in `docs/` if present
