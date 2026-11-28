# Security policy

## Supported versions

| Version | Supported |
|---------|-----------|
| Latest `main` / current npm release | Yes |
| Older tags | Best effort only |

**fscss:micros** is a compile-time FSCSS helper library. It emits static CSS. It does not run in the browser as a JS runtime and does not process user secrets by itself.

## What counts as a security issue

Please report:

- Malicious or surprising expansion that could aid XSS when compiled CSS is inlined unsafely by a host app  
- Supply-chain problems in published artifacts (npm tarball ≠ `main`, unexpected install scripts)  
- Credential or token exposure in repo, CI, or releases  

Out of scope (use normal issues):

- Design preferences, naming, or missing helpers  
- Bugs that only produce incorrect layout/CSS with no security impact  
- Vulnerabilities in **upstream FSCSS** (`Figsh/xfscss`) — report those upstream; mention them here only if micros amplifies them  

## How to report

1. **Prefer private disclosure**  
   - GitHub: Security advisory / private vulnerability report on this repository (if enabled)  
   - Or email the maintainer listed on the GitHub org/profile for **Figsh** / **fscss-ttr** with subject `SECURITY fscss:micros`

2. Include:
   - Description and impact  
   - Minimal reproduction (FSCSS snippet + compiler version)  
   - Whether a fix is already known  

3. Allow reasonable time before public disclosure (e.g. 90 days, or sooner if a fix is released).

## What we will do

- Acknowledge the report when possible  
- Assess impact and fix or document risk  
- Credit reporters who want credit (unless they prefer anonymity)  

## Safe use notes for consumers

- Treat compiled CSS like any static asset; do not concatenate untrusted FSCSS sources in privileged builds without review  
- Pin FSCSS and micros versions in CI for reproducible builds  
- Review `@import` sources (registry, URL, local path) the same way you review other dependencies  

## Upstream compiler

Engine issues belong in **[Figsh/xfscss](https://github.com/Figsh/xfscss)** (or the distribution you use: npm `fscss`, IDE, Python wrapper). This policy covers **micros** source and published package contents only.
