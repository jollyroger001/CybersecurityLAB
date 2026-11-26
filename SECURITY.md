# Security policy

## Scope and authorized use

CybersecurityLAB is an educational collection. Use its contents only for defensive learning and testing in isolated environments that you own or have explicit permission to assess. Do not run lab material against third-party systems or networks.

## Sensitive material in repository history

Some tracked paths in this repository appear, by filename, to contain private keys or key material (including `*.key`, `*_key.pem`, and `pub_priv_pair.key`). Treat these as **potentially exposed**: do not use them for real services or identities. If any key was ever valid, revoke or replace it. Removing a file in a later commit does not erase it from Git history; coordinate history cleanup and secret rotation before distributing a cleaned copy.

The same applies to API tokens, passwords, private certificates, and other credentials. Use synthetic lab-only values, and keep real secrets out of commits.

## Reporting

If you find a security issue in this repository or believe material has exposed a real credential, contact the repository owner privately through GitHub rather than posting sensitive details in a public issue.
