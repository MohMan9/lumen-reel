<h1 align="center">lumen-reel</h1>

<p align="center">A cinematic image and video-prompt planning Skill for AI agents, with storyboards, Chinese prompts, and an HTML workspace.</p>

<p align="center">
  <a href="https://github.com/MohMan9/lumen-reel"><img src="https://img.shields.io/github/stars/MohMan9/lumen-reel?style=social" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/last-commit/MohMan9/lumen-reel" alt="Last commit">
  <img src="https://img.shields.io/github/issues/MohMan9/lumen-reel" alt="Open issues">
  <img src="https://img.shields.io/github/languages/top/MohMan9/lumen-reel" alt="Top language">
</p>

<p align="center">
  <img src="assets/fantasy-brand/fantasy-logo.png" alt="FANTASY logo" width="160">
</p>

This repository mirrors the **CINEMA DNA** Agent Skill (`cinema-dna-21x9x3`), a director-oriented toolkit for turning a story, a character, a scene, or a reference image into cinematic stills, storyboards, and video-generation prompts. It is a re-authored copy of [dacnay816y62-hub/cinema-dna-21x9x3](https://github.com/dacnay816y62-hub/cinema-dna-21x9x3); see [Provenance and credits](#provenance-and-credits).

## Table of contents

- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

CINEMA DNA is an Agent Skill for cinematic image generation, storyboards, shot lists, AI directing, cinematography, and video-generation planning. It organizes camera position, blocking, light, colour, film texture, and shot-to-shot continuity into one workflow.

The Skill is responsible for creative decisions, prompt writing, and generation orchestration. Actual image or video output comes from whichever image or video backend your environment provides. The project does not ship models, API keys, or a video generation service. Prompt-only requests do not trigger media generation.

Prompts are delivered in Chinese by default. The video prompt work is tuned primarily for Seedance 2.5; other backends are adapted to their real capabilities.

## Features

- **Single-frame, triptych, and nine-shot modes** for cinematic stills, with a 2.39:1 widescreen default target for shot prompts.
- **Fixed nine-section Chinese prompt format** for each video segment, with a structure checker.
- **Director-level shot planning**: camera position, shot size, blocking, camera movement, and shot transitions.
- **Continuity rules** for style, character identity, prop ownership, and per-shot state.
- **Segment planning** that separates storyboard image count, edit count, and generated clip count.
- **HTML prompt workspace** (offline, no CDN) with copy buttons and TXT download, built by a Python standard-library script.
- **Storyboard rehearsal tool** (Beta) for arranging images, assets, and generation groups, with a standalone HTML file.
- **Nine-shot composition scripts** for combining existing shots into sheets, with a Python + Pillow backend and a PowerShell entry point.
- **Jimeng edition** packaged under `jimeng/` for the Jimeng (即梦) platform.

| Output mode | Best for | Delivered as |
| --- | --- | --- |
| Single frame | Choosing one visual direction or key moment | 1 widescreen frame |
| Triptych | Three information changes within one event | 3 shots + 1 vertical triptych |
| Nine-shot | Continuous action or a complete short scene | 9 shots + 3 triptychs + 1 3×3 overview |

If no count is specified, the Skill defaults to a triptych. Explicit requests for nine shots or a nine-grid override that default.

## Quick start / Installation

Prerequisites:

- An agent environment that can load Agent Skills (the upstream README mentions Claude Code and Codex).
- Python 3 for the prompt-workspace and composition scripts.
- Pillow, only if you use the Python nine-shot composition script.

Install the Skill with the skills CLI, as documented upstream. This command targets the original repository:

```bash
npx skills add dacnay816y62-hub/cinema-dna-21x9x3 --skill cinema-dna-21x9x3
```

Alternatively, download the upstream repository as a ZIP and install it according to your assistant's skill rules. The invocation name stays `cinema-dna-21x9x3`.

Clone this mirror if you want the files in this repository:

```bash
git clone https://github.com/MohMan9/lumen-reel.git
cd lumen-reel
```

For the Python composition backend:

```bash
pip install -r scripts/requirements-storyboard.txt
```

## Usage

After installation, invoke the Skill in your agent session:

```text
使用 $cinema-dna-21x9x3。
把“清晨，一位旅人隔着车窗看见即将离开的家乡”设计成三个连续电影镜头。
先给完整中文提示词，写清导演构图、运镜、光线、胶片质感与镜头衔接。
```

To request a prompts-only plan with no image generation:

```text
使用 $cinema-dna-21x9x3。
设计一组雨中赛车的三联镜头，强调速度、视线阻挡和赛场压力。
只给精简的中文镜头说明与完整中文提示词，不生成图片。
```

### Prompt workspace

Build the HTML workspace from an existing storyboard and TXT prompts with the maintainer script documented upstream:

```bash
python scripts/build_prompt_html.py 任务目录/交付清单.json
```

Open the generated `分镜与提示词.html` in a browser. The workspace does not generate videos and does not submit paid jobs. Videos appear only if real video files exist.

Example and reference files:

- [Workspace usage instructions (TXT)](工作台使用说明.txt)
- [Example workspace](examples/分镜与提示词.html)
- [HTML template source](assets/prompt-workspace/template.html)
- [Example data manifest](examples/工作台示例.json)

### Nine-shot composition

Combine existing shots into sheets with the Python script or the PowerShell entry point:

```bash
python scripts/compose_nine_shot_storyboard.py
```

```powershell
.\scripts\compose-nine-shot-storyboard.ps1
```

Argument details are described in the [nine-shot usage notes](references/九镜拼版使用说明.md). Those notes are the authoritative reference for flags and paths.

### Prompt template

- [Blank full video prompt template](assets/提示词模板/完整视频提示词模板.txt), for filling in by hand.
- [Multi-shot example: rainy-night kickoff](examples/工作台示例/完整视频提示词.txt)
- [Single-shot example: lantern under the eaves](examples/中文提示词示例/檐下递灯.txt)
- [Fixed Chinese template specification](references/中文固定模板规范.md)
- [Structure checker](scripts/check_prompt_template.py), which checks structure and language only, not video quality.

### Storyboard rehearsal (Beta)

Open the standalone file [分镜预演台.html](分镜预演台/分镜预演台.html) in a browser, or read the [rehearsal guide](分镜预演台/README.md). GitHub file pages show source code, not a running app.

## Project structure

```text
lumen-reel/
├── SKILL.md                    # Skill rules
├── README.md / README_EN.md    # Upstream-style guides
├── agents/openai.yaml          # Agent configuration
├── assets/                     # Brand, templates, workspace and rehearsal sources
├── cases/                      # Racing short-film case study
├── examples/                   # Sample triptychs, prompts and workspace data
├── jimeng/                     # Jimeng edition of the Skill
├── references/                 # Specifications, protocols and testing notes
├── scripts/                    # Builders, checkers, composition tools and tests
├── tests/regression-cases.txt  # Regression case list
├── 分镜预演台/                  # Storyboard rehearsal tool (Beta)
└── .github/workflows/storyboard.yml
```

## Development

The repository contains Python builders, checkers, and their tests under `scripts/`. Install the optional composition dependency first:

```bash
pip install -r scripts/requirements-storyboard.txt
```

Run the test files directly with Python:

```bash
python scripts/test_prompt_html.py
python scripts/test_prompt_template.py
python scripts/test_storyboard.py
python scripts/test_rehearsal_builder.py
python scripts/test_check_plan.py
```

The regression case list lives in [tests/regression-cases.txt](tests/regression-cases.txt), and the testing notes are in [references/testing.md](references/testing.md).

Checkout note: the tree includes the workflow file `.github/workflows/storyboard.yml`, which is the place to look for automated checks.

## Contributing

Contributions are welcome through GitHub issues and pull requests on this repository.

```bash
git clone https://github.com/MohMan9/lumen-reel.git
cd lumen-reel
git checkout -b my-change
# edit files, then run the checks listed in Development
python scripts/test_prompt_template.py
git commit -am "Describe your change"
git push origin my-change
```

Open a pull request against `main` on GitHub. Keep prompt changes in Chinese, and keep the nine-section template intact.

## License

No `LICENSE` file is present in this repository's tracked files, so no license is stated here. Check the upstream project for its licensing terms before reusing the material.

## Provenance and credits

- **Original project:** CINEMA DNA / FANTASY 梵想美学, by [dacnay816y62-hub](https://github.com/dacnay816y62-hub), at [dacnay816y62-hub/cinema-dna-21x9x3](https://github.com/dacnay816y62-hub/cinema-dna-21x9x3). The original upstream README describes the Skill, prompt format, workspace, and case materials credited to FANTASY / 梵想美学.
- **This repository:** a mirror under [MohMan9/lumen-reel](https://github.com/MohMan9/lumen-reel). Its history has been re-authored to this owner, so commit history here does not reflect the original authors' commits.
- For the latest versions, installation, and original release downloads, use the upstream repository.
