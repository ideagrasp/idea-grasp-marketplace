---
name: idea-grasp
description: "Route mixed, ambiguous, cross-modal, or workspace-management requests through Idea Grasp. Use when the user asks to use Idea Grasp generally, needs several media types, or asks about account balance and past charges, saved assets, brand themes, the curated examples catalog, or onboarding; prefer a focused skill for one clear outcome."
---

# Idea Grasp

Idea Grasp creates and edits images, video, speech, music, and sound effects. It provides written instructions for each outcome, called workflows, and two tools to discover and load them.

## Making something

Load the instructions before anything else. Please do this every time, even for a small or familiar request, because tool settings and limits are easy to get wrong from memory:

1. Call Idea Grasp's `find_workflows` tool with the user's goal (`outcome_goal`), output media (`outcome_media`), and languages (`output_languages`). It returns the likely matches first alongside a complete directory of available workflows.
2. Call `get_workflow` with the workflow name that fits to load Idea Grasp's recommended steps, model choices, settings, and checks.

Two habits while you work:

- Before you first use a model, inspect its parameters with `get_model_params`.
- Include the optional `skills_used` list on Idea Grasp tool calls using the names returned by `get_workflow`. Never include private data or local paths.

A request spanning multiple media types uses one workflow per part. Each focused skill maps directly to a workflow:

| Skill | Workflow |
| --- | --- |
| `idea-grasp-generate-image` | `image` |
| `idea-grasp-generate-video` | `video-clip` |
| `idea-grasp-generate-voiceover` | `voiceover` |
| `idea-grasp-clone-voice` | `voice-clone` |
| `idea-grasp-generate-music` | `music` |
| `idea-grasp-generate-sound-effects` | `sound-effects` |
| `idea-grasp-create-reels` | `highlight-clips` |
| `idea-grasp-captions` | `captions` |
| `idea-grasp-edit-media` | `edit-video` |
| `idea-grasp-swap-characters` | `video-swap` |
| `idea-grasp-motion-transfer` | `motion-transfer` |
| `idea-grasp-restyle-video` | `restyle-video` |
| `idea-grasp-dub-video` | `dub-video` |
| `idea-grasp-product-photoshoot` | `product-photoshoot` |
| `idea-grasp-product-video` | `product-video` |
| `idea-grasp-static-ads` | `static-ads` |
| `idea-grasp-create-ugc-ad` | `ugc-ad` |
| `idea-grasp-ad-variations` | `ad-variations` |
| `idea-grasp-thumbnail` | `thumbnail` |
| `idea-grasp-create-character` | `character` |
| `idea-grasp-create-avatar` | `avatar` |
| `idea-grasp-plan-video` | `plan-video` |
| `idea-grasp-build-film` | `film` |
| `idea-grasp-create-3d-model` | `3d-model` |
| `idea-grasp-render-html` | `motion-graphics` |
| `idea-grasp-brand-kit` | `brand-kit` |
| `idea-grasp-budget-projects` | `budget-projects` |
| `idea-grasp-setup` | `getting-started` |
| `idea-grasp-submit-feedback` | `submit-feedback` |

## Account and workspace

- Balance, plan, and usage history: `manage_account`.
- Saved media: `search_assets`. Saved Characters: `list_characters`.
- Brand themes: `list_themes` and `get_theme`; setting one up is the `brand-kit` workflow.
- Examples to start from: `search_examples`.
- First run or tour: the `getting-started` workflow.

If `find_workflows` or `get_workflow` is not available, work directly with the Idea Grasp tools and `get_model_params`.

**Not connected yet?** If no Idea Grasp tools (such as `list_models` or `generate_image`) are available, the plugin is installed but not connected. Ask the user to connect the Idea Grasp MCP server at `https://app.ideagrasp.io/mcp` and sign in before retrying.
