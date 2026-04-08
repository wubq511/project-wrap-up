# Release Decision Table

| Situation | Action |
| --- | --- |
| User asked only for wrap-up and no tags, releases, or release automation indicate a release workflow | Review docs, version files, and repository-native verification first, then prepare an optional commit or PR summary if the result is clean |
| User asked to prepare a PR | Create or update PR, do not merge unless asked |
| User asked to merge and repository conventions establish the target branch and merge strategy | Merge using the repository's established strategy |
| Repository already uses tags/releases as established practice and user asked for release | Prepare notes from the repository state, then tag and create the GitHub release when the convention or explicit user intent supports it |
| Verification failed | Stop the release path and ask whether to override |
| Android/mobile indicators exist and release/build is requested | Run the Android/mobile checklist before claiming wrap-up complete |
