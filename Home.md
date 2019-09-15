# Overview

# Maintainers and Contributors

 * [@adrexia](https://github.com/adrexia)
 * [@brettt89](https://github.com/brettt89/)
 * [@Firesphere](https://github.com/Firesphere)
 * [@chillu](https://github.com/chillu/)

# Hosting

The service is hosted on digitalocean.com, on a plan paid for by SilverStripe Ltd.
It is community supported (not supported by the SilverStripe Ltd. operations team).

# Operations

All maintainers have key-based SSH access.

# Monitoring

Monitoring is implemented via https://uptimerobot.com, checking every 5 minutes and alerting via email on failure.
@chillu holds the account, all maintainers are added via email.

# DNS

Through SilverStripe Ltd. AWS account (Route53). @chillu and @brettt89 have access.

# Social Logins

Set up by @adrexia.

# SSL

SSL is set up via Let's Encrypt ([instructions](https://meta.discourse.org/t/setting-up-lets-encrypt/40709/1)).
The Let's Encrypt email is set to a SilverStripe-maintained group email address at community-forum-maintainers@silverstripe.com.

# Mail

@adrexia is maintaining a free Mailgun account, with domain keys configured via AWS Route53.

# Backups

Application-level backups are performed nightly via Discourse.
Container-level backups are performed weekly via DigitalOcean (stored offsite).

# Host Maintenance

Discourse runs in a Docker container on a host (see https://github.com/discourse/discourse_docker).

 * The Ubuntu host is running automatic updates in Ubuntu via `dpkg-reconfigure -plow unattended-upgrades` (see [instructions](https://github.com/discourse/discourse/blob/master/docs/INSTALL-cloud.md#post-install-maintenance))
 * Installed fail2ban via `apt-get install fail2ban`

# Container Maintenance

 * Either via `/admin/upgrade` (web-based), or failing that, via `./launcher rebuild app` on the host (see https://github.com/discourse/discourse_docker)

# Discourse Setup

TODO