# Security Checklist

Security debt is code, configuration, or repository state that increases the risk of a breach, data leak, or compromise. It's the category where false negatives are the most expensive — a missed finding here can mean production incidents, CVEs, regulatory exposure. This checklist covers the classes that a code-and-configuration read can realistically catch: secret leaks, input-validation gaps, classic injection points, authentication / authorization holes, and insecure configuration.

Security findings follow stricter rules than other categories:
- **Redact ruthlessly.** If the evidence includes a secret value, replace it with `[REDACTED]` before writing to `findings.md`. Record the file and line so the finding is actionable; never paste the value.
- **Severity floor.** Any committed secret, any SQL-concatenation, any default-open auth is at least `high`. A committed private key or active production credential is `critical`.
- **`auto_fixable: false` by default.** The fix often involves rotating credentials, touching auth flow, or coordinating with ops. Auto-applying the wrong fix can create a worse problem.

---

## 0. Applicability

Apply to every project. The subsections gate on what the project *has*:

- Every repo gets sections 1 (secrets) and 9 (supply chain).
- Any repo with HTTP/RPC/CLI entry points adds sections 2–4.
- Any repo with auth gets section 5.
- Any repo with user-generated content or file uploads gets section 6.
- Any repo with client-side code gets section 7.
- Any repo with infra / Docker / IaC gets section 8.

---

## 1. Committed Secrets and Credential Leaks

The highest-severity, highest-frequency category. Start here.

- [ ] No `.env`, `.env.local`, `.env.production`, or similar file committed to the repo. If `.env` is present, it's a critical finding regardless of contents (the pattern is the risk — the file is in git history even if cleaned today).
- [ ] `.gitignore` contains `.env` and all reasonable variants (`*.env`, `.env.*`, `!.env.example`). Verify from the root of the repo.
- [ ] No API keys, tokens, passwords, or connection strings in source files. Grep for common patterns: `api_key`, `apikey`, `secret`, `password`, `authorization`, `bearer`, `-----BEGIN`, `aws_access_key`, `sk_live_`, `ghp_`, `xoxb-`, `hf_`, `SUPABASE_SERVICE_ROLE_KEY`.
- [ ] No credentials in git history (`git log -p | grep -iE 'password|secret|key'` — if invoked with permission). A finding must note whether rotation is needed (if the secret was ever real).
- [ ] Example env files (`.env.example`, `.env.template`) contain placeholder values only, not real credentials.
- [ ] CI/CD config (`.github/workflows/*.yml`, `.gitlab-ci.yml`, `azure-pipelines.yml`) does not have inline secrets — uses the platform's secret store.
- [ ] Docker `ENV` / `ARG` instructions don't bake secrets into image layers.
- [ ] Database connection strings in config don't include credentials in plaintext when env vars would work.
- [ ] Cloud IAM credentials file (`credentials`, `.aws/credentials`, `gcloud` config) is not present in the repo.

## 2. Injection: SQL, Shell, Template, Path

- [ ] No SQL queries built by string concatenation or template interpolation with user input. Parameterized queries / ORM query builder only. `` `SELECT * FROM users WHERE id = ${req.body.id}` `` is a critical finding.
- [ ] No `exec` / `spawn` / `system` / `subprocess.Popen(shell=True)` / `os.system` called with concatenated user input.
- [ ] No server-side template rendering that concatenates user input into the template string (classic SSTI in Jinja/Twig/ERB).
- [ ] No file reads/writes using paths that concatenate user input without normalization + containment check. Path traversal.
- [ ] No `eval` / `Function` / `new Function()` / Python `exec()` with user input.
- [ ] Deserialization of user input uses safe formats (JSON with schema validation) — never `pickle.loads` / `yaml.load` (non-safe) / Java `ObjectInputStream` with untrusted data.

## 3. Input Validation at Boundaries

Overlaps with `bugs-and-logic-checklist.md` but the security angle is distinct: validation prevents classes of exploits, not just incorrect results.

- [ ] Every external-facing handler validates request shape with a schema (zod, pydantic, joi, ajv, FluentValidation).
- [ ] Numeric IDs from URLs/bodies are validated for type AND range (`parseInt(id)` that returns `NaN` is silently coerced elsewhere).
- [ ] String inputs that will be rendered into HTML are sanitized with a context-aware library (DOMPurify, bleach, OWASP Java Encoder) — not regex.
- [ ] File upload handlers validate content-type AND actual magic bytes, not just extension.
- [ ] File uploads have size limits enforced before full buffer.
- [ ] Redirect URLs validated against an allow-list; no open redirects.
- [ ] CORS allow-list is explicit, not `*` in production code paths. `cashmoney`'s `.env.example` sets `CORS_ORIGIN=*` — note this is a template example but verify the production deployment isn't carrying it forward.

## 4. Authentication and Session Management

