# Changelog

## 0.6.2

- Relax `engines.dsh` to `^0.2.1-rc.1 || ^0.2.2-rc.5 || ^0.2.3-alpha.2 || ^0.3.0-rc.2 || ^0.4.0-alpha.1`, so DSH `0.2.1-rc.1` and later 0.2.x installs accept the plugin alongside the existing 0.3.x and 0.4.x range.
- Semver-verified against `0.2.1-rc.1`, `0.2.1`, `0.2.2-rc.5`, `0.3.0-rc.2`, and `0.4.0-alpha.1`; no runtime code changes.
- On DSH 0.2.1, one-click in-plugin updates are unavailable because `pluginManager.updateBundle` does not exist yet, and the custom key field falls back to a fixed mask because `CredentialInfo.masked` is absent; image generation, editing, Decision tools, settings, and key management still work.

## 0.6.1

- Add `sensenova_generate_checked` with Flash / Decision / Both verification modes, a generate → Decision checklist → targeted image edit → re-check loop, `maxRepairRounds` (default 1, max 2), best-attempt selection, and per-round summaries.
- Allow each checklist item to carry an optional `repair` edit instruction used when that check fails.
- Reuse the Decision acceptance and key-failover logic between `sensenova_check_image` and `sensenova_generate_checked`; validation happens before generation.
- Document the three-model call flow and the relationship between the Flash visual-check toggle, the default verification mode, and explicit Decision tools.
- Add Settings rows for the default verification mode (`Flash` / `Decision` / `Both`, default `Both`) and default repair rounds (`0-2`, default `1`) used by `sensenova_generate_checked`.

## 0.6.0

- Add `sensenova_decision` for SenseNova Decision structured multimodal decisions: `choice`, `score`, `noul`, and `box`; reuse the existing API keys, preference toggle, and quota failover.
- Add `sensenova_check_image` for checklist-based image acceptance with per-check probabilities, pass/warn/fail status, overall status, and repair instructions; it never edits the image automatically.
- Support text and 1-4 images, local paths, Data URLs, and public HTTPS URLs; send the required experimental `SenseNova-Danger-Zone-Images` image header and use multipart uploads.
- Add optional `sharp` dependency for WebP/BMP/GIF conversion, resizing, and upload-size control; PNG/JPEG still work without `sharp`.
- Add Settings rows for the Decision model and pass/fail thresholds; defaults are `sensenova-decision`, `0.85`, and `0.15`.

## 0.5.10

- Relax `engines.dsh` to `^0.2.2-rc.5 || ^0.2.3-alpha.2 || ^0.3.0-rc.2 || ^0.4.0-alpha.1`, covering DSH 0.4.x up to `<0.5.0` without claiming 0.5.0.
- Semver-verified against `0.4.0-alpha.1`, `0.4.0`, and `0.4.9`; the plugin already runs on DSH `0.4.0-alpha.1`, and this release changes only the compatibility declaration.

## 0.5.9

- Describe the image model as **SenseNova U series** and the visual checker as **SenseNova Flash series** instead of naming a specific version in user-facing text.
- Make the image model and the Flash-series visual-check model configurable in Settings; defaults are `sensenova-u1.6-lite` and `sensenova-6.9-flash`.
- Use `sensenova-6.9-flash` as the visual checker.

## 0.5.8

- Add DSH `0.3.0-rc.2` and later 0.3.x to `engines.dsh`, so the installer no longer rejects the plugin on that line.
- Keep 0.2.x installs working by retrying the zero-argument `pluginManager.listBundles()` call when the 0.3.x options call is refused.
- Rename the settings page title from "SenseNova 文生图（U1.6 Lite）" to "SenseNova 文生图".

## 0.5.7

- Fix the in-plugin updater failing with `pluginManager/listBundles expected 1 argument(s), got 0` by passing the current DSH `listBundles({})` options argument.
- Add `RELEASING.md` covering the version-number rules, annotated tags and release notes, first-time GitHub Pages setup, and the fixed post-release report.

## 0.5.6

- Save the key-preference switch immediately so a page refresh keeps it, default it to off, and stop hard-coding it in the bundle patch.
- Keep automatic key failover session-scoped: the key that serves a request leads later calls in the same run, but the **Prefer the custom key** toggle is no longer rewritten automatically, and the memory does not survive a restart.
- Drop the precedence claim from the API key status line, show save feedback that names the current preferred key for four seconds, and align the API key hint with the switch.
- Fix a crash when the image tool read its per-process key memory.

## 0.5.5

- Add the embedded `sensenova-prompt` skill: nine-dimension prompt checklist, five templates, gallery-derived examples, and a confirmation-before-generation flow.
- Supplement the skill with 100 U1.6 Lite gallery examples (42 photography, 32 illustration, 26 infographic), including camera/lighting, medium/texture, and typography-layout guidance.
- Document `prompt_extend` / `self_correction` behavior; `prompt_extend` measured +176 input tokens versus off.

