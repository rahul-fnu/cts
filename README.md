# Docker support: volume mount detection, CTS_DATA_DIR, --merge command

## Overview

Add Docker-aware features to ensure token tracking works correctly when Claude Code runs inside Docker containers.

## Requirements

### Docker detection

* Check for `/.dockerenv` file OR `DOCKER_CONTAINER` env var to detect Docker
* If inside Docker AND `CTS_DATA_DIR` is not set, warn that tracking data will be lost
* Suggest: `docker run -v ~/.claude-token-saver:/root/.claude-token-saver ...`

### `cts track --merge <file>` command

* Accept a path to another tracking.json file
* Load both files, deduplicate sessions by timestamp+project, merge, save
* Print summary: "Merged X sessions from <file> (Y new, Z duplicates)"

### Session hook Docker compatibility

* [session-start.sh](<http://session-start.sh>): check if git is available before running git commands
* [post-tool.sh](<http://post-tool.sh>): check if node is available, gracefully fail if not

## Acceptance criteria

* Warning prints when running in Docker without volume mount
* `CTS_DATA_DIR` correctly redirects all storage operations
* `cts track --merge` correctly combines data from two files
* No duplicate sessions after merge
* Hooks don't crash when git/node are unavailable in container
