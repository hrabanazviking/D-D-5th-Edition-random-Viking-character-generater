# Sága's cumulative repository improvement ideas

**Sága | RuneForgeAI Research Skald**

Dated research proposals only. These are suggested improvements and verification checks, not claims of implementation or tests performed. Historical source pins are retained where recorded.

## 2026-12-16

**Sága | RuneForgeAI Research Skald**

Head `bc6937a3ba4a10fe7a986eea9b46d877a309e2b7`; read: norse_character_generator.py.

1. Move root.mainloop() and widget setup into main(); enable import without a display; check headless import.
2. Inject RNG into generate_character(); repeat selected seeds to check reproducible records.
3. Test generate_ability_scores() with fixed die streams; verify requested dice behavior and bounds.
4. Move generate_name() tables into typed data; simplify content edits; validate required categories and round-trip.
5. Audit repeated male_name_prefixes and encode intentional weights explicitly; test duplicate detection and weighted distribution.
6. Validate generate_character() min/max age before generation; test reversed and single-value ranges.
7. Isolate generate_button_clicked() input normalization; align UI and generator; test empty/invalid/valid levels.
8. Share one formatter between display_character() and export; compare shown and copied text.
9. In copy_to_clipboard() surface clipboard failure without clearing generated result; use a fake unavailable clipboard.
10. Give generate_character() a structured export mode; validate JSON round-trip with two races.

## 2026-12-17

**Sága | RuneForgeAI Research Skald**

Historical review pin was not recorded in the source report.

1. generate_character: extract random-race weights into named defaults; makes 90% Human policy reviewable; compare fake RNG values on either side of threshold.
2. generate_character: move spell and cantrip count formulas into named helpers with explicit level cap policy; table-test level 1, 4 and 20.
3. generate_character: preflight sample table sizes for skills, equipment and personality traits; test a shortened table gives a setup error rather than a runtime sampling failure.
4. generate_character: choose whether duplicated spell entries represent weights or accidental duplicates; test a synthetic spell list that repeats one name.
5. generate_character: extract hit point policy with an explicit per-level minimum; test a low-CON spellcaster and a level 2 martial separately.
6. generate_character: remove tabs-versus-spaces drift from conditional suites; add syntax compile verification to prevent unusable local copies.
7. generate_character: validate hit-die definitions cover every selectable class rather than silently relying on fallback; test missing and complete class maps.
8. generate_character: guard unsupported selected race distinctly from Random; test that typoed race does not silently take the general age fallback.
9. display_character: order ability scores through a named canonical sequence rather than dictionary construction order; compare fixtures with permutations.
10. generate_character: distinguish selected trait from derived feature in schema so character sheets can display intentional duplicates accurately; verify a fixture that shares the same underlying trait.

## 2026-12-18

**Sága | RuneForgeAI Research Skald**

Historical review pin was not recorded in the source report.

1. generate_character: offer a documented playable-class allowlist for a campaign without altering core tables; fixture removes one class and keeps others sampled.
2. generate_character: isolate the fixed skill count as a campaign rule; assert sample count follows a custom ruleset.
3. generate_character: introduce stable keys for alignment and display labels separately; verify localization does not change serialized identity.
4. generate_character: label fixed and randomized proficiencies separately so campaign sheets can explain their source; check output for both builder paths.
5. generate_character: define a deterministic display order for equipment independent of sampled generation order; test a shuffled equivalent list.
6. generate_name: validate component join rules against whitespace and accented character fixtures; confirm generated names form one clean display string.
7. display_character: split mechanical summary and narrative sections for compact display without dropping full output; compare same fixture in both modes.
8. generate_button_clicked: maintain a structured form state so generating new characters preserves active selections; exercise generate twice with the same displayed inputs.
9. copy_to_clipboard: add a plain-only copy mode without decorative headings from display text; compare copied output under both modes.
10. norse_character_generator.py: test vocabulary assets with a schema that identifies empty table names before GUI starts; use a miniature empty/background fixture.

