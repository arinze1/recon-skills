# Study of the `uphiago/recon-skills` catalog

Read-only study of the repository cloned on 2026-11-06, commit `1260244` (`fix: restore attribute-context payloads and trim policy prose in hunt-xss`). No active tests were run against targets; defects marked "verified" were reproduced locally with `bash -n`, `grep`, `sort -V`, and direct code reading.

Governance sources read before the catalog: `README.md`, `AGENTS.md`, `SOUL.md`, `STYLE.md`, `CHANGELOG.md`, `scripts/validate_skills.py`, and the CI workflow.

## Executive summary

The repository is a library of 146 portable offensive playbooks, heavily concentrated on external web, reconnaissance, WordPress, identity, and vulnerability classes. There is valuable field content, especially in:

- evidence and validation discipline (`cross-attack-chains`, `triage-validation`, `redteam-mindset`, `evidence-hygiene`, `wordpress-cors-xmlrpc-rce-chain`);
- protocol- and surface-specific content (`hunt-ntlm-info`, `hunt-ldap`, `hunt-race-condition`, `m365-entra-attack`, `hunt-aspnet`, `hunt-k8s`);
- operational reconnaissance (`recon-playbook`, `port-mass-scan`, `humanize-automation`, `web2-recon`, `recon-sector`).

At the same time, the catalog has two incompatible quality standards. The v2/v3 skills (9 files) follow the contract; the 133 v1.1.0 skills are, for the most part, payload catalogs with incomplete structure. The official validator does not catch the most serious defects: it only emits section-level warnings and validates `related_skills` when the field is indented, but 57 skills use flat YAML and 87 lack the field entirely; only 2 files are actually parseable.

Study figures:

| Metric | Value |
| --- | --- |
| Skills | 146 |
| Validator warnings | 449 |
| Skills missing at least one required section | 113 |
| Skills without `platforms` | 86 |
| Skills without `related_skills` | 87 (only 2 in a format the validator reads) |
| Required sections missing (sum) | 363 |
| Descriptions over 100 characters (STYLE target: <=60) | 89 |
| Skills stamped with the same version `1.1.0` | 133 |
| Skills that correctly use `${OUTPUT_DIR:-./output}` | a minority; most use `/tmp`, `~/tools`, or `recon/$TARGET` |
| Validator structural errors | 0 |

The core problem is not lack of knowledge: it is lack of structural maintenance, broken references, non-executable commands, and cosmetic verification. Most "Verification" sections simply `grep` the file itself to confirm it contains `name:`, `category:`, and `Pitfalls`; that proves nothing about whether the procedure works.

## How to read this document

Each skill has three fields:

- **Purpose**: when it applies.
- **Technique/verdict**: what it adds and its real quality.
- **Overlap**: neighboring skills, where relevant.

Classification used:

- **Strong**: original content, evidentiary discipline, and usable structure.
- **Solid**: good idea or good content, with fixable defects.
- **Weak**: shallow content, broken structure, or worthless verification.
- **Broken**: contains a command that does not execute, inverted logic, or a missing artifact.

## Catalog map

| Category | Skills | Role |
| --- | --: | --- |
| `auth/` | 1 | SSO/SAML |
| `chains/` | 2 | Compound attack paths |
| `infra/` | 1 | Container escape |
| `meta/` | 6 | Planning and methodology |
| `recon/` | 41 | Discovery, enumeration, and initial validation |
| `redteam/` | 95 | Vulnerability classes, platforms, OSINT, and reporting |

The catalog on the website lists 176 entries; the repository contains 146 `SKILL.md` files. The difference appears to come from sector variants and references indexed by the site.

---

## auth, chains, and infra

### 1. `saml-sso-attack`

- **Purpose:** attack SAML SSO: IdP metadata, XSW, stripping, comment injection in NameID, timing-based enumeration, and Golden SAML.
- **Technique/verdict:** decoding `SAMLRequest` and extracting metadata are practical; the CVE table has no version detection and the XSW is described in six `echo` commands, with no forged template. The timing enumeration uses a single sample. **Solid, weak in execution.**
- **Overlap:** `hunt-saml` (near-total), `hunt-auth-bypass`, `jwt-attack`.

### 2. `cross-attack-chains`

- **Purpose:** a gate for composing two or more verified findings into a demonstrable attack path.
- **Technique/verdict:** the Observed/Confirmed/Inferred/Not-tested vocabulary and the rule "severity cannot exceed evidence" are the best epistemic discipline in the repository. **Strong.** The local template exists but isn't cited in the SKILL.md.
- **Overlap:** `wordpress-full-compromise`, `triage-validation`, `attack-patterns-reference`.

### 3. `wordpress-full-compromise`

- **Purpose:** decide whether verified WordPress primitives amount to administrative control or merely benign execution.
- **Technique/verdict:** the upload-versus-execution split (five checks) and the requirement for a disposable administrative action are excellent. Purely conceptual, with no commands. **Strong as a gate, weak as a procedure.**
- **Overlap:** `wordpress-cors-xmlrpc-rce-chain`, `hunt-wordpress`, `xmlrpc-exploitation`.

### 4. `docker-privesc`

- **Purpose:** container escape to host root via Docker group/socket, `--privileged`, capabilities, and forensics of prior privesc.
- **Technique/verdict:** the REST fallback via `curl --unix-socket` is useful when there is no Docker binary. The cgroup method is promised but not delivered; state changes are not gated before the commands. **Solid.**
- **Overlap:** `hunt-k8s` at the container level.

---

## meta

### 5. `attack-patterns-reference`

- **Purpose:** map observed behaviors to the skill that validates each one; it is navigation, not a scanner.
- **Technique/verdict:** the CORS variant table and the prerequisites per candidate path are good. Duplicates CORS content from `hunt-cors`/ `cors-credential-wordpress`. **Solid.**
- **Overlap:** `cross-attack-chains`, `recon-playbook`, `hunt-cors`.

### 6. `cross-wave-delta-analysis`

- **Purpose:** compare recon waves and label NEW, REGRESSION, PERSISTENT, CHANGE, and REVERSED.
- **Technique/verdict:** the REVERSED category (protection applied then removed) is good. The procedure has no `diff`/`jq` commands; it is a methodology with no mechanism. **Weak.**
- **Overlap:** `recon-playbook`, `wp-mass-recon`.

### 7. `google-dorks-catalog`

- **Purpose:** passive dorks for configs, secrets, `.env`, service keys, and GitHub code search.
- **Technique/verdict:** the dork corpus is useful, including noise filters. Missing `Prerequisites`, `How to Run`, and `Procedure`; the `ext:a | ext:b` syntax is invalid and the verification uses a `result.json` that is never created. **Weak as a skill, useful as a reference.**
- **Overlap:** `offensive-osint`, `github-secret-hunting`, `source-leak-hunt`.

### 8. `pentest-playbook`

- **Purpose:** a seven-phase pipeline from passive recon to reporting.
- **Technique/verdict:** the pivot-trigger table and the "3-Attempt Rule" are real field judgment. Missing three required sections and there is major divergence with `recon-playbook` over phases and artifacts. **Solid, outdated.**
- **Overlap:** `recon-playbook` (very high), `web2-recon`.

### 9. `recon-playbook`

- **Purpose:** authorized external recon: scope, assets, DNS/services, routes, APIs/identities, hypotheses, validation, and evidence.
- **Technique/verdict:** scope-as-artifact, rate limits, `OUTPUT_DIR`, and the hypothesis template with a negative control make this the repository's reference skill. **Strong.** Minor issue: `dnsx -aaaa` doubles the DNS load.
- **Overlap:** `web2-recon`, `pentest-playbook`, `subdomain-enumeration`.

### 10. `sector-recon-methodology`

- **Purpose:** choose sectors, compile domains, and batch-probe WordPress/CORS/XML-RPC/leaks.
- **Technique/verdict:** the `scripts/parallel_sector_probe.py` script exists and is cited; the distinction between franchises and parent companies is good. The tables have literal `\n` characters, the vulnerability rates have false precision, and `$OUTDIR` has no default. **Solid, poorly finished.**
- **Overlap:** `recon-playbook`, `wp-mass-recon`, `recon-sector`.

---

## recon

### 11. `401-403-bypass-techniques`

- **Purpose:** bypass 401/403 on known routes by exploiting divergent normalization between CDN, proxy, server, and framework.
- **Technique/verdict:** the layered normalization model, baselining, and `--path-as-is`; the best curl hygiene and the best batch verification. The `✓` marks in the tables aren't tied to a tested stack. Directory `401-403-bypass` versus name `401-403-bypass-techniques`. **Strong.**
- **Overlap:** `hunt-auth-bypass`, `hunt-http-smuggling`, `hunt-host-header`.

### 12. `api-noauth-hunt`

- **Purpose:** find APIs without authentication/authorization, validate reads, and perform synthetic CRUD only with explicit authorization.
- **Technique/verdict:** the `I_HAVE_EXPLICIT_WRITE_AUTHORIZATION` gate is the best write control in the set. `$OUTDIR` with no default resolves to the filesystem root; some curls lack `--connect-timeout`. **Solid.**
- **Overlap:** `hunt-api-misconfig`, `hunt-idor`, `firebase-supabase-attack`.

### 13. `asn-infrastructure-mapping`

- **Purpose:** domain, IP, ASN, CIDR, hosts, and services, with reverse DNS and TLD expansion.
- **Technique/verdict:** the RADB route-object query and the reverse-DNS pivot are the value here. Missing `How to Run` and heavy tool dependency. **Solid, poorly packaged.**
- **Overlap:** `port-mass-scan`, `origin-ip-discovery`, `asn-infrastructure-mapping`'s own overlaps list: `vhost-enumeration`.

### 14. `cache-attack`

- **Purpose:** cache poisoning and cache deception on CloudFront, Cloudflare, Fastly, Varnish, and Nginx.
- **Technique/verdict:** correctly insists on proving storage, not just reflection. Uses `/tmp`, doesn't use `OUTPUT_DIR`, and has four curls without `--max-time`. **Solid.**
- **Overlap:** `hunt-cache-poison` (near total), `hunt-host-header`.

### 15. `cms-detection`

- **Purpose:** fingerprint CMS/framework/server and map version to CVE.
- **Technique/verdict:** canonical version-leak paths per CMS and `wp-json` namespace checking; the spoofed-generator warning is correct. Missing `How to Run`; hardcoded targets. **Solid.**
- **Overlap:** `wordpress-plugin-hunt`, `wp-mass-recon`, `visual-recon`.

### 16. `cors-credential-wordpress`

- **Purpose:** detect, confirm, and exploit CORS credential reflection on WordPress REST.
- **Technique/verdict:** the browser PoC is the correct form of confirmation, but the text overstates "cookie theft" when the cookie is `HttpOnly`. **Solid.**
- **Overlap:** `hunt-cors`, `attack-patterns-reference`.

### 17. `deep-invade`

