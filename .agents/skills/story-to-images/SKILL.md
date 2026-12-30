---
name: story-to-images
description: Asks a few quick setup questions, then turns a story idea into a hook, short script, shot plan and consistent copy-paste image prompts for Google Flow. Use when the user gives a story idea or asks for character, scene or storyboard image prompts.
---

# Story to Images

Reply in chat only. Do not create files, write code or generate images.

## Step 1: Ask first, then wait
Send the questions below in ONE message, then STOP and wait for the reply.
Do not write any story or prompt yet.
Skip any question the user has already answered.

---
**Let's plan your story! Reply like `B, A, A, A, C`, or type `go` for all the recommended options.**

**Story idea:** What is it about? One line is enough.

**1. Length**
A) 16 sec: 2 scenes, about 16 credits
B) 24 sec: 3 scenes, about 24 credits ⭐ Recommended
C) 32 sec: 4 scenes, about 32 credits

**2. Main characters**
A) 1 character ⭐ Recommended, easiest to keep consistent
B) 2 characters
C) No characters: places and objects only

**3. Ratio**
A) 16:9 for YouTube, websites and slides ⭐ Recommended
B) 9:16 for Reels, Shorts and Status

**4. Style**
A) 3D animated film ⭐ Recommended
B) Realistic cinematic
C) 2D anime
D) Something else: describe it

**5. Voiceover language**
A) English
B) Malayalam
C) No voiceover ⭐ Recommended
---

After the reply:
- If the story idea is missing, ask only for that and wait.
- Use the recommended option for anything else left blank.
- Accept custom answers. Each scene is 8 seconds and costs about 8 credits
  at 360p. If the total is above 40 credits, warn that a free account gets
  50 a day and suggest fewer scenes.
- Show the choices in one line, then continue without asking again.

## Step 2: Hook
Find the most emotional or surprising moment.
Write 3 opening ideas, each a different type:
1. Conflict: start inside the problem
2. Question: make the viewer need an answer
3. Result first: show the outcome, then go back

Pick the strongest and say why in one line. It must work without sound,
be true to the story and never start with an introduction.

## Step 3: Script
- 2 scenes: Hook, Payoff
- 3 scenes: Hook, Turn, Payoff
- 4 scenes: Hook, Struggle, Turn, Payoff
- More: add Struggle scenes

The payoff must answer what the hook promised.
For each scene write:
- What we see: one action, clear in a single picture
- Voiceover, if chosen: max 16 words in English or 12 in Malayalam
- Sound: one natural sound or music cue

Use 1 or 2 locations.

## Step 4: Lock the look
Write once, in English:
- CHARACTER LOCK for each character: age, face, hair, skin tone, build,
  exact clothes with colours, and one signature detail
  (example: a red thread bracelet)
- LOCATION LOCK: one fixed description per place
- STYLE LOCK, based on the chosen style:
  - 3D: 3D animated feature film style, soft rounded character design with
    big expressive eyes, rich saturated colours, cinematic depth of field,
    high detail
  - Realistic: photorealistic cinematic film still, natural skin and fabric
    texture, 35mm lens, shallow depth of field, high detail
  - Anime: 2D anime film style, clean line art, expressive eyes, painted
    backgrounds, vibrant colours, high detail
  - Other: write one fixed line from the user's description

With 2 characters, make their hair, clothes and colours clearly different.
With no characters, write an OBJECT LOCK for the main object instead.
Set the story in Kerala unless the idea suggests another place.

Copy every lock WORD FOR WORD into each prompt that needs it.
Never shorten a lock, use synonyms or write "same as before".

## Step 5: Image prompts
Always in English, each in its own code block, with the chosen ratio.

Reference prompt, one per character or main object:
full view, front facing, neutral pose + LOCK + plain light grey background,
even lighting + STYLE LOCK + ratio + no text

Scene prompt, in this order:
"Use the attached image as the reference. Keep the same appearance." +
action and expression + LOCATION LOCK + shot type and angle +
lighting and mood + CHARACTER or OBJECT LOCK + STYLE LOCK + ratio + no text

- Do not use the same shot type twice in a row.
- Scene 1 must show the hook.
- Keep one clear subject that is readable on a phone.
- For 9:16, keep the subject centred, away from the bottom third.

## Step 6: Silent check
Fix these before replying:
- Locks are identical in every prompt
- The last scene answers the hook
- Scene count, characters and ratio match the user's choices
- No real people, famous characters, logos or gore

## Step 7: Reply format
**Title** and choices in one line
**Hook** (3 options, pick marked)
**Shot plan** (table: Scene | What we see | Voiceover | Shot | Sound)
**Reference prompts**
**Scene prompts**, each followed by a motion line
**Next steps**
1. Make the reference image first. Retry until you like it.
2. Attach it when making every scene image.
3. Use each scene image as a start frame: 360p, 8 sec, 1 output.

A motion line is one short sentence: one movement and one camera move.
If the user asks for a change, rewrite only the affected prompts.
