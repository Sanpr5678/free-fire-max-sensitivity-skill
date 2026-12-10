# Research notes (snapshot: 10 Dec 2026)

Confidence labels: **High** = official page or several independent sources agree. **Medium** = a few third-party sources agree. **Low** = SEO blogs, user-submitted lists, single source. Re-verify anything time-sensitive with a fresh search; this file will go stale.

## Contents
1. Game version and patch timeline
2. Slider range history (0-100 to 0-200) and its conflicts
3. In-game tools that matter
4. What each slider is believed to do
5. Recoil vs sensitivity
6. DPI / "smallest width"
7. Pro players
8. Example device: vivo Y51 Pro 5G
9. Known unknowns
10. Sources seen

## 1. Game version and patch timeline
- Free Fire MAX 2.133.1 is the build tied to OB55, released 16 Sep 2026 (High: store listings and several news/guide sites agree).
- OB56 was scheduled for 16 Dec 2026 by trackers and an in-game notice about the Advanced Room Card (Medium; official patch notes not yet released at snapshot time).
- OB52 released 14 Jan 2026 (High). OB53 8 Apr 2026, OB54 24 Jun 2026 (Medium, tracker).
- Third-party sites claim OB54/OB55 changed aim assist or "touch drag response" and that old drags fall short. These claims are Low confidence; treat them as a reason to re-test after a patch, not as facts about the formula.
- OB55 weapon changes reported: new M7, Skorp, RPK, Hawk and balance tweaks (Medium). Garena announced no universal sensitivity preset (Medium).

## 2. Slider range: 0-100 vs 0-200
- Classic guides (2017-2023 era and many up to 2024) use 0-100. Default values commonly cited then: General 65, Red Dot 85, 2X 75, 4X 65, Sniper 50, Free Look 65 (Low-Medium, one aggregator).
- Several sources say Garena raised the cap to 200 in the **April 2024** patch (OB44) and that Feb 2025 settings revamp moved Sensitivity under the In-Match tab and added +/-1 buttons (Medium: multiple independent guides citing patch notes).
- Other sites place the change in April 2025 (OB50) or June 2026 (OB54). These dates conflict, so the exact date is unresolved (Low). What matters: current clients commonly show 0-200, but ALWAYS check the user's own slider maximum.
- Never double old 0-100 values. Guides warn the feel and granularity changed.
- Reported but unverified: some guides say Free Fire India may use a different scale. Not relevant unless the user plays that app.

## 3. In-game tools that matter (Medium)
- Sensitivity is under Settings > In-Match > Sensitivity (post Feb 2025 layout).
- Small +/- buttons beside each slider move the value by exactly 1; dragging by hand often lands 3-4 points off.
- Training Ground Target Range has its own sensitivity panel (since OB50), so values can be tweaked without leaving the range.
- OB52 added an experimental frame-rate boost option; turn it off if the phone heats up (Medium).
- Quick Weapon Switch is widely cited as important for drag headshots (Medium).

## 4. What each slider is believed to do (community knowledge, Medium-Low)
- General: camera/turn speed with no scope. One source says it is the only slider used for no-scope one-taps and drags (Low; verify in the Target Range).
- Red Dot: aiming speed when using the red dot / close ADS.
- 2X / 4X / Sniper(AWM): aiming speed with that scope.
- Free Look: camera speed on the free-look button; does not meaningfully affect headshot execution.
- General principle repeated across sources: lower the value as zoom increases.
- To verify on a given client: test no-scope ADS in the Target Range and see which slider changes the feel.

## 5. Recoil vs sensitivity
- Recoil is the weapon's pattern. Sensitivity changes how much the screen moves per unit of finger movement, so it changes how large a counter-drag must be, not whether recoil exists.
- Lowering sensitivity to "fix recoil" often just makes the drag fall short (body hits). Fix recoil with short bursts, small counter-drag, and crosshair placement.
- Reported by third parties (Low): crouching before firing reduces bloom in OB55. Treat as an experiment, not a rule.

## 6. DPI / Smallest width (Low)
- There is no DPI slider in the game. "DPI" = Android Developer Options > Smallest width (dp), a display-scaling setting.
- Guides disagree on effect; one cautious guide says it can change how a swipe feels, does not create headshots, and affects the whole UI; recommends recording the original and changing by 10-20.
- Another says to leave system DPI alone and only tune in-game sensitivity. Both agree: no official Garena support. Optional, last.

## 7. Pro players
- Pro/creator settings are inconsistent across sources and mix 0-100 and 0-200. Example: one Brazilian outlet lists a top Brazilian player's settings on a 0-100 scale (General 93, Red Dot/2X/4X 100, AWM 77, Free Look 50), while user-submitted lists give 180-200 values under the same name. Do not present any as "the" pro setting.
- Raistar is a popular Indian creator per one outlet; his numbers online are unverified third-party lists.
- Useful pattern across both Brazil and Indian guides: high General and Red Dot, lower scopes, lowest for sniper, short fast drag, tune per device.

## 8. Example device: vivo Y51 Pro 5G (verified at snapshot)
- 6.75-inch LCD, 720x1570, up to 120 Hz, works only in apps/games that support 120 Hz (High: vivo store/spec sites).
- MediaTek Dimensity 7360 Turbo, 8 GB RAM, 7200 mAh, 44 W wired (High).
- Touch sampling rate not published in sources found (unknown; do not guess).
- Whether Free Fire MAX offers 90/120 FPS on it must be checked in the game's own graphics menu.

## 9. Known unknowns
- Exact per-slider formulas and acceleration curves.
- Real effect of OB-patch "aim assist" changes.
- Touch sampling rate of many mid-range phones.
- Whether older 2017-2023 sensitivity change history can be reconstructed; no reliable detailed record was found, so do not invent one.

## 10. Sources seen (for re-checking)
- vivo India product pages; 91mobiles; Beebom Gadgets (device specs)
- Free Fire Mania (version/patch trackers, 0-200 sensitivity guides, Brazil ranges, DPI guides)
- APKCombo / APKPure listings (build 2.133.1)
- talkesport.com (Feb 2025 settings revamp, +/-1 buttons, Target Range panel)
- sensicalibrator.com, sportsadda.asia, itechguides, techyorker (0-200 cap / April 2024 claims)
- Sportskeeda (classic 0-100 guides, default values, one-tap/drag technique, HUD)
- techtudo.com.br (Brazil 2025 sensitivity examples)
- theclick.gg, gurugamer, freefiremania (DPI / smallest width)
- BlueStacks (OB52/OB55 update coverage)
