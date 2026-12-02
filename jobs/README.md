# Jobs

Job descriptions I'm tracking, collected to find which skills come up again and again across roles I'm interested in. Each posting lives in `<company>/<role>.md`.

## Postings

| Company | Role | Location | Pay |
|---|---|---|---|
| [Chess.com](chess.com/security-engineer.md) | Security Engineer | Remote | Not listed |
| [Fleet](fleet/qa-automation-engineer.md) | QA Engineer, Automation | Remote | $80K - $160K |
| [Buffer](buffer/lead-security-engineer.md) | Lead Security Engineer | Remote (UTC-3 to UTC+3) | $171K - $223K + equity |
| [Ghost](ghost/senior-security-engineer.md) | Senior Security Engineer | Remote (UTC-6 to UTC+2) | $140K - $190K |
| [Camunda](camunda/information-security-engineer.md) | Information Security Engineer, AppSec | Remote | $120K - $193K (US) + equity |
| [Lido](lido/senior-secops-engineer.md) | Senior SecOps Engineer | Worldwide | Not listed |
| [LiveKit](livekit/security-engineer.md) | Security Engineer, Vulnerability Management | US / Canada | $200K - $300K + equity |
| [Supabase](supabase/product-security-engineer.md) | Product Security Engineer | Remote, global | Not listed (equity) |
| [Metabase](metabase/security-engineer.md) | Security Engineer | Global remote | $160K - $225K (US) + equity |

## Skills Matrix

Only skills that appear in at least two postings are included.

- ● required, or a core responsibility of the role
- ○ preferred / nice to have
- blank: not mentioned

The Fleet column is mostly empty because it's a QA role rather than a security role.

### Security Practice

| Skill | Chess.com | Fleet | Buffer | Ghost | Camunda | Lido | LiveKit | Supabase | Metabase | Count |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Vulnerability triage and severity assessment (exploitability, CVSS) | ● | | ● | ● | ● | ● | ● | ● | ● | 8 |
| Web application security (auth, sessions, injection, XSS, SSRF, IDOR) | ● | | ● | ● | ● | | ○ | ● | ● | 7 |
| Threat modeling and secure design review | ● | | ● | ● | ● | ● | | ● | ● | 7 |
| Incident response and on-call | ● | | ● | ● | ● | ● | ○ | ● | | 7 |
| Security in CI/CD and the SDLC (PR checks, dependency and secret scanning) | ○ | | ● | ● | ● | ● | ● | ● | | 7 |
| Bug bounty and vulnerability disclosure programs | ● | | ● | ● | ○ | | | ● | | 5 |
| Penetration testing and offensive research | ○ | | | | | ● | | | ● | 3 |
| Supply chain security | | | ● | ● | | ○ | | | | 3 |
| AI / LLM system security (agents, prompt injection, tool abuse) | | | ● | | ○ | | ○ | | | 3 |
| SIEM and security monitoring | ○ | | | | | ● | | | | 2 |
| WAF and edge security (e.g. Cloudflare) | ○ | | ● | | | | | | | 2 |

### Engineering

| Skill | Chess.com | Fleet | Buffer | Ghost | Camunda | Lido | LiveKit | Supabase | Metabase | Count |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Building security tooling and automation | | | ● | ● | ● | ● | ● | ● | | 6 |
| Using AI tools in security work (code review, triage, agents) | | | ● | ● | ● | | ● | | ● | 5 |
| JavaScript / TypeScript (Node.js) | ○ | | ● | ● | ○ | ● | | | | 5 |
| Shipping security fixes in the product codebase | | | ● | ● | ● | | | | ● | 4 |
| Python | | | ○ | | ○ | ● | ● | | | 4 |
| Go | | | | | | ● | ● | | | 2 |
| PHP | ○ | | ○ | | | | | | | 2 |

### Infrastructure and Platforms

| Skill | Chess.com | Fleet | Buffer | Ghost | Camunda | Lido | LiveKit | Supabase | Metabase | Count |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| SaaS / multi-tenant platform experience | | | ● | ○ | ● | | | ● | | 4 |
| Kubernetes and containers | | | ● | | ○ | ○ | | ○ | | 4 |
| AWS | | ● | ● | | | | | | | 2 |
| Terraform / infrastructure as code | | | | | | ○ | ● | | | 2 |

### Program and Communication

| Skill | Chess.com | Fleet | Buffer | Ghost | Camunda | Lido | LiveKit | Supabase | Metabase | Count |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Clear written, async communication | ● | ● | ● | ● | ● | ● | ● | ● | ● | 9 |
| Partnering with and enabling engineering teams | ● | ● | | ● | ● | ● | | ● | ● | 7 |
| Compliance programs and audits (e.g. SOC 2) | | | ● | | ● | | ● | | | 3 |
| Writing security advisories | | | | ● | ● | | | | | 2 |

## Left Out

Skills and tools named by only one company aren't in the matrix: Burp Suite (Chess.com), Playwright and load testing (Fleet), Java and BPMN (Camunda), Snyk / Trivy / Semgrep / CodeQL (Camunda), Bash, blockchain and smart contracts (Lido), WebRTC (LiveKit), Postgres (Supabase), and Clojure (Metabase).

## Takeaways

- **Core everywhere:** vulnerability triage, web app security, threat modeling, and incident response show up in nearly every security posting.
- **Code is expected:** most roles want you to build tooling or ship fixes yourself, not only report issues. JavaScript / TypeScript and Python are the most common languages.
- **AI is a growing theme:** five postings expect AI tools in day-to-day security work, and three mention securing AI systems themselves.
