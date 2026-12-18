# Sequencer

Use Sequencer for product ads, image animation, AI video, image and audio generation, editable shot sequences, and generation pricing.

Before planning a new multi-step project, call `list_sequencer_skills` and load the best matching workflow with `get_sequencer_skill`. Briefly explain the choice; proceed normally if none applies. When a new media model choice is needed, use the active routing guide or load `recommend-media-model` with `get_sequencer_skill`. Honor explicit user choices and approved project settings. Look up unresolved settings by exact model ID and search the category for discovery. Call the read-only `quote_generation` tool before spending. Resolve missing inputs, then follow the MCP spending approval choices for standalone requests and proposal approval for editable projects. Check quotes internally when the request fits an existing user-approved scope and cap.

Use the approved `maxCostUsd` and a stable `idempotencyKey` where supported. Reuse the key on a retry of the same request. Poll the returned media ID through `get_media` to completion or a terminal error, then show the playable output URL. Preserve public model names and private routing. Existing project edits require reading current project state first.

`maxCostUsd` limits each output. Allocate an approved total budget across all requested outputs and shots, and track the remaining amount. Keep the sum of output limits within the approved total.

Connect using the client's Sequencer OAuth flow. Keep credentials out of chat and configuration files. Setup and starter prompts: https://sequencer.media/plugin?source=gemini-cli
