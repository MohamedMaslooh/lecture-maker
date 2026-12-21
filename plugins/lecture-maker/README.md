# Lecture Maker

Lecture Maker is an open-source plugin for Claude, made by **Dr. Mohamed Maslooh** (محمد مصلوح), a medical intern at Kasr Al-Ainy, Cairo University, who teaches doctors how AI works in his lecture series AI Rounds. More about him: [maslooh.com](https://maslooh.com).

It makes a lecture or presentation **with** you. You talk about your topic; it asks what it needs, each question with a suggested answer, and agrees the outline with you. Then it checks every fact against a source it opened, builds the slides, has a fresh reviewer go over them, and gives you **one HTML file** that works offline in any browser, animated one click at a time, with a slide navigator.

## Start a lecture

Open a new chat and just talk, for example:

> Make me a lecture on how to present a paper at journal club, about twenty minutes, next Wednesday. I want them to leave knowing what to look for first.

Nothing is built until you say **"go"**.

## What it runs, fetches and sends

- **Runs:** Python scripts that are inside this plugin, to start a lecture folder, build the HTML file, check it, put the pictures inside it, count the tokens used, and take screenshots of the slides. Screenshots need Playwright, and the plugin does not install it for you.
- **Reads, only if you ask what a lecture cost:** the Claude Code session files in the project folder you point it to, on your own computer, to add up token counts. Nothing from them is sent anywhere.
- **Agents:** where Claude supports it, it uses several agents to research, build and review. A full lecture uses a good share of a plan's weekly usage.
- **Fetches:** the web pages it opens to check your facts, and pictures you approved from a list it shows you first.
- **Update check:** only when you say "update the skill", it reads `https://maslooh.com/skills/lecture-maker/version.txt` and tells you if there is a newer version. It never installs or replaces anything by itself.
- **Sends:** the plugin has no server of its own, no tracking and no account, and does not send your lecture to its author. If you ask for a generated picture, that goes through an image tool you already have.

## Install in Claude Code

```
/plugin install lecture-maker --marketplace MohamedMaslooh/lecture-maker
```

## Good to know

- Read the sources line on each slide before you present. The plugin says when it could not check something.
- Never upload patient details, names or faces to any AI tool.

## Licence

MIT. Includes the animated-html-deck engine (MIT) and the fonts Space Grotesk, Inter and IBM Plex Mono (SIL Open Font License).
