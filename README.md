# WordPress Security Checklist for Business Websites

Most hacked WordPress sites I clean up were not targeted. They were simply out of date. Use this checklist monthly.

## Updates
- [ ] WordPress core, themes and plugins updated
- [ ] Unused plugins and themes deleted (not just deactivated)
- [ ] No nulled / pirated themes or plugins

## Access
- [ ] Unique admin username (not "admin")
- [ ] Strong passwords and 2FA for all admins
- [ ] Login attempts limited, XML-RPC disabled if unused
- [ ] Old user accounts removed

## Server
- [ ] PHP 8.2+ on the server
- [ ] SSL everywhere, HTTP redirects to HTTPS
- [ ] File editing disabled in wp-config (DISALLOW_FILE_EDIT)
- [ ] Correct file permissions

## Backups and monitoring
- [ ] Daily off-site backups, restore tested
- [ ] Uptime monitoring
- [ ] Malware scan and firewall (Wordfence or server-level)

## Forms and spam
- [ ] reCAPTCHA / honeypot on forms
- [ ] Contact form emails via SMTP, not PHP mail

---

By **Arun Tyagi**, web developer in Noida, India.

- WordPress development: https://aruntyagi.com/wordpress-development
- Website maintenance and support: https://aruntyagi.com/maintenance-support
- Website: https://aruntyagi.com/
