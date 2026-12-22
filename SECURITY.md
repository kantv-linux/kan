# Security Policy

- [**Reporting a vulnerability**](#reporting-a-vulnerability)
- [**Requirements**](#requirements)
- [**Security Audits for Commercial Users**](#security-audits-for-commercial-users)

## Reporting a vulnerability

> [!IMPORTANT]
> Private vulnerability reporting is disabled until further notice. Please submit fixes directly to the repository via public pull requests. Security emails will be ignored.

If you discover a security vulnerability within the applicable scope, note our current process above.
While we normally prefer private disclosure to coordinate fixes before public exposure, the private reporting channel is unavailable at this time.

### AI-powered code scan

We value reports that come from genuine security research. Automated findings surfaced purely by AI agents generally add limited value beyond our existing automated scanning workflows.

### Requirements

Before submitting your report or fix, please confirm the following:
- You have read and understood this security policy.
- You have checked whether the issue has already been reported; duplicate submissions may be closed.
- AI may be used only as an assistive tool, in accordance with [AGENTS.md](AGENTS.md). We do not accept reports generated exclusively by AI.
- Your report or pull request should include a working proof-of-concept, such as a script or supporting files.

Maintainers reserve the right to close submissions that do not satisfy these requirements.

### Security track

References we follow for upstream security tracking:
- https://www.debian.org/security/
- https://security-tracker.debian.org/tracker/source-package/linux
- https://sourceware.org/pipermail/libc-announce/2026
- https://cve.now/
- https://www.cve.org/
- https://nvd.nist.gov/vuln
- https://github.com/advisories
- https://www.cert.org.cn/
- https://www.cnvd.org.cn/

## Security Audits for Commercial Users

While Kan-Linux ships with built-in tooling including Wireshark to support security inspection, we may, at our discretion, provide source code upon request to commercial customers for independent security auditing. This is a voluntary offering, not a general license requirement, and we reserve the right to decline such requests.
