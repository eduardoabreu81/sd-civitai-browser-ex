<div align="center">
  <img src=".github/logo.png?v=2" alt="CivitAI Browser EX"/>
</div>

# 🎨 CivitAI Browser EX

<div align="center">

[![Forge Classic / A1111](https://img.shields.io/badge/Gradio-3.41.2-orange)](https://gradio.app/)
[![Version](https://img.shields.io/badge/Version-0.5.2--ex-brightgreen)](https://github.com/eduardoabreu81/sd-civitai-browser-ex/releases)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **Extension for [A1111](https://github.com/AUTOMATIC1111/stable-diffusion-webui) and [Forge Classic](https://github.com/Haoming02/sd-webui-forge-classic/)**

</div>

Browse, download, and manage your CivitAI models directly inside the WebUI — with auto-organization, disk usage dashboard, creator management, and support for all modern architectures (FLUX, Wan, Qwen, Pony, Illustrious, and more).

---

## 📋 Table of Contents

- [What's New](#-whats-new)
- [Changelog](#-changelog)
- [Features](#-features)
- [Installation](#-installation)
- [Credits](#-credits)

---

## 🆕 What's New

### v0.5.2-ex — Prompts From ComfyUI Images

- **Prompts for ComfyUI sample images** - some sample images made in ComfyUI reach CivitAI without a prompt in their details (only the negative, or nothing), so the card showed no prompt. The browser now reads the prompt back from the ComfyUI workflow saved with the image, so those cards show it, and clicking it sends it to txt2img. A prompt that came from a prompt file, a random wildcard or another source outside the workflow is left blank instead of guessed, and prompts the image already had on CivitAI are never replaced.
- **Clicking Negative Prompt, CFG Scale or Clip Skip works** - clicking one of these lines of a sample image now sends it to txt2img as that field. Before, the value was pasted on its own, without its name.

### v0.5.1-ex — Same-Format Files Told Apart

- **Files of one version are told apart** - when a version ships several files with the same format, precision and size (two training epochs, for example), the File dropdown now leads with each file name, like `model-10.safetensors (SafeTensor bf16, 138.43 MB)`. Picking another file now updates the file name, download link and hash; before, every file had the same label and the second one could not be chosen.

### v0.5.0-ex — Multi-Version Pages

- **See when a page holds more than one version** — creators often publish several models or variants on one page (poses, faces, outfits, or one LoRA per base model). Cards now show an **N versions** badge when the page has more than one downloadable version inside your base-model filter (turn it off with **Show a "N versions" badge**).
- **Pick exactly which versions to download** — the model panel lists every version of the page under **Versions to download**, with `[Installed]` and `(Early Access)` marked. **Download model** queues what you tick: the version shown in the panel as before, the others as additions that never replace anything you have. Ticking another version also brings the Download button back when the shown one is already installed.
- **Bulk downloads follow your picks** — versions ticked in the panel are remembered per model, and **Download all selected** queues them instead of the newest version.
- **Same-named versions never overwrite each other** — when two versions of a model share a filename, the extra one is saved with the version name appended instead of replacing the first.
- **Early-access check looks at the version you picked** — a download no longer takes the early-access status of the model's newest version; it checks the version actually queued.

Earlier releases are in the [Changelog](#-changelog).

---

## 📖 Changelog

### v0.5.2-ex — Prompts From ComfyUI Images
- Sample images: a missing `prompt` / `negativePrompt` is recovered from the ComfyUI graph in `meta.comfy` (`comfy_meta.fill_prompts_from_comfy`), walking from the sampler to the text-encode node through conditioning and string nodes. Text read at run time (prompt files, wildcards, prompt builders) is left blank; the editor `workflow` widgets are never used. The big Send to txt2img button still depends on CivitAI's own prompt, since it reads the image's embedded params.
- `metaToTxt2Img` matches the row label without case, so the `Negative Prompt`, `CFG Scale` and `Clip Skip` rows are no longer pasted as a bare value.

### v0.5.1-ex — Same-Format Files Told Apart
- File dropdown labels come from `file_choice_labels`: `<file name> (<size> <format> <fp>, <size>)`, leaving out unknown parts, with ` #N` on exact duplicates. `update_file_info` finds the picked file with `find_file_by_label` instead of comparing a label rebuilt from format, precision and size, which matched the first of several same-format files.
- A version without a primary file preselects its first file in the dropdown.

### v0.5.0-ex — Multi-Version Pages
- Cards: `N versions` badge (`count_page_versions`), counting versions with files that are not early access inside the active base filter; setting `civitai_ex_show_versions_badge`.
- Model panel: `Versions to download` checkbox group (`build_version_checklist`) listing every version inside the base filter; the shown free version starts ticked.
- `download_with_extras`: the shown version goes through `download_start` when ticked, other ticks through `selected_to_queue(extra_version_ids=…, extras_only=True)`; installed and early-access ticks are skipped.
- `selected_to_queue` loops over a per-model version list; ticks remembered in `gl.panel_extra_selections` replace the newest version in Download all selected. Added versions skip retention and get `unique_download_filename` on clashes.
- `download_file` checks early access on the queued version (`find_queued_version`: version id → id in the download URL → unique version name) instead of `modelVersions[0]`; `download_start` takes the version id from the download URL.

### v0.4.3-ex — Correct Install Paths
- `sub_folder_value`, `update_model_info` and `update_file_info` treat LoCon and DoRA as LoRA (`LORA_CONTENT_TYPES`) — contributed by kumapo0313.
- `cleaned_name` also strips illegal characters from the `splitext` extension part and, on Windows, trailing dots/spaces — contributed by kumapo0313.
- `update_file_info` resolves default-subfolder placeholders through `convertCustomFolder` (`_converted_default_subfolder`) — contributed by kumapo0313.
- `update_file_info` applies the auto-organize base-model folder; the rule is now the shared `_auto_organize_subfolder`, which also honors the wildcard organize option like the download does.
- `start_aria2_rpc` returns early when `use_aria2` is off, so the RPC server is not launched at startup — contributed by LastStardaughter.

### v0.4.2-ex — Download Fix
- Added missing `version_id` parameter to `create_model_item`.
- `selected_to_queue` now passes `version_id` when enqueuing batch items.
- `download_start` now resolves `version_id` from `gl.json_data` before enqueuing single downloads.

### v0.4.1-ex — Exact Search Fix
- Batch download internal loop: process entire queue in one Gradio event to eliminate inter-item gaps.
- SHA256 silent-update detection: on mismatch, re-query `/api/v1/model-versions/{id}` to accept author-updated files.
- Defensive SHA256 search: handle list responses and missing `modelId` gracefully.
- Update Mode filter isolation: `initial_model_page` respects `update_mode` and ignores Browser-tab filters when active.
- Outdated models sorted by file modification time (descending) for easier prioritization.
- Increased SHA256 verification buffer from 1 MB to 8 MB.
- Queue Trigger re-trigger fix: return `gr.update()` without value when queue is empty.
- Card update polling: pending updates are applied when user returns to the Browser tab.
- MutationObserver stability: observe `document.documentElement` instead of `document.body`.

### v0.3.0-ex — CivitAI Domain Support & Accumulated Fixes

**CivitAI Domain Support (new in this release):**
- Added centralized domain helper to replace all hardcoded `civitai.com` URLs across the extension.
- Added `civitai_sfw_only` checkbox setting (default: off → `civitai.red`) to toggle between domains.
- Fixed search-box direct-link parser to recognize both `civitai.com` and `civitai.red` URLs.
- Updated all API calls, model page links, uploader profile links, `Referer` headers, and JSON sidecar `modelPageURL` fields to use the configured domain.

**Accumulated fixes since v0.2.4-ex:**
- Added exponential backoff retry for transient API errors (50x, timeouts).
- Added trigger word group preservation in local `.json` sidecar cache.
- Added checkpoint SHA256 cache sync with Forge on download and manual scan.
- Added safer delete flow: installed-version priority in Browser dropdown, multi-version quick-delete failsafe, and hybrid local-only card fallback for unmatched files.

### v0.2.4-ex — Trigger Word Consolidation
- Consolidated trigger words from `.safetensors` metadata, local `.json` `activation text`, and API `trainedWords`
- Added case-insensitive deduplication while preserving original order
- Model info now uses local consolidated trigger words first, with API fallback when local cache is unavailable

### v0.2.3-ex — Per-group Trigger Word Rows
- Each trigger word group gets its own row with individual copy and add-to-prompt buttons
- LORA tag row (`<lora:filename:1>`) shown as first entry in purple/monospace
- Clipboard copy with ✓ visual feedback (1.5s)
- "Add all to prompt" button when multiple groups exist

### v0.2.2-ex — Startup Crash Fix
- Fixed `NameError: name 'update_mode_banner' is not defined` — component was used as a Gradio callback output but never declared in the Browser tab layout

### v0.2.1-ex — Wildcard Download Improvements
- Own subfolder per wildcard download (sd-dynamic-prompts compatible)
- Flat zip extraction — no double-nesting when the zip has internal folders
- Skip preview/gallery images for Wildcards
- New settings: `wildcard_own_folder` (ON by default), `wildcard_organize_by_base` (OFF by default)

### v0.2.0-ex
- Update Selected — queue only checked cards, dynamic button label
- Smart version selection by base model filter
- Downloads survive screen lock / SSE disconnect (Win+L, RunPod)
- EARLY_ACCESS/NO_API: no more stray saves or unrelated file deletes
- Embeddings folder auto-detection (old and new layout support)
- Warn when both embeddings folders have content
- Fixed send-to-txt2img intermittent failure
- Guard against None json_data in session restore
- Fixed UnboundLocalError for model_folder in update flow
- Guard None preview_html in save_images
- Fixed _debug_log message format

### v0.1.0-ex
- Native Gradio 3.x compatibility
- Initial EX baseline for A1111 / Forge Classic

---

## 🚀 Features

### 🔍 Browse & Search

- Browse CivitAI directly inside your WebUI — no tab switching needed
- Filter by content type, base model, sort order, time period, and NSFW
- Base model list is auto-updated from CivitAI API at startup
- Favorite or ban creators with instant card filtering
- Search settings persist across restarts

### 📥 Download

- Download any model, version, and file in one click
- Pages with several versions are flagged on the card, and you tick which ones to download
- Aria2 high-speed multi-connection downloads
- Download queue — multiple downloads run in sequence without blocking the UI
- Queue persistence — restore banner after browser disconnect; re-queue everything with one click
- SHA256 integrity check — every download verified; corrupted files caught and removed automatically
- Instant batch enqueue — queuing 10 models is as fast as queuing 1
- Cancel downloads individually or all at once

### 🔄 Model Updates

- Outdated card detection — orange border on cards with a newer version available
- Batch update from cards: select multiple and download all at once
- Retention policy on update: keep, trash, or replace
- Audit log: `ex_update_audit.jsonl`

### 🗂️ Auto-Organization

- Automatically sort new downloads into subfolders by architecture (SDXL/, Pony/, Illustrious/, etc.)
- Organize your entire existing collection in one click
- Validate organization — read-only per-file scan
- Fix misplaced files — moves flagged models with automatic backup
- Full backup & one-click rollback (keeps last 5 backups)
- Custom category patterns via JSON in Settings

### 📊 Dashboard

- Disk usage broken down by model type and architecture
- Pie chart, progress bars, percentage breakdown
- Top 10 largest files and top categories
- Export CSV / JSON

### 🔒 Safety & Integrity

- Deleted models go to OS Trash by default
- SHA256 post-download integrity check
- Filename length capped at 246 UTF-8 bytes (Linux safe)
- Illegal character sanitization

---

## 📦 Installation

1. Open your WebUI (A1111 or Forge Classic)
2. Go to **Extensions** → **Install from URL**
3. Paste: `https://github.com/eduardoabreu81/sd-civitai-browser-ex`
4. Click **Install** and reload the WebUI

**Requirements:** A1111 or Forge Classic or any Gradio 3.x SD WebUI · Python 3.10+

---

## 📄 Credits

- **[sd-civitai-browser](https://github.com/Vetchems/sd-civitai-browser)** by Vetchems — original project
- **[sd-civitai-browser-plus](https://github.com/BlafKing/sd-civitai-browser-plus)** by BlafKing — foundation for this fork
- **sd-civitai-browser-plus** by anxety-solo (no longer on GitHub) — UI redesign and quality improvements
- **[sd-webui-civbrowser](https://github.com/SignalFlagZ/sd-webui-civbrowser)** by SignalFlagZ — creator management inspiration
- **[Forge Classic](https://github.com/Haoming02/sd-webui-forge-classic/)** by Haoming02
- **Contributors** — [kumapo0313](https://github.com/kumapo0313) (LoCon/DoRA subfolders, filename and install-path fixes), [LastStardaughter](https://github.com/LastStardaughter) (Aria2 off when disabled)

---

## 📜 License

MIT — see [LICENSE](LICENSE)

---

<div align="center">

Made with ❤️ for the Stable Diffusion community

**[Report Bug](https://github.com/eduardoabreu81/sd-civitai-browser-ex/issues)** • **[Request Feature](https://github.com/eduardoabreu81/sd-civitai-browser-ex/issues)** • **[Discussions](https://github.com/eduardoabreu81/sd-civitai-browser-ex/discussions)** • **[☕ Ko-fi](https://ko-fi.com/eduardoabreu81)**

<sub>More Forge Neo extensions at <a href="https://eduardoabreu81.github.io/">eduardoabreu81.github.io</a></sub>

</div>