## 0.5.4

- Stop returning a Markdown image embed; instruct the session model to use the plugin's `verification` field instead of calling `read_image`.
- Let `sensenova_edit_image` accept local reference-image paths (png/jpeg/webp, up to 10 MB), read by the plugin on the host; the session model does not need image input.

## 0.5.3

- Show update progress steps and the install-log tail in the plugin settings row.
- Surface the management error code, diagnostic, pnpm output and a network hint when an update fails.
- Build the update target spec from the installed Git origin, and re-check the installed version after a failed or lost response.

## 0.5.2

- Add a **Prefer the custom key** toggle; the selected key is tried first, and rate/quota failures automatically try the other configured key, which becomes the preferred key after it serves the request.
- Reduce the per-attempt visual-check timeout to 60 seconds and raise the tool timeout to 8 minutes so the fallback chain can finish.

## 0.5.1

- Add API key failover: when a configured key is rate-limited or out of quota, image generation and visual checks retry with the other configured key. Duplicate key values collapse to one entry.

## 0.5.0

- Add an in-plugin **插件更新** row that reads the market index and calls `pluginManager.updateBundle` with the index's Git commit, replacing the installed version in place without uninstalling. Requires a Git installation; 0.5.0 is the first version with the button.
- Add a global **Image generation policy** system-prompt section and priority wording in both tool descriptions, so agents prefer `sensenova_generate_image` / `sensenova_edit_image` for image assets instead of HTML/CSS/SVG or web image search, while still using frontend/HTML workflows for web pages and UI.

## 0.4.1

- Fix the visual check returning HTTP 400: fall back from the temporary image URL to a Base64 data URL, then from `sensenova-6.8-flash` to `sensenova-6.8-flash-lite`. If every combination returns 400, skip the check quietly instead of printing an error line; non-400 failures remain visible.
- Serve the plugin market index from `/docs` so GitHub Pages can deploy from the `main` branch; remove the GitHub Actions Pages workflow.

## 0.4.0

- Add `sensenova_edit_image` with 1-5 reference images (public URL or Base64 data URL) through `/v1/images/edits`; the first image is the primary image.
- Add `size: auto` as the default for generation and editing; keep the 2K/4K presets and custom sizes.
- Add the `self_correction` toggle for text accuracy and overall image quality.
- Rename the prompt switch to **prompt polish/expand** (`prompt_extend`); the docs define one parameter for polishing and expansion, so no duplicate switch is added. The provider falls back to the original prompt when expansion fails.
- Keep `n` 1-4 in the plugin even though the docs currently support only `n=1`; keep `watermark` default `false`; keep `response_format` internal as `url`.

## 0.3.0

- Switch the image model to `sensenova-u1.6-lite`; remove `sensenova-u1.5-lite` and `sensenova-u1.5-fast`.
- Add an automatic visual check with `sensenova-6.8-flash` after each image; the same API key and base URL are used for both models, and a failed check does not discard the image.
- Replace the settings-page model selector with a **Visual check** toggle.
- Raise the image request timeout to 5 minutes and the tool timeout to 6 minutes for U1.6 generation.

## 0.2.3

- Fix local directory (`link:`) installs: declare `@deepseek-ai/dsh-tools` and `@deepseek-ai/schemastery` in `peerDependencies`, so the profile resolver maps them for importers outside the profile. npm and Git installs are unaffected.

## 0.2.2

- Add an optional custom SenseNova API key to the settings page. A saved key takes precedence over the configured `SENSENOVA_API_KEY`; clearing it restores the default.

## 0.2.1

- Replace the size presets with 2K/4K options: 2048×2048 (1:1), 2720×1536 (16:9), 1536×2720 (9:16), 1664×2496 (2:3), 2496×1664 (3:2), and 4096×4096 (1:1); the default is now 2048×2048. Custom sizes remain available.
- Declare compatibility with DSH `0.2.2-rc.5` and `0.2.3-alpha.2` via `^0.2.2-rc.5 || ^0.2.3-alpha.2`; the 0.1.0 and 0.2.0 releases use the same range.

## 0.2.0

- Add `sensenova-u1.5-fast` alongside `sensenova-u1.5-lite`; choose the model per tool call or in the settings page.
- Add a **Settings → SenseNova 文生图** page with notes for model, size/resolution, image count, watermark, prompt auto-extend, output format, and save directory.
- Make the request defaults volatile configuration; saved settings apply to the next tool call without a restart.
- Keep explicit tool-call parameters ahead of settings defaults.

## 0.1.0

- Initial release: `sensenova-u1.5-lite` text-to-image tool.
- Calls `/v1/images/generations`, downloads the result, and saves it in the session working directory.
- Returns absolute paths, byte sizes, temporary URLs, and ready-to-use Markdown.
