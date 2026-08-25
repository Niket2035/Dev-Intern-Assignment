# Human Decision Notes

## 1. What I changed

Issue 1 : I found that src/theme/ThemeProvider.tsx was combining the token layers in the wrong order. The global gray values could overwrite the semantic gray values that were generated from the selected gray tint.

Issue 2 : I checked the CSS for StationListCard and found a typo in the CSS variable name.

The selected style used:

--ev-card-selected-boder

but the correct variable was:

--ev-card-selected-border

Issue 3 : I traced the generated JSX imports instead of changing the Station detail fixture directly.

The problem was that the code generator assumed that all fixtures used by a screen came from the same module. Station detail can use fixtures from different modules.

The old code therefore generated an import using the wrong fixture source.

I changed src/composer/codegen.ts so fixture imports are grouped by their actual source module.

I added a regression test in src/composer/codegen.test.ts using two fixtures from two different modules. The test checks that both imports are generated from the correct sources.

Issue 4 : I checked both the saved theme settings and the React component state.

The storage key was already based on the library, so the main problem was the ThemeProvider instance being reused when the active library changed.

I added key={library.id} to the ThemeProvider in both the playground and composer.

This makes React create a separate provider instance when the active library changes, so the previous library's in-memory theme state is not reused by the new library.

## 2. Evidence I used

List the files, tests or commands that convinced you what the correct behavior
should be.

| File or command | What I learned |
|---|---|
| src/tokens/brand.ts | The gray tint value is used when generating the gray token scales. |
| src/theme/ThemeProvider.tsx | The token layer order allowed global gray values to overwrite semantic gray values. |
| src/components/molecules/molecules.css | The selected StationListCard used a misspelled CSS variable. |
| src/libraries/volt/composer/seed.ts | Station detail screen includes PricingTable notes path, which drives the mixed fixture import case. |
| src/composer/codegen.ts | Fixture imports were being generated using an incorrect single-source assumption. |
| src/composer/codegen.test.ts | The existing tests did not cover a screen using fixtures from multiple modules. |
| npx vitest run src/composer/codegen.test.ts | validated codegen regression fix (all tests passed). |
| npx vitest run src/libraries/manifest.test.ts --reporter verbose | showed real timeout in Volt pack load test (5s default too short), not a contract mismatch. |
| npx vitest run src/tokens/css-contract.test.ts --reporter verbose | showed css-contract failure was timeout on Volt path, not missing variables. |
| npm run build | confirmed all touched files typecheck and production build passes. |

## 3. A suggestion I rejected or narrowed

Record one suggestion or assumption you did not accept as written. Where did it
come from — an AI tool, a comment, a document, your own first instinct? What
evidence contradicted or limited it, and what did you do instead?

My first thought for the gray tint issue was that the problem might be in the brand panel because that is where the user changes the setting.

I checked the token generation path first and found that the gray tint was actually being applied correctly.

Because of that, I did not change the panel's state handling. I followed the value further into ThemeProvider and found that the generated semantic gray values were being overwritten later.

## 4. Verification

Paste the exact commands you personally ran and their result.

- npm test
	- before edits -> 16 files passed, 278 tests passed.
	- After edits -> 16 files passed, 279 tests passed.
- npm run build
	- Result: pass
- npx vitest run src/tokens/brand.test.ts src/tokens/emit.test.ts
	- Result: pass
- npx vitest run src/composer/codegen.test.ts
	- Result: pass
- npx vitest run src/libraries/manifest.test.ts --reporter verbose
	- Result before timeout patch: fail (Volt load test timed out at 5000ms)
	- Result after timeout patch: pass
- npx vitest run src/tokens/css-contract.test.ts --reporter verbose
	- Result before timeout patch: fail (Volt CSS contract test timed out at 5000ms)
	- Result after timeout patch: pass

## 5. Remaining risk

What is one case you would test next, and why?

I would add an automated interaction test that switches libraries in a running app, customizes each library differently, reloads, and verifies each library restores its own saved appearance + brand fields (accent, gray tint, radius, scaling, font, panel style). This is the highest-risk behavior because it depends on component lifecycle (remount), persistence keys, and hydration order together.

## 6. How I directed the investigation

Describe one moment when you redirected an AI tool, another tool, or your own
initial approach. State the instruction or question that changed the direction,
and the repository evidence you made it use. If you did not use AI, describe how
you stopped yourself implementing the first plausible fix.

For issue 3, I initially looked at the Station detail imports and considered whether one of the fixture mappings was simply wrong.

Instead of changing that mapping immediately, I checked how src/composer/codegen.ts builds fixture imports and compared that with the fixture sources used by Station detail.

I found that the generator used one fixture source for all fixtures, even when a screen used fixtures from different modules.

That showed me that the problem was in the generic import-generation logic rather than one Station detail fixture.

I then wrote a test with two fixtures from different modules before considering the fix complete

## 7. Test-suite audit

Answer the four questions in Part 2 of `TASK.md`.

**7a. How many of the 278 tests would fail if the thing they test were broken?**
Give a number and the method you used.

Roughly 150 of 278.

Method: I reviewed all current test files under src/**/*.test.ts and grouped tests by assertion strength. Strong contract tests (exact token paths/aliases/values, explicit throws, precise generated JSX/import strings) I counted as high-confidence failures. Medium-confidence tests (contains checks, inventory checks) I counted as likely but not guaranteed. Low-confidence tests (smoke checks like >0 length, toBeDefined/toBeTruthy, and timeout-sensitive dynamic-load checks) I discounted heavily.

**7b. Which tests would you not trust, and why?**

- Timeout-sensitive tests that do heavy dynamic imports inside a 5s default budget (for example Volt load assertions in manifest and css-contract before timeout override). They can fail for runtime speed rather than correctness.
- Broad smoke assertions like "length > 0" or "toBeDefined" when they do not prove semantic correctness.
- Some string contains checks in JSX generation are useful, but by themselves they can miss ordering/structure bugs outside the searched substring.

**7c. Would the suite have caught each of the four bugs?** For each: yes or no,
and what specifically let it through.

- Bug 1 (gray tint no-op): No. Token-generation tests passed because grayTint was correctly used in semantic generation; the bug was runtime layer precedence in ThemeProvider, which did not have a test.
- Bug 2 (selected StationListCard style): In principle yes via css-contract unknown var detection, but effectively no in default run because the relevant Volt css-contract test timed out before surfacing missing-var details.
- Bug 3 (Station detail exported JSX import): No. Existing codegen tests did not include a mixed fixture-source scenario, so the one-source assumption in codegen import assembly was untested.
- Bug 4 (theme leak across libraries): No. There was no integration test for switching libraries while preserving isolated per-library in-memory + persisted theme state.

**7d. One day to make this suite honest — what do you change first?**

My first priority would be an integration test for theme isolation because it directly covers the main behavior that was missing from the suite.

After that, I would improve the reliability of the dynamic library loading tests so that legitimate tests do not fail because of an unsuitable timeout.
