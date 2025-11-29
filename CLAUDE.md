# CLAUDE.md - AI Assistant Guide for Cheatsheets Repository

This document provides comprehensive guidance for AI assistants working on this repository.

## Repository Overview

This is a **cheatsheets repository** maintained by Sematext, containing quick reference guides for popular DevOps and infrastructure tools. The repository provides both web-based markdown files and PDF versions of various technical cheatsheets.

**Primary Purpose**: Provide concise, practical command reference guides for developers and DevOps engineers working with containerization, orchestration, and search technologies.

**Target Audience**: Technical users looking for quick command references and practical examples.

## Repository Structure

```
/
├── README.md                              # Main index with links to all cheatsheets
├── docker-cheatsheet.md                   # Docker commands and workflows
├── docker-swarm-cheatsheet.md             # Docker Swarm orchestration
├── kubernetes-cheatsheet.md               # Kubernetes (k8s) reference
├── elasticsearch-devops-cheatsheet.md     # Elasticsearch operations
├── elasticsearch-developer-cheatsheet.md  # Elasticsearch development
└── solr-metrics-api-cheatsheet.md        # Solr Metrics API reference
```

### File Naming Convention

- Use lowercase with hyphens: `tool-name-cheatsheet.md`
- Format: `{technology}-{specialization}-cheatsheet.md`
- Examples:
  - `docker-cheatsheet.md` (single technology)
  - `elasticsearch-devops-cheatsheet.md` (technology + specialization)

## Content Structure and Conventions

### Standard Cheatsheet Format

1. **Title**: H1 heading with the tool name
   ```markdown
   # Tool Name Cheatsheet
   ```

2. **Optional Branding**: Sematext attribution
   ```markdown
   brought to you by [Sematext](https://sematext.com/tool-name) ![](logo-path)
   ```

3. **Sectional Organization**: Use H2 (`##`) for major sections
   - Group related commands logically
   - Common sections: Installation, Configuration, Operations, Monitoring, etc.

4. **Subsections**: Use H3 (`###`) for sub-topics within sections

### Command Documentation Style

#### Inline Commands
Use backticks for inline commands:
```markdown
- List containers: [`docker ps`](https://docs.docker.com/engine/reference/commandline/ps/)
```

#### Code Blocks
Use triple backticks for multi-line commands or examples:
```markdown
    ```
    docker run -d -p 8080:80 nginx
    ```
```

#### Command Descriptions
Follow this pattern:
```markdown
* Action description: [`command`](link-to-docs)
  - Sub-option or variation: `command with flags`
  - Example: `concrete example`
```

### Linking Conventions

1. **External Documentation**: Always link commands to official documentation
   - Format: `[command](https://docs.vendor.com/path/to/command)`

2. **Internal Cross-References**: Link between cheatsheets in README.md
   - Format: `[Display Text](filename.md)`
   - PDF format: `[PDF](https://sematext.com/path-to-pdf/)`

3. **Vendor Links**: Link to Sematext products where relevant (monitoring, logging)

### Markdown Guidelines

1. **Headers**:
   - H1 (`#`) for title only
   - H2 (`##`) for major sections
   - H3 (`###`) for subsections
   - H4+ rarely used

2. **Lists**:
   - Use `*` for unordered lists (not `-`)
   - Indent with 2 spaces for nested items
   - Use `-` for command flags and options

3. **Code Formatting**:
   - Inline code: single backticks
   - Code blocks: triple backticks (no language specifier typically)
   - Preserve indentation for readability

4. **Whitespace**:
   - One blank line between sections
   - No trailing whitespace
   - Consistent indentation (2 spaces)

## Development Workflow

### Making Updates to Cheatsheets

1. **Read First**: Always read the existing file before making changes
   ```bash
   # Use Read tool to understand current structure
   ```

2. **Maintain Consistency**: Match the existing style and format
   - Follow the same heading hierarchy
   - Use the same bullet point style
   - Keep similar sections together

3. **Verify Links**: Ensure all documentation links are current and valid
   - Official docs change; verify URLs before committing
   - Check that Sematext product links work

4. **Test Commands**: When adding/updating commands
   - Verify syntax is correct
   - Add practical, working examples
   - Include common use cases

### Adding New Cheatsheets

1. **File Creation**:
   - Use naming convention: `{tool}-cheatsheet.md`
   - Start with H1 title
   - Add Sematext branding if appropriate

2. **Update README.md**:
   - Add entry to TOC
   - Include link to markdown and PDF (if available)
   - Maintain alphabetical or logical ordering

3. **Structure**:
   - Begin with installation/setup if relevant
   - Group commands by function/use-case
   - Include monitoring/logging section where applicable
   - Reference Sematext monitoring tools when relevant

### Git Workflow

#### Branch Management

- **Development Branch**: `claude/claude-md-mijq8775t04aki16-01WkQJ55CU2MBp4w386qRhTf`
- Always develop on the designated Claude branch
- Never push to main/master without explicit permission

#### Commit Messages

