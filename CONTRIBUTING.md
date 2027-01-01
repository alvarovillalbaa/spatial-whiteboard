# Contributing to Spatial Whiteboard

Read [the repository instructions](AGENTS.md), [current evidence and known limits](README.md) and [the product contract](docs/specs/product.md) first. Keep each pull request focused on one change.

Read [the BoardCore contract](docs/specs/core-contract.md). Maintain one coordinate system for rendering and hit testing, accessible object-list actions and one history entry per committed batch. Cover invalid inputs and stale revisions without mutating state. Preserve document compatibility and keep simulator, device and signing checks separate.

## Review checklist

- Describe a reproducible problem or an observable documentation improvement. Include expected and actual behavior, the platform and any relevant tool versions. Use fictional examples and remove private information.
- Check the diff with `git diff --check`. For [the offline exercise](docs/launch/index.html), open the HTML locally in a browser. Try a narrow and a wide viewport, keyboard navigation and the interaction below. Keep the example standalone and free of external requests.
- Select all and move right once. Check that every x coordinate increases by 30, revision increases once and Undo restores all positions together.
- Follow the repository’s Storage Guard and authorization boundaries for native work. List the checks that ran and any that remain unverified. Keep historical evidence intact and separate browser checks from native results.

[MIT license](LICENSE)
