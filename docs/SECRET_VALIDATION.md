# Secret Validation Guide

This repository includes automated validation to prevent secrets from being committed or pushed to the remote repository.

## 🔒 Automated Validation

### Pre-Push Hook (Automatic)

A **git pre-push hook** automatically validates your changes before pushing to remote:

- **Location**: `.git/hooks/pre-push`
- **Trigger**: Runs automatically on `git push`
- **Action**: Blocks push if secrets detected

The hook checks for:
- ✅ JWT tokens (long tokens)
- ✅ AWS access keys
- ✅ API keys (OpenAI, Stripe, Google, etc.)
- ✅ Private keys
- ✅ Database URLs with passwords
- ✅ `.env` files (except `.env.example`)
- ✅ Secret file types (`.key`, `.pem`, `.crt`, etc.)

### Manual Validation

You can run validation manually at any time:

```bash
# Validate all tracked files
npm run validate:secrets

# Validate only staged files (before commit)
npm run validate:secrets:staged
```

Or run the script directly:

```bash
# Node.js version (works on all platforms)
node scripts/validate-secrets.js

# Check only staged files
node scripts/validate-secrets.js --staged

# PowerShell version (Windows)
pwsh scripts/validate-secrets-pwsh.ps1
pwsh scripts/validate-secrets-pwsh.ps1 -Staged
```

## 📋 What Gets Checked

### Secret Patterns Detected

1. **JWT Tokens**: `eyJ...` tokens longer than 40 characters
2. **AWS Access Keys**: `AKIA...` format
3. **OpenAI/Stripe Keys**: `sk-...` format
4. **Google API Keys**: `AIza...` format
5. **Private Keys**: `-----BEGIN PRIVATE KEY-----`
6. **Database URLs**: `postgresql://user:password@host`

### File Types Blocked

- `.env` files (except `.env.example`)
- `.key` files
- `.pem` files
- `.crt` files
- Files with `secrets` or `credentials` in the name
- Directories named `secrets/` or `.secrets/`

### Exclusions

The validator automatically skips:
- Binary files (images, PDFs, archives)
- `node_modules/`
- Build outputs (`dist/`, `build/`)
- Test data with obvious placeholders (`example`, `test`, `placeholder`)
- Documentation examples (when clearly marked)

## 🚨 When Secrets Are Detected

If secrets are found:

1. **Pre-push hook** blocks the push automatically
2. **Manual validation** shows detailed report of issues
3. **Fix**: Remove secrets from files before pushing

### Example Error

```
❌ SECRET DETECTED in: config/database.ts
   Pattern: Database URL with Password
   Match: postgresql://user:secret123@host:5432/db

🚨 BLOCKED: Secrets detected in files to be pushed!
Please remove secrets before pushing.
```

## ✅ Best Practices

1. **Always use environment variables** for secrets:
   ```typescript
   // ✅ Good
   const apiKey = process.env.API_KEY;
   
   // ❌ Bad
   const apiKey = 'sk-abc123...';
   ```

2. **Never commit `.env` files**:
   - `.env` is already in `.gitignore`
   - Use `.env.example` for documentation

3. **Validate before pushing**:
   ```bash
   npm run validate:secrets
   git push
   ```

4. **If secrets are accidentally committed**:
   - Remove them immediately
   - Rotate the exposed secrets
   - Consider using `git filter-branch` or BFG Repo-Cleaner if already pushed

## 🛠️ Troubleshooting

### Pre-push hook not running?

On Windows, ensure Git Bash or PowerShell is used:

```bash
# Check if hook exists
ls .git/hooks/pre-push

# Make executable (Linux/Mac)
chmod +x .git/hooks/pre-push

# Test manually
.git/hooks/pre-push
```

### False positives?

If the validator flags something that's not actually a secret:

1. **Use placeholders**: `your_api_key_here`, `example_key`, etc.
2. **Add to exclusions**: Update the pattern exclusions in the script
3. **Check context**: Ensure it's clearly example/test data

### Need to bypass validation?

**⚠️ WARNING**: Only bypass in emergencies, and only temporarily!

```bash
# Skip pre-push hook (NOT RECOMMENDED)
git push --no-verify
```

**Always validate manually** after bypassing:
```bash
npm run validate:secrets
```

## 📚 Related Documentation

- [`.gitignore`](../.gitignore) - Files automatically excluded from Git
- [`env.example`](../env.example) - Template for environment variables
- [Project Rules](../.cursor/rules/Project.mdc) - Secret handling policies

---

**Remember**: Secrets in version control can never be fully removed. Always rotate exposed secrets immediately!

