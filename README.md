# dsh-sensenova-image

A DeepSeek Harness plugin that exposes a **SenseNova U-series** image model as generation and editing tools, a **SenseNova Flash-series** visual check after generation, and **SenseNova Decision** structured decision tools, with a settings page for the default request parameters.

Models:

- **SenseNova U series** — image generation and editing; default model ID `sensenova-u1.6-lite`
- **SenseNova Flash series** — visual check of each generated image (same API key); default `sensenova-6.9-flash`
- **SenseNova Decision** — structured multimodal decisions (choice / score / noul / box); default `sensenova-decision`

## Features

- Generate images from Chinese or English prompts through `/v1/images/generations` with the configured U-series model.
- Edit 1-5 reference images through `/v1/images/edits`; each reference may be a public URL, a Base64 data URL, or a local file path read by the plugin.
- An embedded **sensenova-prompt** skill checks the request against a nine-dimension prompt checklist, expands missing details, and asks you to confirm or edit the prompt before generating.
- Download the result and save it in the session working directory; return an absolute path, byte size, temporary URL, and ready-to-use Markdown.
- Check each image against the prompt with a configured Flash-series model and return `pass` / `warn` / `fail` plus issues; a failed check does not discard the image. If the temporary URL returns HTTP 400, the check retries the same model with a Base64 data URL; an unsupported payload is skipped quietly.
- Use `sensenova_decision` for structured judgments (intent routing, tool selection, scoring, yes/no checks, object localization) and `sensenova_check_image` for checklist-based image acceptance with pass/warn/fail results and repair instructions.
- Use `sensenova_generate_checked` for automatic verification/repair with Flash, Decision, or both, with a configurable maximum number of repair rounds.
- Choose the U-series image model, the Flash-series visual-check model, size/resolution (default `auto`), image count, watermark, prompt polish/expand, text-and-quality enhancement (`self_correction`), visual check, output format, and save directory on **Settings → SenseNova 文生图**, with a note for each option.
- Explicit tool-call parameters override the saved defaults.
- Works for the root agent and subagents / agent teams.

## API key failover

The plugin keeps the configured `SENSENOVA_API_KEY` and the optional key saved in Settings. The settings page has a **Prefer the custom key** toggle: the selected key is tried first, and if it is rate-limited or out of quota, the other configured key is tried. The key that serves the request leads later calls in this run, but the toggle itself is only changed by you. The remembered key lives in the current process and workspace; a restart starts from the toggle again. Duplicate key values collapse to one entry; both keys stay in the DSH credential store.

## In-plugin update

Version `0.5.0` and later shows **插件更新** at the top of **Settings → SenseNova 文生图**. It reads the market index, compares the installed Git version, and calls the DSH plugin manager's `updateBundle` with the target commit. Clicking **更新到 x.y.z** replaces the installed version in place without uninstalling. The row shows checking/removing/installing/restoring steps and the install-log tail; on failure it shows the management error code, diagnostic, pnpm output and a network hint. The target spec is built from the installed Git origin, so a copy installed through a mirror or proxy updates through the same origin. The page may reload while the plugin restarts.

This requires a Git installation (the market index uses Git). A `link:`/local install shows that in-place update is unsupported. `0.5.0` is the first version with the button, so install `0.5.0` once from Discover; later updates are one click. DSH `0.2.1` does not provide `updateBundle`, so update checks run there but the one-click update button is unavailable.

## Prompt spec skill

The plugin registers the model-facing skill **sensenova-prompt**. Before an image tool runs, the agent should load it and:

1. classify the deliverable (poster, infographic, illustration, photo, portrait, product, edit);
2. check the request against nine dimensions: purpose, aspect ratio, style/medium, subject/action, composition/camera, color/light, typography/layout, mood/audience, constraints;
3. expand only missing key details, without inventing brands, people, data, or exact copy;
4. present the completed prompt and ask you to confirm or edit it;
5. generate only after confirmation, or when you explicitly say "直接生成 / 不用确认";
6. use the tool's `verification` field instead of reading the image with the session model.

