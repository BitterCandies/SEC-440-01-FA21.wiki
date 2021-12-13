1.1: Web01 is possibly vulnerable because of the somewhat unnecessary SSH port forward for it on VyOS.

1.2: Either remove the SSH port forward or figure a way to make it more secure, like a 2FA.

2.1: The lack of firewall rules in the router could mean vulnerabilities for all of the included boxes, especially since there is so much surface area for attack (ha01, ha02, web01, web02, u1, u2, u3).

2.2: Either tighten firewall rules or manage to shrink the redundancy and make it more compact.

3.1: The general weakness of the security in the web pages could easily lead to an attack through them.

3.2: The answer would just be to use HTTPS.