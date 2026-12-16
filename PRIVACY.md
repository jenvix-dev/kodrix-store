# KODRIX Privacy Policy

_Last updated: 16 December 2026_

KODRIX is an app for building Android apps on your phone, made by **JENVIX**. This page explains what KODRIX keeps, what it sends, and where it sends it.

## The short version

- KODRIX has **no servers of its own** and **no analytics** of its own.
- The free version shows **ads from Google AdMob**. **KODRIX Premium** (a Google Play subscription) removes them.
- Your projects stay **on your phone** unless you choose to send them somewhere.
- Your keys (GitHub sign-in, AI API keys) are stored **encrypted on your phone**.
- KODRIX talks to **GitHub** and **the AI service you choose** when you use those features, to **Google AdMob** to show ads to free users, and to **Google Play** for updates and Premium.

## What stays on your phone

- **Your projects and files.** They are saved in KODRIX's private storage. If you turn on folder sync, they are also copied to the folder you picked.
- **Settings**, such as theme, editor options and notification choices.
- **Your GitHub sign-in and AI API keys.** They are encrypted with a key kept in the Android Keystore.

Uninstalling KODRIX deletes all of this. Make a backup first (Settings → Backup) if you want to keep your projects.

## What is sent, and when

### GitHub
When you sign in with GitHub, KODRIX uses your account to do what you ask:

- **Cloud builds:** your project is uploaded to your own GitHub repository and built with GitHub Actions.
- **Push / pull:** your code goes to and from the repositories you choose.
- **Explore (project gallery):** see below.
- **Follow and profile:** your public GitHub profile (name, picture, bio) is shown in the app.

GitHub's own privacy statement applies to everything stored on GitHub: https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement

### AI assistant
If you add an AI API key (for example Gemini, OpenAI or Claude), the messages you write to the assistant are sent to **that** provider. With **Project context** on (Settings), the open file is sent too. Nothing is sent to any AI service unless you use the assistant. The provider's own privacy policy applies.

### Explore (project gallery)
Explore runs on a **public** GitHub repository: https://github.com/jenvix-dev/kodrix-store

- **Publishing an app** sends the project, its icon, screenshots and description to that repository. Once approved, **anyone can see and download it.** Builds and secret files (keys, `local.properties`, `.env`) are left out.
- **Reviews, likes and reports** are posted as public GitHub comments, reactions and issues under your GitHub name.
- **Download counts** come from GitHub's download counter. KODRIX does not record who downloaded what.

### Bug reports
"Report a bug" opens a GitHub issue that you can read and edit before sending. It adds your KODRIX version, phone model and Android version.

### Crash reports
If KODRIX crashes, it asks you the next time it opens whether to send the error. Only if you tap **Send**, a public GitHub issue is made with the error details (the stack trace), your KODRIX version, phone model and Android version. It does not include your code or files. You can turn this off in Settings → Privacy → Crash reports.

### Reporting content
When you report an app, a review or an AI answer, the report is posted as a public GitHub issue. A review report includes the review text; an AI report includes the first part of that AI answer only, not your question or your code.

### App updates
KODRIX checks Google Play for a newer version using Google Play's in-app update service. Updates are downloaded and installed by Google Play.

### Contests
If you win a KODRIX contest, we use your username and the contact you gave only to reach you and send your Google Play promo code. Redeeming the code happens in Google Play; we don't see your payment details.

### Ads (free version)
KODRIX uses **Google AdMob** to show ads: video ad cards and banners in Explore, banners in Plugins, and sometimes a full-screen ad when you open a project from Explore or after a release build. To show and measure ads, Google may collect and use your device's advertising ID, IP address and information about ad interactions, and may show personalized ads where the law allows. In the European Economic Area, the UK and Switzerland, Google's consent form asks you first; you can change your choice in Settings → Privacy → Ad privacy choices. You can reset or delete your advertising ID in your phone's Android settings. Google's policy: https://policies.google.com/technologies/partner-sites

Premium users see no ads, and KODRIX does not start AdMob for them.

### KODRIX Premium
Premium is a subscription sold through **Google Play**. Google handles the payment; KODRIX never sees your card or payment details. The app only asks Google Play whether your account has an active Premium subscription.

## Notifications
If you allow notifications, KODRIX checks GitHub about once an hour for news about **your own** published apps (approved, not accepted, new reviews). You can turn this off in Settings → Notifications.

## Children
KODRIX is not made for children under 13 and does not knowingly collect information from them.

## Your choices
- Sign out of GitHub at any time (Profile → Sign out). You can also remove KODRIX's access from your GitHub settings.
- Delete your AI keys in Settings → AI.
- Remove your published project from Explore (Profile → My Projects → Unpublish).
- Delete a review you wrote from the app's page.

## Delete your data
KODRIX (by JENVIX) has no KODRIX accounts and no server of its own, so most of your data never leaves your phone. To delete your data:

1. **On your phone:** uninstall KODRIX, or clear its storage (Android Settings → Apps → KODRIX → Storage → Clear storage). This deletes your projects, settings, saved GitHub sign-in and AI keys.
2. **Reviews and replies:** open the project in Explore and delete your review, or delete your comment on GitHub.
3. **Published projects:** Profile → My Projects → Unpublish. The project is removed from Explore.
4. **Crash and content reports:** these are GitHub issues under your account; you can delete or edit them on GitHub.
5. **Anything else, or if you can't do it yourself:** open an issue at https://github.com/jenvix-dev/kodrix-store/issues with the title "Delete my data" and your GitHub username. We delete your reviews, replies, published projects and reports from the KODRIX store within 30 days.

What is kept: nothing from KODRIX itself. Data held by GitHub, Google Play, Google AdMob or the AI service you chose follows their own policies (for example, delete your advertising ID in Android settings, or your GitHub account at github.com/settings).

## Changes
If this policy changes, the new version is published on this page with a new date.

## Contact
Questions? Open an issue: https://github.com/jenvix-dev/kodrix-store/issues
