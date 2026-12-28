# Troubleshooting

## Command missing

In a POSIX shell run `command -v takumi`, check that your chosen bin directory is on PATH, then run `takumi --version`. Check for an older binary after upgrades. See [installation](getting-started.md).

## Wrong workspace

Run `pwd` and `takumi status`. Takumi searches upward for .takumi. Check whether a parent directory already owns the workspace. For separate projects initialize sibling roots, then compare their status.

## Unexpected packages

Use `takumi graph` and check the ignore list in takumi.yaml. If the graph is invalid, run `takumi validate` and inspect dependencies in takumi-pkg.yaml. Missing or cyclic edges can block the entire workspace.

For example, in the [quickstart](../../examples/quickstart), `app/takumi-pkg.yaml` already contains:

```yaml
dependencies:
  - shared
```

If `shared/takumi-pkg.yaml` also contains the following entry, neither package can build first:

```yaml
dependencies:
  - app
```

Run `takumi validate`. It exits with status 1 and reports `Dependency cycle detected: dependency cycle detected involving: [app shared]`.

Remove the accidental `dependencies` entry from `shared/takumi-pkg.yaml`, leaving the original `app` → `shared` edge intact. Run `takumi validate` again; it succeeds with `All configs valid`. Then run `takumi graph`. `shared` is now in Level 0 (no deps), and `app ← shared` is in Level 1.

## Build failed

Read the command and its log path. Run `takumi build --dry-run`, review the phase command, and try the failing package with --no-cache. Check [cache behavior](cache.md) and [agent registration](ai-skills.md) if results differ between the terminal and a client.
