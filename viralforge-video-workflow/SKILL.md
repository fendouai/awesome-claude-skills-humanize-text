---
name: viralforge-video-workflow
description: Inspect local short-video structure and export editable ViralForge project artifacts through a documented CLI and MCP workflow.
---

# ViralForge video workflow

Use for a user-owned local reference video when the user wants to inspect shots and pacing, plan a different product/script, or prepare variant scripts.

## Prerequisites

Install the Apache-2.0 ViralForge project from https://github.com/fendouai/ViralForge and follow its setup documentation. Local analysis needs FFmpeg, Python, numpy and OpenCV. Use the documented CLI entry point or MCP server. Do not invent an npm package.

## Steps

1. Confirm the input is a local file the user owns or may analyze. Do not download platform footage without authorization.
2. Run `node /path/to/ViralForge/cli/viralforge.mjs analyze ./reference.mp4 --out dna.json`.
3. Run the `report` subcommand on `dna.json` and explain computed structural findings. Distinguish computed analysis from curated semantic demo fixtures.
4. Through the documented MCP `get_case` and `build_project` tools, inspect a demo and export an editable project. Identify the selected demo rather than claiming arbitrary generated output.
5. Plan product/script substitutions and variant scripts. Keep reference footage separate from output assets.
6. Report files written, estimates and current limits. Model adapters and batch generation are not fully integrated; never present manually generated examples as automatic service output.

## Safety and verification

Use explicit output paths, avoid overwriting user files, and ask before destructive actions. Do not expose keys. Do not swap a real person's face. Keep AI labels on generated examples. Verify exported JSON and report subprocess errors instead of hiding them.

## Example

User: Analyze my local reference and plan a product variant.

Output: Local structural report, an explicitly identified editable demo project when requested, proposed substitutions and variant scripts, plus limitations and artifact paths.

Inspired by the fendouai/ViralForge Skill + CLI + MCP workflow; see https://github.com/fendouai/ViralForge/tree/main/skills/viralforge for the upstream skill. Prepared by its maintainer's assistant.
