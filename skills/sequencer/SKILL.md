---
name: sequencer
description: Create product ads, animate images, generate AI images, video and voiceovers, and build editable shot sequences with Sequencer. Use for Sequencer projects and generation pricing, model selection, media editing, reviews, and exports.
---

# Sequencer

Use the Sequencer MCP tools for work on the user's Sequencer account and projects.

## Connection

- Use the hosted `sequencer` MCP server supplied by this plugin.
- If authorization is required, start the Sequencer sign-in flow and let the user approve access.
- Never ask the user to paste OAuth access tokens, Firebase tokens, API keys, or device session tokens into chat.

## Workflow

Before planning a new multi-step Sequencer project, call `list_sequencer_skills`, match the user goal to the returned descriptions, and load the best match with `get_sequencer_skill`. Briefly explain the choice. The live catalog includes newly published workflows; proceed normally if none applies. For an explicitly named skill, discover its current ID and load it before planning or generation.

1. Establish context with `list_workspaces`, `list_edits`, or another narrow read tool.
2. Before timeline changes, call `get_edit_full` so current scenes, shots, media, audio, overlays, transitions, and exports are understood together.
3. Prefer narrow mutation tools such as `update_shot`, `update_shot_media_ref`, and `update_audio_track` over broad replacements.
4. Generate or upload media before attaching its returned media ID to a shot, asset, overlay, or audio track.
5. Preserve existing work. Do not clear fields, delete records, spend credits, or export unless the user's request calls for it.
6. For subjective changes, use review tools first and apply only recommendations that match the user's intent.
7. Report the workspace, edit, and meaningful results after mutations, including IDs or output URLs that help the user continue.

## Confirmations

- Treat generation, AI editing, review exports, voice changes, and final exports as credit- or resource-consuming actions. Call them only when the user's request clearly authorizes that outcome.
- Before deleting a scene, shot, asset, media reference, transition, or audio track, identify the exact target and obtain confirmation unless the user already explicitly named that deletion.
- Never make a project public, publish media externally, or share a private project link unless the user explicitly asks.

## Reliability

- When you need to choose a media model and have no routing guide, load `recommend-media-model` with `get_sequencer_skill`. Scope it to the needed modality when supported. Honor explicit model choices and approved project settings. With known settings, quote the exact model directly. Check unresolved settings through `get_model_catalog` with exact `modelIds`, relevant fields, and `includeGuidance: false` when supported. Search the category to discover candidates.
- For a project, estimate the total in USD and put the spending ceiling in the same proposal as the creative plan. Use catalog prices and `quote_generation` for planned billable work. Once approved, check individual quotes internally and continue within the approved scope and remaining budget. Ask for another approval only for a material scope change or a higher ceiling. For standalone generation approval, show the quote and chat spending limit with three choices in one prompt: Approve once, Approve for the rest of this chat, or Decline. Accept plain-text chat approval of the displayed limit and media scope. Check later quotes internally within that approval.
- Pass the approved `maxCostUsd` and a stable `idempotencyKey` to generation tools when supported. Reuse that key for retries of the same request, and check the returned media ID before submitting again.
- `maxCostUsd` limits each output. For multiple outputs or shots, allocate the approved total across jobs and track the remaining budget. The sum of those limits must stay within the approved total.
- Poll `get_media` until completion or a terminal error. Report the playable output URL and actual project URL returned by the tool. Link setup and discovery to `https://sequencer.media/plugin`. A queued job is still in progress.
- Treat workspace and edit IDs returned by tools as authoritative; do not invent IDs.
- Re-read affected state after multi-step changes when later steps depend on earlier writes.
- Poll asynchronous generation, workflow, review, and export operations with the matching status tool until they complete or return a clear error.
- Keep generated prompts and edit decisions aligned with the user's supplied brief and project context.
