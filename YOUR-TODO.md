# Your to-do list before submission

Winter Hacks closes **Sunday 20 Dec 2026, midnight IST**. Work top to bottom: each section needs the one before it.

Tick boxes as you go (`- [x]`).

---

## 1. Setup only you can do (about 30 min)

Never paste a key, token or password into chat, code or this file. Type it straight into the AWS or Meta console.

- [ ] **Groq key (voice notes).**
  1. Revoke the old key that was pasted in chat (console.groq.com → API Keys) and create a new one.
  2. In AWS Secrets Manager (Sydney region), open the secret named in the `GroqSecretName` output.
  3. Set its value to `{"apiKey":"<new key>"}`.
- [ ] **Meta allowed list.** On Meta for Developers, open your app → WhatsApp → API Setup → "To" numbers. Add every phone you'll use in testing and in the video. The test number only replies to numbers on this list.
- [ ] **Meta access token still valid.** If WhatsApp stops replying, check the `accessToken` in the secret named in `WhatsAppSecretName`. It must be the permanent system-user token.
- [ ] **A real coordinator login.** Follow the README section that runs `admin-create-user`, then add the user to the `coordinator` group. Set the password yourself.
- [ ] **Volunteer and caretaker logins for the video.** Sign up on the site as a volunteer, then approve and verify them from the coordinator screen (Shelters tab → Approve / Verify Night). Create a caretaker the same way as the coordinator, with group `caretaker` and attribute `custom:shelterId=shelter-fake-01`.
- [ ] **Student verification on AWS Builder Center.** This is mandatory to win, and every team member must do it.
- [x] **Deploy and publish the latest fixes.** Done 18 Dec (Amplify job 9): 112 on step 1, Ranchi demo GPS, approvals list, volunteer map fix.
- [ ] **Install on your phone.** Open the site in Chrome (Android) → menu → "Install app" / "Add to Home screen". On iPhone: Safari → Share → "Add to Home Screen". It opens full-screen like an app. The installed name is "Winter Relief" until you pick one name (section 5).

---

## 2. Manual tests on a real phone (about 1 hour)

Use the live site: https://main.dppsyjf4soul3.amplifyapp.com. Night rule: between 10 PM and 6 AM IST a run needs **two** volunteers who are verified for night runs.

### Citizen (no login)
- [ ] On the home page, tap "Report Someone in the Cold". Check that **"Emergency? Call 112"** shows on step 1 and that tapping it opens the dialler.
- [ ] Take a photo with the camera and allow location. Check that the GPS badge shows your position.
- [ ] Turn off location. Check that "Use Demo GPS (Ranchi)" appears and works.
- [ ] Answer the quick taps and submit. On the Track page, open the report. You should see only Received / Assigned / Resolved: no map, no names.
- [ ] Cancel the report with "Cancel this report" → "Yes, cancel it". It should show Closed and say the photo was deleted.
- [ ] Switch to Hindi (हिन्दी में देखें) and repeat once. Every label should be in Hindi.
- [ ] **Offline:** turn on airplane mode, submit a report, then turn airplane mode off and reopen the app. The report should send on its own.
- [ ] **Install / service worker:** in Chrome, check that "Add to Home screen" is offered. My browser pane couldn't test this.

### Volunteer (login)
- [ ] An unapproved volunteer sees no tickets. After a coordinator approves them, tickets appear.
- [ ] Accept a ticket. At night, the first accept shows "waiting for a second volunteer"; accept with a second account to start the run.
- [ ] Tap "On my way". Allow location and check the notice "Sharing your location with coordinators…".
- [ ] Walk or drive a little. On the coordinator's map, the blue ➤ team pin should move and show the position's age ("40 s ago").
- [ ] Deny location once. The run should still work, and the notice should say location is off.

### Caretaker
- [ ] When the volunteer arrives, the caretaker taps to generate the handoff code.
- [ ] The volunteer takes a drop-off photo and enters the code. A wrong code is refused; the right code closes the run.
- [ ] Change the shelter's free beds on the stock screen. The coordinator should see the new count.

