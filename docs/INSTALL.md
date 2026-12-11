# Installing the TUGBOAT beta

TUGBOAT is a Claude Skill. You get your own copy as one ZIP file, `tugboat-beta-<your tester ID>-<date>-<build>.zip`, shared with you from Google Drive. Download it; it holds a single folder called `tugboat`. Keep the ZIP as it is: Claude.ai needs the folder inside it, not the loose files.

By installing TUGBOAT you agree to the TUGBOAT Beta Licence (the `LICENSE` file in the folder, which also names you as the licensed tester). In short: it is free, it is for your own use, please don't pass the files on, and the price is your feedback.

## Claude.ai (web and desktop app)

Works on Free, Pro, Max, Ultra, Team and Enterprise plans.

1. Turn on code execution. In **Settings > Capabilities**, switch on **Code execution and file creation** (called **Create and edit files** in the newer Settings layout). On Team plans this is on by default; on Enterprise plans an owner has to allow both code execution and Skills.
2. Click **Plugins** in the sidebar (or go to claude.ai/plugins), click **Add**, then **Upload plugin**, and choose the TUGBOAT ZIP. If your sidebar shows **Customize** instead of Plugins, go to **Customize > Skills**, click **+**, then **+ Create skill**, then **Upload a skill**.
3. Check that TUGBOAT is switched on in **Customize > Skills**.
4. Start a new chat and give it real business analysis work. Claude loads TUGBOAT when the work calls for it; you can also ask for it by name ("use TUGBOAT").

The skill stays private to your account. On Team and Enterprise plans, please don't share it with colleagues from there; ask them to join the beta instead.

## Claude Code

1. Unzip the file so the folder sits at `~/.claude/skills/tugboat/` (so the main file is `~/.claude/skills/tugboat/SKILL.md`). On Windows that is `%USERPROFILE%\.claude\skills\tugboat\`.
2. Start a new Claude Code session. Claude loads TUGBOAT when the work calls for it, or you can run it directly with `/tugboat`.

To use it in one project only, put the folder at `.claude/skills/tugboat/` inside that project instead.

If you have already turned TUGBOAT on in Claude.ai, it also loads in Claude Code when you sign in with the same account, so you don't need both. Type `/skills` in Claude Code to see which skills are loaded.

## Updating

When a new build arrives, remove the old one first. On Claude.ai, switch TUGBOAT off in **Customize > Skills**, click the **...** button next to the toggle and choose **Delete**, then upload the new ZIP. In Claude Code, delete the `tugboat` folder and unzip the new one in its place.

## Giving feedback

Send feedback to **tugboat.feedback@gmail.com**. The most useful feedback says:

- what you asked TUGBOAT to do, in a sentence or two
- what it did well, and where it got in your way
- anything it got wrong, missed, or made up
- whether you would have done better without it

Please leave out confidential client or employer information. Describe the situation in general terms instead. Your name won't be published or quoted without your permission.
