# Security policy

This is the default security policy for Yet One More repositories. A repository's own security policy takes precedence.

## Report privately

Email **[dev@yetonemore.com](mailto:dev@yetonemore.com)** with the subject `Security report: <project>`.

Include the affected project and version or commit, a description of the impact, prerequisites, and the smallest safe reproduction. Identify the trust boundary involved, such as authentication, agent execution, file access, proxying, or quote submission. Redact credentials, personal data, private hostnames, and customer content. If sensitive evidence is necessary, ask how to share it before sending it.

Do not disclose suspected vulnerabilities through public issues, pull requests, discussions, or social posts. Coordinate disclosure with maintainers so a fix or mitigation can be assessed before details become public. Test only systems and data you own or have explicit permission to test; stop if you encounter another person's data. Do not perform disruptive testing.

There is **no guaranteed response or remediation time, support SLA, or bounty program**. A report does not grant authorization to test third-party or hosted systems. Ordinary, non-sensitive bugs belong in the affected repository's issue tracker.

## Developer Preview scope

Public Developer Previews are for evaluation and feedback, not a promise of production readiness. Unless a repository documents otherwise, security work targets the current preview; older versions and branches have no guaranteed maintenance or backports. Check each project's release notes and security policy for specific limitations.

**YOM Gateway's public preview is held pending security hardening.** Its architecture documentation is not approval to deploy it on the public internet.

## Trust boundaries

- **Agent authority:** Local CLI agents can read or change files and execute commands with their process account's permissions. Use a dedicated workspace and least privilege, review approvals and generated changes, and keep recoverable backups. A phone or browser interface does not sandbox the underlying agent.
- **Network access:** Keep preview control interfaces limited to trusted operators and trusted networks. Follow the project's authentication and transport guidance. Do not expose a local listener directly to the public internet, bypass approvals, or assume multi-user isolation unless the project explicitly documents and enforces it.
- **Model providers:** Local-first execution does not guarantee local-only processing. Configured providers may receive prompts, code, attachments, or other context under their own policies. Check configuration before using sensitive material.
- **Untrusted input:** Treat model output, repository content, spreadsheets, uploads, and links as untrusted. Validate data at server boundaries; a browser-side check or an agent's statement is not an authorization decision.
- **WordPress and quotes:** Evaluate plugins in staging first. Keep WordPress and dependencies updated, restrict administrative access, and verify server-side permissions, catalog values, and quote handling. Never rely on submitted client prices or quantities as authoritative.

For setup and limitations, begin at the [documentation directory](https://yetonemore.com/docs/).
