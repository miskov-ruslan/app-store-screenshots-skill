---
name: storelight-screenshots
description: Makes App Store and Google Play screenshots from an app's raw screens and writes the store listing (subtitle, description, keywords) with the StoreLight MCP server. Use when the user asks for App Store screenshots, Google Play screenshots, store or marketing screenshots, a store listing, or translated screenshots for a mobile app, or wants clean raw captures from the iOS Simulator or an Android emulator.
license: MIT
compatibility: Needs the StoreLight MCP server (https://storelight.dev, free account with an API key) and curl. Capturing screens needs Xcode or the Android SDK.
metadata:
  author: StoreLight
  version: "1.0.1"
---

# App Store and Google Play screenshots with StoreLight

StoreLight builds the frames, headlines and listing on its server. Your part is to find or capture good raw screens, agree on the price with the user, check the result and save the ZIP into the project.

If the user only wants raw captures, follow [references/capture.md](references/capture.md) and stop there: no account and no upload are needed.

## Rules

- **Never spend credits without a yes.** `compose_set`, `generate_listing` and `add_languages` are paid. Call each one without `maxCredits` first: it only returns the price. Tell the user the price and their balance, wait for the answer, then pass the agreed amount as `maxCredits`. Never raise it yourself.
- **Use `next` for the details.** Most answers say in `next` which arguments, amounts and retries to use: trust them over this file. But `next` does not know what the user asked for, so keep the order of steps here: look at the set before exporting, and write the listing only if the user wants it.
- **Never ask for the API key in the chat**, and never write it into a project file. The user runs the connect command in their own terminal.
- **Show the real app.** Use only screens of this app. Do not draw fake screens, ratings or awards, and do not put a claim into the texts that the app does not support.
- **Delete nothing on your own.** Call `delete_frame` only when the user asked to remove that frame. Call `delete_project` only when the user asked for it and confirmed the project you named: it can't be undone. Never delete a project to free a place on the Free plan.

## 1. Check the connection

Look for the StoreLight tools: in Claude Code their names start with `mcp__storelight__`, and they may be deferred, so search for them before you decide that they are missing. If there are none, read [references/connect.md](references/connect.md) and give the user the steps. In the same message say whether the project has screens you can use, so that they do not sign up for nothing. Do not go to step 3 until the server is connected.

Then call `get_account` (plan, credits, limits, export quota, prices) and `list_projects`. If this app has no project yet and the plan has no room for one, say so now, before you collect screens.

## 2. Collect the raw screens

Aim for 3–8 PNG or JPEG files, up to 10 MB each, one per key screen. The limit per project is 10 on Free and 30 on Pro.

1. Look in the project first: `screenshots/`, `fastlane/screenshots/`, `docs/`, test snapshots. Open the images: skip old designs, frames that already have marketing text, debug banners and empty states.
2. If there are not enough, ask the user where they are or offer to capture them. For capturing read [references/capture.md](references/capture.md). If the app does not run here, ask the user for the files.
3. Put them in the order of the story: the main benefit first, settings and sign-in last or not at all.

Show the user the list of files and the order, and wait for their OK before uploading. Point out anything that looks like personal data.

## 3. Create the project and upload

1. If this app already has a project, ask whether to continue in it. If it already has screenshots, do not upload the same files again: look at the set with `preview_set` and go on from there. If the user wants other screens in a set that is already built, explain the choice before you upload anything: new screens join the old set as frames without headlines, which you then write with `update_frame_text`, and the set is not rebuilt. A fresh set needs a new project, and the Free plan has room for only one.
2. Otherwise call `create_project` with the app's exact store name, `platform` (`IOS`, `ANDROID` or `BOTH`), `storeLocale` and a description in 1–3 sentences. Read the README and the code for the description. Confirm the store and the main language with the user: the main language can't be changed later. On Free the ZIP has one size, so one store: ask which store matters more and create the project for it, because `BOTH` on Free exports only the iPhone size.
3. Call `request_upload` with the path, `contentType` and exact size in bytes of each file (`wc -c < file`). Run the returned curl commands: the links work for 10 minutes. Then call `confirm_upload` with the storage keys in screen order.

## 4. Build the set

1. Call `compose_set` without `maxCredits` for the price. Without `style` the server picks one. On Pro that includes an AI background, decorations and close-ups (up to 11 credits), on Free close-ups (up to 4 credits). Tell the user the cheaper option too: `closeup: "none"`, and on Pro also `background: "app"` and `decorations: "none"`, bring the price down to 2. Pass the style already in this call.
2. Compare the price with the balance from `get_account`. If the balance is lower, do not start: the server does not refuse, it builds a simpler set with the credits that are left, and a set is built only once. Offer a cheaper style, or let the user add credits first.
3. After the yes, call `compose_set` with `resume: true` and `maxCredits`: that keeps the style from the price call. While the status is `analyzing` or `building`, call again with `resume: true`. A resumed call never pays twice. If the user changes the style after hearing the price, ask for the price again without `resume` and with the new style.
4. Call `preview_set` and look at the picture. For both stores call it again with `format: "android-phone"`: the frame has other proportions, so decorations near the edges can be cut differently. Check each frame:
   - the headline matches the screen under it;
   - nothing is cut off, and no two headlines say the same thing;
   - the highlighted word in the headline is easy to read on its background: `update_frame_text` with `accent: ""` removes the highlight;
   - every claim is true for this app;
   - the order is the one the user approved: the server may reorder the frames. If it did, say so and offer to restore the order with `move_frame`.
5. Tell the user what you see. If they agree, fix it for free: `update_frame_text` for texts, `move_frame` for the order.

A set is built once. To change its style, the user opens the project in the editor (`editorUrl`).

## 5. Write the listing, if the user wants it

The user may have asked only for screenshots. Then offer the listing in one sentence and skip it if they say no.

1. Call `generate_listing` without `maxCredits` for the price, then with it after the yes.
2. Show the user the texts and every issue the answer reports. Check the claims yourself: for example, the release notes may say that this is the first release when it is not. Fix single fields with `update_listing_field`, which is free. `overwrite: true` rewrites every field except the app name, including the ones edited by hand: ask first.

## 6. Other languages, if the user wants them

Finish the main language first: a translation copies its headlines and its listing.

1. Call `get_languages` for the codes. The plan limits the number of languages, the main one included: 2 on Free, 20 on Pro.
2. Call `add_languages` without `maxCredits` for the price, then with it after the yes. The price covers the screenshot texts and, if there is one, the listing. While the status is `translating`, repeat with the `locales` and `maxCredits` from `next`, not with the first amount.
3. If the app itself has this language, offer to use screens in it: `request_upload` and `confirm_upload` with `locale`. They replace the main screens on the frames of that language. Building the set can change the order of the screens, so do not rely on the order of your files: call `get_languages`, match each file to a screen by its number and name, and pass these numbers as `screens` to `confirm_upload`.
4. Check the result with `preview_set` and `locale`: every screen is under its own headline, and nothing is cut off, because translated headlines are often longer. Fix them with `update_frame_text` and `locale`. If the listing was translated, read it with `get_listing` and `locale`: it should address the reader the same way as the frames, formally or informally.

## 7. Export

Each export uses the plan's quota (Free: 3 a month), so export after the fixes, not before them.

1. Call `export`. Without arguments it renders the project's main size only.
   - **Pro:** pass `formats` for more sizes, for example `["ios-6.9", "android-phone"]` for both stores. All translated languages are included, with the listing texts.
   - **Free:** one size and one language per ZIP. For a translation pass `locales`, for example `["de"]`; it uses one more export, so tell the user first. The ZIP holds only the images: save the listing texts yourself, for example to `store-screenshots/listing.md`.
2. If it is still rendering, call `export_status` with the `jobId` and `filename` from the answer.
3. If it answers `SET_DRIFTED`, a frame of an applied set was changed on the website, for example another screen was put into it. Tell the user what the answer says and, with their OK, call `export` again with `acknowledgeDrift: true`.
4. Read `warnings` and the other notes in the answer and tell the user about them, for example a frame left out or an iOS status bar inside Google Play frames.
5. Make a folder for the result, for example `store-screenshots/` (`store/` is often a code folder), and run the returned curl command from inside it. The link expires in about 15 minutes. Ask before adding the files to git.

Finish with the path to the ZIP, the listing texts if you wrote them, the credits spent and the `editorUrl` for manual changes.

If the app is about to go to review, offer `get_readiness`. It reports what could get the app rejected and lists items for you to verify in the code; record each answer with `set_readiness_check`. It can also say that a card was not found on a language's own screenshot: call `preview_set` with that `locale` and compare the frame with the screenshot you uploaded for it. Only the user can clear the remark, in the editor: move the card's area, or confirm it with "Area is correct".

## When a call fails

- `PLAN_REQUIRED`: the user's plan does not allow this step. Say what is not possible and what still is.
- `INSUFFICIENT_CREDITS`, or a price above `maxCredits`: nothing was charged. Tell the user the price and the balance, and let them decide.
- `compose_set` finished with `no-credits` for the background, decorations or close-up: that part was skipped. Tell the user.
- `RETRY_AFTER`: wait that long and repeat the call. For `generate_listing` call `get_listing` first: if the texts are there, do not call it again. If it is more than a few minutes, tell the user instead of waiting.
- 401: the key is wrong or revoked. See [references/connect.md](references/connect.md).
- An upload link expired: call `request_upload` again for the files that did not go through.
- The ZIP link expired: call `export_status` with the same `jobId` and `filename` for a new link. Do not call `export` again: it uses the quota.
