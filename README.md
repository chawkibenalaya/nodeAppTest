Rhapsody DEV Environment Down – WAL-E Blocked
Hi Team,

Rhapsody is currently unavailable in the DEV environment, returning HTTP 503 (Service Unavailable).

This issue is blocking development and testing activities on the WAL-E project.

Could you please investigate and restore the service as soon as possible?

Thanks for your support.

Best regards,
Chawki

curl -sv --noproxy '*' --connect-timeout 5 -o /dev/null https://gateway-rhapsody-int.pf.dev.echonet 2>&1 | grep -E 'Trying|Connected|timed out'