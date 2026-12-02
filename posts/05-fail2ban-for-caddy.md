---
title: Fail2Ban for Caddy
tags:
  - caddy
  - fail2ban
  - security
  - docker
  - self-host
date: 2023-12-23
description: How to configure Fail2Ban to block undesired traffic attempting to access services behind Caddy.
icon: 🛡️
---

---
## Prerequisite

To proceed with this guide, ensure you have:

- A functioning **fail2ban** instance (refer to [[03-fail2ban-in-docker]])
- A **Caddy** instance (check out [[01-caddy-in-docker]])
- Plugin `access-formatted` for **Caddy** (look [[04-install-caddy-plugins]] to know how to add the plugin).

---

## Return an Unauthorized Error

Referencing the earlier post [[02-caddy-hardening]], update the configuration to permit only the local network, resulting in an unauthorized error (401) response instead of an abort.

```txt {6-8}
(safe) {
    # 192.168.0.0/24: local ip range
    @allowed remote_ip 192.168.0.0/24

    handle {
        # return unauthorized error if
        # the remote IP isn't in the specified range
        respond 401
    }
}
```

![[05-ban-local-401.png]]

---

## Format Caddy Logs

Add a global configuration on top of your `Caddyfile` that add a `log` directive:

```txt
{
    log access-log {
        include http.log.access.access-log
        output file /data/access.log
    }
}
```

Configured in this manner, all `access-log` logs will be written to the `/data/access.log` file, serving as the reference for **Fail2Ban** to monitor and identify potentially suspicious access.

The **Caddy** logfile is rich in information. For improved readability and parsing, leverage the `transform` logging encoder available in the `access-formatted` plugin.

```txt {5-7}
{
    log access-log {
        include http.log.access.access-log
        output file /data/access.log
        format transform `{ts} {request>headers>X-Forwarded-For>[0]:request>remote_ip} {request>host} {request>method} {request>uri} {status}` {
            time_format "02/Jan/2006:15:04:05"
        }
    }
}
```

This will standardize the format of each log entry to look like:

```txt
23/Dec/2023:17:53:24 192.168.0.24 subdomain.domain.name GET /index 200
```

---

## Create Fail2Ban Filter

On the `data/filter.d/` folder, create a file `caddy-custom.conf` with the content:

```yml
# data/filter.d/caddy-custom.conf

[Definition]
# catch all lines that terminate with an unauthorized error
failregex = <HOST> \S+ \S+ \S+ (401)$
ignoreregex =
```

---

## Create Fail2Ban Jail

On the `data/jail.d/` folder, create a file `caddy.conf` containing:

```yml
# data/jail.d/caddy.conf

[caddy]
backend = auto
enabled = true
chain = FORWARD
protocol = tcp
port = http,https
filter = caddy-custom
maxretry = 3
bantime = 86400
findtime = 43200
# replace with the correct path
logpath = /opt/caddy/data/access.log
```

---

## Configure Fail2Ban Access Log

```yml {14-15}
version: "3.9"

services:
 fail2ban:
   image: crazymax/fail2ban:latest
   container_name: fail2ban
   network_mode: "host"
   cap_add:
     - NET_ADMIN
     - NET_RAW
   volumes:
     - "./data:/data"
     - "/var/log/auth.log:/var/log/auth.log:ro"
      # replace with the correct path
     - "/opt/caddy/data/access.log:/opt/caddy/data/access.log:ro"
   restart: unless-stopped
```

You can now restart **Fail2Ban** using the command:

```bash
docker compose restart
```

## Conclusion

**Fail2Ban** is now set to automatically ban clients attempting to connect to a subdomain configured exclusively for the local network. After three unsuccessful attempts, the client will be restricted from making further requests to the **Caddy** server.

![[05-ban-local-firewall.png]]

> [!note] Update
> I now use my own tool instead of Fail2Ban, with a dashboard to see who gets banned and why: see [[19-banalize-home-server]].

---

## Ressources

- [Fail2Ban Github](https://github.com/fail2ban/fail2ban)
- Photo by [Baron Gimenez](https://unsplash.com/@baronseye?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) on [Unsplash](https://unsplash.com/photos/silver-colored-chain-necklace-with-box-8PGcxEJ678k?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)