- [ ] Password storage uses a purpose-built KDF: argon2, bcrypt, scrypt, or PBKDF2 with appropriate work factor. Never MD5/SHA1/SHA256-without-salt.
- [ ] JWT signing uses a sufficient algorithm (HS256 with a strong secret, or RS256/ES256). `alg: none` rejected. Algorithm confusion prevented (library's verify explicitly specifies expected algorithm).
- [ ] Session cookies: `HttpOnly`, `Secure`, `SameSite=Lax` or `Strict`, appropriate expiry.
- [ ] MFA / 2FA code path exists if the product has one; backup codes stored hashed.
- [ ] Account lockout / rate limiting on login to prevent credential stuffing.
- [ ] Password reset flow: tokens are single-use, expire quickly, sent only to verified emails.
- [ ] OAuth flows: `state` parameter used for CSRF; PKCE for public clients; tokens stored appropriately (httpOnly cookie for server, secure store for native apps).

## 5. Authorization

- [ ] Every HTTP handler has an explicit auth check — authorization is not implicit from routing.
- [ ] Horizontal-access checks enforced (user can access their own resources, not others'). Classic IDOR vulnerability.
- [ ] Admin endpoints are gated on role, not just authenticated status.
- [ ] No "security through obscurity" endpoints (`/internal/...` that are reachable but undocumented).
- [ ] Role checks happen server-side; client-side role UI is cosmetic.
- [ ] Service-to-service auth uses mTLS, signed requests, or short-lived tokens — not shared secrets in env vars (except where mandatory).

## 6. Cryptographic Primitives

- [ ] No custom crypto. Use vetted libraries: libsodium, Web Crypto API, Go's crypto stdlib, .NET's System.Security.Cryptography.
- [ ] Random values for security use cryptographically-secure PRNGs (`crypto.randomBytes`, `secrets.token_bytes`, `RandomNumberGenerator.GetBytes`) — not `Math.random`, `rand()`, `random.random()`.
- [ ] Symmetric encryption uses authenticated modes (AES-GCM, ChaCha20-Poly1305) — not CBC without HMAC, not ECB.
- [ ] Certificate / TLS pinning appropriate to the client context.
- [ ] No outdated TLS versions accepted server-side (TLS 1.0/1.1 disabled).

## 7. Client-Side / Browser Security

- [ ] Content-Security-Policy header configured, ideally nonce-based or strict-dynamic.
- [ ] `X-Frame-Options` / `frame-ancestors` CSP to prevent clickjacking.
- [ ] Cookies: see section 4.
- [ ] No `dangerouslySetInnerHTML` / `v-html` / `bypassSecurityTrustHtml` with user input.
- [ ] `target="_blank"` links include `rel="noopener noreferrer"`.
- [ ] localStorage/sessionStorage does not contain auth tokens or sensitive data (XSS-accessible).
- [ ] Environment config in the client bundle does not include server-only secrets. (Bundler + variable naming — `PUBLIC_` prefix discipline.)

## 8. Infrastructure and Runtime Configuration

- [ ] Docker containers do not run as root by default. `USER` directive set.
- [ ] Docker images minimize surface (`-alpine`, distroless, or multi-stage builds that discard build tooling).
- [ ] No `latest` tag for production base images.
- [ ] Exposed ports in `docker-compose.yml` match intended surface — `0.0.0.0` binding on dev services is fine; on production-intent services it's a red flag. (`cashmoney`'s redis is exposed on `6379:6379` to the host — verify this is intentional for dev only.)
- [ ] Kubernetes / orchestrator manifests: resource limits set, security contexts restrict capabilities, secrets mounted from secret manager not env vars when possible.
- [ ] Debug / admin endpoints disabled or auth-gated in production.
- [ ] Logs do not include secrets, PII, or full request bodies without redaction.

## 9. Supply Chain

- [ ] Dependencies sourced from trusted registries (see `dependencies-checklist.md` §2 for CVE flow).
- [ ] Lockfile committed (same).
- [ ] CI enforces dependency audit on every build (Dependabot / Renovate / `npm audit` step / `pip-audit` step).
- [ ] No `postinstall` / `preinstall` scripts in manifests that run arbitrary shell commands when installing from npm — review them. Known supply-chain attack vector.
- [ ] SBOM generation and review, if the project is consumed downstream.

## 10. Repository Hygiene

- [ ] No `.DS_Store`, `Thumbs.db`, editor swap files committed.
- [ ] Debug/scratch files from onboarding (credentials pasted into `notes.md`) not committed.
- [ ] Git history reviewed for secrets at least once before first public release.

---

## 11. What a Finding Looks Like

```yaml
id: TD-019
category: security
severity: critical
effort: m
file: .env
line: 1-8
evidence: ".env file is tracked in git; contains SUPABASE_SERVICE_ROLE_KEY and other credentials. Values REDACTED."
tags: [secrets, committed-credentials, rotation-required]
auto_fixable: false
risk_if_unfixed: "Credentials are in git history forever. Anyone with read access to the repo (including past CI caches, forks, backups) can extract them. If the repo ever goes public, credentials must be considered compromised."
```

**Description** — What the security debt is, without the secret value.
**Rationale** — Why this is a real risk in this repo (surface area, blast radius).
**Suggested fix** — For a committed secret: (1) rotate the credential NOW, (2) remove from tracking with `git rm --cached .env`, (3) add to `.gitignore`, (4) purge from history with `git filter-repo` or BFG if the repo has ever been shared. Explicitly mark as requiring human coordination (auth rotation can cause outages if mistimed).

---

## 12. What Is NOT Security Debt

- Architectural opinions about frameworks' security posture without a concrete vulnerability.
- Generic suggestions to "add more validation" without a specific entry point.
- Performance issues that are called "DoS risks" but have no actual attacker-controllable amplification.
- "This code might be vulnerable if X changes" — flag only current vulnerabilities.
- Compliance-framework checkboxes that don't map to actual code/config. (SOC2 / PCI / HIPAA audit findings belong in a compliance report, not code debt.)

---

## 13. Special Note for This Pack

When the audit discovers a committed `.env` or equivalent high-severity secret, the audit skill MUST:
1. Immediately file a security finding (do not batch with other findings that get written later — write this one first).
2. Redact the secret value in the finding. Record the file and the line-range only.
3. Escalate in the audit summary: the user should see this surfaced at the top of the report, not buried.
4. The fix skill, when it encounters this finding, MUST NOT attempt to auto-fix. It prints the rotation + history-purge steps for the user and exits the finding with a loud advisory.
