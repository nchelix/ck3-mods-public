# Changelog — Allied AI War Fix

## [1.0.2] — 2026-12-03

### Changed
- Rebuilt for **CK3 1.21.1**. The game changed one value in `00_war_values.txt`: the AI's bonus for
  Haesteinn invading Mercia (`viking_conquest_ai_score_value`, `d_hereford` `multiply` 100 -> 1.1, the patch
  note "AI Haesteinn no longer always invades Mercia"). The 1.0.1 copy would have kept the old value.
  The fix itself (the same two `is_ai = yes` conditions) is unchanged.

## [1.0.1] — 2026-11-17

### Changed
- Rebuilt for **CK3 1.21** from the game's own `00_war_values.txt`. The 1.20 copy would have undone
  1.21's war-value changes and used the province `monthly_income` trigger, which 1.21 renamed.
  The fix itself (the same two `is_ai = yes` conditions) is unchanged.
- `supported_version` is now 1.21.*.

## [1.0] — 2026-10-14

### Added
- When the AI weighs an offensive war, only its **AI** allies count towards its side's strength
  (`root_military_strength_higher_than_military_target_value`); players are never assumed to join.
- Built from CK3 1.20's own `00_war_values.txt` by `tools/build_allied_ai_war_fix.py`, with only those two
  conditions added, so nothing 1.20 added is lost. A fresh build of the idea behind Allied AI Offensive War
  Fix (Workshop 3260179649, CK3 1.12), whose file predates 1.20.
