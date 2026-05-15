# Postmortem-test-1
homelab/   postmortems/     2026-05-15-nginx-config-failure.md   projects/   notes/
# Incident: nginx config failure
**Date:** 2026-05-15  
**Duration:** ~5 minutes  
**Severity:** Low (home lab)

## What happened
nginx failed to restart after config edit

## Root cause
Invalid directive added to /etc/nginx/nginx.conf line 17

## Detection
systemctl status showed failed state

## Resolution
1. journalctl -xe -u nginx identified unknown directive
2. nginx -t pinpointed line 17
3. Removed invalid line
4. nginx -t confirmed fix
5. systemctl restart nginx restored service

## Prevention
Always run nginx -t before restarting nginx
