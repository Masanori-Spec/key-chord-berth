# KeyChordBerth

[配布ZIPをダウンロード](./KeyChordBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**A bounded, context-aware logical-key press conflict planner for Godot editor/game interfaces.**
By default, Godot's non-exact action matching can accept additional modifiers. A Ctrl+Shift+Z press can therefore match both relaxed Ctrl+Z and exact Ctrl+Shift+Z. KeyChordBerth chooses allowed key/modifier/exact-mode recipes with minimal weighted editing cost, keeping required inputs, denied inputs, context-reserved events and locks. Actions may share a key when the declared contexts never activate them together.

## Run
Python 3.10+ (standard library):
```sh
python3 keychord_berth.py examples/editor-kit.json plan.json
python3 project_export.py examples/editor-kit.json plan.json my-project
```
Open my-project/project.godot in Godot 4.8 and run F5. Select a context, press logical A–Z or 0–9 with modifiers, and inspect matching actions. It is a diagnostic preview, not a dispatcher. Original diagnostic scene export: add --phase before and use a different new destination. After export refuses HOLD, stale/altered plans and existing destination. Context and exact mode are in routing.json; **copying only InputMap settings without the router does not preserve exact-match behavior.** The template uses InputEvent.is_action_pressed(action, false, exact), not global Input state polling. Use the exact flag in any production router and ensure the declared active context actually gates dispatch.

Read the JSON baseline matches/conflicts/reserved, baseline_unary, filtered domains and selected choices. READY = no multiple actions or reserved-event activations in declared contexts and required/denied rules satisfied. HOLD = no complete assignment, reason given. Conflict counts are context+event combinations, not unique physical keys or action pairs. Cost is an arbitrary priority unit. Malformed input exits 2.

## Input and limitations
- 1–14 action names beginning kb_; each has 1–8 choices (first is old, cost 0; other choices positive cost), locked flag, must and deny lists of explicit logical pressed events. Cartesian choices ≤1,000,000 before pruning. 1–20 named contexts with active action names and reserved logical events. All actions active in at least one context. Reserved events are user-specified design constraints, not operating system shortcut claims.
- Logical ASCII uppercase A–Z or digits 0–9. Modifier bits Shift=1, Alt=2, Ctrl=4, Meta=8; combinations sum. exact=true requires precisely that mask; false requires specified bits and allows extra modifiers. Device/physical key, layout differences, IME, gamepad, mouse, OS interception, modifier-only keys, key rollover/ghosting, simultaneous key sequences and press/release stateful actions not modeled. Press-only non-echo routing. Release and repeat explicitly ignored; they do not certify InputMap release behavior. Godot built-in actions and third-party consumers are outside the kb_ route.
- Objective: cost, changed action count, lex choice indices in input order. Exact within this bounded discrete model; caller must accurately list co-active contexts. Plan does not change an existing project, OS keyboard settings, or user data.

## Synthetic cases and evidence
- editor-kit: 12 multi-action context-events→0, reserved 1→0, four edits cost 9. Switch Undo/Brush/Reset to exact; move Save As from Ctrl+Shift+S to Ctrl+Shift+P so required Ctrl+Alt+S continues to activate Save. Search and Frame can reuse F only in disjoint contexts.
- relaxed-save: relax the Ctrl+Alt+S requirement and reservation, cost 4 / three edits.
- undo-locked, reserved-hold, overlay-hold: impossible. Diagnostic before project only.
- examples/native contains seven actual Godot projects and native reports. KeyChordBerth-overview.pdf summarizes results.
- bash tests/verify_release.sh NEW_TEMP_DIRECTORY replays with installed Godot 4.8 and ReportLab. Native audit uses same scene startup/route as F5 but synthesized InputEventKey rather than physical keyboard. No screenshot/physical input claims.

MIT. All data and projects synthesized. See METHODS.md and VERIFICATION.md.
