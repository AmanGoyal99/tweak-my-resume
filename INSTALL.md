# Install guide

Five minutes. No coding required.

## Step 1 — Download the file

Open [`dist/tweak-my-resume.skill`](dist/tweak-my-resume.skill) and click download.

Your browser may warn you because `.skill` is an unfamiliar extension. Keep the file. Do not rename it or unzip it.

## Step 2 — Turn on code execution

This is the step people miss, and skipping it means the skill uploads fine and then never runs, with no error explaining why.

In Claude, open **Settings**, then **Capabilities**, and switch on **Code execution and file creation**.

## Step 3 — Upload the skill

Open **Customize**, then **Skills**. Add a skill and select the file you downloaded.

Check the toggle beside it is on.

## Step 4 — Use it

Start a new chat, attach your resume, and paste one job posting.

```
Here's my resume and the role I'm applying for: [paste the job link]

Tailor it, and tell me what you couldn't fix.
```

You will get a diagnosis first, then rewritten bullets with the originals beside them, then the gaps that tailoring cannot close.

## Get more out of it

**One posting at a time.** A resume tailored to a whole industry is just a resume. Give it one specific role and it has something to aim at.

**Read the diagnosis before the rewrites.** If it tells you the problem is which roles you are choosing rather than how your bullets are worded, that is the useful output, however unwelcome. Rewriting will not fix it.

**Check every original against its rewrite.** You have to defend each line in an interview. If a rewrite says something you would not say out loud, push back and it will revert that bullet.

**Say if you are changing function or industry.** It handles pivots differently, and the standard approach makes those worse.

## If it does not fire

Check the toggle beside the skill in Customize > Skills.

Check code execution is on in Settings > Capabilities. This is the cause about nine times out of ten.

Ask directly if it still sits idle: "Use the tweak-my-resume skill on this."

## Using Claude Code

Copy the `tweak-my-resume/` folder into `~/.claude/skills/`, then run `/tweak-my-resume`.

Custom skills do not sync between claude.ai and Claude Code, so install it separately in each place you want it.