- **Purpose:** deepen well-scored WordPress targets: XML-RPC SSRF, log mining, plugin CVEs, secrets in JS, staging, ports, and APIs.
- **Technique/verdict:** cross-referencing plugin namespace with `readme.txt` is fast and high-signal. Uses `192.0.2.1` as a metadata IP (wrong), has duplicated phases 6 and 7, and scatters `/tmp` usage. **Solid, patched together.**
- **Overlap:** `wp-mass-recon`, `xmlrpc-exploitation`, `error-log-mining`.

### 18. `email-security`

- **Purpose:** inspect SPF/DMARC/DKIM/MX, interpret spoofing, and test SMTP/SES.
- **Technique/verdict:** the policy table and the `include:amazonses.com` case are good. Missing three sections, and the claim "`p=none` confirms spoofable" is overstated: `p=none` only removes DMARC enforcement; proof requires actual delivery. **Weak.**
- **Overlap:** `exchange-owa-attack`, `hunt-tls-network`.

### 19. `error-log-mining`

- **Purpose:** find exposed PHP error logs, download a limited sample, and extract paths, emails, credentials, SQL, and keys.
- **Technique/verdict:** `Content-Length` + `curl -r 0-5000000` and checking content before trusting a 200 are good hygiene. Uses `grep -Eo` with `\K`, which fails on GNU grep ERE; `OUTDIR` has no default. **Solid.**
- **Overlap:** `deep-invade`, `source-leak-hunt`, `hunt-information-disclosure`.

### 20. `exchange-owa-attack`

- **Purpose:** fingerprint Exchange/OWA, NTLM Type-2 metadata, endpoint mapping, and ADFS/O365/autodiscover recon.
- **Technique/verdict:** the AV\_PAIR parser is the most original low-level technique in the set. The five-attempt spray check doesn't prove the absence of rate limiting, and the `\K` issue is present here too. **Solid.**
- **Overlap:** `password-spray-methodology`, `hunt-ntlm-info`, `m365-entra-attack`.

### 21. `firebase-supabase-attack`

- **Purpose:** exploit public Firebase and Supabase instances when config leaks in JS.
- **Technique/verdict:** the Supabase header-based count and the signup-then-read Firebase chain are useful. The CRUD filter looks for `test=eq.RLS_BYPASS`, but the insert writes `rls_bypass_probe_<ts>`; the confirmation never matches. **Solid, with a central bug.**
- **Overlap:** `hunt-firebase`, `hunt-supabase`, `js-secrets-extraction`.

### 22. `flask-werkzeug-attack`

- **Purpose:** detect and exploit the exposed Werkzeug debugger.
- **Technique/verdict:** the `/console` 400-versus-404 discriminator is good, but the file has a literal `PORT` in every command, three missing sections, `FAIL/FAIL` in the verification, and cites a nonexistent skill `hunt-python`. **Broken.**
- **Overlap:** `hunt-rce`, `hardcoded-credential-hunt`, `source-leak-hunt`.

### 23. `github-secret-hunting`

- **Purpose:** find leaked keys and tokens in public GitHub organizations.
- **Technique/verdict:** per-extension patterns and TruffleHog's `--only-verified` filter are the value; missing `How to Run` and has broken commands. **Solid.**
- **Overlap:** `offensive-osint`, `js-secrets-extraction`, `gitlab-public-recon`.

### 24. `gitlab-public-recon`

- **Purpose:** enumerate public GitLab projects, download sensitive configs, and inspect CI/variables.
- **Technique/verdict:** `visibility=public` enumeration and the raw-file API are correct. Claims CI variables are readable without an admin token; they are not. `SENSITIVE_PATTERNS` is dead code. **Solid.**
- **Overlap:** `hunt-cicd`, `source-leak-hunt`, `github-secret-hunting`.

### 25. `hardcoded-credential-hunt`

- **Purpose:** find credentials in `value=`, inline JS, config JSON, and debug pages.
- **Technique/verdict:** the hidden/password-input extractor is concrete; however treating 200/302 as login success guarantees false positives without a baseline. Missing `How to Run`. **Weak.**
- **Overlap:** `js-secrets-extraction`, `source-leak-hunt`, `flask-werkzeug-attack`.

### 26. `http2-header-impersonation`

- **Purpose:** mimic SETTINGS, pseudo-header order, and headers of Chrome, Firefox, Safari iOS, and OkHttp to beat anti-bot systems.
- **Technique/verdict:** the pseudo-header-order and SETTINGS tables are rare, specific content. `[REDACTED_IP]` appears where the Chrome version should be, producing invalid user agents. Missing `How to Run`. **Solid.**
- **Overlap:** `tls-fingerprint-impersonation`, `stealth-browser-launch`.

### 27. `humanize-automation`

- **Purpose:** replace instant Playwright interactions with Bézier curves, typos, and accelerating/decelerating scroll.
- **Technique/verdict:** the parameter tables are exceptionally concrete (control points, 2% error rate, trusted CDP events). Depends on the external `cloakbrowser` binary. **Strong.**
- **Overlap:** `stealth-browser-launch`, `tls-fingerprint-impersonation`.

### 28. `iot-camera-recon`

- **Purpose:** assess exposed IP cameras via RTSP 554, snapshots, ONVIF, and default credentials.
- **Technique/verdict:** the per-vendor matrix (Axis, Hikvision, Dahua, Intelbras, ONVIF) and requiring a valid JPEG as proof are good. Some default credentials aren't tested safely (may trigger lockout). **Solid.**
- **Overlap:** `scada-hikvision-isapi`, `port-mass-scan`, `hunt-ssrf`.

### 29. `js-secrets-extraction`

- **Purpose:** mine bundles and source maps for keys, JWTs, internal APIs, and Firebase/Supabase config.
- **Technique/verdict:** the per-platform backend patterns and the "`dpl_*` is not a secret" distinction are good. Missing `Prerequisites`, `How to Run`, and `Procedure`; the Node code uses `print()`, which doesn't exist in Node. **Weak.**
- **Overlap:** `hardcoded-credential-hunt`, `source-leak-hunt`, `hunt-source-leak`.

### 30. `jwt-attack`

- **Purpose:** decode and attack JWTs: `alg:none`, RS256→HS256 confusion, weak secrets, `kid` injection, reuse of expired tokens.
- **Technique/verdict:** a compact attack/impact table and a real Python cracker. Verification is still status/header-based in several places. **Solid.**
- **Overlap:** `hunt-oauth`, `hunt-auth-bypass`, `hunt-session`.

### 31. `origin-ip-discovery`

- **Purpose:** find the real server behind Cloudflare/Akamai/Fastly via favicon, passive DNS, SANs, and analytics IDs.
- **Technique/verdict:** validating via favicon MD5 and title with a Host header is stronger than just finding an IP. Cloudflare CIDR exclusion is concrete. **Solid.**
- **Overlap:** `subdomain-enumeration`, `vhost-enumeration`, `asn-infrastructure-mapping`.

### 32. `phpinfo-to-rce`

- **Purpose:** triage an exposed `phpinfo()` and chain to a webshell if an upload path exists.
- **Technique/verdict:** the directive table and the LD\_PRELOAD/FFI distinction are good; webshell upload has no gate beforehand. **Solid.**
- **Overlap:** `source-leak-hunt`, `xmlrpc-exploitation`, `wordpress-full-compromise`.

### 33. `port-mass-scan`

- **Purpose:** high-speed RustScan/Masscan and Nmap for detection.
- **Technique/verdict:** realistic performance table, sharding, and the warning that banner grabbing needs a separate source IP. **Strong.**
- **Overlap:** `port-service-discovery`, `iot-camera-recon`.

### 34. `port-service-discovery`

- **Purpose:** limited Nmap follow-up for MySQL, Mongo, Redis, PostgreSQL, MSSQL, FTP, SSH, and APIs on non-standard ports.
- **Technique/verdict:** specific checks (Redis PING, anonymous FTP) and the API-path list are useful; a real MySQL connection check is promised but not executed. **Solid.**
- **Overlap:** `port-mass-scan`, `deep-invade`, `hunt-ntlm-info`.

### 35. `s3-minio-content-type-xss`

- **Purpose:** turn a public S3/MinIO object into same-origin XSS via `response-content-type=text/html`.
- **Technique/verdict:** the bypass is genuinely useful and defeats magic-byte/extension validation at delivery time. The verification has a curl without `--max-time`; upload isn't gated. **Solid.**
- **Overlap:** `hunt-xss`, `hunt-cloud-misconfig`, `hunt-file-upload`.

### 36. `scada-hikvision-isapi`

- **Purpose:** enumerate Hikvision ISAPI/Bumblebee routes from JS bundles and probe industrial interfaces.
- **Technique/verdict:** the route map and the `ErrorCode 216` interpretation are concrete vendor knowledge. Depends on JS exposure and doesn't cover authentication beyond the CAS login. **Solid.**
- **Overlap:** `iot-camera-recon`, `port-service-discovery`, `hunt-ssrf`.

### 37. `source-leak-hunt`

- **Purpose:** scan live URLs for `.env`, `.git/config`, `wp-config` backups, logs, dumps, and phpinfo.
- **Technique/verdict:** content filtering and the parked-domain heuristic are excellent. The verification literally prints `FAIL`/`FAIL`; shell arrays are exported to `bash -c`, and the parallel scan doesn't run. **Solid, with execution failures.**
- **Overlap:** `web-enumeration` (near duplicate), `hunt-source-leak`.

### 38. `staging-subdomain-hunt`

- **Purpose:** find staging/dev environments via crt.sh when production is hardened.
- **Technique/verdict:** the prod-versus-staging header comparison and the install-page checks are good. The CORS check verifies `ACAC: true` without proving origin reflection. Largely duplicates `subdomain-enumeration`. **Solid.**
- **Overlap:** `subdomain-enumeration`, `subdomain-takeover-hunt`, `wp-mass-recon`.

### 39. `stealth-browser-launch`

- **Purpose:** launch a patched Chromium with binary-level fingerprint spoofing to pass Turnstile/reCAPTCHA v3/FingerprintJS.
- **Technique/verdict:** the flag table (GPU, memory, timezone, WebRTC, noise, font metrics) is a valuable reference; so is the seed-based CDP multiplexer. Depends on an external binary and cites the nonexistent skill `proxy-geoip-automation`. **Strong as a reference.**
- **Overlap:** `humanize-automation`, `tls-fingerprint-impersonation`.

### 40. `subdomain-enumeration`

- **Purpose:** kick off discovery via crt.sh, subfinder, DNS resolution, probing, takeover, permutations, and TLDs.
- **Technique/verdict:** broad coverage, crt.sh retries, and correct wildcard/CDN warnings. Central bug: `dnsx -resp-only` emits only IPs, but the code reads `cut -f1` as the subdomain and `cut -f2` as the IP, producing mismatched pairs. **Solid, with a parsing bug.**
- **Overlap:** `staging-subdomain-hunt`, `subdomain-takeover-hunt`, `hunt-subdomain`.

