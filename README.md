# lmprobe

`lmprobe` is repository intelligence for software maintenance work.

The project is focused on helping engineers understand a repository before changing it:

- search code structure and repo history
- triage public issues and related pull requests
- detect duplicate or competing PR risk before submitting work
- identify files, functions, and tests likely affected by a change
- find reviewers and maintainers familiar with a code path
- summarize verification evidence for follow-up

## Why This Exists

Public open source bug fixing is not only a coding problem. A good workflow also needs to answer questions like:

- Is someone already assigned or already working on this issue?
- Is there an open PR that fixes the same problem?
- Have similar bugs been fixed before?
- Which files and tests are likely affected?
- Who has reviewed or maintained this area recently?

`lmprobe` is being built around those questions.

## Repository Status

This public repository contains documentation, examples, and helper utilities for the `lmprobe` project. Product source code is released separately as it becomes ready.

## Related Work

- [`lmctl`](https://github.com/lmctlhq/lmctl): coordination tools for multi-agent engineering workflows.
- [LMCTL organization](https://github.com/lmctlhq)

## License

The public documentation, examples, and utilities in this repository are released under the MIT License.