The skill includes templates for posters, infographics, illustration/photo, portrait, and editing, plus patterns from the U-series galleries (153 examples).

## Decision tools

`sensenova_decision` calls the dedicated endpoint
`POST https://token.sensenova.cn/sensenova-decision/v1/systemone` with model `sensenova-decision`. It is not a chat
model and is not part of the Chat Completions model list. It returns probabilities, scores, or normalized boxes:

| Question type | Use | Result |
| --- | --- | --- |
| `choice` | Intent / tool / category selection; 2–255 options | `choice`, `probabilities`, `confidence` |
| `score` | Ordinal quality assessment; 2–10 levels | `score`, `probabilities`, `legend`, `confidence` |
| `noul` | True/false probability for a statement | `noul` (0–1) |
| `box` | Object localization in one image | normalized `box` and `confidence` |

Image inputs are experimental on the API. The plugin sends the required
`SenseNova-Danger-Zone-Images: true` header for image requests and supports PNG/JPEG directly; with the optional
`sharp` dependency it also converts WebP/BMP/GIF and downscales images to the API limits. Images can be local paths,
base64 data URLs, or public https URLs. Each request accepts 1–4 images; `box` questions require exactly one image.

`sensenova_check_image` turns a checklist into `noul` questions, checks one image with up to three reference images,
and returns per-check probability and `pass`/`warn`/`fail` status, an overall status, failed/uncertain names, and
repair instructions. It never edits the image; call `sensenova_edit_image` when a repair is needed. Default thresholds
are `pass >= 0.85` and `fail <= 0.15`; they are provisional and should be calibrated on real samples. Thresholds can be
overridden per tool call and in Settings.

`sensenova_generate_checked` generates one image and verifies it according to the selected mode:

- `flash` — run only the Flash-series visual check; no Decision check or repair.
- `decision` — run the Decision checklist and automatically repair failed checks; no Flash check.
- `both` — run Decision acceptance/repair and then one final Flash-series visual check.

The default mode comes from **Settings → Default verification mode**; the tool can override it with `verifyMode`.
For `decision`/`both`, `checks` is required and failed checks are repaired with targeted image edits using the generated
image as the primary reference, up to `maxRepairRounds` (default from the Settings repair-rounds value, maximum 2).
`flash` mode does not require checks. `accepted` is `true` only when the selected verification passes (`both` requires
both Decision and final Flash to pass). Each checklist item may carry an optional `repair` edit instruction; when
omitted, the check instruction is used as the repair hint.

The existing **Visual check (Flash series)** toggle controls the normal `sensenova_generate_image` / `sensenova_edit_image`
tools. The default verification-mode setting controls `sensenova_generate_checked`; Decision remains available through
the explicit `sensenova_decision` and `sensenova_check_image` tools.

## Agent priority policy

DSH has no global "tool priority" switch; the model chooses from the system prompt and tool descriptions. This plugin registers a global system-prompt section, **Image generation policy**, for every agent in the profile (including subagents and agent teams):

- For an image asset request (illustration, poster, cover, icon, infographic, product shot, photo, avatar, visual asset), call `sensenova_generate_image` first.
- For reference-image editing or rewriting, call `sensenova_edit_image`.
- For explicit checklist acceptance call `sensenova_check_image`; for automatic verification/repair call `sensenova_generate_checked` (checks required for decision/both; Flash mode needs no checks).
- Do not substitute HTML/CSS/SVG/canvas rendering or a web image search for a generation request.
- For a web page or UI, use the frontend/HTML workflow; for an image asset placed into a page, use this plugin.
- If no API key is configured or the tool fails, say so instead of silently switching to HTML or search.

This is a prompt-level default, not a hard tool lock. An explicit user instruction (for example, "build this poster as HTML") still wins.

## Install from a plugin index

1. Open **Plugins** in the DSH Web GUI.
2. Enable **Custom plugin indexes** under **Experimental plugins**.
3. Open **Discover → Add index source** and enter the index URL:
   `https://xdlg93.github.io/dsh-sensenova-image/index.json`

   Mirrors: `https://cdn.jsdelivr.net/gh/xdlg93/dsh-sensenova-image@main/docs/index.json` and `https://raw.githubusercontent.com/xdlg93/dsh-sensenova-image/main/docs/index.json`. The CDN and raw mirrors can lag briefly.
