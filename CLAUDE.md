# CLAUDE.md - AI Assistant Guide for Generative AI for Beginners

This document provides comprehensive guidance for AI assistants (like Claude) working with this repository. It covers codebase structure, development workflows, conventions, and best practices.

## Repository Overview

**Name:** Generative AI for Beginners
**Owner:** Microsoft
**Type:** Educational Curriculum
**License:** MIT
**Primary Languages:** Python, JavaScript, C#/.NET
**Purpose:** A 12-lesson comprehensive course teaching fundamentals of building Generative AI applications

### Key Resources
- **Main Repository:** https://github.com/microsoft/generative-ai-for-beginners
- **Discord Community:** https://aka.ms/genai-discord
- **Learning Collection:** https://aka.ms/genai-collection
- **Founders Hub:** https://aka.ms/genai-foundershub

---

## Codebase Structure

### Directory Organization

```
generative-ai-for-beginners/
├── .devcontainer/              # Dev container configuration for GitHub Codespaces
│   ├── devcontainer.json       # VS Code dev container config
│   ├── post-create.sh          # Post-creation setup script
│   └── Setup.txt               # Setup instructions
├── .github/                    # GitHub configuration
│   ├── workflows/              # GitHub Actions workflows
│   │   ├── validate-markdown.yml    # Validates markdown on PRs
│   │   ├── deploy-quiz-app.yml      # Quiz app deployment
│   │   ├── welcome-pr.yml           # Welcome message for PRs
│   │   ├── welcome-issue.yml        # Welcome message for issues
│   │   ├── stale.yml                # Stale issue/PR management
│   │   └── lock.yml                 # Lock closed issues/PRs
│   └── ISSUE_TEMPLATE/         # Issue templates
├── .vscode/                    # VS Code configuration
│   └── ltex.dictionary.en-US.txt    # Spell-check dictionary
├── docs/                       # Documentation for Docsify website
│   ├── _navbar.md              # Navigation bar
│   ├── _sidebar.md             # Sidebar navigation
│   └── .nojekyll               # Disable Jekyll on GitHub Pages
├── images/                     # Shared repository images and assets
│   ├── favicon-*.png           # Favicons (16x16, 32x32, 192x192, 512x512)
│   ├── apple-touch-icon.png    # Apple touch icon
│   └── repository-thumbnail.png     # Repo thumbnail
├── translation/                # Root-level translations
│   └── cn/                     # Chinese translations
├── [00-13]-*/                  # 14 lesson directories (numbered)
│   ├── README.md               # Main lesson content
│   ├── images/                 # Lesson-specific images
│   ├── translations/           # Lesson translations
│   │   └── cn/                 # Chinese translations
│   ├── *.ipynb                 # Jupyter notebooks (code lessons)
│   ├── *.py                    # Python scripts/assignments
│   ├── dotnet/                 # C# polyglot notebooks
│   │   └── *.dib               # .NET interactive notebooks
│   ├── javascript/             # JavaScript code (some lessons)
│   │   ├── assignment.js
│   │   └── solution.js
│   ├── scripts/                # Helper scripts (lesson 08)
│   └── requirements.txt        # Lesson-specific dependencies
├── .env.copy                   # Environment variable template
├── .gitignore                  # Git ignore rules
├── .nojekyll                   # GitHub Pages config
├── CODE_OF_CONDUCT.md          # Microsoft Open Source Code of Conduct
├── CONTRIBUTING.md             # Contribution guidelines
├── SECURITY.md                 # Security policy
├── README.md                   # Main course guide
├── index.html                  # Docsify entry point
├── docsifytopdf.js             # PDF conversion utility
├── package.json                # Node.js dependencies
├── package-lock.json           # Locked Node.js dependencies
└── requirements.txt            # Global Python dependencies
```

### Lesson Directory Pattern

The repository contains **14 lessons** (00-13) with the naming pattern: `[number]-[descriptive-name]/`

| # | Lesson | Type | Has Code |
|---|--------|------|----------|
| 00 | Course Setup | Setup/Intro | No |
| 01 | Introduction to GenAI | Conceptual | No |
| 02 | Exploring LLMs | Conceptual | No |
| 03 | Using GenAI Responsibly | Conceptual | No |
| 04 | Prompt Engineering Fundamentals | Code/Concept | Yes |
| 05 | Advanced Prompts | Code | Yes |
| 06 | Text Generation Apps | Code | Yes |
| 07 | Chat Applications | Code | Yes |
| 08 | Search Applications | Code | Yes |
| 09 | Image Generation | Code | Yes |
| 10 | Low Code AI Apps | Low Code | Yes |
| 11 | Function Calling | Code | Yes |
| 12 | UX Design for AI | Design | No |
| 13 | Continued Learning | Resources | No |

