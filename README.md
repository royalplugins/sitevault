# SiteVault

**WordPress backup plugin with automated scheduled backups, incremental storage, cloud destinations, one-click restore, and full-site migration.**

[![Download](https://img.shields.io/badge/Download-royalplugins.com-blue?style=for-the-badge)](https://royalplugins.com/sitevault/)

## About

SiteVault is a WordPress backup and migration plugin built for site owners who want backups that actually work when they need them. Full backups, incremental backups, database-only backups, and file-only backups — all with one-click restore, verified integrity, and encrypted cloud storage. No bloated cron-loop daemons, no SaaS subscription on top of the license, no per-site fees for real-world deployment.

Every backup is verified after creation. You can restore an entire site, a single database table, an individual plugin directory, or a specific media file without unpacking the full archive. Migration between hosts is a single upload — the restore handles URL rewrites, serialized-data fixups, and host-specific path differences automatically.

SiteVault supports scheduled and manual backups across four backup types (Full, Database-only, Plugins & Themes, Uploads-only) with configurable retention, encryption, and off-site cloud destinations (Google Drive, Dropbox, Amazon S3, Backblaze B2, DigitalOcean Spaces, and Cloudflare R2). Multisite networks are supported with per-site or network-level scheduling.

## Features

- Four backup types: Full, Database-only, Plugins & Themes, Uploads-only
- Automated scheduled backups with configurable retention
- Incremental backups — only changed files ship to storage
- Cloud destinations: Google Drive, Dropbox, Amazon S3, Backblaze B2, DigitalOcean Spaces, Cloudflare R2
- One-click full-site restore
- Selective restore for individual tables, directories, or files
- Full-site migration between hosts and domains
- Backup encryption with passphrase protection
- Integrity verification after every backup
- Multisite support with per-site or network-level scheduling

## More Royal Plugins

- [GuardPress](https://royalplugins.com/guardpress/) — WordPress security hardening
- [ForgeCache](https://royalplugins.com/forgecache/) — Caching and performance
- [SEObolt](https://royalplugins.com/seobolt/) — SEO toolkit for WordPress
- [Royal Affiliates](https://royalplugins.com/royal-affiliates/) — Affiliate program management
- [FormForge](https://royalplugins.com/formforge/) — Form builder with PDF generation

## Free WordPress Tools

- [SSL Checker](https://royalplugins.com/tools/ssl-checker/) — Check your SSL certificate status
- [HTTP Headers Checker](https://royalplugins.com/tools/http-headers-checker/) — Inspect HTTP response headers
- [WordPress Security Scanner](https://royalplugins.com/tools/wordpress-security-scanner/) — Scan any WordPress site
- [Plugin Security Scanner](https://royalplugins.com/tools/wordpress-plugin-security-scanner/) — Audit plugin code for vulnerabilities

## Disclaimer

SiteVault is provided as-is without warranty of any kind. Always test restores in a staging environment before relying on them in production. Off-site cloud storage is only as reliable as the third-party provider hosting it — users are responsible for verifying that their chosen destination meets their availability and retention requirements.

---
<p align="center">
  <strong>Built by <a href="https://royalplugins.com">Royal Plugins</a></strong><br/>
  Lightweight, security-first WordPress plugins.<br/>
  © 2026 Royal Plugins. All rights reserved.
</p>
