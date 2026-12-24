# StarCut · Plan a vertical video from the words you actually say

**English** · [简体中文](README.zh-CN.md) · [Download v0.1.0-rc.2](https://github.com/haoxiaolong1102/starcut-video-editor/releases/tag/v0.1.0-rc.2) · [Heliu](https://heliuai.com/en?utm_source=github&utm_medium=readme&utm_campaign=starcut)

StarCut is an open-source editing skill for agents such as Codex and WorkBuddy. Give it a final script, a voice or talking-head recording, and any screen captures you have. Review the spoken edit and a shot-by-shot plan before spending time on a full 9:16 render.

**Try it on a product demo.** Imagine the presenter says “Click Export, then choose MP4.” A good cut shows the exact menu while the word “Export” is heard. If the recording skips the menu, the editor should flag the missing shot. That decision is what StarCut puts in the shot plan, called a **SHOTBOOK**.

| Line in your script | Editing decision | What to check |
| --- | --- | --- |
| “Here’s what took me an hour.” | Keep the presenter on screen. | Leave enough room for the first breath. |
| “Now I click Export.” | Cut to the recording and focus on the actual control. | Can a phone viewer read the button? |
| “Here’s the result.” | Show the output file or mark the shot as missing. | Does the footage support the claim? |

## Pick your setup

- **Codex or another local agent** · [Portable Skill ZIP](https://github.com/haoxiaolong1102/starcut-video-editor/releases/download/v0.1.0-rc.2/starcut-video-editor.zip) · [Installation guide](INSTALL.md)
- **WorkBuddy** · [Manual ZIP](https://github.com/haoxiaolong1102/starcut-video-editor/releases/download/v0.1.0-rc.2/starcut-video-editor-workbuddy-manual.zip) · [WorkBuddy guide](adapters/workbuddy/INSTALL.md)
- **No Skill importer** · [Setup](adapters/generic-agent/INSTALL_GUIDE.md) · [Master prompt](adapters/generic-agent/MASTER_PROMPT.md) · [Workflow](adapters/generic-agent/WORKFLOW.md)

This is a **release candidate**. The agent needs access to files and local commands. The bundle contains instructions, schemas, templates, checks and adapter contracts. Install Python 3 for the scripts and FFmpeg with FFprobe for media processing. Transcription, renderers, face models and other providers are separate. Read [what ships](BUNDLE_MANIFEST.md) and [security notes](SECURITY.md) before installing.

## First project with Codex

Unzip the portable package and enter the folder containing `SKILL.md` and `scripts/`. Point `PROJECT` at an existing video project folder. Start with a short, non-sensitive clip.

```sh
PROJECT="/path/to/your/video-project"
python3 scripts/install_starcut.py --agent codex --scope project --project "$PROJECT"
python3 scripts/starcut_doctor.py --project-root "$PROJECT"
python3 scripts/detect_adapters.py --project-root "$PROJECT"
```

For user-wide WorkBuddy installation from the portable bundle, use `python3 scripts/install_starcut.py --agent workbuddy --scope user` instead of the Codex installation command. To upgrade, review the existing installation first. The installer refuses to overwrite it unless you request a timestamped backup with `--backup-existing`.

Reload your agent, open your project and adapt this example to your file names.

> Use `$starcut-video-editor` with script.md, RAW/voice.mov and RAW/demo.mp4. Mark repeats and pauses, keep a word timeline and draft a SHOTBOOK. Flag missing screen captures. Show me the proposed speech edit and shot plan before rendering. Leave RAW untouched and use no music.

Review the timing and evidence, then choose a configured renderer. Check caption fit on a phone, listen for cut-off words and inspect the final export. See the [sample shot plan](assets/templates/SHOTBOOK.md), [QA checklist](assets/templates/QA_REPORT.md) and [Skill rules](SKILL.md).

## Editing choices and limits

- Talking heads, narrated vlogs, explainers, software demos, picturebook and collage sequences can each use different framing. Prefer real footage and screenshots to invented illustrations. Keep motion only where it helps the viewer follow the point.
- The release checks pauses and repeated speech, checks caption layout, and requires render receipts for eligible Remotion shots. Verify the renderer, provider access and licensing in your own environment. [Adapter notes](references/adapters.md)
- Keep originals read-only and write edits separately. Optional smoothing targets skin only. Music defaults to `NO_MUSIC`. Uploading media or publishing requires explicit permission.
- [MIT license](LICENSE) · [License audit](LICENSE_AUDIT.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Release notes](CHANGELOG.md)

## Need a second pair of eyes?

[Heliu](https://heliuai.com/en?utm_source=github&utm_medium=readme&utm_campaign=starcut) brings AI creators and their tools together. [Find editing software](https://heliuai.com/en/toolkit?utm_source=github&utm_medium=readme&utm_campaign=starcut) or [ask another creator](https://heliuai.com/en/community?utm_source=github&utm_medium=readme&utm_campaign=starcut) which shot makes your demo easier to follow. Share only footage you have permission to publish. GitHub downloads work without a Heliu account.
