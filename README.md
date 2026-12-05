# Agent Helpers

Reusable skills for software projects.

| Skill | Use it for |
| --- | --- |
| [Product demo video](skills/product-demo-video/SKILL.md) | Software product films, live walkthroughs, launch demos, and hackathon videos. |

## Reuse in Codex

Clone this repository once and link the skill into your user skills directory. This makes it available across your local projects.

```sh
mkdir -p "$HOME/src" "$HOME/.agents/skills"
git clone https://github.com/sasivarnan/agent-helpers.git "$HOME/src/agent-helpers"
ln -s "$HOME/src/agent-helpers/skills/product-demo-video" "$HOME/.agents/skills/product-demo-video"
```

In a project, invoke `$product-demo-video` and describe the audience, app, and video destination. Pull updates in the shared checkout to update the linked skill. To share a project-specific copy with teammates, place the entire skill directory under that project's `.agents/skills/`.

For a video you want to continue in another thread, keep a copy of the [video brief](skills/product-demo-video/references/video-brief.md) with the project and reference it alongside the skill.