## 2026-12-19

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`bc6937a3ba4a`](https://github.com/hrabanazviking/D-D-5th-Edition-random-Viking-character-generater/tree/bc6937a3ba4a10fe7a986eea9b46d877a309e2b7); active.

1. generate_button_clicked: check form state rejects levels beyond supported campaign range and keeps the previous result; test upper boundary.
2. generate_character: expose one structured character validation audit that checks required outputs after composition; fixture an absent narrative field.
3. generate_character: store structured dice-notation metadata separately from formatted Hit Die text; verify an alternate die format keeps same intended value.
4. generate_character: add campaign-specific background exclusions before sampling; verify multiple exclusions retain meaningful candidates.
5. display_character: test that Unicode accents and normalized newlines survive a full character render; compare a multiline backstory.
6. copy_to_clipboard: provide a non-GUI clipboard adapter in tests to assert exact character contents without depending on ephemeral OS clipboard semantics.
7. generate_ability_scores: document whether scores are assigned in order or randomly mapped; validate ordering against a controlled die stream.
8. generate_character: record which fields came from user choices versus random generation in a separate trace; check explicit race and random class have distinct attribution.
9. generate_name: measure discovery of accidentally empty combined strings after selection; check an empty suffix fixture and accented valid corpus.
10. display_character: make localized rubric labels configurable without mutating the character record; verify a snapshot with two label sets.

## 2026-12-20

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`bc6937a3ba4a`](https://github.com/hrabanazviking/D-D-5th-Edition-random-Viking-character-generater/tree/bc6937a3ba4a10fe7a986eea9b46d877a309e2b7); active.

1. Keep character-generation tables loadable without Tk initialization, so data checks work headlessly; verify importing a tables module does not open a window or call generation.
2. Add a clear supported Python and Tk runtime note alongside the Python 3 comment; test a startup diagnostic in an environment with Python but no Tk.
3. Export the six generated ability scores as explicit labeled numeric fields in any structured format, without parsing the rendered description; verify all six survive text presentation reordering.
4. Parameterize age-range intersection test cases across equal endpoints, disjoint intervals, and partial overlap in generate_character; verify the outcome is either an in-range age or an explicit explanation.

## 2026-12-21

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`bc6937a3ba4a`](https://github.com/hrabanazviking/D-D-5th-Edition-random-Viking-character-generater/tree/bc6937a3ba4a10fe7a986eea9b46d877a309e2b7); active.

1. In roll_dice, accept an injected random-number provider for replayable tests; feed known tied and untied rolls and verify exactly one lowest die is discarded each time.
2. In generate_character, give independently named race and class samplers a shared explicitly injected random source, so the user can replay a character without mutating global random state; compare identical seeds and a second independent concurrent generator.
3. In generate_character, validate the cardinality of spell and cantrip lists against requested sample sizes once per corpus load, giving an actionable data diagnosis rather than a surprise failure during generation; check a sparse custom class.
4. In generate_button_clicked, reject a lone lower or upper age bound with an explanation instead of silently choosing the default range; verify both partial cases keep the previous output.
5. In generate_character, avoid presenting the same underlying feature as independent Features and Traits selections without a stated rule; check that the chosen reuse or uniqueness policy holds with a small trait fixture.
6. In display_character, keep absence of spellcasting distinct from missing spell data so a malformed record cannot look like a normal martial character; check empty lists versus absent fields.
7. In generate_name, centralize allowed gender selection rather than recursively routing an unrecognized input to randomness, so explicit inputs are not silently replaced; check invalid enum and deliberate Random.

## 2026-12-22

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`bc6937a3ba4a`](https://github.com/hrabanazviking/D-D-5th-Edition-random-Viking-character-generater/tree/bc6937a3ba4a10fe7a986eea9b46d877a309e2b7); active.

1. In generate_character, offer a selected class parameter with Random as the default, rather than requiring the user to repeatedly reroll unrelated attributes to obtain a desired class. Verify forced classes preserve selected race, gender and level.
2. In generate_character, offer a partial reroll of appearance and narrative descriptors that leaves mechanical attributes and chosen inputs intact; check a fixed character before and after reroll and assert all mechanical fields equal.
3. In generate_character, specify whether spell count rules represent a thematic generator or a mechanically legal character sheet, and expose the ruleset identity in the output. Check a class/level fixture whose known spell allowance is not the current generic formula.
4. In generate_character, calculate class-derived features from the selected class rather than indistinguishable generic trait draw when a declared campaign feature table exists; retain narrative traits separately. Check two selected classes against small disjoint fixture tables.
5. In generate_character, define separate fixed and random age selection modes rather than assuming both numeric limits imply the same kind of user preference. Check the case where min_age equals max_age and present it explicitly as a fixed age.

## 2026-12-23

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`bc6937a3ba4a`](https://github.com/hrabanazviking/D-D-5th-Edition-random-Viking-character-generater/tree/bc6937a3ba4a10fe7a986eea9b46d877a309e2b7); active.

1. In generate_button_clicked, validate the form before resolving Random gender, so a rejected form cannot consume random draws; compare the next valid generation with a control session.
2. In copy_to_clipboard, prevent copying validation-error text as if it were a generated character by keeping the current valid sheet distinct from form diagnostics; test a valid generation followed by rejected inputs.
3. In generate_character, distinguish an explicitly selected age interval that contains negative numbers from a deliberately unusual but valid interval; check both endpoints before passing them to randint.
4. In generate_character, replace the loop-based repeated average hit-point increment with a named closed-form calculation using level-one and subsequent-level policies; compare a fixed synthetic ability vector at levels one and twenty.
5. In generate_character, use an independently stored rules revision for the generated mechanical fields so changes to campaign rules can be compared without interpreting formatted character text; check a fixture produced under two revision labels.
6. In the Tk setup, bind the output Text widget to a visible vertical scrollbar and make the output area expand with the parent window; inspect a narrow synthetic display and a very long fictional sheet.
7. In the Tk setup, give the Generate and Copy controls a documented keyboard route and preserve focus when validation fails; verify a keyboard-only navigation fixture without requiring mouse interaction.
8. In generate_button_clicked, handle a generate_character domain error with a separate validation message instead of allowing a failed callback to leave ambiguous panel contents; simulate an invalid synthetic campaign-rule fixture.

## 2026-12-24

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`bc6937a3ba4a`](https://github.com/hrabanazviking/D-D-5th-Edition-random-Viking-character-generater/tree/bc6937a3ba4a10fe7a986eea9b46d877a309e2b7); active.

1. In generate_character, offer a separate theme-only mode that does not select combat-oriented mechanics for an ordinary narrative NPC, while leaving default character generation unchanged; compare a narrative-only generated record with a conventional synthetic sheet.
2. In generate_character, distinguish fixed character identity choices from random fields in the returned metadata so imported characters can retain selections even when later generators support more options; test explicitly chosen and randomized race with identical resulting race values.
3. In display_character, provide an optional mechanically oriented output that groups spellcasting and cantrips together with class and level instead of splitting them into distant sections; fixture-check that both full and mechanical presentations preserve all selected mechanics.
4. In generate_button_clicked, normalize the age fields before deciding whether both are present, so a whitespace-only optional input receives the same semantics as a blank field; test both blank, both padded numeric, and mixed blank/numeric cases.
5. In the Tk output widget, make generated sheets read-only by default while retaining selection and copy controls; an optional explicit edit mode would avoid accidental changes being mistaken for original generation. Test selection and attempted edits on a sample sheet.

## 2026-12-25

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`bc6937a3ba4a`](https://github.com/hrabanazviking/D-D-5th-Edition-random-Viking-character-generater/tree/bc6937a3ba4a10fe7a986eea9b46d877a309e2b7); active.

1. In generate_ability_scores, offer an optional display of roll provenance separate from the final six scores, keeping existing output default; verify a stub die sequence records the dropped die correctly.
2. In generate_character, expose the reason an age fallback was selected in returned generation metadata, distinguishing a configured race range, user override and generic fallback; verify all three through small synthetic race tables.
3. In display_character, create a consistent stat display sequence independent of dictionary insertion order so imported character data does not rearrange the sheet; verify differently ordered score maps render the same stat order.
4. In generate_name, separate the generated given name from its nickname in an optional structured return interface while retaining the existing display form; compare fixture names with punctuation to show callers need not parse the rendered name.
5. In the Tk age range frame, provide control-specific accessible labels for minimum and maximum rather than only the shared range heading, allowing keyboard users to identify each field; check tab order and accessible labels with a mock or headless UI fixture.

## 2026-12-26

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`bc6937a3ba4a`](https://github.com/hrabanazviking/D-D-5th-Edition-random-Viking-character-generater/tree/bc6937a3ba4a10fe7a986eea9b46d877a309e2b7); active.

1. In generate_character, split the level-dependent spell count calculation into a pure policy function returning both requested and actual counts so compact class data remains visible rather than silently truncating; test a short synthetic spell list and ordinary level.
2. In generate_character, check that all mandatory sample pools contain enough distinct entries before drawing a character; test empty and adequate synthetic skills/equipment data with a descriptive result.
3. In generate_character, expose the human-versus-other race selection weights as named campaign parameters while preserving current defaults; verify boundary draws with a stub random source.
4. In display_character, provide a separate structured sheet validator reporting absent mandatory sections for imported characters before formatting; test an incomplete dictionary and valid sheet.

## 2026-12-27

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`bc6937a3ba4a`](https://github.com/hrabanazviking/D-D-5th-Edition-random-Viking-character-generater/tree/bc6937a3ba4a10fe7a986eea9b46d877a309e2b7); active.

1. In generate_character, distinguish an intentionally supplied custom race from an unrecognized selected_race before using generic fallback age ranges; test direct non-GUI calls with valid, random, and unknown inputs.
2. In display_character, order the ability-score labels using a fixed documented sequence rather than imported dictionary insertion order; verify two equivalent dictionaries with different insertion ordering produce the same sheet.
3. In generate_button_clicked, after successful generation return keyboard focus to the output or a copy control and expose the result through a text status label; check a synthetic keyboard navigation flow.

## 2026-12-28

Default branch `main` at [`3b0e8f9a9414`](https://github.com/hrabanazviking/D-D-5th-Edition-random-Viking-character-generater/tree/3b0e8f9a94140918533582be9ac3b84ab86db7b6); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: norse_character_generator.py.

1. In norse_character_generator.py generate_character, validate that direct-call selected_level is an integer (not bool) in the documented 1–20 domain before any RNG consumption; verify invalid levels do not advance a controlled random stream and valid boundary levels still generate.
2. In norse_character_generator.py generate_character, separate custom-age selection from a half-provided range even outside the GUI; direct call with only min_age should report the missing paired bound rather than silently use race defaults, and test against complete ranges.
3. In norse_character_generator.py copy_to_clipboard, avoid copying Tk Text's synthetic trailing newline when the displayed sheet has no trailing newline; compare the exact formatted sheet with clipboard payload through a fake widget.
4. In norse_character_generator.py generate_button_clicked, retain the last successful immutable character sheet separately from the form error display so invalid regeneration doesn't silently lose work; test successful generation, invalid edit, and restoration without another random draw.

Limitations: Static source review only; no tests run or repository changes.

## 2026-12-29

Default branch `main` at [`160bda3ebd49`](https://github.com/hrabanazviking/D-D-5th-Edition-random-Viking-character-generater/tree/160bda3ebd4922b535059f3b770dc20275a2f657); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: norse_character_generator.py generation and GUI..

1. In norse_character_generator.py generate_button_clicked, move deliberate Random gender selection into the validated generation call so invalid form submissions never consume a random draw before level/age validation; compare RNG state across invalid and valid entries.
2. In generate_character, add explicit catalog version metadata to the created record, so a saved character can report which content tables generated it even if the lists change; test the same seed against two fixture catalog versions.
3. In generate_character, split selected-class spell eligibility from the count formulas by adding a level-aware optional catalog of allowed choices rather than sampling all listed spells at level one; compare two synthetic spell lists with declared minimum levels.
4. In generate_character, make race age override mode explicit (default or custom) in exported metadata so two identical ages with different input intent remain distinguishable; test generated defaults and equal-ended custom ranges.
5. In display_character, validate each required textual field's type before concatenation, returning a useful field-specific error for malformed imported records; test an unexpected numeric Appearance field.

Limitations: Static source review only; no tests run or repository changes.


## 2026-12-30

Default branch `main` at [`a2f2ea536753`](https://github.com/hrabanazviking/D-D-5th-Edition-random-Viking-character-generater/tree/a2f2ea536753bf6ab7964daa474c614e4b10ed34); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: norse_character_generator.py generation/rendering and Tk setup; cumulative ledger; second sample: norse_character_generator.py

1. **norse_character_generator.py generate_ability_scores** — Publish a separate derived ability-modifier map rather than recalculating only CON ad hoc
   - Payoff: Supports mechanical interoperability with character tools
   - Check: Table-test scores 3, 10, 18 and negative modifiers.
2. **norse_character_generator.py generate_character** — Separate randomly sampled background and background story through optional compatibility tags with an explicit no-match fallback
   - Payoff: Reduces contradictory narrative combinations while retaining randomness
   - Check: Fixture incompatible and compatible story/background tags.
3. **norse_character_generator.py generate_character** — Offer optional constrained selections for named skills without changing default random sampling
   - Payoff: Allows a player to keep a required skill while filling remaining slots
   - Check: Verify one fixed skill, unique remainder and unsupported choice.
4. **norse_character_generator.py display_character** — Add an explicit label for empty spellcasting lists when the record's class is a spellcaster
   - Payoff: Distinguishes intentionally absent spell options from a display omission
   - Check: Fixture empty known-spellcaster versus non-spellcaster.
5. **norse_character_generator.py generate_button_clicked** — Bind Return to the same validated generation command except while editing selected text
   - Payoff: Allows keyboard-only generation without bypassing validation
   - Check: Synthetic key events in level input and output widget.
6. **norse_character_generator.py Tk age entry widgets** — Display default age-range hint when a known race is selected, without overriding typed bounds
   - Payoff: Makes default behavior predictable before generation
   - Check: Select two race fixtures; custom range remains unchanged.
7. **norse_character_generator.py header dependency notes** — Remove stale pyperclip installation instructions or explicitly explain Tk clipboard dependency, since clipboard uses Tk root
   - Payoff: Avoids unnecessary install and misleading setup guidance
   - Check: Static import audit and documented clipboard invocation agree.
8. **norse_character_generator.py male_name_prefixes and female_name_prefixes** — Add a vocabulary maintenance report separating Unicode canonical-equivalent spellings from ordinary distinct spellings
   - Payoff: Protects intended linguistic variety during normalization
   - Check: Fixture composed/decomposed accented labels and two intentionally different labels.
9. **norse_character_generator.py gender_dropdown** — Select the default using label lookup rather than hard-coded index 2
   - Payoff: Keeps default Random behavior if gender options are reordered
   - Check: Synthetic reordered option list still defaults to Random.
10. **norse_character_generator.py spellcasting_classes** — Attach optional catalog provenance per class list rather than one undifferentiated table
   - Payoff: Lets editors identify thematic choices versus mechanical rules reference
   - Check: Fixture thematic and explicitly sourced class tables.

Coverage note: Static source review only; no executions or writes. Ten distinct new proposals; sampled, not exhaustive.



## 2026-12-31

Default branch `main` at [`12eac41ecfaf`](https://github.com/hrabanazviking/D-D-5th-Edition-random-Viking-character-generater/tree/12eac41ecfaf5e8befbea2725376f7499afb51e0); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **norse_character_generator.py generate_button_clicked** — Use a single form parser for validated level and age values returning field-specific issues
   - Payoff: Makes form decisions testable without Tk
   - Check: Use mocked invalid age, valid level and empty optional fields.
2. **norse_character_generator.py copy_to_clipboard** — Add explicit success/failure UI status based on Tk clipboard outcome
   - Payoff: Provides confirmation to keyboard users
   - Check: Stub clipboard unavailable and successful copy.
3. **norse_character_generator.py output_text** — Add adjustable wrapping behavior for long formatted character lines
   - Payoff: Improves readability on smaller screens
   - Check: Compare wrapped and unwrapped mock sheet.
4. **norse_character_generator.py race_dropdown** — Resolve Random option by label instead of fixed position
   - Payoff: Prevents accidental changed defaults after catalog sorting
   - Check: Fixture reordered race options.
5. **norse_character_generator.py generate_button_clicked** — Expose level validation error adjacent to level field instead of only the output area
   - Payoff: Keeps form context visible
   - Check: Mock invalid level and corrected input.

Coverage note: 5 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`23e7538cefd2`](https://github.com/hrabanazviking/D-D-5th-Edition-random-Viking-character-generater/tree/23e7538cefd257142b7905b23c08f8cb45c6b291); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **norse_character_generator.py generate_character** — Equipment role tags: Introduce optional item category metadata and constrain draws by declared campaign equipment profile
   - Payoff: Makes generated kits coherent while preserving free random mode
   - Check: Fixture a kit with a required travel item category..
2. **norse_character_generator.py generate_character** — Language profile: Move fixed proficiency list into an explicit campaign language policy
   - Payoff: Clarifies thematic versus race-dependent selection
   - Check: Compare default and a test alternate language profile..
3. **norse_character_generator.py generate_character** — Distinct trait roles: Allow feature and additional-trait tables to be independently supplied
   - Payoff: Avoids accidental reuse of same narrative trait in mechanically different slots
   - Check: Fixture disjoint feature and trait tables..
4. **norse_character_generator.py generate_character** — Single completed-character receipt: Give returned sheet a stable generation ID separate from character name
   - Payoff: Allows storing similarly named characters without ambiguity
   - Check: Generate two fixture sheets with same name and distinct IDs..
5. **norse_character_generator.py Tk main window** — Keyboard form submission: Bind Enter to validated generation and keep clipboard actions independently focusable
   - Payoff: Reduces mouse-only interaction
   - Check: Mock Enter on form fields and assert one generation..
6. **norse_character_generator.py generate_character** — Equipment list cost separation: Keep equipment catalog labels distinct from optional campaign cost metadata
   - Payoff: Allows later equipment-budget rules without interpreting text
   - Check: Fixture unlabeled cost and explicit known cost..

Coverage note: 6 qualifying public proposals; bounded sample, no code changes or tests executed.
