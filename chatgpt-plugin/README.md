# CoolMaths ChatGPT / OpenAI Plugin

Connect ChatGPT and Codex to [coolmaths.ai](https://coolmaths.ai/) as an interactive Socratic math tutor backed by 1,276 browser puzzles, their mathematical explanations, runnable game logic, and your live puzzle position.

## What's Included

- **MCP Server (`coolmaths`)**: Connects over Streamable HTTP with OAuth 2.1 to `https://tutor.coolmaths.ai/mcp/me`.
  - **Public tools**: `search`, `list_games`, `get_game`, `explain_concept`, `list_actions`, `run_game_logic`
  - **Personal tools** (signed-in players): `my_position`, `my_progress`, `recommend_next`
  - **Prompts**: `tutor`, `quiz_me`, `coach_me`
- **Skill (`coolmaths-tutor`)**: Guides the assistant to tutor Socratically, ground explanations in the site's material, and verify moves with `run_game_logic`.

## Packaging for the OpenAI Plugin Directory

Zip the contents of this directory so `plugin.json` and `mcp.json` sit at the root of the archive:

```sh
cd chatgpt-plugin && zip -r ../coolmaths-chatgpt-plugin.zip plugin.json mcp.json assets/ skills/ README.md CHANGELOG.md
```

Upload the ZIP in the OpenAI Platform **Plugins** dashboard (`Create plugin` / `Upload new or existing plugin`).

## Authentication

The first time a learner uses the plugin, ChatGPT opens the [coolmaths.ai](https://coolmaths.ai/) sign-in page. Signing in with Google or GitHub and clicking **Allow** grants read-only access to their progress and active puzzle position. Access can be toggled off at any time from their coolmaths profile.

## Privacy & Support

- Privacy policy: [https://coolmaths.ai/privacy/](https://coolmaths.ai/privacy/)
- Source & issues: [https://github.com/orsenthil/coolmaths](https://github.com/orsenthil/coolmaths)
