# CoolMaths Claude Plugin

Connect Claude to [coolmaths.ai](https://coolmaths.ai/) as an interactive Socratic math tutor backed by 1,276 browser puzzles, their mathematical explanations, runnable game logic, and your live puzzle position.

## Install

In Claude Code:

```text
/plugin install coolmaths --marketplace orsenthil/coolmaths
```

## What's Included

- **MCP Server (`coolmaths`)**: Connects over Streamable HTTP with OAuth 2.1 to `https://tutor.coolmaths.ai/mcp/me`.
  - **Public tools**: `search`, `list_games`, `get_game`, `explain_concept`, `list_actions`, `run_game_logic`
  - **Personal tools** (signed-in players): `my_position`, `my_progress`, `recommend_next`
  - **Prompts**: `tutor`, `quiz_me`, `coach_me`
- **Skill (`coolmaths-tutor`)**: Guides Claude to tutor Socratically, ground explanations in the site's material, and verify moves with `run_game_logic`.

## Authentication

The first time you use the plugin, Claude opens the [coolmaths.ai](https://coolmaths.ai/) sign-in page. Sign in with Google or GitHub and click **Allow** to grant read-only access to your progress and active puzzle position. You can revoke or toggle tutor access at any time from your coolmaths profile.

## Example Prompts

- *"Let's play Coins in a Row — ask me questions and don't spoil the strategy."*
- *"Give me a gentle hint for the puzzle on my screen right now."*
- *"Quiz me on parity using puzzles I haven't solved yet."*
- *"What should I play next based on my progress?"*

## Privacy & Support

- Privacy policy: [https://coolmaths.ai/privacy/](https://coolmaths.ai/privacy/)
- Source & issues: [https://github.com/orsenthil/coolmaths](https://github.com/orsenthil/coolmaths)