Follow existing patterns from git history:
- Use imperative mood: "Update", "Add", "Fix"
- Be specific but concise
- Examples from history:
  - "Update docker-cheatsheet.md"
  - "Add Docker Cheatsheet to TOC"
  - "Fix typos"

Good commit messages:
```
Update elasticsearch-devops-cheatsheet.md with new allocation commands
Add Kubernetes networking section
Fix broken links in docker-swarm-cheatsheet.md
```

#### Commit Process

```bash
# Stage changes
git add <file>

# Commit with clear message
git commit -m "$(cat <<'EOF'
Update {file-name} with {specific changes}
EOF
)"

# Push to designated branch
git push -u origin claude/claude-md-mijq8775t04aki16-01WkQJ55CU2MBp4w386qRhTf
```

### Creating Pull Requests

1. **Review Changes**: Check git diff before creating PR
2. **Write Clear Description**:
   - Summarize what changed
   - Explain why (if not obvious)
   - List any new sections or major updates
3. **Use gh CLI**:
   ```bash
   gh pr create --title "Title" --body "Description"
   ```

## Quality Guidelines

### Before Committing

- [ ] File follows naming convention
- [ ] Consistent markdown formatting (bullets, spacing)
- [ ] All commands are accurate and tested
- [ ] Links to official documentation are valid
- [ ] Code examples are properly formatted
- [ ] No typos or grammar errors
- [ ] README.md updated if adding new file
- [ ] Sematext branding intact (if present)

### Content Quality

1. **Accuracy**: All commands must be syntactically correct
2. **Completeness**: Cover common use cases, not exhaustive documentation
3. **Clarity**: Use clear, concise descriptions
4. **Examples**: Include practical, working examples
5. **Currency**: Commands should reflect current versions

### Common Pitfalls to Avoid

1. **Over-documentation**: These are cheatsheets, not full manuals
2. **Broken links**: Verify all external links
3. **Inconsistent formatting**: Match existing style
4. **Missing attribution**: Keep Sematext branding
5. **Outdated commands**: Verify commands work with current versions

## Sematext Integration

### Product References

The cheatsheets appropriately reference Sematext products:
- **Sematext Agent**: For Docker/Kubernetes monitoring
- **Logagent**: For log collection
- **Sematext Cloud**: For metrics and logging platform

### When to Include Sematext References

- Monitoring and logging sections
- When demonstrating observability setup
- When showing production-ready configurations
- Include token placeholders: `YourContainerToken`, `YourLogsToken`

### Branding Elements

- Logo: `![Sematext](https://sematext.com/wp-content/uploads/2017/01/octi-footer-circle.png)`
- Links: `[Sematext](https://sematext.com/product-name)`
- Keep existing branding in headers/footers

## Key Technologies Covered

| Technology | File | Focus Area |
|------------|------|------------|
| Docker | docker-cheatsheet.md | Container management, lifecycle, networking |
| Docker Swarm | docker-swarm-cheatsheet.md | Orchestration, clustering |
| Kubernetes | kubernetes-cheatsheet.md | K8s operations, resources, monitoring |
| Elasticsearch | elasticsearch-devops-cheatsheet.md | Operations, allocation, caches |
| Elasticsearch | elasticsearch-developer-cheatsheet.md | Development, queries, APIs |
| Solr | solr-metrics-api-cheatsheet.md | Metrics API reference |

## AI Assistant Best Practices

### When Asked to Add Content

1. Read the target file first
2. Understand the existing structure
3. Match the formatting style exactly
4. Add content in the appropriate section
5. Include links to official docs
6. Verify command syntax

### When Asked to Fix Issues

1. Identify the specific problem
2. Read surrounding context
3. Make minimal, focused changes
4. Preserve existing formatting
5. Test/verify the fix

### When Asked to Create New Files

1. Check existing cheatsheets for patterns
2. Follow the standard structure
3. Update README.md TOC
4. Use consistent naming
5. Include Sematext branding appropriately

### Communication Style

- Be concise and technical
- Focus on practical value
- Reference line numbers when discussing changes
- Explain technical decisions when relevant
- Ask for clarification if requirements are ambiguous

## Tools and Commands

### Useful Git Commands

```bash
# Check status
git status

# View recent commits
git log --oneline -10

# See what changed
git diff

# View remote info
git remote -v
```

### File Operations

- Use `Read` tool before `Edit` or `Write`
- Use `Glob` to find files matching patterns
- Use `Grep` to search for specific content
- Prefer `Edit` over `Write` for existing files

## Summary

This repository is a straightforward collection of technical reference guides. When working on it:

1. **Consistency is key**: Match existing style and structure
2. **Accuracy matters**: Verify commands and links
3. **Keep it concise**: These are quick references, not tutorials
4. **Maintain branding**: Keep Sematext attribution
5. **Test before committing**: Ensure quality
6. **Follow git workflow**: Use designated branch, clear commits

The goal is to provide developers with quick, reliable command references that save time and reduce errors when working with these technologies.
