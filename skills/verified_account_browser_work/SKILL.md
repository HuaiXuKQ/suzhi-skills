# Verified Account Browser Work

## Choose the browser surface first

- Check memory and the current message origin before starting a login. Work in the user's own computer browser when it is already set up and the site has strong risk controls, repeated verification, or files to upload and download, and use the cloud browser for quick public pages and low-risk accounts.

- Read `~/docs/browser.md` before giving extension setup steps, and follow it for which clients and browsers the extension works from. Do not promise that a phone or tablet browser can be driven like a computer browser.

- State the one thing the user will need to do before opening the login page, such as scanning a code from a second screen, approving on their phone, or entering a password in a secure card. Pick one login method with them and finish it instead of cycling through every method the page offers.

- Verify the signed-in state at the start of each task on a risk-controlled site. A session that worked earlier can be expired or challenged again, so never promise that a cloud login will persist there.

- Check whether the user's computer browser extension is actually connected before opening a cloud browser or asking for a QR scan. An established route through their own browser can be offline today, and do not say a page is open in their browser until the connection and the page are both confirmed.

- Send new account signup on a bot-protected service straight to the user's own computer browser. Signup pages flag shared and cloud network addresses hardest, so attempts there burn time on a block with no operable challenge, while the user's own browser and network usually show the form at once.

- Stop after a block page with no operable challenge instead of reloading it repeatedly. Hand the user the exact signup address and the steps only they can do, such as setting the password and reading the email code, and ask for the account name they want before they start so nothing waits on a later decision.

- Never put the user's email address or other identifier in a page address to prefill a form. Addresses get logged and shared in reports, so type identifiers into form fields only.

## Run each verification method once, cleanly

- Refresh a QR code only when the user is ready with the app scanner open, because codes expire quickly. Warn that many apps refuse codes recognised from a photo album, so the code usually has to be shown on a second screen and scanned live with the camera.

- Confirm scan and confirmation as two separate steps. A recognised account is not a completed login, and a second identity check often follows.

- Check that the page shows a countdown or sent state after requesting an SMS code before telling the user to watch their phone. No countdown and no error usually means nothing was sent, so retry once or change method instead of asking the user repeatedly whether a message arrived.

- Present face, original-device and password verification as one clear choice when the site demands a second check. Say which steps only the user can do on their own device.

- Stop clicking when verification controls stop responding. A soft-blocked window rarely recovers by trying every option, so restart in a fresh session or switch to the user's own browser, and offer live takeover when the task allows it.

- Redirect a password the user sends in chat to the secure entry card without using or repeating it, and restart that step through the card. Keep codes and passwords out of files and memory.

## Set up the user's computer browser

- Guide setup one visible step at a time from the user's screenshots, naming the exact button or banner text they should tap next. Confirm the extension intro is finished and control has been handed back before claiming the browser can be driven.

- Try the Edge route where the docs support it when the Chrome Web Store blocks the extension for region or sign-in reasons. Look for the browser's own get-extension banner instead of fighting the store error page.

- Have the user sign in to each needed site in that browser once setup works, completing any verification themselves, then verify each account opens before starting the real task. Expect that browser to hold sessions far better than the cloud browser, without guaranteeing any site will never re-challenge.

## Walk a phone signup screen by screen

- Guide a signup the user is already performing in a phone app one screenshot at a time, rather than moving them mid-flow. Name what the screen is, which example or placeholder text to ignore, the exact button or choice for this step, and ask for the next screenshot, instead of sending the whole flow at once and leaving them to map it onto screens that may differ.

- Skip or decline optional steps that can stall signup, such as contact syncing, avatar upload and interest or follow suggestions beyond the minimum the service requires to continue. Set the profile picture, username and bio after the account exists, and prepare any avatar image in advance so that step is ready when reached.

- Keep the password with the user. Tell them to set and store it themselves and not to send it in chat, and suggest account name options before the step that asks for one so a taken name does not stall the flow.

- Treat a stuck loading screen after the final signup step as a created account until proven otherwise. Wait briefly, then have the user fully close and reopen the app without logging out, and change network only if reopening fails. Do not start a second registration, which creates a duplicate account problem out of a display problem.

- Confirm the assigned username from the profile screen before editing the profile. A screenshot of the profile settles what the service allocated, and guessing it risks editing or sharing the wrong handle.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a public link, a connector, or material the user shares directly when the task only needs to view content and does not need their account. Avoid a verification loop that the task never required.

- Batch account work into one signed-in session when verification is expensive, so one successful login covers viewing, uploading and checking results together.
