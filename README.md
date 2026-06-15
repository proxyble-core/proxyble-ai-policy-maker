# Proxyble AI Policy Maker

Proxyble AI Policy Maker helps you use Codex to create real-time threat-detection policies for [Proxyble](https://github.com/proxyble-core/proxyble), a production-grade software package for protecting APIs, web applications, and TCP endpoints.

When Proxyble is paired with the RioDB stream processing engine, it can analyze traffic as it happens, detect threats, and emit mitigation rules immediately. Those real-time analytics policies are written as RioDB SQL files, which means good policies require both cybersecurity judgment and RioSQL syntax knowledge.

This project packages that context for Codex. Import this folder into Codex, describe the business or security problem you want to solve, and Codex can help weigh the operational risk, apply security best practices, and generate the `.sql` files needed for Proxyble real-time analytics.

If RioDB feels unfamiliar or intimidating, that is the point of this project: you do not need to start by learning RioSQL from scratch. Bring the problem; Codex handles the policy shape.

## What This Project Does

This project helps Codex turn plain-language security and reliability problems into working Proxyble RioSQL policies.

Examples of problems you can ask about:

- "Slow down clients that flood one API endpoint."
- "Detect credential stuffing against login routes."
- "Limit scraping from one source IP."
- "Catch clients that retry too aggressively after 503 responses."
- "Protect expensive report endpoints without blocking normal users."

Codex will use this project to design:

- RioDB streams that match the HAProxy log fields Proxyble sends.
- RioDB windows that count or summarize traffic in real time.
- RioDB queries that emit Proxyble rule lines to `rule_queue`.
- Policy catalog entries in `templates/RioSQL/policies.json` when a reusable policy template is created.

## Why Codex Helps

RioDB is powerful, but RioSQL is not normal SQL. The syntax is strict, the files must load in the right order, and Proxyble rule output has to match exact rule formats.

This repository gives Codex the local context it needs:

- `AGENTS.md` tells Codex how to behave in this project.
- `docs/` explains RioSQL streams, windows, queries, functions, and Proxyble threat detection.
- `proxyble-policy-rules-reference.md` lists the Proxyble rules Codex is allowed to emit.
- `templates/RioSQL/` contains known-good examples Codex can adapt.
- `templates/RioSQL/policies.json` catalogs reusable policy templates and their required files.

In practice, you bring the operational problem. Codex handles the RioSQL shape.

## Quick Start

1. Import this folder as a project in Codex.
2. Ask Codex for the policy you want in normal language.
3. Answer any questions about your Proxyble deployment, such as whether traffic is HTTP-visible or TCP/TLS passthrough.
4. Let Codex generate or update the SQL files under `templates/RioSQL/`.
5. Copy the generated `.sql` files to an actual Proxyble instance so RioDB can load them.

The generated SQL files do not run by themselves in this repository. They must be deployed to Proxyble's RioDB SQL directory, or copied using whatever Proxyble deployment workflow you use.

## What To Tell Codex

You do not need a perfect spec. Start with the problem.

Helpful details include:

- What you are trying to stop: flooding, scraping, credential abuse, retry storms, endpoint discovery, slow clients, export abuse, or another pattern.
- Whether HAProxy can see HTTP fields, meaning plain HTTP or TLS terminated at HAProxy.
- Which log fields are available today.
- What "normal" traffic looks like.
- Which endpoints, methods, tenants, users, tools, or source IPs matter.
- Whether you prefer gentle shaping, rate limiting, timeouts, rejects, or hard drops.
- How long a temporary rule should last.

If you do not know the numbers yet, Codex can create conservative starter thresholds and mark them clearly for tuning.

## Where Files Go

Generated sql files should go into:

```text
templates/RioSQL/
templates/RioSQL/policies/
```

Common file roles:

- `00-...sql` files create shared streams such as `rule_queue`.
- `01-stream-...sql` files define source streams from HAProxy logs.
- `10-...sql` files define RioDB windows.
- `policies/20-...sql` files define deployable policy queries.
- `policies.json` tells tools which files belong to each policy.

RioDB loads `.sql` files alphabetically on startup, so the file order matters.

## Deploying To Proxyble

After Codex generates a policy, copy the required `.sql` files into the RioDB SQL directory on a Proxyble instance. The selected files should be copied in a flat SQL directory, even if the template lives under `templates/RioSQL/policies/` in this project.

At minimum, a deployable policy usually needs:

- `00-stream-rule-queue.sql`
- one or more `01-stream-...sql` files
- one or more `10-...sql` window files
- one `20-...sql` policy query file

RioDB loads SQL files when it starts, so restart RioDB or follow your Proxyble deployment procedure after copying files.

## Important Notes

This project creates policy SQL. It is not a running Proxyble instance.

Generated policies should be reviewed against your actual HAProxy log format before production use. The stream field order must match the log records Proxyble sends to RioDB.

Some policies require HTTP visibility. If Proxyble is running TCP or TLS passthrough, Codex should use only L4-safe signals and rules.

When Codex creates a reusable policy template, it should also update `templates/RioSQL/policies.json` so the policy can be discovered and deployed later.

## Getting Help

#### Community Support

[Proxyble on Reddit](https://www.reddit.com/r/proxyble/)


#### RioDB Documentation

The `templates/` folder includes RioDB RioSQL files. For advanced RioDB
documentation, visit:

https://www.riodb.co/docs/

## About Us

https://www.proxyble.com/

Proxyble Core is open source and avaialable at:

https://github.com/proxyble-core/proxyble