# Sample Audit Gate

## Input under review

A generated architecture document for a public GitHub repository.

## Audit checks

- [ ] Does it match the original goal?
- [ ] Does it expose private implementation details?
- [ ] Does it make claims that are stronger than the evidence?
- [ ] Are risky assumptions clearly marked?
- [ ] Does it explain the public/private boundary?
- [ ] Does it provide enough detail to be credible?

## Decision

- Pass: safe to publish
- Needs revision: fix issues and re-run audit
- Escalate: human decision required

## Example finding

> The phrase “production AI platform” may be too strong if the system is currently private/local. Suggested rewrite: “production-minded agentic workflow control plane.”