### Technology Stack

**Python Stack:**
- OpenAI Python SDK (v4.10.0+)
- Jupyter/IPython notebooks
- Data libraries: pandas, numpy, matplotlib
- Utilities: python-dotenv, tiktoken, tqdm, ipywidgets

**JavaScript Stack:**
- OpenAI JavaScript SDK (v4.10.0+)
- Node.js environment
- Docsify.js for documentation

**C#/.NET Stack:**
- Polyglot Notebooks (.dib format)
- Azure OpenAI SDK
- .NET interactive environment

**Web Framework:**
- Docsify.js (documentation display)
- Static HTML-based site hosted on GitHub Pages

---

## Development Environment Setup

### Prerequisites
- Python 3.x
- Node.js (for JavaScript examples and Docsify)
- .NET SDK (for C# examples)
- OpenAI API key or Azure OpenAI credentials

### Environment Configuration

1. **Copy the environment template:**
   ```bash
   cp .env.copy .env
   ```

2. **Add your API key:**
   ```bash
   echo "OPENAI_API_KEY=your-key-here" > .env
   ```

3. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Install Node.js dependencies (for documentation):**
   ```bash
   npm install
   ```

### GitHub Codespaces

The repository is configured for GitHub Codespaces with:
- Dev container: `mcr.microsoft.com/devcontainers/universal:2`
- CPU requirements: 4 cores
- Pre-installed extensions: Python, Jupyter
- Automatic dependency installation via `requirements.txt`

**Post-creation command:**
```bash
bash .devcontainer/post-create.sh
```

---

## Key Conventions and Guidelines

### Markdown and Documentation Standards

#### Link Formatting
1. **All URLs must be wrapped correctly:**
   ```markdown
   [Link text](https://example.com)  # Correct
   [Link text] (https://example.com) # Wrong - extra space
   ```

2. **Relative links must start with `./` or `../`:**
   ```markdown
   [Lesson 01](./01-introduction-to-genai/README.md)  # Correct
   [Lesson 01](01-introduction-to-genai/README.md)    # Wrong
   ```

3. **All relative links MUST include tracking ID:**
   ```markdown
   [Setup](./00-course-setup/README.md?WT.mc_id=academic-105485-koreyst)
   ```

4. **URLs from specific domains MUST have tracking ID:**
   Domains requiring tracking: github.com, microsoft.com, visualstudio.com, aka.ms, azure.com
   ```markdown
   [Azure](https://azure.microsoft.com?WT.mc_id=academic-105485-koreyst)
   ```

5. **No country-specific locales in URLs:**
   ```markdown
   https://docs.microsoft.com/azure/  # Correct
   https://docs.microsoft.com/en-us/azure/  # Wrong - has /en-us/
   ```

#### Image Conventions
1. All images must be stored in `./images` folder (lesson-specific) or `/images` (shared)
2. Image names must use English characters, numbers, and dashes only
3. No spaces or special characters in image names
4. Use descriptive names: `prompt-engineering-diagram.png` not `image1.png`

### Code Conventions

#### Python
- Use virtual environments for development
- Follow PEP 8 style guidelines
- Include docstrings for functions and classes
- Use type hints where appropriate
- Keep notebooks clean with clear markdown sections

#### JavaScript
- Use modern ES6+ syntax
- Follow Node.js best practices
- Use async/await for OpenAI API calls
- Include error handling

#### C#/.NET
- Use polyglot notebook format (.dib)
- Follow .NET naming conventions
- Include XML documentation comments
- Use async/await patterns

### Translation Guidelines

**CRITICAL:** Never use machine translation. Translations must be done by proficient human translators.

- Translations go in `translations/cn/` subdirectories
- Currently, primary translation is Simplified Chinese
- Must translate entire lesson, not partial content
- Create single PR for all translated files in a lesson

---

## Contribution Workflow

### Before Making Changes

1. **Fork the repository** to your own GitHub account
2. **Create a feature branch** (never work directly on main)
3. **Ensure you understand CLA requirements:**
   - All contributions require Contributor License Agreement (CLA)
   - CLA-bot will automatically check on PRs
   - One-time signature across all Microsoft repos

### Making Changes

1. **One change per PR:**
   - Bug fix in one PR
   - Documentation update in separate PR
   - Feature addition in another PR
   - Exception: Complete translations (all files together)

2. **Keep main branch updated:**
   - Sync your fork before starting work
   - Rebase if conflicts arise
   - Never combine unrelated changes

3. **Follow validation rules:**
   - All relative paths must work locally
   - All links must have tracking IDs
   - No country locales in URLs
   - Images properly named and stored

### Testing Locally

**Before submitting PR, verify:**

1. **Links work in VS Code:**
   - Hover over links and Ctrl+Click to verify they work
   - VS Code will show broken links

2. **Relative paths are correct:**
   - Type `./` or `../` and let VS Code autocomplete
   - This ensures paths are valid

3. **Tracking IDs are present:**
   - Check all relative links have `?WT.mc_id=academic-105485-koreyst`
   - Check URLs from specified domains have tracking

4. **Code runs successfully:**
   - Test Python notebooks end-to-end
   - Verify JavaScript examples execute
   - Check .NET notebooks compile

### Submitting Pull Requests

1. **Write clear PR description:**
   - Explain what changed and why
   - Reference any related issues
   - Include testing notes

2. **Expect automated validation:**
   - Check Broken Relative Paths
   - Check Paths Have Tracking
   - Check URLs Have Tracking
   - Check URLs Don't Have Locale

3. **Respond to feedback:**
   - Address automated workflow comments
   - Make requested changes promptly
   - Keep PR scope focused

---

## GitHub Actions Workflows

### Validation Workflow (validate-markdown.yml)

Triggered on: Pull requests to main that modify `.md` or `.ipynb` files

**Four validation jobs:**

1. **check-broken-paths:**
   - Verifies all relative paths resolve correctly
   - Comments on PR if broken paths found
   - Fails PR if validation fails

2. **check-paths-tracking:**
   - Ensures relative paths have tracking ID
   - Comments with missing tracking locations
   - Runs even if previous job fails

3. **check-urls-tracking:**
   - Ensures URLs from specified domains have tracking
   - Comments with missing tracking locations
   - Runs even if previous job fails

4. **check-urls-locale:**
   - Ensures no country-specific locales in URLs
   - Comments with problematic URLs
   - Runs even if previous job fails

**All jobs must pass for PR to merge.**

### Other Workflows

- **deploy-quiz-app.yml:** Deploys quiz applications
- **welcome-pr.yml:** Welcomes new contributors
- **welcome-issue.yml:** Welcomes new issue reporters
- **stale.yml:** Marks stale issues/PRs
- **lock.yml:** Locks closed issues/PRs

---

## Common Tasks and Commands

### Working with Python Notebooks

```bash
# Activate virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook

# Run specific notebook
jupyter nbconvert --to notebook --execute notebook.ipynb
```

### Working with JavaScript

```bash
# Install dependencies
npm install

# Run JavaScript example
node javascript/solution.js
```

### Building Documentation

```bash
# Install docsify-cli globally
npm install -g docsify-cli

# Serve documentation locally
docsify serve docs

# Convert to PDF
npm run convert
```

### Testing Changes Locally

```bash
# Check Python syntax
python -m py_compile *.py

# Run Jupyter notebooks
jupyter nbconvert --to notebook --execute *.ipynb

# Check markdown links (manual in VS Code)
# Hover over links and Ctrl+Click to verify
```

---

## File Organization Patterns

### Adding a New Lesson

If creating a new lesson, follow this structure:

```
[number]-[lesson-name]/
├── README.md                   # Main lesson content
├── images/                     # Lesson-specific images
│   └── [lesson-name]-*.png
├── notebook.ipynb              # Jupyter notebook (if code lesson)
├── assignment.py               # Python assignment (if applicable)
├── solution.py                 # Python solution (if applicable)
├── dotnet/                     # .NET notebooks (if applicable)
│   └── notebook.dib
├── javascript/                 # JavaScript code (if applicable)
│   ├── assignment.js
│   └── solution.js
├── requirements.txt            # Lesson-specific dependencies (if needed)
└── translations/               # Translations
    └── cn/
        └── README.md
```

### Lesson README Structure

Each lesson README should include:

1. **Header with lesson banner image**
2. **Learning objectives**
3. **Prerequisites**
4. **Conceptual content with diagrams**
5. **Code examples (if applicable)**
6. **Hands-on assignment**
7. **Knowledge check**
8. **Resources and further reading**
9. **Continue learning link**

### Naming Conventions

**Directories:**
- Lowercase with hyphens: `building-chat-applications`
- Numbered prefix: `07-building-chat-applications`

**Files:**
- README.md (capitalized)
- notebook.ipynb (lowercase)
- assignment.py, solution.py (lowercase)
- Images: descriptive-name-with-hyphens.png

**Branches:**
- feature/add-lesson-14
- fix/broken-link-lesson-05
- docs/update-contributing-guide

---

## Important Notes for AI Assistants

### When Modifying Content

1. **Always preserve tracking IDs:**
   - Don't remove `?WT.mc_id=academic-105485-koreyst` from links
   - Add tracking to any new links

2. **Maintain consistent formatting:**
   - Follow existing markdown structure
   - Keep lesson structure consistent
   - Preserve image naming conventions

3. **Test before committing:**
   - Verify all relative links work
   - Check code examples run successfully
   - Ensure notebooks execute without errors

4. **Respect translations:**
   - Don't modify translations unless you're proficient in the language
   - Keep English and translations in sync
   - Never use machine translation

### When Adding Code

1. **Multiple SDK support:**
   - Provide Python examples (primary)
   - Consider JavaScript alternatives
   - Include .NET polyglot notebooks where relevant

2. **API key handling:**
   - Always use environment variables
   - Reference `.env.copy` pattern
   - Never commit actual API keys
   - Include setup instructions

3. **Dependencies:**
   - Add to `requirements.txt` if global
   - Create lesson-specific `requirements.txt` if needed
   - Pin versions for reproducibility
   - Test on fresh environment

4. **Error handling:**
   - Include try/except blocks
   - Provide clear error messages
   - Handle API rate limits gracefully
   - Check API key existence

### When Reviewing PRs

1. **Check automated validation:**
   - All four workflow checks must pass
   - Review workflow comments
   - Verify fixes address issues

2. **Code quality:**
   - Code runs without errors
   - Follows language conventions
   - Includes comments/documentation
   - Uses best practices

3. **Content quality:**
   - Clear explanations
   - Accurate technical content
   - Proper grammar and spelling
   - Consistent with other lessons

4. **Accessibility:**
   - Alt text for images
   - Clear headings structure
   - Code examples well-commented
   - Links are descriptive

### When Encountering Issues

1. **Broken links:**
   - Use VS Code path autocomplete
   - Test locally before pushing
   - Check tracking ID present

2. **Code not working:**
   - Verify API keys configured
   - Check dependency versions
   - Test in clean environment
   - Review OpenAI SDK changelog

3. **Workflow failures:**
   - Read automated comments carefully
   - Fix exactly what's highlighted
   - Re-run after fixes
   - Ask for help if unclear

4. **Translation conflicts:**
   - Defer to human translators
   - Don't modify without proficiency
   - Keep issues separate from code changes
   - Coordinate with translation team

---

## Quick Reference

### Essential Commands

```bash
# Setup
cp .env.copy .env
pip install -r requirements.txt

# Development
jupyter notebook
python assignment.py
node javascript/solution.js

# Documentation
docsify serve docs

# Validation (manual)
# Use VS Code to check links with Ctrl+Click
```

### Essential Links

- Contributing Guide: `./CONTRIBUTING.md`
- Code of Conduct: `./CODE_OF_CONDUCT.md`
- Security Policy: `./SECURITY.md`
- Main README: `./README.md`

### Tracking ID Template

```
?WT.mc_id=academic-105485-koreyst
```

### File Path Patterns

```markdown
# Relative to current directory
[Link](./README.md?WT.mc_id=academic-105485-koreyst)

# Parent directory
[Link](../00-course-setup/README.md?WT.mc_id=academic-105485-koreyst)

# Images
![Alt text](./images/diagram.png)
```

---

## Version History

- **v1.0** (2025-11-15): Initial CLAUDE.md creation with comprehensive repository documentation

---

## Maintainers

For questions about this guide or repository structure, please:
- Open an issue at: https://github.com/microsoft/generative-ai-for-beginners/issues
- Join Discord: https://aka.ms/genai-discord
- Review Contributing Guide: `./CONTRIBUTING.md`

---

**Last Updated:** 2025-11-15
**Repository Version:** Current (as of last commit)
**Maintained By:** Microsoft Cloud Advocates and Community
