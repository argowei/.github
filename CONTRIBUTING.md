# Contributing to Argowei

The [application repository](https://github.com/argowei/argowei) owns the API,
dashboard, and research tools. The [demo repository](https://github.com/argowei/argowei.github.io)
owns the browser simulator and website build. This repository owns the
organization profile and shared community guidance.

## Before you start

- Search existing issues and pull requests before opening a new one.
- For a larger change, open an issue describing the problem and proposed approach so the scope can be discussed.
- Keep changes focused. Explain the user-visible behavior and any network or deployment assumptions.
- Use the [security policy](SECURITY.md) for sensitive vulnerabilities instead of a public issue.

## Local checks

- **Application.** Follow the [local development](https://github.com/argowei/argowei/blob/main/docs/TECHNICAL-REFERENCE.md#local-development)
  and [backend check](https://github.com/argowei/argowei/blob/main/docs/TECHNICAL-REFERENCE.md#backend-checks)
  instructions. The [frontend workflow](https://github.com/argowei/argowei/blob/main/.github/workflows/frontend.yml)
  lists the dashboard formatting, lint, test, and build checks.
- **Demo.** Follow the [demo build checks](https://github.com/argowei/argowei.github.io#develop-locally),
  which build and test the pinned application frontend with the simulator.
- **Documentation.** Verify the links and preview the rendered Markdown.

## Pull requests

Describe what changed, why, and how you checked it. Include screenshots for
visible dashboard changes. Call out effects on deployment, configuration,
permissions, or data migrations.

Make shared dashboard changes in the application. When a change affects the
public demo, open a linked demo PR with any simulator changes. After the
application PR merges, pin a commit reachable from application `main` in the
demo PR and run its checks before merging.

For claims about measurement or policy accuracy, include the input revision,
configuration, commands, and limits needed to interpret and reproduce the
result. Label synthetic inputs explicitly. The [presence lab protocol](https://github.com/argowei/argowei/blob/main/docs/PRESENCE-LAB.md)
covers work with independent reference observations.
