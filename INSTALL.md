# How to add the skill

A skill is a folder with one file in it, `SKILL.md`. Once it's added, Claude follows those instructions any time you ask for it.

The skill folder is `skill/dm-voice-script/`.

Menu names change from time to time. If a name below doesn't match what you see, look for the word **Skills** in settings.

## Claude.ai (the website or the desktop app)

1. Zip the `dm-voice-script` folder, so you have `dm-voice-script.zip` with `SKILL.md` inside the folder.
2. Open Claude and go to **Settings**.
3. Open **Capabilities** and find **Skills**. If skills need code execution turned on, turn it on there.
4. Choose **Upload skill** and pick `dm-voice-script.zip`.
5. Make sure the skill is switched on.
6. Start a new chat and say: "Use the dm-voice-script skill."

## Claude Cowork

1. Zip the `dm-voice-script` folder the same way.
2. In the Claude desktop app, open **Settings**, then **Capabilities**, then **Skills**.
3. Upload `dm-voice-script.zip` and switch it on.
4. Start a new Cowork task and say: "Use the dm-voice-script skill. Save the finished script as a file."

## Claude Code

Skills live in a `skills` folder. Copy this one in.

For every project on your computer:

```
mkdir -p ~/.claude/skills
cp -R skill/dm-voice-script ~/.claude/skills/
```

For one project only, run this from that project's folder:

```
mkdir -p .claude/skills
cp -R /path/to/this/download/skill/dm-voice-script .claude/skills/
```

Then start Claude Code and type `/dm-voice-script`, or just say "use the dm-voice-script skill."

## ChatGPT or any other AI

Open `skill/dm-voice-script/SKILL.md`. Copy everything below the block at the top. Paste it as your first message, then paste your sample messages.

## Check it worked

Ask: "What does the dm-voice-script skill do?" Claude should describe writing a comment-to-DM script in your voice. If it doesn't know the skill, it isn't switched on yet.