4. Search for `sensenova` and install version `0.6.2` (or an older version from the Versions list).

The API key is read from the `SENSENOVA_API_KEY` credential reference by default. You can also save a custom key on **Settings → SenseNova 文生图**: it is stored in the DSH credential store and takes precedence; clear it to fall back to `SENSENOVA_API_KEY`. The same key is used for the U-series image model and the Flash-series visual check.

## Install manually from Git

```sh
dsh plugin --profile web add 'git+https://github.com/xdlg93/dsh-sensenova-image.git#v0.6.2'  # privacy-ok
```

For a monorepo the plugin manager uses the package directory; this repository keeps the package at the root.

## Usage

```text
sensenova_generate_image(
  prompt="一座漂浮在云海上的未来图书馆，清晨金色阳光，电影感广角",
  size="auto",
  n=1,
  watermark=false,
  prompt_extend=true,
  self_correction=true,
  verify=true,
  output_format="png"
)

sensenova_edit_image(
  prompt="将背景替换为雪山，保持主体不变",
  images=["https://example.com/source.png"],
  size="auto",
  self_correction=true,
  verify=true
)
```

Only `prompt` is required. Omitted parameters use the settings page defaults, then the schema defaults.

## Settings page

Open **Settings → SenseNova 文生图**:

| Option | Values | Note |
| --- | --- | --- |
| API key | Text (password input) | Uses `SENSENOVA_API_KEY` by default; a saved custom key takes precedence and is stored in the DSH credential store, not in the plugin configuration |
| Image model (U series) | Text | Model ID; defaults to `sensenova-u1.6-lite` |
| Visual-check model (Flash series) | Text | Model ID; defaults to `sensenova-6.9-flash` |
| Decision model (Decision) | Text | Model ID; defaults to `sensenova-decision` |
| Acceptance pass threshold | Number 0–1 | A Decision image check passes at or above this probability; default `0.85`, calibrate on real samples |
| Acceptance fail threshold | Number 0–1 | A Decision image check fails at or below this probability; default `0.15`, must be lower than the pass threshold |
| Default verification mode | Flash / Decision / Both | Used by `sensenova_generate_checked`; default `Both` |
| Default repair rounds | Integer 0–2 | Used by `sensenova_generate_checked` when `maxRepairRounds` is omitted; default `1` |
| Size / resolution | auto (default), 2048×2048 (1:1, 2K), 2720×1536 (16:9, 2K), 1536×2720 (9:16, 2K), 1664×2496 (2:3, 2K), 2496×1664 (3:2, 2K), 4096×4096 (1:1, 4K), custom | The API has no separate `resolution` parameter; `size` is the output resolution. `auto` follows the main image for edits; width and height must be 512–4096, multiples of 32, at most 3:1 apart |
| Images per call | 1–4 | More images take longer and consume more quota |
| Watermark | On / Off | Off produces a clean original during the free public beta |
| Prompt polish/expand (`prompt_extend`) | On / Off | The provider polishes/expands the prompt and falls back to the original prompt if expansion fails |
| Text and quality enhancement (`self_correction`) | On / Off | Improves text accuracy and overall image quality |
| Visual check | On / Off | Controls the Flash-series check for normal generate/edit; for `sensenova_generate_checked`, use the default verification mode |
| Output format | PNG / JPEG / WebP | PNG is lossless and larger; JPEG/WebP are smaller |
| Save directory | Text | Relative to the session working directory; defaults to `generated-images` |

Saved values are volatile configuration: they apply to the next tool call without a restart.

Defaults: image model `sensenova-u1.6-lite`; visual-check model `sensenova-6.9-flash`; Decision model `sensenova-decision`; Decision pass/fail thresholds `0.85`/`0.15`; verification mode `both`; repair rounds `1`; `n` stays 1-4 even though the docs currently support only `n=1`; `watermark` defaults to `false`; `response_format` is internal `url` (not exposed in the UI).