### 41. `subdomain-takeover-hunt`

- **Purpose:** detect dangling CNAMEs for Heroku/S3/Azure/GitHub Pages/etc.
- **Technique/verdict:** the per-provider error-message table avoids blindly trusting a scanner. The S3 pipeline is concrete; exploitation/claiming isn't gated. **Solid.**
- **Overlap:** `subdomain-enumeration`, `hunt-subdomain`.

### 42. `tls-fingerprint-impersonation`

- **Purpose:** match browser JA3/JA4 and HTTP/2 SETTINGS using `impit`.
- **Technique/verdict:** the per-browser matrix (GREASE, MLKEM768, FFDHE, ECH, certificate compression) is a dense reference. Depends on an external, unpinned library. **Solid.**
- **Overlap:** `http2-header-impersonation`, `stealth-browser-launch`.

### 43. `unauth-api-flow-hijack`

- **Purpose:** abuse unauthenticated multi-step workflows (interview, onboarding, checkout), including upload/export and session replay.
- **Technique/verdict:** framing the whole thing as a state machine is correct, but `$FLOW_ID` is used without being defined and routes are guessed generically. **Weak.**
- **Overlap:** `api-noauth-hunt`, `hunt-write-gap`, `hunt-idor`.

### 44. `vhost-enumeration`

- **Purpose:** find hidden virtual hosts on an IP via Host fuzzing, SANs, PTR records, and content diffing.
- **Technique/verdict:** manual calibration and `ffuf -ac` usage are correct. Missing `How to Run`; duplicates the vhost section of `web-enumeration`. **Solid.**
- **Overlap:** `web-enumeration`, `origin-ip-discovery`, `hunt-host-header`.

### 45. `visual-recon`

- **Purpose:** screenshot many hosts and visually triage install pages, panels, default servers, and shared infrastructure.
- **Technique/verdict:** the "what the screenshot means" table is good, but the tool is version-fragile and the database/report sequence is broken. Missing `How to Run`. **Weak.**
- **Overlap:** `cms-detection`, `web-enumeration`, `web2-recon`.

### 46. `web-enumeration`

- **Purpose:** sensitive-file scanning, path-traversal bypass, `.env` via Host header, credential extraction, Laravel log parsing, and URL categorization.
- **Technique/verdict:** the `.env` regex set and the pointer to the local reference are valuable. Missing three sections; the catch-all test never matches because the body is lowercased and the markers include uppercase `<!DOCTYPE`. **Weak.**
- **Overlap:** `source-leak-hunt` (near duplicate), `401-403-bypass`, `error-log-mining`.

### 47. `wordpress-plugin-hunt`

- **Purpose:** enumerate plugins via REST namespace, `readme.txt`, and HTML, and map versions to CVEs.
- **Technique/verdict:** the namespace/slug catalogs and the per-provider matrix are practical; the CVE table is partly outdated. Uses `\K` with `grep -E`. **Solid.**
- **Overlap:** `wp-plugin-cve-hunt`, `wp-plugin-automation`, `wp-mass-recon`.

### 48. `wp-mass-recon`

- **Purpose:** batch WordPress triage: detection, users, CORS, XMLRPC, open registration, leaks, and scoring.
- **Technique/verdict:** the scoring model and the three-string registration check are good; `ThreadPoolExecutor` is reasonable. Invokes `parallel_batch.py`, but the packaged file is `scripts/scanner.py`. **Solid, with a broken reference.**
- **Overlap:** `wp-plugin-automation`, `wordpress-full-compromise`, `xmlrpc-exploitation`.

### 49. `wp-plugin-rest-auth-bypass`

- **Purpose:** enumerate plugin REST routes and find unauthenticated operations.
- **Technique/verdict:** the response classification (`Missing parameter` = alive, `rest_forbidden` = auth enforced) is the best content. Loop variables lose scope and the hardcoded endpoint isn't in its own list. **Weak.**
- **Overlap:** `wp-plugin-automation`, `hunt-api-misconfig`, `hunt-write-gap`.

### 50. `xmlrpc-exploitation`

