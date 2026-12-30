# Security Policy

## Reporting a Vulnerability

Please do not report security vulnerabilities in public issues, discussions, or pull requests.

Instead, use GitHub’s [private vulnerability reporting](https://github.com/masugadesign/link-vault-craft-cms/security/advisories/new) to send us a report. Please include:

- The Link Vault and Craft CMS versions you tested
- A description of the impact: what an attacker could do, and what access they would need first
- Steps to reproduce the issue on a clean Craft installation
- Any settings the issue depends on, such as values in `config/linkvault.php`

If you can’t use GitHub, email [info@gomasuga.com](mailto:info@gomasuga.com) to ask for another private way to send your report. Please leave the details out of that first email.

We’ll acknowledge your report within 3 business days. If we confirm the issue, we’ll keep you updated as we work on a fix, and we may ask you to help verify it. If we decide it isn’t a vulnerability, we’ll explain why.

## Supported Versions

| Version | Craft CMS | Supported |
| ------- | --------- | --------- |
| 5.x     | 5         | ✅ |
| 4.x     | 4         | Security fixes only, until March 31, 2027 |
| 3.x and earlier | 3 and earlier | ❌ |

After March 31, 2027, Link Vault 4 will no longer receive updates of any kind. Craft 4 itself [reached end of life on April 30, 2026](https://craftcms.com/knowledge-base/supported-versions), so sites still using it should plan to upgrade to Craft 5 and Link Vault 5.

Fixes are released for the latest version in each supported series, so you may need to update to the latest release to get one.

## Severity & Remediation

We classify vulnerabilities as critical, high, moderate, or low, based on who can exploit them, what they gain, and which settings or conditions are required. We recommend updating within the following timeframes:

| Severity | Recommended update timing |
| -------- | ------------------------- |
| Critical | As soon as possible |
| High     | Within 30 days |
| Moderate | Within 90 days |
| Low      | At your convenience |

## Disclosure

When we release a fix, the changelog notes its severity and advisory ID. We publish the full security advisory 30 days after that release, so site owners have time to update.

Please do not disclose details of a vulnerability before its advisory is published.

## Scope

The following are not considered vulnerabilities in Link Vault:

- Issues that require an administrator account or `allowAdminChanges` to be enabled
- Vulnerabilities in Craft CMS or third-party libraries (please report those to their maintainers)
- Output from automated scanners without a demonstrated impact

Some behavior is by design:

- **Download links work for anyone who has them.** They don’t expire and aren’t tied to a user account. Sites that need to restrict a download should control who can see the link.
- **Leech blocking is a deterrent, not access control.** It compares the request’s `Referer` header to the site’s domain, and a client can set that header to any value.
- **Link Vault doesn’t block direct requests to a file.** Files stored in a public folder or bucket can still be reached at their own URLs.

A way to read or change the contents of a download link without the site’s encryption key, or to download a file that no link was created for, is in scope.

## Credit

We credit reporters in the published advisory, unless you ask us not to. We don’t offer a bug bounty.
