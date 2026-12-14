# RSMAX Shield: support and issues

This repository is the public issue tracker of **RSMAX Shield: Cybersecurity Monitor and Advisor**
(`local_rsmaxshield`), a Moodle plugin by RSMAX Consulting S.L. (Pluginia). It watches a Moodle site for spam and
fake accounts, login attacks and unusual activity, explains what it finds and advises what to do; a person
always decides.

The source code is distributed with the plugin package; it is not kept in this repository.

## Report a problem or ask a question

Open an [issue](../../issues/new/choose) and choose:

- **Bug report**: something does not work as the manual says.
- **Question**: how to configure or use the plugin.

Please include your Moodle version, the plugin version (Site administration > Plugins > Plugins overview) and
your database (PostgreSQL, MariaDB or MySQL).

**Do not post personal data** (names, e-mail or IP addresses of your users), passwords, API keys or the content
of your site's publications. If the problem needs them, say so in the issue and we will agree a private channel.

**Security vulnerabilities**: do not open a public issue. Use
[Report a vulnerability](../../security/advisories/new) in the Security tab of this repository.

## Documentation

- Configuration manual: https://claude.ai/artifact/Ef1wQ2wGw9C6UeA1NTms2P
- Diagnostic skill for AI assistants:
  https://github.com/jmolpea/pluginia-skills/raw/main/dist/rsmax-shield-moodle-diagnostico.zip

## Supported versions

| Plugin | Moodle | Databases |
|---|---|---|
| 1.0.0-beta | 4.5 to 5.3 | PostgreSQL, MariaDB, MySQL |
