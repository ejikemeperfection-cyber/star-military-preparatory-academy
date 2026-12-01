# Star Military Preparatory Academy

A mobile-first, static learning platform for JAMB and Nigerian Defence Academy preparation.

## Current starter features
- Dashboard with local learning progress
- JAMB preparation area and beginner lessons
- NDA admission preparation guide with official-source reminders
- Computer Science learning pathway with Cybersecurity as a specialisation
- Starter quiz with answer explanations and saved results
- Study planner stored in the browser
- Export/reset local progress
- PWA manifest and basic offline caching

## Important accuracy note
The app does not claim that its starter topics form the complete official 2027 JAMB syllabus. Admission requirements and service allocation information can change. Verify current information using the official JAMB, NDA and service websites before making decisions.

## Run locally
Open `index.html` in a browser, or serve this folder using any static web server. The service worker works only on localhost or HTTPS.

## Deploy
This is currently a frontend-only static app. It can be hosted on GitHub Pages after Pages is configured in repository settings. No backend, account login, cloud sync or multi-device progress sync exists yet. Browser progress is stored locally on the device.

## Next development milestones
1. Verify and import official syllabus material when published.
2. Expand subject-by-subject lessons and question banks.
3. Add full timed CBT sessions and review analytics.
4. Add accessible sign-in and secure cloud sync only after selecting a suitable hosting/backend approach.
5. Test on common Android screen sizes and low-bandwidth connections.