### Coordinator
- [ ] On the map, check the team pin, the "➤ N on the way" pill and the **Heatmap** toggle.
- [ ] Open a ticket. Check the team names, the position age and the night-rule note.
- [ ] "Cancel / close report…" opens the reason picker, and closing works.
- [ ] Shelters tab: "Waiting for approval: …" lists pending donors and volunteers first. Approve one.
- [ ] Submit a report with "Children / in danger?" ticked. It should go to the P0 alert stream with helplines, and never to volunteers.

### WhatsApp: the core demo, so test it twice
- [ ] **Donor setup:** on the website's donor page, register a donor with your test phone. A coordinator must approve the donor.
- [ ] From that phone, send the business number a **Hindi voice note**, for example: "50 packed meals ready at Lalpur community hall." The reply should read back the portions and place.
- [ ] Send the tray photo. A run should start, and a volunteer should see it.
- [ ] Book ahead: say "ready at 9 PM", then send the photo when it's ready. Nothing should be dispatched before the photo.
- [ ] **Citizen on WhatsApp:** from an allowed number, send "hi". The first reply leads with 112. Then send a photo and a location pin; a report should be created. Type STATUS to check it.
- [ ] Plain text only, with no photo: the reply should say what's missing.

---

## 3. Known gaps (don't show them in the video)

- Volunteers' directions use a Google Maps link, and the map falls back to OpenStreetMap tiles. Both break the "AWS only" rule. Amazon Location is the fix if time allows.
- The heatmap shows open reports only, not history.
- WhatsApp has no "cancel" command (the website has one).
- The status page prints its message twice and shows "Share my impact" on a cancelled report.
- The donation form is a demo, and nothing is sent.
- Map pins refresh every few seconds, so a click can occasionally miss.

---

## 4. Demo video (under 3 min, recorded, the only thing judges see)

Story: **"A caterer's WhatsApp voice note reaches a night shelter within the hour, with proof."**

- [ ] **0:00–0:20** The problem: in a Ranchi winter, people sleep outside while wedding kitchens throw food away.
- [ ] **0:20–1:20** The Hindi voice note on WhatsApp, the reply, the tray photo, a volunteer accepting, and the team moving on the coordinator map.
- [ ] **1:20–2:00** The hard part from the hackathon's Blanket Run idea: two volunteers grab the same bundle and exactly one wins. Show the test where 70 people try for 60 beds and exactly 60 succeed. Then a caretaker changes stock mid-route, and the run keeps its bed.
- [ ] **2:00–2:30** The caretaker's handoff code, and the run closes as Resolved.
- [ ] **2:30–3:00** One AWS architecture slide (Lambda, API Gateway, DynamoDB, Step Functions, Amplify, Cognito, S3+KMS, Bedrock, Rekognition, Location, WAF, Cedar/Verified Permissions). One safety line: faces blurred, no solo runs at night, child cases go to helplines only.
- [ ] Record each part separately so a WhatsApp hiccup doesn't ruin a take. Use only [FAKE] seed data and your own test phones: no real faces, no real numbers on screen.
- [ ] Add captions, since judges may watch without sound.

---

## 5. Submission

- [ ] Pick **one** name (Ashray / RaahatSetu / Winter Relief Dispatch) and use it everywhere.
- [ ] Merge PR #3 into main, or submit the `feat/food-rescue` branch.
- [ ] Writeup: who it's for, why this season, the one core flow, where AWS fits, the safety rules, what's fake (all shelters, volunteers and supplies are [FAKE] seed data). Claude can draft it.
- [ ] Submit the repo link, the writeup, the video and the live site link before **Sun 20 Dec, 11:59 PM IST**.
- [ ] After judging: run `cdk destroy` (ask Claude) to stop AWS costs, and revoke the Meta token and Groq key.
