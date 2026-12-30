# Story to Images: an Antigravity skill for Google Flow

Type a story idea. The skill asks a few quick questions, then gives you a hook, a short script, a shot plan and image prompts that keep your character looking the same in every scene.

Antigravity writes the prompts. You paste them into Google Flow.

## Install

1. Click **Code → Download ZIP** on this page and extract it.
2. Open the extracted folder in **Antigravity**. It must be the folder that contains `.agents`.
3. Start a new chat.

`.agents` may be hidden in your file manager. That is normal.

**To use it in another project:** copy the `.agents` folder into that project.

## Use

```
/story-to-images a student loses his water bottle on exam day
```

Answer the questions, or type `go` to use the recommended options.

## Make it in Google Flow

1. **Character first.** Paste the reference prompt and make the image. Retry until you like it.
2. **Scene images.** Attach the character image, then paste each scene prompt.
3. **Animate.** Use each scene image as a start frame and paste its motion line. Set 360p, 8 seconds, 1 output.
4. **Join.** Put the clips in order in Scenebuilder and download.

## Save your credits

As of December 2026, a free Flow account gets 50 credits a day. Check the cost Flow shows before you click Generate.

| Step | Credits |
|---|---|
| Images | 0 (daily limit applies) |
| 3 scenes × 8 seconds at 360p | about 24 |
| Left for retries | about 26 |

## Keep your character consistent

- Attach the same character image to every scene.
- Do not edit the character description between prompts.
- Give the character one memorable detail, like a yellow raincoat.
- Use one action per scene.
- If a result is bad, change one thing, not everything.

## Skill not loading?

Open [SKILL.md](.agents/skills/story-to-images/SKILL.md), copy all of it, paste it into [Gemini](https://gemini.google.com) and add your story idea at the end.

## Credits

Made by [Aadhil Nandan](https://github.com/AadhilNandan) for the Build with AI workshop at Jyothi Engineering College.

Hook ideas inspired by [youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) (MIT).
