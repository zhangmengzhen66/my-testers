# Mission: test HmSmartHome as a new user

This is a smart-home app (`com.heiman.HmSmartHome`, v1.3.7). Explore it as a real new user and report anything that blocks, confuses, or visibly breaks the experience.

## Safety / account rules

- Never use a real phone number, real e-mail, or real password. Use the test e-mail pattern from your persona, or `success+<persona>@simulator.amazonses.com`.
- If a path requires an SMS code, e-mail code, or an existing real account, record it as a blocked finding, then try reasonable alternatives (other test address, lower-case, longer password, back, scroll). Do not ask the user for credentials.
- Do not pair, rename, reset, unlink, or control any real device. If a device list is empty or shows simulated devices, treat it as a UI/empty-state test only.

## What to check

1. First launch, privacy dialogs, permissions, and onboarding until the main screen.
2. Registration and login flows: field validation, password rules, error messages, verification screens.
3. Main screens: home overview, rooms, device list, scenes/automation, profile/settings.
4. Empty states and error states: empty device list, failed search, no network answer, wrong input.
5. Layout on THIS device: cut text, buttons hidden by keyboard, small touch targets, large text sizes, dark-mode contrast, right-to-left if the persona uses it.
6. Accessibility: unlabeled controls and touch targets under 48 dp / 44 pt. Report each kind once, with the screens where it appeared.

## Reporting

Follow the numbered screenshots rule from AGENT_BRIEF.md. Report issues in Chinese if possible, most severe first, with steps to reproduce, actual result, expected result, and severity (blocker / major / minor / cosmetic). Include the persona's own verdict and score out of 10.