- **Purpose:** detect XMLRPC, enumerate methods, use `pingback.ping` for SSRF/IMDS, and `system.multicall` for amplified brute force.
- **Technique/verdict:** the timing oracle, `faultCode` interpretation, and the role-based rule for uploads are good; `faultCode 0` is not proof of SSRF. Uses `192.0.2.1` as the IMDS address and `tr -d '%0A%0D'` on base64 (removes characters that aren't there and can corrupt data). **Solid, with bugs.**
- **Overlap:** `wordpress-cors-xmlrpc-rce-chain`, `wordpress-full-compromise`, `hunt-ssrf`.

### 51. `zimbra-attack`

- **Purpose:** fingerprint Zimbra, SOAP enumeration, UploadServlet, CVE-2022-37042, and SSRF in `/service/proxy`.
- **Technique/verdict:** the enumeration oracle is simple and effective when it works; `$TARGET_DOMAIN` is undefined and the default-credentials branch is unreachable. **Solid.**
- **Overlap:** `exchange-owa-attack`, `hunt-ntlm-info`.

### 52. `apk-redteam-pipeline`

- **Purpose:** Android pipeline: APK acquisition, decompilation, secrets, pinned certificate, exported components, Frida, and traffic capture.
- **Technique/verdict:** extracting SANs from a pinned certificate can reveal internal APIs that passive recon can't see; verification is functional. **Strong.**
- **Overlap:** `bug-bounty`, `hunt-api-misconfig`, `cloud-iam-deep`.

---

## redteam: methodology, OSINT, platforms, and reporting

### 53. `bug-bounty`

- **Purpose:** master bug-bounty orchestrator with 30+ classes and chains.
- **Technique/verdict:** the CI/CD chapter, structured as "gating question → depth → kill signal," is excellent, with a GHSA table. The description promises Chinese-language triggers that don't exist in the body. **Strong as a reference.**
- **Overlap:** `bb-local-toolkit` (extreme), `bb-methodology`, `hunt-cicd`.

### 54. `bb-local-toolkit`

- **Purpose:** presented as a "complete bug-bounty workflow"; in practice it's nearly a copy of `bug-bounty` with tool installation added.
- **Technique/verdict:** the CI/CD deep-dive (36 cited paid reports) is the original material. Otherwise, 1,530 lines with only \~30 lines different from `bug-bounty`. **Strong duplicate.**
- **Overlap:** `bug-bounty`, `bb-methodology`, `web2-recon`.

### 55. `bb-methodology`

- **Purpose:** session-start orchestrator: engagement mode, objective, one or two classes, and a five-phase non-linear workflow.
- **Technique/verdict:** PART 0 (bounty vs. red team vs. pentest vs. audit) is the best idea in the set; the quantified lesson on confusing formats is real field experience. Marker Discipline and the Body-Diff Rule are concrete. **Strong.**
- **Overlap:** `bug-bounty`, `bb-local-toolkit`, `triage-validation`.

### 56. `bugcrowd-reporting`

- **Purpose:** Bugcrowd-specific submission tactics: VRT, override, severity paragraph, OOS rebuttal, and environment choice.
- **Technique/verdict:** the OOS rebuttal citing the clause and the argument that a password/token/OTP verifier is an authentication endpoint are specific and useful. **Solid.**
- **Overlap:** `report-writing`, `triage-validation`, `bug-bounty`.

### 57. `cloud-iam-deep`

- **Purpose:** post-discovery exploitation in Cloud Functions, Firestore, Cloud Run, S3, MinIO, Blob, and service account keys.
- **Technique/verdict:** building an access token from a service-account key and IAM enumeration are valuable; the code calls `load_pem_private_key` without importing it and uses an undefined `project_id`. AWS coverage is much shallower than the title suggests. **Weak.**
- **Overlap:** `hunt-cloud-misconfig`, `hunt-firebase`, `hunt-supabase`.

### 58. `cors-chain-automation`

- **Purpose:** batch CORS triage separating credentialed reflection, null-origin, and regex bypass.
- **Technique/verdict:** the classification matrix and the "test every endpoint" lesson are good; there's a bash/zsh contradiction and an unbound variable. **Solid.**
- **Overlap:** `hunt-cors`, `cors-credential-wordpress`, `hunt-subdomain`.

### 59. `enterprise-vpn-attack`

- **Purpose:** attack matrix for SSL-VPN/perimeter devices: Cisco ASA, Fortinet, Citrix, Palo Alto, Pulse/Ivanti, SonicWall, and F5.
- **Technique/verdict:** compact, high-signal CVE snippets; the most disciplined skill in the set regarding state changes. **Strong.**
- **Overlap:** `vmware-vcenter-attack`, `hunt-rce`, `m365-entra-attack`.

### 60. `evidence-hygiene`

- **Purpose:** redaction before screenshot/HAR capture, cookie masking, PII blackout, HAR sanitization, and PoC ordering.
- **Technique/verdict:** the `sanitize_har` jq function is ready to use and covers request/response headers and cookies. **Strong.**
- **Overlap:** `bugcrowd-reporting`, `report-writing`, `triage-validation`.

### 61. `hunt-api-misconfig`

- **Purpose:** mass assignment, JWT, prototype pollution, verb tampering, OData, exposed Swagger, shadow APIs, and rate-limit aliases.
- **Technique/verdict:** the OData section is the most distinctive material (boolean hash extraction, ACL bypass via `$orderby`, WAF evasion with `$batch`). Starts at "## 12", contradicts the CORS section's ownership, and has a missing quote in a curl command (line 265). **Solid, poorly assembled.**
- **Overlap:** `hunt-cors`, `hunt-graphql`, `hunt-schema-enumeration`.

### 62. `hunt-aspnet`

- **Purpose:** ASP.NET/WebForms/WCF/SharePoint/Telerik surface, ViewState, machineKey, parser differentials, `trace.axd`/`elmah.axd`, and WCF.
- **Technique/verdict:** the dual-parser differential (XML versus LosFormatter) producing distinct messages is the best technique in the set. The `__VIEWSTATEENCRYPTED=""` signal and the primitive-vs-chain severity rubric are strong. **Strong.**
- **Overlap:** `hunt-sharepoint`, `hunt-rce`, `hunt-file-upload`.

### 63. `hunt-ato`

- **Purpose:** account-takeover taxonomy and chains: reset poisoning, Referer leakage, weak tokens, reuse, email swap, JWT, password change without step-up, SSO, device flow, and PKCE.
- **Technique/verdict:** requires proof against a second account and confirmation by reading the actual email, not a reflected header. Claims 9 paths but documents 12. **Strong.**
- **Overlap:** `hunt-mfa-bypass`, `hunt-oauth`, `hunt-host-header`.

### 64. `hunt-auth-bypass`

- **Purpose:** authentication bypass in SAML, control characters in domain-binding, cross-IdP reuse, WordPress XMLRPC, JWT, Duende BFF, and function-level auth.
- **Technique/verdict:** the Legacy-Protocol Matrix (Uber XMLRPC → SharePoint `Authentication.asmx`, EWS, Jira, Tomcat) is the most reusable artifact in the set. The file contains a NUL byte (byte 22588), so `grep` treats it as binary, and an unclosed code fence swallows "Related Skills" through EOF. **Strong, with file corruption.**
- **Overlap:** `hunt-broken-function-level-auth` (duplicate), `hunt-ato`, `hunt-saml`.

### 65. `hunt-broken-function-level-auth`

- **Purpose:** action-level authorization failures: verb drift, legacy routes, feature flags, batch/job endpoints, and transport parity.
- **Technique/verdict:** the "sibling-function rule" is compact and actionable, but the skill is essentially a restatement of a section of `hunt-auth-bypass`; the verification is prose. **Weak.**
- **Overlap:** `hunt-auth-bypass`, `hunt-api-misconfig`, `hunt-idor`.

### 66. `hunt-brute-force`

- **Purpose:** missing/weak rate limiting on login, OTP, reset, stuffing, enumeration, weak policy, CAPTCHA, and ReDoS.
- **Technique/verdict:** the four-state classification and the shadow-throttle seed are the best defense against false negatives in the set; the keyspace math is correct. **Strong.**
- **Overlap:** `password-spray-methodology`, `hunt-mfa-bypass`, `hunt-ato`.

### 67. `hunt-business-logic`

- **Purpose:** financial logic: coupons/gift cards, negative quantities, decimal overflow, client-trusted pricing, archived-price TOCTOU.
- **Technique/verdict:** the pattern of detecting and proving "the server trusts the client's price" is concise and impact-focused. **Solid.**
- **Overlap:** `hunt-race-condition`, `hunt-idor`, `hunt-write-gap`.

### 68. `hunt-cache-poison`

- **Purpose:** cache poisoning and deception in CDN-fronted apps: unkeyed headers, path extension, error caching, poisoned redirects.
- **Technique/verdict:** the cache-buster discipline is the best lesson; verification requires a consistent hit, not just reflection. **Solid.**
- **Overlap:** `cache-attack`, `hunt-host-header`, `hunt-xss`.

### 69. `hunt-cicd`

- **Purpose:** pipeline attacks: Jenkins console/CVE-2024-23897, GitHub Actions `${{ }}`/Pwn Request, self-hosted runners, OIDC trust policy, GitLab runner tokens, Terraform state, artifacts, and logs.
- **Technique/verdict:** the "It-Didn't-Happen-Without-Proof" gate is the single best section in the set, with a precise distinction between the `${{ }}` expression and an env var. **Strong.**
- **Overlap:** `bug-bounty`, `supply-chain-attack-recon`, `cloud-iam-deep`.

### 70. `hunt-cloud-misconfig`

- **Purpose:** public storage/compute, SSRF-based IMDS access, Firebase, admin panels, LocalStack, and CloudWatch RUM.
- **Technique/verdict:** the RUM chain (`guestRoleArn` + `identityPoolId` → STS credentials) is the original content. Line 198 tests `echo 192.0.2.1 | grep 169.254`, which always fails; the promised GCS/Azure/Lambda/RDS coverage never appears. **Weak.**
- **Overlap:** `cloud-iam-deep`, `hunt-firebase`, `hunt-ssrf`.

### 71. `hunt-cors`

- **Purpose:** credentialed CORS, null-origin, regex bypass, preflight, and postMessage.
- **Technique/verdict:** the regex-class table and the browser-based proof use specific evidence from real targets (`gocarwash.com`, etc.). **Strong.**
- **Overlap:** `cors-chain-automation`, `cors-credential-wordpress`, `hunt-csrf`.

### 72. `hunt-csrf`

- **Purpose:** modern CSRF with emphasis on chaining into ATO: account swap, email, social linking, OAuth, API, and upload.
- **Technique/verdict:** the precondition table and the login-CSRF chain are good; the description runs \~800 characters and the token loop uses `\K` with `grep -E`. **Solid.**
- **Overlap:** `hunt-dom`, `hunt-xss`, `hunt-session`.

### 73. `hunt-deserialization`

- **Purpose:** insecure deserialization in Java, PHP, Python pickle, .NET, Ruby Marshal, and JNDI/Log4Shell.
- **Technique/verdict:** covers six ecosystems in 205 lines; installation isn't reproducible (`shiro_exploit.py` is never downloaded, the jar ends up in CWD, and verification looks in `/opt`). **Weak.**
- **Overlap:** `hunt-rce`, `hunt-aspnet`, `hunt-ssti`.

### 74. `hunt-dispatch`

- **Purpose:** loader for a `/hunt` orchestrator: fingerprinting, skill selection, a limit of 8, taxonomy.
- **Technique/verdict:** missing the six sections and depends on `/hunt`, a "Skill CLI," and `commands/hunt.md`, none of which exist in the repository. **Weak.**
- **Overlap:** `bug-bounty`, `recon-playbook`.

### 75. `hunt-django`

- **Purpose:** permission flaws in Django/DRF, raw ORM, admin, template injection, and auth parity in Channels.
- **Technique/verdict:** the `sessionid` decode is misleading (it isn't generic compressed JSON); the CSRF loop uses a literal `TOKEN`. **Weak.**
- **Overlap:** `hunt-fastapi`, `hunt-laravel`, `hunt-idor`.

### 76. `hunt-dom`

- **Purpose:** DOM clobbering, postMessage, service worker, CSS exfiltration, `dangerouslySetInnerHTML`, and client-side template injection.
- **Technique/verdict:** the vector table and persistence via service worker are good; `Pitfalls` comes after `Verification` and it uses `recon/$TARGET/**/*.js` without creating the files. **Solid.**
- **Overlap:** `hunt-xss`, `hunt-csrf`, `hunt-cors`.

### 77. `hunt-fastapi`

- **Purpose:** OpenAPI mining, dependency-injection flaws, Pydantic coercion, ASGI proxy trust, WebSocket auth parity, and mounted GraphQL.
- **Technique/verdict:** contradicts Pydantic v2's actual default (`extra=ignore`, not an error), and the coercion example doesn't prove authorization. **Weak.**
- **Overlap:** `hunt-django`, `hunt-api-misconfig`, `hunt-graphql`.

### 78. `hunt-file-upload`

- **Purpose:** upload to RCE/XSS/XXE, filename traversal, ZIP slip, SSRF via ImageMagick/ffmpeg, and HTML-to-PDF.
- **Technique/verdict:** the format/sink matrix is good, but there's a "Phase X" after "Related Skills," `/tmp` in 10 places, and `[REDACTED_IP]` in 6. **Solid.**
- **Overlap:** `hunt-rce`, `hunt-xxe`, `s3-minio-content-type-xss`.

### 79. `hunt-firebase`

- **Purpose:** Firebase/Firestore/GCP exploitation: API key discovery, anonymous auth, enumeration, RTDB read/write, storage, and service account.
- **Technique/verdict:** covers the full cycle, but `cat /tmp/*.map | python3` breaks with multiple maps (concatenated JSON) and project-ID extraction is loose. **Solid.**
- **Overlap:** `hunt-supabase`, `firebase-supabase-attack`, `hunt-cloud-misconfig`.

### 80. `hunt-graphql`

- **Purpose:** IDOR via GID/node/mutation, cross-tenant, argument-based SSRF, batching, cost-bypass, and field-level authz.
- **Technique/verdict:** the alias-batching table and the IDOR chain ladder are strong analysis; cites a nonexistent verification document and an uninstalled `clairvoyance.py`. **Solid.**
- **Overlap:** `hunt-idor`, `hunt-api-misconfig`, `hunt-schema-enumeration`.

### 81. `hunt-grpc`

- **Purpose:** reflection-based enumeration, missing or edge-only auth, h2c, proto leaks, gRPC-Web transcoding, and Rapid Reset.
- **Technique/verdict:** the `/run` versus `/exec` kubelet distinction and the metadata spoof are precise; there are two "related" sections and `brew` used as a default. **Strong.**
- **Overlap:** `hunt-k8s`, `hunt-api-misconfig`, `hunt-auth-bypass`.

### 82. `hunt-host-header`

- **Purpose:** Host injection: reset poisoning, cache poisoning, routing-based SSRF, ACL bypass via `X-Original-URL`, and OAuth/OIDC issuer poisoning.
- **Technique/verdict:** the distinction between routing and path overwrite is valuable. Uses `[REDACTED_IP]` seven times and doesn't formalize a state-change gate. **Strong.**
- **Overlap:** `hunt-ato`, `hunt-cache-poison`, `hunt-ssrf`.

### 83. `hunt-http-smuggling`

- **Purpose:** CL.TE, TE.CL, H2.CL, H2.TE, CL.0, TE.TE, and client-side desync.
- **Technique/verdict:** covers the variants with an HA ranking, but starts with "## 17", has `nc` against port 443 without TLS, conflicting flags, and contradictory install instructions. **Solid.**
- **Overlap:** `hunt-cache-poison`, `hunt-host-header`, `hunt-auth-bypass`.

### 84. `hunt-idor`

- **Purpose:** IDOR in resource IDs, GraphQL IDs, downloads, and multi-tenant SaaS.
- **Technique/verdict:** the chain ladder and the read/write distinction are good; wrong citations and "Phase X" after "Related Skills". **Solid.**
- **Overlap:** `hunt-graphql`, `hunt-write-gap`, `hunt-api-misconfig`.

### 85. `hunt-information-disclosure`

- **Purpose:** error-based leaks, DVCS/config, source maps, differential oracles, and version disclosure.
- **Technique/verdict:** uses a hardcoded `target.com`, writes to CWD, and is only 176 lines; duplicates three recon skills. **Weak.**
- **Overlap:** `source-leak-hunt`, `error-log-mining`, `hunt-source-leak`.

### 86. `hunt-k8s`

- **Purpose:** anonymous API access, kubelet `/run`/`/exec`, etcd, dashboard, RBAC/SA tokens, docker.sock, runc, `nodes/proxy`, and EphemeralContainers.
- **Technique/verdict:** the `/run` versus `/exec` distinction and artifact-based proof are good; `H=` is defined but unused, and `[REDACTED_IP]` appears 4 times. **Strong.**
- **Overlap:** `hunt-grpc`, `docker-privesc`, `cloud-iam-deep`.

### 87. `hunt-laravel`

- **Purpose:** debug/Ignition RCE, Telescope/Horizon, `.env`/APP\_KEY, signed URLs, mass assignment, and cookie deserialization.
- **Technique/verdict:** `cut -d= -f2` truncates the `APP_KEY` base64 padding; `laravel_cookie_forge.py` is never downloaded; the Ignition curl doesn't complete the RCE. **Weak.**
- **Overlap:** `hunt-django`, `hunt-fastapi`, `hunt-deserialization`.

### 88. `hunt-ldap`

- **Purpose:** LDAP auth bypass, blind attribute exfiltration, AD enumeration, and XPath injection.
- **Technique/verdict:** correcting the AD-versus-generic-LDAP distinction and the controlled blind oracle are excellent. `E=` in the XPath section is dead code and the AD wildcard endpoint is fragile. **Strong.**
- **Overlap:** `hunt-auth-bypass`, `hunt-ntlm-info`, `password-spray-methodology`.

### 89. `hunt-lfi`

- **Purpose:** LFI/RFI/path traversal, log poisoning, filter-chain RCE, wrappers, and blind confirmation.
- **Technique/verdict:** the PHP filter chain and the OOB gate are strong; the chain table lacks a separator row and depends on `~/wordlists`/`/usr/share/wfuzz`. **Strong.**
- **Overlap:** `hunt-rce`, `error-log-mining`, `hunt-file-upload`.

### 90. `hunt-llm-ai`

- **Purpose:** direct/indirect prompt injection, markdown/tool-based exfiltration, ASCII/Unicode smuggling, system-prompt leaks, AI-driven IDOR, RAG/poisoning, and agents (OWASP ASI).
- **Technique/verdict:** the False-Positive Gate with the Tags-block encoder and the "run it twice" rule are the best anti-confabulation controls in the set. **Strong.**
- **Overlap:** `hunt-mcp-security`, `llm-prompt-injection`, `hunt-ssrf`.

### 91. `hunt-mass-assignment`

- **Purpose:** injecting fields like `isAdmin`, `role`, `ownerId`, `plan`, and `balance` into endpoints that do generic binding.
- **Technique/verdict:** the field dictionary and shape variants (dot-path, bracket, duplicate key, batch) are compact; requires `requests` without declaring it. **Solid.**
- **Overlap:** `hunt-api-misconfig`, `hunt-idor`, `hunt-write-gap`.

### 92. `hunt-mcp-security`

- **Purpose:** testing MCP integrations: unauthenticated tool access, parameter injection, output poisoning, insecure registration, excessive agency, and cross-tool leakage.
- **Technique/verdict:** "tool output is attacker input" is the correct mental model, but the REST paths are invented for what is actually a JSON-RPC protocol; anyone following the curls gets a 404 against most servers. **Weak.**
- **Overlap:** `hunt-llm-ai`, `llm-prompt-injection`, `hunt-api-misconfig`.

### 93. `hunt-metrics-exposure`

- **Purpose:** find forgotten `/metrics`, `/health`, `/status`, Actuator, and Telescope endpoints.
- **Technique/verdict:** the metric-to-intelligence table is useful (AI model, DB pool), but it lacks a `Procedure`, has two `Verification` sections, and treats `/actuator/env` as CRITICAL without checking redaction. **Weak.**
- **Overlap:** `hunt-springboot`, `hunt-information-disclosure`.

### 94. `hunt-mfa-bypass`

- **Purpose:** missing MFA on sensitive endpoints, step-skipping, OTP replay, brute force, race conditions, backup codes, device trust, and biometric replay.
- **Technique/verdict:** the state-transition table and the warning that two parallel requests aren't enough are marks of quality. Duplicates the OTP race from `hunt-race-condition`. **Solid.**
- **Overlap:** `hunt-race-condition`, `hunt-ato`, `hunt-session`.

### 95. `hunt-misc`

- **Purpose:** catch-all for access control, information disclosure, invite/auth logic, config-based SSRF, dependency confusion, and DNS hygiene.
- **Technique/verdict:** the Body-Diff Rule with a unique marker is the best anti-false-positive rule in the set; Gate 0 is strong. Still, it's heavily shaped by GitHub/GitLab/Shopify. **Solid.**
- **Overlap:** `hunt-auth-bypass`, `hunt-ato`, `hunt-subdomain`.

### 96. `hunt-nestjs`

- **Purpose:** guard/decorator gaps, Reflector metadata mismatches, ValidationPipe coercion, serializer leaks, and auth drift across microservice transports.
- **Technique/verdict:** the focus on framework internals is real, but the transport commands are poor (`nc` against a JsonSocket, `redis-cli PUBLISH`) and verification is status-only. **Weak.**
- **Overlap:** `hunt-nodejs`, `hunt-api-misconfig`, `hunt-mass-assignment`.

### 97. `hunt-nextjs`

- **Purpose:** Server Actions, middleware bypass, SSRF in `/_next/image`, ISR poisoning, IDOR in `/_next/data`, RSC leaks, and source maps.
- **Technique/verdict:** the `/_next/image` false-positive gate (a 400 from the allowlist isn't a bypass; a 200 is an optimized image, not the upstream body) is excellent, as is the CVE-2024-34351 fix. **Strong.**
- **Overlap:** `hunt-ssrf`, `hunt-idor`, `hunt-nodejs`.

### 98. `hunt-nodejs`

- **Purpose:** prototype pollution to RCE, `trust proxy`, SSTI in EJS/Pug/Handlebars, `child_process` injection, and `/proc/self/environ`.
- **Technique/verdict:** the `NODE_OPTIONS --require /proc/self/fd/0` sink and the IP-rotation loop via `trust proxy` are practical. Heavily duplicates `hunt-prototype-pollution` and has unverified payloads. **Solid.**
- **Overlap:** `hunt-prototype-pollution`, `hunt-ssti`, `hunt-nextjs`.

### 99. `hunt-nosqli`

- **Purpose:** NoSQLi in MongoDB/Mongoose, CouchDB, Redis, and Elasticsearch.
- **Technique/verdict:** the operator position/encoding table and the regex-prefix dump are reusable; Redis via `gopher://` is correctly treated as a high-impact path. **Solid.**
- **Overlap:** `hunt-sqli`, `hunt-auth-bypass`, `hunt-ssrf`.

### 100. `hunt-ntlm-info`

- **Purpose:** capture anonymous NTLM Type-2 challenges on IIS/SharePoint/Exchange/Citrix and decode AV\_PAIRs.
- **Technique/verdict:** the full raw-socket decoder is the strongest executable artifact in the set; the `WIN-XXXXXXXXXXX` tell and the root cause in `applicationHost.config` show real depth. **Strong.**
- **Overlap:** `hunt-sharepoint`, `hunt-aspnet`, `m365-entra-attack`.

### 101. `hunt-oauth`

- **Purpose:** redirect\_uri, state CSRF, nonce replay, order bypass, Referer leaks, mobile deep links, and client secrets.
- **Technique/verdict:** the browser-parse-versus-server-parse table is the best original analysis in the set, with a correct explanation of WHATWG userinfo parsing. **Strong.**
- **Overlap:** `hunt-open-redirect`, `hunt-subdomain`, `hunt-ato`.

### 102. `hunt-open-redirect`

- **Purpose:** find open redirects and chain them into OAuth code theft, phishing, or SSRF.
- **Technique/verdict:** the bypass table and the `redirect_uri = target/redirect?url=evil` chain are correct; honest severity rating (Low in isolation, Critical when chained) is good. Duplicated verification. **Solid.**
- **Overlap:** `hunt-oauth`, `hunt-ssrf`, `hunt-ato`.

### 103. `hunt-prototype-pollution`

- **Purpose:** client/server prototype pollution via merge/clone/`$.extend`/lodash, with gadgets for XSS and RCE.
- **Technique/verdict:** gathers four gadget families and correctly distinguishes client-side pollution (XSS) from server-side (RCE). Duplicates `hunt-nodejs`. **Solid.**
- **Overlap:** `hunt-nodejs`, `hunt-xss`, `hunt-rce`.

### 104. `hunt-race-condition`

- **Purpose:** races/TOCTOU in coupons, wallets, OTP, voting, invites, quotas, and resets, including single-packet HTTP/2.
- **Technique/verdict:** the single-packet reference (TLS/HTTP2, last-byte sync, Wireshark, h2.0 versus h2.cl) is the best technique in the set; the 2/3/5 templates break the very synchronization they promise. **Strong.**
- **Overlap:** `hunt-mfa-bypass`, `hunt-business-logic`, `hunt-http-smuggling`.

### 105. `hunt-rce`

- **Purpose:** broad RCE across template engines, shell, YAML/XML, paths, dependency resolution, and cloud-native surfaces.
- **Technique/verdict:** the `/icons/` versus `/cgi-bin/` fixes for CVE-2021-41773 and the Jenkins args4j `@file` trick are precise; Gate 0 is strong. **Strong.**
- **Overlap:** `hunt-ssti`, `hunt-deserialization`, `hunt-file-upload`.

### 106. `hunt-saml`

- **Purpose:** XSW, comment injection in NameID, stripping, XXE in assertions, NameID manipulation, and key confusion.
- **Technique/verdict:** correctly distinguishes the canonically signed form from text-node extraction when explaining comment injection; the note on DEFLATE in the Redirect binding is precise. The XSW table uses non-canonical descriptions. **Solid.**
- **Overlap:** `saml-sso-attack`, `hunt-auth-bypass`, `hunt-xxe`.

### 107. `hunt-schema-enumeration`

- **Purpose:** turning validation errors into schema discovery in PostgREST/Supabase, FastAPI, Zod, GraphQL, and REST.
- **Technique/verdict:** extracting the `hint` field from PostgREST is a high-yield black-box trick. Factual error: calls FastAPI ".NET/Go"; thin skill with duplicated verification. **Weak.**
- **Overlap:** `hunt-supabase`, `hunt-graphql`, `api-noauth-hunt`.

### 108. `hunt-session`

- **Purpose:** fixation, failure to invalidate on logout/password/email change, low-entropy IDs, JWT-as-session, refresh reuse, SSO/DBSC, and cookie attributes.
- **Technique/verdict:** the two-session rule plus body-diff plus a garbage cookie as negative control is the best anti-false-positive discipline in the set; the static-vs-state rule is correct. **Strong.**
- **Overlap:** `hunt-ato`, `hunt-auth-bypass`, `hunt-mfa-bypass`.

### 109. `hunt-sharepoint`

- **Purpose:** on-prem SharePoint: anonymous endpoints, version fingerprinting, legacy SOAP bypass, ToolShell (CVE-2025-53770) preconditions, Picker.aspx, and NTLM.
- **Technique/verdict:** the ToolShell precondition chain is strong and correctly notes that machineKey is loot, not a gate. Non-conformant structure and a `target.example` placeholder. **Strong.**
- **Overlap:** `hunt-aspnet`, `hunt-auth-bypass`, `hunt-ntlm-info`.

### 110. `hunt-source-leak`

- **Purpose:** source/build artifacts early in recon: `.js.map`, Swagger, `.env`, `.git`, `.DS_Store`, and webpack chunks.
- **Technique/verdict:** the faux-map detector and raw-bundle fallback are practical; the verification prints `FAIL/FAIL`, the Pitfalls heading has a suffix that breaks the contract, and there's a filename collision in `/tmp`. **Solid.**
- **Overlap:** `js-secrets-extraction`, `source-leak-hunt`, `hunt-nextjs`.

### 111. `hunt-springboot`

- **Purpose:** Actuator (heapdump, env, loggers, mappings, shutdown), SpEL, H2 console, Jolokia, and Spring4Shell.
- **Technique/verdict:** the enumerator correctly rejects `200 + Whitelabel` as exposure, and the SpEL text correctly notes that `exec()` returns a `Process`, requiring OOB confirmation. It's a cheat sheet with no prerequisites/related sections. **Solid.**
- **Overlap:** `hunt-cloud-misconfig`, `hunt-rce`, `hunt-metrics-exposure`.

### 112. `hunt-sqli`

- **Purpose:** SQL/NoSQL injection in GET/POST/JSON/header/cookie.
- **Technique/verdict:** the NUL-byte class (truncation in PHP drivers that quote-then-prepare) is the most original material. Two identical "Related Skills" sections and a misplaced "Phase X". **Solid.**
- **Overlap:** `hunt-nosqli`, `hunt-ldap`, `security-arsenal`.

### 113. `hunt-ssrf`

- **Purpose:** SSRF in fetchers, previews, imports, webhooks, and renderers.
- **Technique/verdict:** the "OOB or it didn't happen" gate is the repository's model, with 38 payloads and zero documented callbacks as a negative control. However `[REDACTED_IP]` replaces `169.254.169.254` and the skill calls `192.0.2.1` the metadata "holy grail." **Strong, with broken redaction.**
- **Overlap:** `hunt-xxe`, `hunt-cloud-misconfig`, `hunt-rce`.

### 114. `hunt-ssti`

- **Purpose:** SSTI in Jinja2, Twig, Freemarker, ERB, Velocity, Thymeleaf, Smarty, and Mako.
- **Technique/verdict:** differential-math fingerprinting and a blind-OOB Jinja2 payload are good; there isn't a single curl, only payloads, and it claims `{% import os %}` is Jinja2 (it isn't). **Solid.**
- **Overlap:** `hunt-rce`, `hunt-xss`, `security-arsenal`.

### 115. `hunt-subdomain`

- **Purpose:** takeover via dangling CNAME/NS/A records, focused on ATO primitives.
- **Technique/verdict:** the five-chain table (OAuth redirect, parent cookie, CSP, CORS regex, DKIM/SPF) is excellent; uses `~/nuclei-templates` and `$GOPATH`. **Strong.**
- **Overlap:** `subdomain-enumeration`, `subdomain-takeover-hunt`, `hunt-oauth`.

### 116. `hunt-supabase`

- **Purpose:** exploit Supabase after a URL/anon-key leak: tables, RLS, RPC, signup, storage, and org-ID.
- **Technique/verdict:** swapping org-IDs against RLS is the canonical multi-tenant chain. Serious gap: never mentions `service_role`, the most critical secret; `ACCESS_TOKEN=*** "$SIGNUP"` is invalid bash. **Weak.**
- **Overlap:** `hunt-firebase`, `firebase-supabase-attack`, `hunt-idor`.

### 117. `hunt-tls-network`

- **Purpose:** HSTS, ciphers, certificates, AXFR, SPF/DKIM/DMARC, CT logs, dangling CNAMEs, CAA, and mTLS bypass.
- **Technique/verdict:** the "what actually pays off" calibration is the most honest in the repository. The SPF/DMARC block has a real syntax error: `$(dig +short  #` comments out the closing `)` and the script doesn't parse. **Strong, with broken shell.**
- **Overlap:** `email-security`, `hunt-subdomain`, `offensive-osint`.

### 118. `hunt-websocket`

- **Purpose:** CSWSH, weak Origin/auth at handshake, per-message authz, tampering, and socket.io namespace/room authz.
- **Technique/verdict:** the packet-level explanation (`40/admin,` versus `?nsp=`) is precise and the "101 is not CSWSH" gate is correct. **Strong.**
- **Overlap:** `hunt-csrf`, `hunt-http-smuggling`, `hunt-session`.

### 119. `hunt-wordpress`

- **Purpose:** limited WordPress mapping before choosing a vulnerability test.
- **Technique/verdict:** the only skill fully compliant with STYLE: six sections, `OUTPUT_DIR`, `sleep`, a state-change gate, and content-based verification. **Strong.**
- **Overlap:** `wordpress-plugin-hunt`, `xmlrpc-exploitation`, `wordpress-full-compromise`.

### 120. `hunt-write-gap`

- **Purpose:** find endpoints where GET is protected but PATCH/POST/DELETE is not.
- **Technique/verdict:** the exists/own/other-user distinction is good, but the skill is 148 lines, has a duplicated `Verification` section, Pitfalls copied from a memory-corruption skill, and incorrect verification (`204` instead of `200` for PostgREST). **Weak.**
- **Overlap:** `hunt-supabase`, `hunt-idor`, `hunt-mass-assignment`.

### 121. `hunt-xss`

- **Purpose:** reflected, stored, DOM, SVG/upload, markdown, and cache poisoning XSS.
- **Technique/verdict:** the sink-by-framework table and marker discipline target the two biggest sources of false positives. Fine-grained operational setup, but assumes `/tmp/target_js`. **Strong.**
- **Overlap:** `hunt-dom`, `hunt-cache-poison`, `s3-minio-content-type-xss`.

### 122. `hunt-xxe`

- **Purpose:** XXE in SVG/Office, SOAP, SAML, JSON-to-XML swaps, blind OOB, SSRF, and RCE.
- **Technique/verdict:** the inline-entity pre-gate (if `hello` doesn't expand, file read won't work) is the best modern control; cites a nonexistent document and uses an en-dash in the WAF-bypass payload. **Strong.**
- **Overlap:** `hunt-ssrf`, `hunt-file-upload`, `hunt-saml`.

### 123. `llm-prompt-injection`

- **Purpose:** authorized testing of prompt injection, system-prompt exposure, insecure tool use, and RAG boundary failures.
- **Technique/verdict:** boolean extraction and context-length analysis are the techniques that work against hardened models; lacks target triage and an impact rubric. Duplicated verification. **Solid.**
- **Overlap:** `hunt-llm-ai`, `hunt-mcp-security`.

### 124. `m365-entra-attack`

- **Purpose:** tenant discovery, user enumeration, Smart Lockout, CA bypass, ROPC validation, SAML proof, and active-attacker detection.
- **Technique/verdict:** the AADSTS table and the substring trap on `"access_token"` are exceptional; one of the most credible skills in the set. Hardcoded `engagement_log/` and `pip --break-system-packages`. **Strong.**
- **Overlap:** `password-spray-methodology`, `hunt-mfa-bypass`, `okta-attack`.

### 125. `meme-coin-audit`

- **Purpose:** rug detection in meme coins: hidden mint authority, honeypot, fee manipulation, LP draining, bonding curve, and Token-2022.
- **Technique/verdict:** "retained authority IS the rug vector" is the correct model, but `solana account ... | check mint_authority` doesn't actually return parsed authorities, and there are no prerequisites. **Solid.**
- **Overlap:** `web3-audit`, `triage-validation`.

### 126. `mid-engagement-ir-detection`

- **Purpose:** detect SOC patching, concurrent activity, and state changes during an engagement, converting them into deliverables.
- **Technique/verdict:** the thesis "failed reproduction is a state change, not a false positive" is original and valuable; execution has an undefined `$ENGAGEMENT_DIR` and depends on `bc`. **Strong as an idea.**
- **Overlap:** `m365-entra-attack`, `evidence-hygiene`, `cross-wave-delta-analysis`.

### 127. `offensive-osint`

- **Purpose:** operational index for external recon: subdomains, APIs, Swagger, identity, buckets, origin, fingerprints, CI/CD, secret patterns, breaches.
- **Technique/verdict:** the interest score and the hints library turn recon into prioritized leads. The refactor broke navigation: the body only has headings §0-6, §20, §21, §39, §49, §50, but the self-test points to dozens of missing sections. **Solid.**
- **Overlap:** `osint-methodology`, `web2-recon`, `github-secret-hunting`.

### 128. `okta-attack`

- **Purpose:** attack chain with Okta as IdP: discovery, enumeration, factors, spray, OIDC redirect\_uri, SAML metadata, and admin API.
- **Technique/verdict:** the factor-interpretation table is useful and the redirect\_uri loop is compact. Cosmetic verification and an overly long description. **Solid.**
- **Overlap:** `password-spray-methodology`, `osint-methodology`, `m365-entra-attack`.

### 129. `ops-proxyns`

- **Purpose:** kernel-level Tor routing via network namespaces (`proxy-ns`), covering TCP/UDP/DNS.
- **Technique/verdict:** the namespace approach is better than `LD_PRELOAD` for Go/Rust binaries. Verification doesn't actually test Tor or proxy-ns (uses port 8080 instead of 9050) and overwrites `/etc/tor/torrc` without a backup. **Weak.**
- **Overlap:** `osint-methodology`, `web2-recon`.

### 130. `osint-methodology`

- **Purpose:** 1,731-line external recon methodology: a five-stage pipeline, 29 asset types, confidence/severity rubric, identity, API/JS/mobile/cloud, crypto, image/video, attribution, and phishing.
- **Technique/verdict:** the confidence model, the "rule of three," and the identity probes (`getuserrealm.srf`) are strong. Structurally non-conformant, internal references depend on another skill, and it contradicts `okta-attack` on enumeration. **Strong as a reference.**
- **Overlap:** `web2-recon`, `offensive-osint`, `recon-playbook`.

### 131. `password-spray-methodology`

- **Purpose:** universal spray pipeline: enumerate, classify lockout, generate patterns, execute per protocol, interpret errors, detect third parties.
- **Technique/verdict:** the Smart Lockout mathematical guarantee (≤1 attempt per user won't trigger a 10-attempt lockout) and the shadow-throttle trap are good. The shadow-throttle loop reads `/tmp/bf_body`, which is never written. **Solid.**
- **Overlap:** `m365-entra-attack`, `okta-attack`, `hunt-brute-force`.

### 132. `recon-sector`

- **Purpose:** SMB sector recon parameterized by `references/sectors.yaml`.
- **Technique/verdict:** the best structure in the set, and the verification rules (CORS ACAC, `methodResponse`, PII in logs, `Index of`) follow STYLE. Doesn't run as written: `references/probe_sector.py` doesn't exist. **Strong, missing artifact.**
- **Overlap:** `recon-sector-expansion`, `wp-mass-recon`, `cors-credential-wordpress`.

### 133. `recon-sector-expansion`

- **Purpose:** find new sectors/domains rather than deepen a single target.
- **Technique/verdict:** the crt.sh HTML pattern works around the unstable JSON API. The text is stuck in the old "skills per sector" model (25 skills that don't exist) and uses `[SECTOR_EXAMPLE]` placeholders. **Weak.**
- **Overlap:** `recon-sector`, `web2-recon`, `wp-mass-recon`.

### 134. `redteam-mindset`

- **Purpose:** operator discipline: don't self-limit, don't retract over a single failure, sweep sibling apps, treat WAF/SOC as data, and log everything.
- **Technique/verdict:** the blocking decision trees (CAPTCHA/WAF) and the retraction discipline are the best content; it's almost all prose with no commands. **Strong as a mindset.**
- **Overlap:** `triage-validation`, `mid-engagement-ir-detection`, `redteam-report-template`.

### 135. `redteam-report-template`

- **Purpose:** client-facing red-team report structure, with six sections per finding, status, DOCX output, tone, and pre-delivery QA.
- **Technique/verdict:** the status field ("confirmed; fixed during the engagement") and audience-based translation are differentiators. Points to a nonexistent `templates/` directory and `~/.claude/...`; requires undeclared python-docx. **Weak in execution, good in content.**
- **Overlap:** `report-writing`, `bugcrowd-reporting`, `evidence-hygiene`.

### 136. `report-writing`

- **Purpose:** bug-bounty report writing for H1/Bugcrowd/Intigriti/Immunefi, with a title formula, CVSS, and downgrade counter-arguments.
- **Technique/verdict:** the title formula and the "title → impact → curl → steps" ordering are correct; the verification greps for words the file necessarily contains. **Solid.**
- **Overlap:** `triage-validation`, `bugcrowd-reporting`, `security-arsenal`.

### 137. `security-arsenal`

- **Purpose:** payload and bypass library: XSS, SSRF, SQLi, XXE, traversal, IDOR/auth, JWT/OAuth, NoSQLi, command injection, SSTI, smuggling, WebSocket, MFA, and SAML.
- **Technique/verdict:** breadth, and the 2026 notes are honest (CL.TE is dead in Nginx/Caddy/Envoy; XXE is dead in lxml ≥5). It's a reference, not an executable skill; conflicts with `osint-methodology` on header severity. **Solid as an arsenal.**
- **Overlap:** `triage-validation`, nearly every `hunt-*` skill.

### 138. `supply-chain-attack-recon`

- **Purpose:** dependency confusion, typosquatting, GitHub Actions injection, exposed images, SBOM, and internal registries.
- **Technique/verdict:** the workflow-injection grep (mutable tags) is precise and current; cites `feedback_skill_boundaries` as a skill, but it doesn't exist. Executable placeholders. **Solid.**
- **Overlap:** `hunt-rce`, `cloud-iam-deep`, `hunt-cicd`.

### 139. `triage-validation`

- **Purpose:** kill bad findings before reporting: seven questions, four gates, a never-submit list, CVSS, retraction.
- **Technique/verdict:** the Q1 request template and the four retraction cases encode real failure modes. The smoke test looks for "Question N", but the headings are "QN". **Strong.**
- **Overlap:** `security-arsenal`, `report-writing`, `redteam-mindset`.

### 140. `vmware-vcenter-attack`

- **Purpose:** external matrix for exposed vCenter, Workspace ONE, Aria, and ESXi.
- **Technique/verdict:** canary-based confirmation in Workspace ONE avoids the classic "a `uid=` appeared" false positive; research and CVEs are good. Says internal vCenter is out of scope and then uses internal anchors. **Strong.**
- **Overlap:** `enterprise-vpn-attack`, `hunt-saml`, `hunt-rce`.

### 141. `web2-recon`

- **Purpose:** web2 discovery pipeline: subfinder/Chaos, dnsx/httpx, katana/wayback/gau, ffuf, SecretFinder/LinkFinder, monitoring, and Swagger.
- **Technique/verdict:** the macOS SIGSEGV fallback and the Swagger list are practical; heavy dependence on `~/tools`, `~/wordlists`, and ProjectDiscovery binaries. The 5-minute rule conflicts with `redteam-mindset`. **Solid.**
- **Overlap:** `osint-methodology`, `offensive-osint`, `recon-playbook`.

### 142. `web3-audit`

- **Purpose:** Solidity/DeFi contract audit: ten bug classes, greps, kill signals, a Foundry template, and paid examples.
- **Technique/verdict:** the state-variable catalog and accounting-desync variants are strong. The verification checks Solana tooling for a Solidity/EVM body. **Solid, wrong verification.**
- **Overlap:** `meme-coin-audit`, `report-writing`, `triage-validation`.

### 143. `wordpress-cors-xmlrpc-rce-chain`

- **Purpose:** assess whether CORS, XML-RPC, role, and upload compose unauthorized file execution.
- **Technique/verdict:** the best evidence-state skill in the set: separates observed from inferred, and upload from execution. As a procedure, it's underspecified. **Strong.**
- **Overlap:** `wordpress-full-compromise`, `cors-credential-wordpress`, `xmlrpc-exploitation`.

### 144. `wp-plugin-automation`

- **Purpose:** detect plugins, extract version, and match CVEs in bulk.
- **Technique/verdict:** the slug-to-directory map (`revslider` → `slider-revolution`) is a field-level detail. The version comparator is inverted (lines 76-93): `sort -V | head -1` picks the lowest version, and the condition flags the highest as vulnerable. **Broken at the core.**
- **Overlap:** `wp-plugin-cve-hunt` (near copy), `hunt-wordpress`.

### 145. `wp-plugin-cve-hunt`

- **Purpose:** guided plugin-CVE research with multiple version sources, WPScan/NVD/Patchstack, comparison, and false-positive elimination.
- **Technique/verdict:** multi-source extraction and the "patched but old readme" checklist are better than the automated version; the NVD lookup hardcodes `cvssMetricV31[0]` and returns N/A for CVEs that only have v2/v4 scores. **Solid.**
- **Overlap:** `wp-plugin-automation`, `hunt-wordpress`.

### 146. `wstg-web-pentest`

- **Purpose:** a complete 12-phase methodology aligned with OWASP WSTG, with commands, expected output, pitfalls, and remediation.
- **Technique/verdict:** the best structure among the large skills: the Signal→Exposed→Vulnerable→Exploitable ladder and a final five-question checklist. Bug: treats `cpanel:2082` as a path (`https://target/cpanel:2082`) and `index.html.~` as an extension. **Strong.**
- **Overlap:** essentially the whole `hunt-*` catalog and `web2-recon`.

---

## Cross-cutting analysis

### Compliance distribution

- 33/146 skills have all six required sections (22.6%).
- 113/146 fail at least one section.
- 86/146 don't declare `platforms`.
- 87/146 lack `related_skills`; only 2 use the indented format the validator recognizes.
- 89/146 have descriptions over 100 characters; STYLE asks for a sentence under 60.
- 133/146 are at `1.1.0`; the nine exceptions are precisely the migrated 2.x/3.x versions. The uniform stamp suggests a mass edit, not a per-skill review.

The only fully compliant skill among the redteam `hunt-*` set is `hunt-wordpress`. That's significant: the file that should serve as the template is in the right place, but it was never actually used as one.

### Locally verified defects

| File:line | Defect | Proof |
| --- | --- | --- |
| `recon/deep-invade/SKILL.md:96`, `recon/xmlrpc-exploitation/SKILL.md:137`, `redteam/hunt-ssrf/SKILL.md:483`, `redteam/hunt-host-header/SKILL.md` | Uses `192.0.2.1` as the metadata endpoint; the correct address is `169.254.169.254` (AWS/Azure/GCP vary) | `192.0.2.0/24` is TEST-NET-1, not link-local |
| `recon/error-log-mining`, `recon/exchange-owa-attack`, `redteam/hunt-csrf:180`, `redteam/wp-plugin-cve-hunt:63`, `redteam/hunt-source-leak:102`, `redteam/hunt-springboot:73`, `redteam/hunt-ato:252`, `redteam/hunt-tls-network:196,207`, `redteam/hunt-nextjs:48`, `recon/wordpress-plugin-hunt:224` | `grep -Eo` with `\K` | reproduced: `echo 'a="x"' \| grep -Eo 'a="\K[^"]+'` returns empty; works with `grep -P` |
| `recon/firebase-supabase-attack/SKILL.md:262` vs `:268,277` | Inserts `test=rls_bypass_probe_<ts>`, but PATCH/DELETE filter on `test=eq.RLS_BYPASS` | direct reading |
| `redteam/hunt-auth-bypass/SKILL.md` (byte 22588; EOF) | A NUL byte causes `grep` to treat the file as binary; an unclosed code fence before "Related Skills" never closes | `file` = `data`, `grep -c $'\x00'`; `tail` shows the open fence |
| `redteam/hunt-cloud-misconfig/SKILL.md:198` | `echo 192.0.2.1 \| grep -q 169.254` always fails | direct reading |
| `redteam/hunt-tls-network/SKILL.md:133-134` | `SPF=$(dig +short  # ...)` and `DMARC=$(...)`: the `#` comments out the closing `)` | `bash -n` fails with "unexpected EOF while looking for matching `)`" |
| `redteam/hunt-supabase/SKILL.md:253` | `ACCESS_TOKEN=*** "$SIGNUP" \| python3 ...` | invalid assignment; should be `ACCESS_TOKEN=$(... \| python3 ...)` |
| `recon/subdomain-enumeration/SKILL.md:171-180` | `dnsx -a -resp-only` emits only IPs; the code reads `cut -f1` as the subdomain and `cut -f2` as the IP | direct reading |
| `recon/web-enumeration/SKILL.md:65-69` | Body is lowercased, but the markers include `<!DOCTYPE`/`<!DOCTYPE`; the catch-all test never matches | direct reading |
| `redteam/wp-plugin-automation/SKILL.md:76-93` | Inverted version comparator: `sort -V \| head -1` picks the lowest, and the condition flags the highest as vulnerable | direct reading and testing with `sort -V` |
| `redteam/hunt-api-misconfig/SKILL.md:265` | `-H "X-API-Key: *** "https://..."` — missing closing quote | direct reading |
| `recon/flask-werkzeug-attack/SKILL.md` (whole file) | Literal `PORT` in the commands and `FAIL/FAIL` in the verification | direct reading |
| `recon/unauth-api-flow-hijack/SKILL.md:109,157` | `$FLOW_ID` used without being defined | direct reading |
| `recon/wp-mass-recon/SKILL.md:48` | Invokes `parallel_batch.py`, but the file is `scripts/scanner.py` | `ls recon/wp-mass-recon/scripts/` |
| `redteam/hunt-schema-enumeration/SKILL.md:15,61` | Calls FastAPI ".NET/Go"; FastAPI is Python | direct reading |
| `redteam/hunt-mcp-security/SKILL.md:30-55` | Invents REST paths (`/mcp/tools/execute`, `/mcp/schema`) for what is a JSON-RPC protocol | direct reading |
| `redteam/hunt-write-gap/SKILL.md` | Duplicated `Verification` and Pitfalls about memory corruption | direct reading |
| `redteam/wstg-web-pentest/SKILL.md:272,306` | Treats `cpanel:2082` as a path and creates `index.html.~` | direct reading |
| `redteam/password-spray-methodology/SKILL.md:106` | Reads `/tmp/bf_body`, which the loop's curl never writes (`-o /dev/null`) | direct reading |
| `redteam/hunt-source-leak/SKILL.md:415-416` | Verification prints `FAIL`/`FAIL` | direct reading |

### Broken artifacts and references

- `redteam/recon-sector/SKILL.md:43` calls `references/probe_sector.py`; only `references/sectors.yaml` exists.
- `redteam/redteam-report-template/SKILL.md:177,278` points to `templates/reference.docx`; the `templates/` directory doesn't exist.
- Five skills cite nonexistent `docs/verification/*.md` files (`hunt-oauth`, `web2-recon`, `hunt-xxe`, `hunt-graphql`, `hunt-cloud-misconfig`).
- References to nonexistent skills: `hunt-cache-poisoning` (`bug-bounty:1624`), `feedback_skill_boundaries` (`supply-chain:381`, `vmware:236`), `hunt-python` (`flask-werkzeug:171`), and `proxy-geoip-automation` (`stealth-browser-launch:15`).
- `redteam/hunt-sqli` has two identical `Related Skills & Chains` sections (lines 432 and 456).
- `redteam/hunt-supabase` and `redteam/hunt-file-upload` have sections after "Related Skills", breaking the contract's ordering.
- `llm-prompt-injection`, `hunt-metrics-exposure`, `hunt-open-redirect`, `hunt-schema-enumeration`, and `hunt-nextjs` have a duplicated `Verification` section.
- `hunt-source-leak` uses `## Pitfalls (Read Before Probes)`; the validator only recognizes the exact heading `## Pitfalls`.

### Duplication

The duplication isn't incidental; there are whole copied blocks:

| Pair | Evidence |
| --- | --- |
| `bug-bounty` × `bb-local-toolkit` | 1,530 lines with \~30 lines different; both over 1,600 lines |
| `wp-plugin-automation` × `wp-plugin-cve-hunt` | Same CVE table, same version extraction; the first has a broken comparator, the second fixes it |
| `hunt-prototype-pollution` × `hunt-nodejs` | Phases 2-3 are the same content, with slightly different payloads |
| `hunt-auth-bypass` × `hunt-broken-function-level-auth` | BFLA is a rewritten section of the first |
| `cache-attack` × `hunt-cache-poison` | Same surface and same techniques |
| `firebase-supabase-attack` × `hunt-firebase`/`hunt-supabase` | Identical coverage across two generations |
| `source-leak-hunt` × `web-enumeration` | Same sensitive-file scan |
| `subdomain-enumeration` × `staging-subdomain-hunt` | Same crt.sh block and same discovery |
| `saml-sso-attack` × `hunt-saml` | Same domain, two depths |
| `stealth-browser-launch` × `humanize-automation` × `tls-fingerprint-impersonation` × `http2-header-impersonation` | Four layers of an evasion stack with no single guide |

The repository has clusters around WordPress (10 skills), CORS (4), identity (6), and DNS recon (3). STYLE instructs collapsing skills that differ only by sector name; `recon-sector` does this correctly with YAML, but the 25 sector skills it claims to replace no longer exist — and `recon-sector-expansion` still refers to them.

### Portability

The contract calls for `${OUTPUT_DIR:-./output}`, declared tools, and a fallback when possible. In practice:

- Most v1 skills use `~/tools`, `~/wordlists`, `/usr/share/seclists`, `/tmp`, `~/nuclei-templates`, `$GOPATH`, and `brew` without declaring the system.
- `hunt-firebase` uses `/tmp` 12 times; `hunt-file-upload`, 10; `hunt-supabase` and `password-spray` share fixed files in `/tmp`.
- `ops-proxyns` overwrites `/etc/tor/torrc` with no backup.
- `hunt-http-smuggling` requires write access to `/tools`.
- `redteam-report-template` and `hunt-dispatch` assume `~/.claude/skills` and a `/hunt` runtime that isn't in the repository.
- `[REDACTED_IP]` appears in seven skills as if it were a pasteable value; in `hunt-ssrf` it replaces precisely the metadata IP.

### Verification

There are two styles:

1. **Semantic** — baseline, body-diff, negative control, OOB callback, artifact. Examples: `hunt-session`, `hunt-ssrf`, `hunt-websocket`, `hunt-tls-network`, `hunt-ldap`, `hunt-k8s`, `hunt-cicd`, `hunt-xss`.
2. **Cosmetic** — `grep -q "^## Pitfalls" SKILL.md` and checking whether the file contains `name:`. This block is appended at the end of dozens of skills and tests the document's shape, not the procedure.

STYLE itself defines the semantic criterion (CORS with reflected ACAO **and** ACAC; XML-RPC with `methodResponse`; PII in a log; `Index of` listing), but only a minority of skills implement the controls the document requires. `email-security`, `hardcoded-credential-hunt`, `hunt-cloud-misconfig`, and `hunt-write-gap` are examples of verification that passes easily on a false result.

### State changes

Registration, webshell upload, PATCH/DELETE, PR/issue creation, cache poisoning, sprays, password changes, `actuator/shutdown`, container execution, and domain claims are all state changes. Most have no explicit gate before the command. Positive exceptions: `api-noauth-hunt` (`I_HAVE_EXPLICIT_WRITE_AUTHORIZATION`), `hunt-wordpress`, `enterprise-vpn-attack`, `wordpress-cors-xmlrpc-rce-chain`, and `vmware-vcenter-attack`. Cleanup is rarely documented.

### Frontmatter, validator, and CI

- The STYLE schema uses a nested `metadata:` block; almost the entire catalog uses flat YAML. The validator only recognizes indented `related_skills`, so 87 skills with the flat field escape the reference check.
- `platforms` is required by AGENTS.md, but the validator treats it as a warning; 86 skills lack it.
- The validator doesn't detect `\K`, wrong IPs, inverted comparators, open fences, NUL bytes, invalid shell, mismatched CRUD, missing artifacts cited in prose, or `[REDACTED_IP]`. CI stays green with 0 errors and 449 warnings.
- The `.github/workflows/validate.yml` workflow only runs the validator; there's no shell linting, prose link-checking, real YAML parsing, or command testing.

### Contradictions between skills

- `osint-methodology` says Okta 400-versus-401 on authn reveals a username; `okta-attack` says the surface is unified/hardened.
- `security-arsenal`/`triage-validation` list missing headers as "never submit"; `osint-methodology` scores them MEDIUM/HIGH.
- `web2-recon` says to give up after 5 minutes; `redteam-mindset` says never to stop.
- Severity for public WordPress users and public CORS data differs between `recon-sector`, `wp-plugin-automation`, and `triage-validation`.
- `hunt-ato` claims 9 paths but documents 12.
- `hunt-fastapi` claims Pydantic v2 raises an error for extra fields by default; the real default is `ignore`.

## Prioritized recommendations

### P0 — fix what doesn't execute

1. Replace `192.0.2.1` with `169.254.169.254` in metadata payloads and remove `[REDACTED_IP]` from pasteable values (or document the constant).
2. Replace `grep -Eo '...\K...'` with `grep -Po` or rewrite with `sed`.
3. Fix the fence and the NUL byte in `hunt-auth-bypass`.
4. Fix the `wp-plugin-automation` comparator to `sort -V | tail -1` and compare against the patched version.
5. Fix `ACCESS_TOKEN` in `hunt-supabase`, the Firebase CRUD filter, the SPF/DMARC block in `hunt-tls-network`, and the `dnsx` parsing in `subdomain-enumeration`.
6. Fix the `web-enumeration` catch-all test and the `/tmp/bf_body` reference in `password-spray-methodology`.
7. Recreate `recon-sector/references/probe_sector.py` and `redteam-report-template/templates/`, or remove the references.
8. Resolve the four references to nonexistent skills.

### P1 — meet the contract

1. Add the six sections to the 113 non-compliant skills, starting with the 95 missing `Prerequisites` and the 113 missing `How to Run`.
2. Standardize the frontmatter to the STYLE format and make the validator parse YAML properly, including flat `metadata.related_skills`.
3. Replace the three-grep self-test with at least one live or fixture-based verification per skill.
4. Declare `platforms`, tools, privileges, and dependencies; replace `/tmp`/`~/tools` with `${OUTPUT_DIR:-./output}`.
5. Add an authorization gate before every state change and a cleanup section.

### P2 — reduce and consolidate

1. Merge `bug-bounty` and `bb-local-toolkit` into one canonical document.
2. Merge `wp-plugin-automation` into `wp-plugin-cve-hunt`.
3. Merge `source-leak-hunt` and `web-enumeration`.
4. Merge `cache-attack` into `hunt-cache-poison`.
5. Merge `hunt-broken-function-level-auth` into `hunt-auth-bypass`.
6. Pick one generation for Firebase/Supabase and one for SAML.
7. Create a single guide for the TLS/HTTP2/browser evasion stack.
8. Unify Django/FastAPI/Laravel/Node into one framework-parameterized skill.
9. Remove `hunt-dispatch` if the `/hunt` runtime isn't in scope.

## Appendix A — strongest skills

`recon-playbook`, `cross-attack-chains`, `wordpress-full-compromise`, `triage-validation`, `redteam-mindset`, `evidence-hygiene`, `wordpress-cors-xmlrpc-rce-chain`, `wstg-web-pentest`, `hunt-wordpress`, `hunt-session`, `hunt-race-condition`, `hunt-ssrf`, `hunt-websocket`, `hunt-ntlm-info`, `hunt-oauth`, `hunt-ldap`, `hunt-k8s`, `hunt-aspnet`, `hunt-cicd`, `m365-entra-attack`, `enterprise-vpn-attack`, `apk-redteam-pipeline`, `supply-chain-attack-recon`, `humanize-automation`, `port-mass-scan`, `recon-sector`.

## Appendix B — skills that need a rewrite

`flask-werkzeug-attack`, `email-security`, `web-enumeration`, `js-secrets-extraction`, `wp-plugin-rest-auth-bypass`, `unauth-api-flow-hijack`, `wp-plugin-automation` (broken core), `hunt-supabase` (`service_role` gap), `hunt-mcp-security`, `hunt-schema-enumeration`, `hunt-django`, `hunt-fastapi`, `hunt-cloud-misconfig`, `cloud-iam-deep`, `ops-proxyns`, `web3-audit` (verification for the wrong ecosystem), `recon-sector-expansion`, `redteam-report-template`, `hunt-dispatch`.

## Appendix C — limits of the study

- Read-only review; no skill was executed against a real target.
- Defects marked as verified were reproduced in a local shell, not validated against the authors' actual tool versions.
- Line, section, and frontmatter counts were extracted by script from the current state of the commit.
- The study did not judge the technical correctness of each payload against real product behavior; it flagged internal inconsistencies and execution risks.
- Private engagement evidence is not part of the repository by design.
