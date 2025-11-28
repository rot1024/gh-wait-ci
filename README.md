# gh-wait-ci

A GitHub CLI extension that waits for CI workflows to complete on the current commit.

## Features

- Polls GitHub Actions workflow runs for the current branch and commit
- Waits until all workflows complete
- Exits with success (0) if all workflows pass, or failure (1) if any fail
- Configurable polling interval and timeout
- Shows real-time status of workflow runs

## Installation

```sh
gh extension install rot1024/gh-wait-ci
```

## Requirements

- [GitHub CLI](https://cli.github.com/) (`gh`)
- [jq](https://jqlang.github.io/jq/)

## Usage

Run inside a git repository:

```sh
gh wait-ci
```

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `INTERVAL_SEC` | Polling interval in seconds | `5` |
| `TIMEOUT_SEC` | Timeout in seconds | `1800` (30 minutes) |

### Examples

Wait with custom polling interval:

```sh
INTERVAL_SEC=10 gh wait-ci
```

Wait with shorter timeout:

```sh
TIMEOUT_SEC=600 gh wait-ci
```

## Use Cases

- Block merging until CI passes
- Chain commands after CI completion:
  ```sh
  gh wait-ci && gh pr merge --auto
  ```
- Wait for CI in automation scripts

## Exit Codes

| Code | Description |
|------|-------------|
| `0` | All CI workflows passed |
| `1` | CI failed, timed out, or error occurred |

## License

MIT
