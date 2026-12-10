# Security

sfdigest runs on Salesforce orgs, often production ones, so security problems in it
matter. Thank you for reporting them.

## Reporting a problem

Report it privately through GitHub:
[Report a vulnerability](https://github.com/porwiszek/sfdc_digest/security/advisories/new).
Please don't open a public issue.

Describe the problem and how to reproduce it. Don't include a real digest, snapshot or
credentials: they contain your org's data. Expect a first reply within a week.

## What counts

For example:

- sfdigest writes to, or changes anything in, a Salesforce org
- org data, tokens or credentials are sent anywhere other than the org itself, or are
  written somewhere other than the local `snapshots/` and `reports/` folders
- an access token is kept in a snapshot, report or log
- content from the audit trail can run script in the HTML digest

A flag the digest should have raised, or one that is noise, is not a security problem:
please open a normal issue for that.

## Supported versions

Only the latest version on the `main` branch.
