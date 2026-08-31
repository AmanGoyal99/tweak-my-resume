# tweak-my-resume

A Claude Skill that tailors your resume to a specific job description without turning it into fiction.

Paste your resume and one posting. Get rewritten bullets, the original beside each one, and an honest list of what tailoring could not fix.

## The idea

A tailored resume sits between two failures, and most advice only warns about one.

Tailor too far and it reads as written for one posting. The scope is inflated, the vocabulary is borrowed, and you cannot talk for ninety seconds about your own bullet in the interview. That resume gets callbacks and loses in the room.

Tailor too little and it describes real work in the language of your last job. A recruiter scanning for six seconds against the posting they wrote sees nothing they recognise. That resume never gets read.

The job is the mix. Change the words, never the work.

## How it decides

Two tests on every rewritten line, pulling in opposite directions.

**The old manager test.** Would the person who managed that work recognise the bullet? If "contributed" became "led", it fails.

**The recruiter test.** Would the person who wrote the posting see their own language in it? If not, real experience is sitting there invisible.

A bullet passing both is correctly tailored. The skill tells you which test failed and why, rather than just saying it went too far.

## The second balance

Your resume argues for a job. Weighted entirely toward what you have done, it argues for the job you already had. Weighted toward what you want next with no evidence underneath, it reads as a cover letter.

This gets solved structurally. Direction lives at the top: the summary, the ordering of roles, which bullets lead. Evidence lives in the body as unchanged real work. Direction earns the read. Evidence survives the interview. They stop fighting once they occupy different parts of the page.

## What it does

1. Diagnoses which gap you actually have, because tailoring only fixes one of four. Vocabulary gaps it closes completely. Evidence, direction and targeting gaps it cannot touch, and it says so before you spend a week rewriting.
2. Separates required from preferred in the posting, so you stop disqualifying yourself against a wishlist.
3. Rewrites bullets in the posting's vocabulary with your facts intact.
4. Runs a drift check for scope creep, number inflation, invented specificity, keyword stuffing, and vocabulary you would not say out loud.
5. Returns every original beside its rewrite, so you can defend each line.
6. Names the gaps tailoring could not close, with one action for the week.

There is a separate mode for career changers, where the balance is hardest and the usual advice does the most damage.

## What it will not do

If you did not do it, it does not go on the resume. No inflated numbers, no upgrading contribution to ownership, no tools you touched once.

When a required experience is genuinely missing, it gives you three real options instead of one invented line: surface adjacent work you undersold, name a project that would create the evidence, or point at the role where your experience is the strong case.

## Install

Full walkthrough in [INSTALL.md](INSTALL.md). The short version:

1. Download [`dist/tweak-my-resume.skill`](dist/tweak-my-resume.skill).
2. In Claude, open Settings > Capabilities and turn on **Code execution and file creation**. The skill will not run without it.
3. Open Customize > Skills and upload the file.
4. Start a chat, attach your resume, paste a job link.

Skills are available on Free, Pro, Max, Team and Enterprise plans, so a paid subscription is not required.

Using Claude Code? Copy the `tweak-my-resume/` folder into `~/.claude/skills/`.

## Related

[get-me-hiring-manager](https://github.com/amangoyal99/get-me-hiring-manager) finds the hiring manager behind a role and writes the DM and the email. Tailoring gets you read. Outreach gets you in the room.

## Author

Aman Goyal. Agentic AI PM. I write about AI and job search for international students in tech.

[linkedin.com/in/amangoyal99](https://www.linkedin.com/in/amangoyal99)

## Licence

MIT. See [LICENSE](LICENSE).
