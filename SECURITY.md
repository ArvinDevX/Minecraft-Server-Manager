# Security Policy

Security issues should be reported responsibly.

## Reporting a vulnerability

Please do not publish exploitable details, credentials, or private server information in a public issue. Use GitHub's private vulnerability reporting feature for this repository if it is enabled. Otherwise, contact the repository maintainer privately through an appropriate GitHub channel.

Include:

- A concise description of the issue.
- The affected file or component, if known.
- Reproduction steps that do not expose real credentials or private data.
- The potential impact.

## Sensitive configuration

Never commit:

- RCON passwords or other server credentials.
- GitHub tokens, API keys, or private keys.
- Private server addresses or personal information.
- Local environment files containing secrets.
- Backups, logs, or configuration exports that contain sensitive data.

Before any source release, configuration handling and secret removal must be reviewed.
