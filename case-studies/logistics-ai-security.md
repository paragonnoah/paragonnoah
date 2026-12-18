# Secure AI Logistics Assistant

Python development • AI application security • API/tool integration

## The problem

An assistant connected to business tools can do more than generate an incorrect answer. It may request another customer's records or attempt changes suggested by an untrusted document. Useful automation needs authorization at the point where actions run, plus evidence for investigation.

## The project

A logistics prototype combines a browser dispatcher interface, shipment and warehouse tools, a delay predictor and a Python authorization gateway. Synthetic scenarios demonstrate permitted reads, blocked cross-customer access, approval handling and incident investigation.

```mermaid
flowchart TD
    U[Dispatcher using synthetic records] --> C[Chat application and agent]
    C --> G[Authorization gateway]
    G -->|Permitted requests| T[Shipment and warehouse tools]
    G -->|Changes requiring review| A[Approval workflow]
    G --> L[Structured decision logs]
    L --> I[Local trace investigation]
    L --> S[Azure log-ingestion integration]
    P[Separate governance simulation] --> E[Scenario reports and evidence review]
```

## Engineering demonstrated

- Python application and tool integration with a browser interface.
- Customer-scope checks and tool permission enforcement.
- Security tests for malicious carrier notes and unauthorized requests.
- Human approval and emergency-stop exercises.
- Trace-based investigation, evidence preservation and local token revocation.
- Failure handling for unavailable services, missing prediction models and stale data.
- Setup scripts, repeatable test runners and technical handover documentation.

## Additional policy prototype

A separate in-memory exercise explores agent ownership, destination allowlists, approvals bound to the exact action, expiry and replay protection, workflow suspension and document quarantine. Its nineteen scenario assertions are separate from the browser application's execution path.

## Scope and evidence

This is a development and security demonstration using synthetic scenarios, not a production deployment or certification. Azure upload acceptance has been recorded for instructor runs; those runs' workspace-query and scheduled-alert evidence require separate verification. Another participant's reported cloud incident is not presented as my independently verified result.

The new governance controls are a standalone simulation. Enterprise identity delegation, Chipp integration and autonomous software repair are outside this implementation.

## How this translates into client work

The same development and testing approach can support a scoped AI-workflow review, a Python integration, access-control tests, logging improvements or a repeatable regression suite. Deliverables should specify the client's environment, permitted actions, expected outcomes and evidence required for acceptance.