## Versions

- `0.6.2` — allow DSH `0.2.1-rc.1` and later 0.2.x by relaxing `engines.dsh`; semver-verified, no runtime changes.
- `0.6.1` — add `sensenova_generate_checked` for an automatic generate → Decision check → targeted edit → re-check loop, plus Settings defaults for verification mode (Flash / Decision / Both) and repair rounds.
- `0.6.0` — add `sensenova_decision` and `sensenova_check_image` tools with Decision key failover, image conversion via optional `sharp`, configurable model/thresholds, and endpoint/limit validation.
- `0.5.10` — relax `engines.dsh` to include DSH 0.4.x up to `<0.5.0`; semver-verified, no runtime API changes.
- `0.5.9` — use generic U-series/Flash-series descriptions, add a configurable image model and a single configurable Flash-series visual-check model, and default the checker to `sensenova-6.9-flash`.
- `0.5.8` — support DSH `0.3.0-rc.2`/0.3.x while keeping 0.2.x with a `listBundles` compatibility fallback; rename the settings page to SenseNova 文生图.
- `0.5.7` — fix the in-plugin updater for the current DSH `listBundles(options)` signature; document the release process.
- `0.5.6` — save the preferred-key switch immediately, default it to off, keep failover session-scoped, and remove the ambiguous key status text.
- `0.5.5` — expand the `sensenova-prompt` skill with 100 U1.6 Lite gallery examples and camera/lighting, illustration-medium, and typography-layout guidance.
- `0.5.4` — accept local reference-image paths for edits and stop returning Markdown image embeds; session models use the plugin's `verification`.
- `0.5.3` — show update progress and detailed failure diagnostics; build the update spec from the installed Git origin.
- `0.5.2` — add a preferred-key toggle with automatic failover and persistence.
- `0.5.1` — add API key failover for rate/quota limits.
- `0.5.0` — add in-plugin one-click updates and a global image-generation priority policy.
- `0.4.1` — fix the visual-check 400 with Base64/6.8-flash-lite fallback and quiet skip; serve the market index from `/docs`.
- `0.4.0` — add `sensenova_edit_image` with 1-5 reference images; `size: auto`; `self_correction`; prompt polish/expand.
- `0.3.0` — switch to `sensenova-u1.6-lite`; add `sensenova-6.8-flash` visual checks.
- `0.2.3` — fix `link:` installs by declaring the Host peer dependencies.
- `0.2.2` — optional custom SenseNova API key in the settings page.
- `0.2.1` — 2K/4K size presets, default 2048×2048, custom sizes.
- `0.2.0` — Fast model + settings page.
- `0.1.0` — initial Lite-only tool.

All twenty-two are preserved as Git tags (`v0.1.0` … `v0.6.2`) and in the plugin market index. The current release declares DSH compatibility `^0.2.1-rc.1 || ^0.2.2-rc.5 || ^0.2.3-alpha.2 || ^0.3.0-rc.2 || ^0.4.0-alpha.1`.

## Local directory (`link:`) installs

Version `0.2.3` and later declare `@deepseek-ai/dsh-tools` and `@deepseek-ai/schemastery` in `peerDependencies`. DSH's profile resolver only maps those packages for a linked importer when the importer declares them, so older releases may show `fiberPhase: null` when installed with `link:`. Use `0.2.3` or later for local-directory installs; npm and Git installs are unaffected.

## Development

The Host half is `index.js`; the browser half is `client.js` and registers a `settings.section`. The bundle patch is `cordis.patch.yml`.

```sh
node --check index.js
node --check client.js
```

`engines.dsh` is `^0.2.1-rc.1 || ^0.2.2-rc.5 || ^0.2.3-alpha.2 || ^0.3.0-rc.2 || ^0.4.0-alpha.1`, which covers 0.2.1-rc.1 and later 0.2.x through 0.4.x but not 0.5.0.

## License

MIT. See [LICENSE](LICENSE).

## Releasing

See [RELEASING.md](RELEASING.md) for the versioning rules, annotated tag and release-note requirements, first-time GitHub Pages setup, and the fixed post-release report.
