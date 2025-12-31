# CLAUDE.md - AI Assistant Guide for aem-test-repo

## Repository Overview

This is an **Adobe Experience Manager (AEM) Cloud Manager validation repository**. It serves as a minimal test repository for validating Adobe Cloud Manager integration and authentication.

### Purpose
- Validate Cloud Manager access and permissions
- Demonstrate repository ownership through challenge-response mechanism
- Test repository connectivity with Adobe Cloud Manager

### Repository Metadata
- **Owner**: daniel-at-pop
- **Repository**: aem-test-repo
- **Primary Branch**: Not specified (minimal repo)
- **Current Working Branch**: `claude/claude-md-mjthqox8pk7tx5uh-bVfhB`

## Repository Structure

```
aem-test-repo/
├── .git/                    # Git version control
├── .well-known/            # Well-known URIs (RFC 8615)
│   └── adobe/
│       └── cloud-manager-challenge  # Adobe Cloud Manager validation token
└── CLAUDE.md               # This file - AI assistant guide
```

### Key Files

#### `.well-known/adobe/cloud-manager-challenge`
- **Purpose**: Contains a UUID token used by Adobe Cloud Manager to verify repository ownership
- **Format**: Single-line UUID (e.g., `0e606f04-d291-47c3-9be6-7987a9064adb`)
- **Location**: `.well-known/adobe/cloud-manager-challenge:1`
- **Critical**: This file should NOT be modified without proper authorization
- **Standard**: Follows RFC 8615 well-known URI specification

## Technology Stack

### Platform
- **Type**: Adobe Experience Manager (AEM) Cloud Manager integration
- **Version Control**: Git
- **Purpose**: Validation/Testing repository

### No Build Tools
This repository contains no:
- Package managers (npm, yarn, maven, etc.)
- Build systems
- Dependencies
- Source code
- Test frameworks

## Development Workflows

### Branch Strategy

**Feature Branches**: All development must occur on feature branches with specific naming convention:
- Pattern: `claude/claude-md-{session-id}`
- Example: `claude/claude-md-mjthqox8pk7tx5uh-bVfhB`
- **Critical**: Branch names MUST start with `claude/` and end with matching session ID

### Git Operations

#### Pushing Changes
```bash
# Always use upstream tracking
git push -u origin <branch-name>

# Branch must follow pattern: claude/*
# Otherwise push will fail with 403 HTTP error
```

**Retry Policy for Network Errors**:
- Retry up to 4 times on network failures
- Exponential backoff: 2s, 4s, 8s, 16s
- Only retry on network errors, not authorization failures

#### Fetching/Pulling
```bash
# Prefer specific branch fetching
git fetch origin <branch-name>

# For pulls
git pull origin <branch-name>

# Apply same retry policy as push operations
```

### Commit Practices

**Commit Message Style**:
Based on existing commit history:
- Use lowercase, concise messages
- Example: "adding secret to validate w CM"
- Focus on action and purpose
- Abbreviations acceptable (w = with, CM = Cloud Manager)

**When to Commit**:
- After modifying the cloud-manager-challenge file (with authorization)
- After adding documentation
- After any structural changes to the repository

### Security Considerations

#### Sensitive Files
The `.well-known/adobe/cloud-manager-challenge` file contains a validation token:
- **Classification**: Potentially sensitive (UUID token)
- **Visibility**: Should be in repository (required for Cloud Manager)
- **Modification**: Only modify with explicit authorization
- **Purpose**: Adobe Cloud Manager uses this to verify repository access

**Warning**: Do not commit files with:
- API keys or secrets
- `.env` files with credentials
- Private certificates or keys

## AI Assistant Guidelines

### Working with This Repository

1. **Understand the Purpose**
   - This is a minimal validation repository
   - Primary purpose is Adobe Cloud Manager integration
   - Limited scope - not a full application

2. **File Modifications**
   - **DO NOT** modify `.well-known/adobe/cloud-manager-challenge` without explicit user permission
   - Changes to this file may break Cloud Manager integration
   - Always read files before suggesting modifications

3. **Adding New Files**
   - This repository is intentionally minimal
   - Only add files when explicitly requested
   - Prefer documentation or configuration files
   - Avoid unnecessary complexity

4. **Branch Management**
   - Always work on designated feature branches
   - Never push to main/master without permission
   - Follow branch naming convention: `claude/{session-id}`
   - Verify branch name before pushing

5. **Git Operations Safety**
   - Always use `git push -u origin <branch-name>`
   - Verify branch name matches pattern before push
   - Implement retry logic for network failures
   - Never force push without explicit permission

