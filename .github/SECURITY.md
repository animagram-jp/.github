# Security Policy

## Supported Versions

| Repository | Version | Supported |
|-|-|-|
| app | 0.0.x | true |
| css | 0.1.x | true |
| flair | < 0.2 | false |
| | 0.2.x | true |
| rectgrid | < 0.4 | false |
| | 0.4.x | true |

## Reporting a Vulnerability

- Report a vulnerability privately via `https://github.com/animagram-jp/<repository>/security/advisories/new`. Do not open a public issue for it.
- The maintainer acknowledges a report within 14 days.

## Automated Findings

- CodeQL reports static analysis findings, and Dependabot reports known vulnerabilities in dependencies, as alerts of each repository.
- Every alert is fixed or dismissed before the next release, and within the deadline below, counted from the earlier of the publication and the detection of the vulnerability.
- An alert is dismissed only when the maintainer judges it not exploitable, with the reason recorded in the alert.
- An exploitable alert in a supported version follows the Disclosure Policy as a reported vulnerability.

| Severity | Deadline |
|-|-|
| Critical | 30 days |
| High | 30 days |
| Medium | 60 days |
| Low | 180 days |

## Disclosure Policy

- The maintainer and the reporter agree on a disclosure date. The default is the release date of the fix, and it is no later than 90 days after the report.
- A fix is released for the supported versions listed above.
- A fixed vulnerability is published at `https://github.com/animagram-jp/<repository>/security/advisories`, crediting the reporter unless the reporter declines.
