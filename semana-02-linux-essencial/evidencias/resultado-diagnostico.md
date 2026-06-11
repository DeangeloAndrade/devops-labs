# Resultado do Diagnóstico Linux - Semana 02

Data da coleta:
Thu Jun 11 00:03:48 -03 2026

## 1. Identificação do ambiente
```bash
Usuário atual:
wslusers

Hostname:
DESKTOP-03U8F0K

Sistema operacional / Kernel:
Linux DESKTOP-03U8F0K 6.6.114.1-microsoft-standard-WSL2 #1 SMP PREEMPT_DYNAMIC Mon Dec  1 20:46:23 UTC 2025 x86_64 x86_64 x86_64 GNU/Linux

Diretório atual:
/home/wslusers/devops-labs
```

## 2. Uso de disco
```bash
Filesystem      Size  Used Avail Use% Mounted on
none            7.8G     0  7.8G   0% /usr/lib/modules/6.6.114.1-microsoft-standard-WSL2
none            7.8G  4.0K  7.8G   1% /mnt/wsl
drivers         953G  114G  840G  12% /usr/lib/wsl/drivers
/dev/sdd       1007G  1.9G  954G   1% /
none            7.8G   36K  7.8G   1% /mnt/wslg
none            7.8G     0  7.8G   0% /usr/lib/wsl/lib
rootfs          7.8G  2.8M  7.8G   1% /init
none            7.8G  548K  7.8G   1% /run
none            7.8G     0  7.8G   0% /run/lock
none            7.8G     0  7.8G   0% /run/shm
none            7.8G   80K  7.8G   1% /mnt/wslg/versions.txt
none            7.8G   80K  7.8G   1% /mnt/wslg/doc
C:\             953G  114G  840G  12% /mnt/c
tmpfs           1.6G   20K  1.6G   1% /run/user/1000
```

## 3. Uso de memória
```bash
               total        used        free      shared  buff/cache   available
Mem:            15Gi       563Mi        14Gi       3.5Mi       528Mi        14Gi
Swap:          4.0Gi          0B       4.0Gi
```

## 4. Processos em execução
```bash
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.1  0.0  21708 12888 ?        Ss   Jun10   0:00 /sbin/init
root           2  0.0  0.0   3172  2200 hvc0     Sl+  Jun10   0:00 /init
root           6  0.0  0.0   3188  2128 hvc0     Sl+  Jun10   0:00 plan9 --control-socket 7 --log-level 4 --server-fd 8 --pipe-fd 10 --log-truncate
root          52  0.0  0.0  50452 15708 ?        S<s  Jun10   0:00 /usr/lib/systemd/systemd-journald
root          98  0.0  0.0  24872  6228 ?        Ss   Jun10   0:00 /usr/lib/systemd/systemd-udevd
systemd+     114  0.0  0.0  21460 12856 ?        Ss   Jun10   0:00 /usr/lib/systemd/systemd-resolved
systemd+     115  0.0  0.0  91028  7832 ?        Ssl  Jun10   0:00 /usr/lib/systemd/systemd-timesyncd
root         167  0.0  0.0   4236  2620 ?        Ss   Jun10   0:00 /usr/sbin/cron -f -P
message+     168  0.0  0.0   9632  5272 ?        Ss   Jun10   0:00 @dbus-daemon --system --address=systemd: --nofork --nopidfile --systemd-activation --syslog-only
root         176  0.0  0.0  17964  8676 ?        Ss   Jun10   0:00 /usr/lib/systemd/systemd-logind
root         179  0.0  0.0 1830352 13696 ?       Ssl  Jun10   0:00 /usr/libexec/wsl-pro-service
root         190  0.0  0.0   3116  1928 tty1     Ss+  Jun10   0:00 /sbin/agetty -o -p -- \u --noclear - linux
syslog       191  0.0  0.0 222508  5860 ?        Ssl  Jun10   0:00 /usr/sbin/rsyslogd -n -iNONE
root         208  0.0  0.1 107028 22884 ?        Ssl  Jun10   0:00 /usr/bin/python3 /usr/share/unattended-upgrades/unattended-upgrade-shutdown --wait-for-signal
```

## 5. Interfaces de rede
```bash
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet 10.255.255.254/32 brd 10.255.255.254 scope global lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1480 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:28:6a:a0 brd ff:ff:ff:ff:ff:ff
    inet 172.22.144.155/20 brd 172.22.159.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:5dff:fe28:6aa0/64 scope link 
       valid_lft forever preferred_lft forever
```

## 6. Teste de conectividade
```bash
PING google.com (172.217.30.110) 56(84) bytes of data.
64 bytes from gru06s35-in-f14.1e100.net (172.217.30.110): icmp_seq=1 ttl=116 time=5.55 ms
64 bytes from gru06s35-in-f14.1e100.net (172.217.30.110): icmp_seq=2 ttl=116 time=40.9 ms
64 bytes from gru06s35-in-f14.1e100.net (172.217.30.110): icmp_seq=3 ttl=116 time=33.4 ms
64 bytes from gru06s35-in-f14.1e100.net (172.217.30.110): icmp_seq=4 ttl=116 time=37.6 ms

--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3002ms
rtt min/avg/max/mdev = 5.549/29.348/40.865/13.994 ms
```