### Common Tasks

#### Adding Documentation
```bash
# Documentation is welcome and helpful
# Examples: README.md, CONTRIBUTING.md, docs/
git add <new-doc-file>
git commit -m "add documentation for [purpose]"
git push -u origin claude/claude-md-{session-id}
```

#### Updating Cloud Manager Challenge
```bash
# ONLY with explicit authorization
# Read current value first
cat .well-known/adobe/cloud-manager-challenge

# If authorized to update:
echo "new-uuid-value" > .well-known/adobe/cloud-manager-challenge
git add .well-known/adobe/cloud-manager-challenge
git commit -m "update cloud manager challenge token"
git push -u origin claude/claude-md-{session-id}
```

#### Creating Pull Requests
```bash
# After changes are committed and pushed
gh pr create --title "Description of changes" --body "$(cat <<'EOF'
## Summary
- List of changes made
- Purpose of changes

## Test Plan
- How to verify changes
- What to check
EOF
)"
```

### Research and Analysis

When asked to analyze or research:

1. **Check Existing Files**: Use `Read` tool on known files
2. **Search for Patterns**: Use `Grep` for content search
3. **Explore Structure**: Use `Glob` for file discovery
4. **Git History**: Check `git log` for context
5. **Document Findings**: Create or update documentation

### Code Quality Standards

Since this is a validation repository:
- **No code quality tools** are configured
- **No linting** required
- **No testing** framework present
- **Focus on documentation** clarity and accuracy

### Anti-Patterns to Avoid

1. ❌ **Don't over-engineer**: This is a simple validation repo
2. ❌ **Don't add unnecessary dependencies**: No package.json needed
3. ❌ **Don't create complex build systems**: None required
4. ❌ **Don't modify the challenge file**: Without authorization
5. ❌ **Don't push to wrong branches**: Follow naming convention

### Best Practices

1. ✅ **Keep it simple**: Minimal is the goal
2. ✅ **Document clearly**: Help others understand purpose
3. ✅ **Ask before modifying**: Especially the challenge file
4. ✅ **Follow conventions**: Branch naming, commit messages
5. ✅ **Verify before push**: Check branch name and remote

## Troubleshooting

### Common Issues

**Push fails with 403 error**:
- ✓ Verify branch name starts with `claude/`
- ✓ Verify branch name ends with correct session ID
- ✓ Check remote URL is correct
- ✓ Ensure you're on the correct branch

**Cloud Manager validation fails**:
- ✓ Verify challenge file exists at `.well-known/adobe/cloud-manager-challenge`
- ✓ Check file contains valid UUID
- ✓ Ensure no extra whitespace or newlines
- ✓ Confirm file is committed and pushed

**Network errors during git operations**:
- ✓ Implement retry logic (up to 4 attempts)
- ✓ Use exponential backoff (2s, 4s, 8s, 16s)
- ✓ Check network connectivity
- ✓ Verify proxy configuration if applicable

## Repository History

**Latest Commit**: `582dab5 - adding secret to validate w CM`
- Purpose: Added Cloud Manager validation token
- File modified: `.well-known/adobe/cloud-manager-challenge`

## Related Documentation

### Adobe Cloud Manager
- Cloud Manager uses the `.well-known` directory for repository validation
- Challenge-response mechanism verifies repository ownership
- Required for connecting repositories to Adobe Cloud Manager

### RFC 8615 - Well-Known URIs
- Standard for defining well-known locations for site-wide metadata
- `.well-known/` directory is a standardized location
- Used by various services for discovery and validation

## Quick Reference

### Essential Commands
```bash
# Check current branch
git branch --show-current

# Check status
git status

# View recent commits
git log --oneline -10

# Read challenge file
cat .well-known/adobe/cloud-manager-challenge

# Push to remote
git push -u origin claude/claude-md-{session-id}

# Create PR
gh pr create --title "Title" --body "Description"
```

### File Locations
- Cloud Manager challenge: `.well-known/adobe/cloud-manager-challenge:1`
- AI assistant guide: `CLAUDE.md` (this file)
- Git configuration: `.git/config`

## Contact and Support

For issues or questions about:
- **Repository purpose**: Contact repository owner (daniel-at-pop)
- **Cloud Manager integration**: Refer to Adobe Cloud Manager documentation
- **AI assistant behavior**: This guide should be your primary reference

---

**Last Updated**: 2025-12-31
**Version**: 1.0.0
**Maintained by**: AI assistants working with this repository
