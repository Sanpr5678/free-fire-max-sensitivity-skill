# ff-sensitivity-tuner

An AI skill (Claude-style `SKILL.md`) that coaches Free Fire / Free Fire MAX players to find sensitivity settings that suit their own phone and hand, using verified facts, a sensible baseline and a measured tuning loop instead of copy-pasted presets.

## What it does
- Verifies game version, slider range (0-100 vs 0-200) and phone specs before recommending anything.
- Builds a starting baseline from community ranges and device traits (refresh rate, RAM, screen size).
- Diagnoses problems (body hits only, overshoot, recoil, scope mismatch) and fixes one variable at a time.
- Supports Brazil-style ("subir capa") setups without pretending any pro's numbers are official.
- Gives Training Ground / Target Range drills and a log template.

## What it will not do
- Promise zero recoil or a guaranteed headshot percentage.
- Present unverified pro-player numbers as real.
- Help with hacks, mods, macros or auto-headshot tools.

## Structure
```
ff-sensitivity-tuner/
  SKILL.md                      main instructions and workflow
  references/
    research-notes.md           verified facts, conflicts, sources (snapshot Dec 2026)
    tuning-protocol.md          test drill, bracketing, recoil drill, log template
    brazil-style.md             vocabulary and ranges for Brazil-style setups
```

## Install
Place the `ff-sensitivity-tuner` folder where your assistant loads skills (for Claude: upload the folder or the packaged `.skill` file under Settings > Capabilities > Skills, or place it in the skills directory for Claude Code).

## Maintenance
`references/research-notes.md` is a dated snapshot. Re-verify version, slider range and patch behaviour after each Free Fire OB update.

## Disclaimer
Community sources, third-party sites and user-submitted lists are of mixed quality. Results vary by device and player. Not affiliated with Garena.
