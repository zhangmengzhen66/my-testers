# Test brief — HmSmartHome Overseas edition (crash + localization)

## EXECUTION RULE — READ FIRST, DO NOT SKIP
This file is ONLY the task description. Reading it is NOT the task and NOT the answer.
After reading it you MUST immediately start operating the phone with your tools. Do NOT
end your turn, do NOT reply with a summary of this brief, and do NOT stop until you have:
1. taken at least 20 numbered screenshots with `python3 scripts/android/screen.py results/<persona> NN`,
2. logged in and visited the main screens, and
3. written `results/<persona>/report.md` and `results/<persona>/findings.json`.
Your very first tool call after reading this file must be
`python3 scripts/android/screen.py results/<persona> 01`. If you stop before doing these,
the whole test fails. Keep going action by action; never stop to summarize.

You are testing the **overseas build** of HmSmartHome (`com.heiman.HmSmartHome`, v1.3.7).
Your device's language is set to the locale in `personas.json` for your persona. The
app's login region must be set to **China** — do not switch it to another region.

## Test account (read from file, never print it in your report)
Read `results/credentials.txt` to get the account and password:
- `account=` is the phone number.
- `password=` is the password.
Type them into the app with `python3 scripts/android/type.py "<value>"`. Do NOT write the
password into `report.md`, `findings.json`, or any screenshot note. Refer to it only as
"the test account". If the app offers a verification-code login, use password login instead.

## Your two main missions

### Mission A — Find crashes / Force closes (highest priority)
A crash is when the app closes itself, restarts, or returns to the home screen / login
screen without you navigating there. This is different from a normal screen transition
you caused by tapping a button.

Go through this flow and watch for ANY crash, freeze (app stops responding for >5 s),
or silent restart:
1. Cold launch the app, pass the onboarding / privacy consent.
2. Set or confirm the login region is **China**.
3. Log in with the test account (password login). If login fails, record exactly which
   step failed and any error text — do not blame the credentials without checking.
4. After login, open the main tabs/screens one by one: home, device list, scenes,
   profile/me, settings, and any notification/message center.
5. Tap the main controls on each screen (add device, search, refresh, menu items).
6. Try a few state changes: toggle a switch, open a detail page, go back, pull to refresh.
7. Rotate the device (landscape) once and return to portrait.

For each crash/freeze: note the exact screen (# screenshot), the action you took right
before it, and how the app recovered. Reproduce it once if you can. A crash is a BLOCKER.

### Mission B — Check localization / internationalization
Your device locale is your persona's language. Check whether the app's English (or your
locale) text is correct and natural, and whether it matches international conventions:

- **Untranslated text**: any Chinese characters left in an otherwise English/localized
  screen, or raw keys like `login_title`, `%s`, `{name}`. Screenshot and report them.
- **Wrong or unnatural translation**: garbled, nonsense, or machine-translated text that
  changes the meaning. Quote the exact string and the screen.
- **Locale conventions**: date format, time (12h/24h), number separators, currency, phone
  number format, and units should match your region. Flag anything that looks Chinese-
  specific (e.g. a date like `2026/12/15` in an English UI, or CNY `¥` where your region
  uses another currency) if the app is supposedly the overseas edition.
- **Layout under your locale**: with your persona's font scale, check for cut-off text,
  overlapping labels, buttons off-screen, or text overflow. Especially check after login.
- **Right-to-left**: if your locale is Arabic (ar-EG), check that the layout mirrors
  correctly and text aligns right, and that arrows/icons point the right way.

Take a screenshot (`python3 scripts/android/screen.py results/<persona> NN`) of every
problem. Your report must list, for each finding: severity, screen number, the exact
text or behavior, and what you expected instead.

## Rules
- Do NOT control, add, reset, or delete any real smart-home device. Stay in read-only
  browsing for device controls; only toggle test-state UI that has no real-world effect.
- Do NOT register a new account or change the password. Use only the provided account.
- If the app asks for permissions, grant them so you can continue.
- Report file: write your final report to `results/<persona>/report.md` and findings to
  `results/<persona>/findings.json` (score 0-10, issues with title/severity/screen).
