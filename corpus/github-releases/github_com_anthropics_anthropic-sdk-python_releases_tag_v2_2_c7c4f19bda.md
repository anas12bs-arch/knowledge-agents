---
title: "anthropics/anthropic-sdk-python v2.23.0 released"
url: "https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.23.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "anthropic-sdk-python"]
date: "2026-12-18T22:16:23Z"
metadata:
  repo: "anthropics/anthropic-sdk-python"
  version: "v2.23.0"
---

# anthropics/anthropic-sdk-python v2.23.0 released

> Source: github-releases | Category: changelog | 2026-12-18T22:16:23Z

## anthropics/anthropic-sdk-python — v2.23.0

### Features

* **api:** add Claude Science to the product filter of the usage and cost reports
* **api:** add connector file upload and download counts to user analytics
* **api:** add each user's tagged request count to the analytics users report
* **api:** add images in MCP tool results

  Send `mcp-client-2026-11-21` in place of earlier MCP beta headers. In the beta types, the items of `mcp_tool_result` content are now text or image blocks, so code that assumes text needs to check each item's type.

* **api:** add none to Workspace safeguards_storage for zero data retention
* **api:** add organization_mcp_servers_disabled and organization_media_urls_disabled error codes
* **api:** add resource-named ID fields to Claude Tag delete responses and deprecate `id`
* **api:** add the schema_compilation_rate_limit_exceeded error code


### Bug Fixes

* **api:** declare organization_mcp_servers_disabled and organization_media_urls_disabled as 403 errors
* **bedrock:** send betas, including those set for the whole client, in the request body
* **client:** raise when middleware sets a header to `None`
* **deps:** require truststore 0.10.5 for TLS fixes on macOS and Windows

  With truststore 0.10.5, threads that share a client do TLS handshakes one at a time.

* **foundry:** don't print the token when the token provider returns the wrong type
* **tools:** keep the agent toolset's file tools in their directories while symlinks change

  `read`, `write`, `edit`, `glob` and `grep` now refuse a path through an absolute symlink, or with control or text-direction characters. Relative symlinks that stay inside `workdir`, or inside one of `allowed_roots`, still work. `write` and `edit` replace a file instead of changing it in place, so it then belongs to the process's user, and the files and directories that `write` creates are private to the user. `resolve_path` is deprecated. The shell of `bash` starts with `PWD` set to `workdir`, and the environment worker no longer lists memory folders inside `workdir` in `allowed_roots`.

* **tools:** keep the installation of skills inside the working directory

  A skill must be a zip archive that unpacks to at most 1 GiB and 10,000 files and directories, and its name must be one file name. The installed files are now readable only by their owner. A `skills` directory that is an absolute symlink, or leads out of the working directory, is refused.

* **tools:** keep the memory tool and the memory sync inside their folders

  Both now refuse absolute symlinks and names with control or text-direction characters, and the errors of the memory tool for existing files and paths outside `/memories` have a new text. The memory tool also raises `ToolError` if its directory cannot be created. Memory files with a backslash in their name now sync.

* **tools:** run ripgrep in the grep tool with a time limit and without the process's environment

  `rg` is stopped after 60 seconds. It gets only the locale, `TZ` and `TMPDIR` from the environment. On Windows, `grep` always uses its built-in search.

* **tools:** run the `bash` tool's shell through the internal process module

  A timeout, a cancellation or a close also stops jobs in a process group of their own. The output loses control characters such as `\r`, and stdout and stderr are capped at 8 MiB each. Relative entries of `PATH` and the loader's variables are dropped. A shell that can't start raises `AnthropicError`. `BashSession.exec` raises `RuntimeError` if `close` is called meanwhile and `ValueError` for a timeout of 0, less or more than 24 days, and its `exit_code` is -1 for a shell that a signal ended. A long output is saved in `TMPDIR` or `/tmp`. `BashSession()` takes other arguments, so use `BashSession.start()`.

* **tools:** use the internal file system module in the glob tool and the browser file policy

  `glob` no longer enters a symlinked directory that a wildcard matches (name it in the pattern or in `path` instead), and leaves out absolute symlin