## 7. Teste HTTP/HTTPS
```bash
HTTP/2 200 
date: Thu, 11 Jun 2026 03:03:48 GMT
content-type: text/html; charset=utf-8
vary: X-PJAX, X-PJAX-Container, Turbo-Visit, Turbo-Frame, X-Requested-With, Accept-Language, Sec-Fetch-Site,Accept-Encoding, Accept, X-Requested-With
content-language: en-US
etag: W/"2b3f99f99d5a0d181f0a47132f2f8719"
cache-control: max-age=0, private, must-revalidate
strict-transport-security: max-age=31536000; includeSubdomains; preload
x-frame-options: deny
x-content-type-options: nosniff
x-xss-protection: 0
referrer-policy: origin-when-cross-origin, strict-origin-when-cross-origin
content-security-policy: default-src 'none'; base-uri 'self'; child-src github.githubassets.com github.com/assets-cdn/worker/ github.com/assets/ gist.github.com/assets-cdn/worker/; connect-src 'self' uploads.github.com www.githubstatus.com collector.github.com raw.githubusercontent.com api.github.com github-cloud.s3.amazonaws.com github-production-repository-file-5c1aeb.s3.amazonaws.com github-production-upload-manifest-file-7fdce7.s3.amazonaws.com github-production-user-asset-6210df.s3.amazonaws.com *.rel.tunnels.api.visualstudio.com wss://*.rel.tunnels.api.visualstudio.com github.githubassets.com objects-origin.githubusercontent.com copilot-proxy.githubusercontent.com proxy.individual.githubcopilot.com proxy.business.githubcopilot.com proxy.enterprise.githubcopilot.com *.actions.githubusercontent.com wss://*.actions.githubusercontent.com productionresultssa0.blob.core.windows.net productionresultssa1.blob.core.windows.net productionresultssa2.blob.core.windows.net productionresultssa3.blob.core.windows.net productionresultssa4.blob.core.windows.net productionresultssa5.blob.core.windows.net productionresultssa6.blob.core.windows.net productionresultssa7.blob.core.windows.net productionresultssa8.blob.core.windows.net productionresultssa9.blob.core.windows.net productionresultssa10.blob.core.windows.net productionresultssa11.blob.core.windows.net productionresultssa12.blob.core.windows.net productionresultssa13.blob.core.windows.net productionresultssa14.blob.core.windows.net productionresultssa15.blob.core.windows.net productionresultssa16.blob.core.windows.net productionresultssa17.blob.core.windows.net productionresultssa18.blob.core.windows.net productionresultssa19.blob.core.windows.net github-production-repository-image-32fea6.s3.amazonaws.com github-production-release-asset-2e65be.s3.amazonaws.com insights.github.com wss://alive.github.com wss://alive-staging.github.com api.githubcopilot.com api.individual.githubcopilot.com api.business.githubcopilot.com api.enterprise.githubcopilot.com edge.fullstory.com rs.fullstory.com; font-src github.githubassets.com; form-action 'self' github.com gist.github.com copilot-workspace.githubnext.com objects-origin.githubusercontent.com; frame-ancestors 'none'; frame-src viewscreen.githubusercontent.com notebooks.githubusercontent.com www.youtube-nocookie.com; img-src 'self' data: blob: github.githubassets.com media.githubusercontent.com camo.githubusercontent.com identicons.github.com avatars.githubusercontent.com private-avatars.githubusercontent.com github-cloud.s3.amazonaws.com objects.githubusercontent.com release-assets.githubusercontent.com secured-user-images.githubusercontent.com user-images.githubusercontent.com private-user-images.githubusercontent.com opengraph.githubassets.com marketplace-screenshots.githubusercontent.com copilotprodattachments.blob.core.windows.net/github-production-copilot-attachments/ github-production-user-asset-6210df.s3.amazonaws.com customer-stories-feed.github.com spotlights-feed.github.com explore-feed.github.com objects-origin.githubusercontent.com *.githubusercontent.com images.ctfassets.net/8aevphvgewt8/; manifest-src 'self'; media-src github.com user-images.githubusercontent.com secured-user-images.githubusercontent.com private-user-images.githubusercontent.com github-production-user-asset-6210df.s3.amazonaws.com gist.github.com github.githubassets.com assets.ctfassets.net/8aevphvgewt8/ videos.ctfassets.net/8aevphvgewt8/; script-src github.githubassets.com; style-src 'unsafe-inline' github.githubassets.com; upgrade-insecure-requests; worker-src github.githubassets.com github.com/assets-cdn/worker/ github.com/assets/ gist.github.com/assets-cdn/worker/
server: github.com
accept-ranges: bytes
set-cookie: _gh_sess=d3PP%2BRya8%2BgEhEGXxh%2FZd0wYncX7XcvuEZd2NNqmi8Z2H1j%2Fb6swgrenxsCd5bSmRPWOtJdHtNyVW7gaa1NiFaXZxF3vlhYi0jXeJUEC8lDjfNxsRpUJHMpmvfTReHNe%2FibkgHEj2Eg0tRsvbesFj9QI7ns7uRxF5jpO30HJTbGzc9ZZnSJxRivJKQqLY8c%2BQAKBdQyGRjoNRg3Jx0ek7kIdL5Y5nNpq2ZJB615fmHICPl%2FiBPDMCDnAohMXGdoT2yG1wUkwvlaU1hAI76GS8Q%3D%3D--KPQexSbjcmJlvwGX--H6LPU%2FTNwCr4YlQsvG9Z5w%3D%3D; path=/; HttpOnly; secure; SameSite=Lax
set-cookie: _octo=GH1.1.1811304229.1781147029; expires=Fri, 11 Jun 2027 03:03:49 GMT; domain=.github.com; path=/; secure; SameSite=Lax
set-cookie: logged_in=no; expires=Fri, 11 Jun 2027 03:03:49 GMT; domain=.github.com; path=/; HttpOnly; secure; SameSite=Lax
x-github-request-id: F9AA:846F1:45EA1E:4F7B82:6A2A2595

```

## Observação
Este arquivo registra uma coleta básica de diagnóstico Linux, simulando uma análise inicial de ambiente em uma rotina de infraestrutura ou DevOps.
