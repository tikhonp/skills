---
name: solve-browser-test
description: Solve and save answers in the user's currently open browser test or quiz, including coding questions. Use when asked to work through an open assessment, not to test a website or run a repository's test suite. Leave final submission to the user unless explicitly requested.
---

# Solve a browser test

Work through the open test, save answers, and verify the state the page reports. A saved answer is not proof of correctness. Passing sample checks is not proof that hidden tests pass.

## Access the current test

Use the available shared browser when it can access the user's test. Follow the environment's browser instructions. In T3 Code, start with `preview_status` and reuse the relevant tab. Use `preview_open` only if no tab can be automated. Prefer snapshot locators to coordinates and inspect the page again after navigation or a layout change.

If the user explicitly requests their existing Safari session, use AppleScript only when that access is available and permitted by the environment. Confirm the target window and tab before reading or changing the page. Do not assume the frontmost tab is the test. If Safari automation or JavaScript access is blocked, report the specific limitation. Do not change browser security settings to enable it. Switch browser methods only when the environment permits it and the alternate method can reach the intended session.

If several open tests fit the request, ask which one to use before editing. Reuse the current attempt. Do not restart it or create another attempt merely to simplify automation. If no permitted browser method can reach it, explain what access is missing and stop browser actions.

## Inspect and answer

Read the test instructions and inspect its question navigation, timer, answer controls, save behavior, and submission controls. Identify whether a button saves one answer, grades one question, or ends the whole attempt. Do not infer its effect from its label alone when the surrounding page leaves it unclear.

Keep a short record of each question's identifier, answer, save status, available check result, and unresolved uncertainty. Inspect each full prompt, its choices, and any diagrams, code, or attached material before answering. Scroll or expand content when needed. Do not infer missing text from a partial view.

Solve each question using its stated assumptions. Match the required answer format and distinguish single-choice from multiple-choice questions. Preserve existing answers until you have inspected them and have a reason to change them. Flag ambiguous wording or unreadable material by question identifier. Do not present a guess as a verified answer.

Enter the answer through the page's controls and use its save action, or wait for its autosave confirmation. Verify the selected choice or editor contents and the resulting saved state before moving on. If a write times out or the page reports an error, inspect the current state before retrying. Stop repeating the action if the same failure persists and report the affected question.

## Coding questions

Read the required language, function signature or input format, output format, constraints, and examples. Preserve required starter code and implement the solution in the test's editor. Use the editor's supported input method. Changing an underlying text field may not update the editor's actual value, so inspect the visible code and save state afterward.

Run the built-in checks available for the question when they do not finalize the attempt. Inspect compilation errors, runtime errors, and failing cases, then fix and rerun as needed. Add targeted edge cases if the interface permits custom input and the problem warrants them. If checking consumes limited attempts, account for the displayed limit before running it.

Record what the checks actually cover. Distinguish sample tests, custom cases, and any grading result the site exposes. If no checks are available, say that the code has not been executed there. Recheck the saved code after the last edit, since a passing result for an earlier version does not validate the current answer.

## Verify and hand back

Review the question overview and revisit missing, flagged, or unsaved answers. Where navigation permits, reopen edited questions to confirm their answers persisted. If navigation locks earlier questions, verify before leaving each question and report that revisit verification was unavailable.

Compare the page's answered and saved counts with the questions inspected. Keep saved, checked, and graded statuses separate. Report any mismatch instead of claiming the whole test is complete.

Leave the test open for the user. Do not end the attempt or activate final submission unless the user explicitly asked for that action. A request to solve or finish answering the test authorizes answering and saving, but does not by itself authorize final submission. If submission is explicitly requested, verify the overview first, submit, and confirm the result the page reports. Do not repeat an uncertain submission without checking its state.

Report how many questions you answered and verified, which coding checks ran, and which questions remain uncertain or blocked. State whether final submission occurred. Mention access or verification limits that affected the work, and do not promise a score the site has not reported.
