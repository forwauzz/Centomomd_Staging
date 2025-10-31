# 🔒 Secret Validation Quick Reference

## Before Pushing to Remote

**Run validation to ensure no secrets will be pushed:**

```bash
npm run validate:secrets
```

✅ **If it passes**: Safe to push  
❌ **If it fails**: Fix the issues before pushing

## Validation Commands

```bash
# Validate all tracked files
npm run validate:secrets

# Validate only staged files (before commit)
npm run validate:secrets:staged
```

## Automatic Protection

A **pre-push hook** automatically runs when you do `git push`:
- ✅ Blocks push if secrets detected
- ✅ Shows which files contain secrets
- ✅ Prevents accidental secret leaks

## What Gets Checked

- JWT tokens
- AWS access keys  
- API keys (OpenAI, Stripe, Google, etc.)
- Private keys
- Database URLs with passwords
- `.env` files (except `.env.example`)
- Secret file types (`.key`, `.pem`, `.crt`)

## Need Help?

See full documentation: [`docs/SECRET_VALIDATION.md`](docs/SECRET_VALIDATION.md)

---

**Remember**: Validation runs automatically on push, but you can also check manually anytime!

