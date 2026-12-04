# Repository Guidelines

## Project scope

This repository is a Chinese-language study notebook for i.MX6ULL and embedded Linux, not a single software package. Its main threads are board and Linux notes in `000_imx6ull相关/`, Linux driver and device-model chapters in `001_driver/`, and Linux porting, Docker build-environment notes, and U-Boot analyses in `002_Linux移植/`. Follow links between chapters when extending a topic so explanations remain consistent across the series.

The U-Boot notes intentionally analyze different upstream/vendor versions and board configurations, including 2016, 2017, and 2024.04 examples. Keep version-specific APIs, source paths, and behavior tied to the version under discussion; do not silently combine them into one generic implementation. The Docker guide describes building an external i.MX6ULL Linux 4.1.15 kernel tree; that kernel source and its toolchain inputs are not present in this repository.

## Build, test, and lint

There are no repository-level build, test, or lint scripts, and no single-test command. Most changes are Markdown documentation.

For the separate kernel workspace described in [`docker_builder_guide.md`](../002_Linux移植/docker/docker_builder_guide.md), build the image from the kernel workspace's Docker build context:

```sh
docker build -t imx6ull-kernel-builder:ubuntu18.04 .
```

After starting the container with the kernel workspace mounted, configure and build the kernel inside it:

```sh
source env_setup.sh
make imx_alientek_emmc_defconfig
make -j"$(nproc)"
```

Run the Docker build from the kernel workspace with its required Docker build context and toolchain files, not from this notes repository root. There is no automated test command for these notes; validate Markdown edits in context, including relative image and chapter links.

## Documentation conventions

- Write technical explanations in Chinese, using the existing textbook-like, declarative tone rather than conversational Q&A.
- Follow the chapter numbering already present in the target document (`# 1`, `## 1.1`, `### 1.1.1`); continue its sequence instead of restarting numbering mid-chapter.
- For driver/API explanations, introduce the concept, show relevant prototypes or code, explain parameters and return values where applicable, then describe call order, failure handling, cleanup, and kernel-version differences. The established driver-writing workflow is captured in [the repository's driver Markdown skill](../.claude/skills/drivers-md-format-skill/SKILL.md).
- Keep hardware/OS facts tied to the board, kernel, or U-Boot version being analyzed. When documenting source behavior, identify the corresponding source path/configuration and distinguish observed behavior from general device-model rules.
- Preserve relative Markdown links and image references; image files are organized alongside the notes (for example, `000_imx6ull相关/img/`). Check link targets relative to the Markdown file being edited.
- Treat commands in these notes as examples for their stated Linux, Docker, or embedded target environment; do not imply that they run from the Windows documentation repository root.
