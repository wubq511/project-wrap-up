# Wrap-Up Checklists

## General Repository
- Confirm git repository, branch, dirty state, and remotes.
- Inspect README, changelog, release notes drafts, and version files.
- Run repository-native verification commands. Discover them from repository-native sources such as package scripts, build files, CI configs, task runners, and automation before running them.
- Build required artifacts if the repository expects them. Use repository-native files, scripts, CI, or release automation to confirm they are expected.
- Prepare commit, PR, or release summary text.

## Android or Mobile Route
- Check for build.gradle, app/build.gradle, gradle.properties, AndroidManifest.xml, and fastlane.
- Inspect versionCode, versionName, and any mirrored app version fields.
- If the repository is mobile but not Android-style, stay on the general route unless equivalent build or release evidence establishes a distinct mobile wrap-up path.
- Build APK or AAB only if the project exposes a standard path to do so; keep this Android-focused rather than assuming broader mobile support.
- Confirm artifact output paths before reporting success.

## GitHub Release Route
- Inspect existing tags, release notes style, and release automation files.
- Draft release notes from actual repository state.
- Tag and publish only when existing tags/releases or release automation show that workflow is established, or when the user explicitly asks for a release.

## Post-Merge Cleanup
- Confirm merge completed successfully.
- Remove local branches only when the selected mode from the main skill, `审慎模式` or `自动模式`, and repository policy allow it.
- Verify the working tree is clean at the end.
