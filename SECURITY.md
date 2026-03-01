# Security Policy

## Reporting

If you discover a security issue, email security at the domain listed on zot.run.
Do not open a public issue.

## Scope

ZOT repositories contain research organisms that spawn CPU/cache stress threads
during benchmarks. This is by design — they create substrate perturbations to
test detection.

ZOT organisms do NOT:
- Access the network
- Read or write files outside their working directory
- Execute external commands
- Collect or transmit any data

## Supported Versions

| Repository | Version | Supported |
|------------|---------|-----------|
| zot-cell   | 2.x     | Yes       |
| zot-cell   | < 2.0   | No        |
