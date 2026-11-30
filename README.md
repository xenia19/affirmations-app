# Positive Audio Affirmations

A published Android app for creating and replaying personal affirmation audio. It appears on Google Play as **Positive AI Sleep Affirmations**.

[Google Play listing](https://play.google.com/store/apps/details?id=com.voiceapp.voice&hl=en) · [Privacy policy](https://xenia19.github.io/policy-app/policy.html)

## Problem and audience

The app is for people who want a personal listening routine and need a straightforward way to choose words, record or select a voice, and replay the result. It brings the text library, recording, playback, and reminders into one workflow.

## My role

I defined the concept and recording experience, built and localized the app, published it on Google Play, and maintained it after launch. I designed the flow from choosing a phrase to saving an audio item and finding it again later.

## Product journey and design decisions

1. Choose a phrase from themed collections or prepare your own text.
2. Record it in your voice or select a synthetic voice where the feature is available.
3. Save the audio to a personal library and replay it with optional looping or ambient sound.
4. Set a reminder to return to the routine.

A public store review asked for text-to-speech because the reviewer preferred hearing a different voice. I responded after adding the feature. English, Spanish, and Russian are supported in the localized experience.

## AI integration and quality

A published release introduced optional AI suggestions for wording and a separate text-to-speech feature. The documented integrations use DeepSeek for text suggestions and ElevenLabs for synthesis. People choose when to use these features. The app also supports curated text and recording in the user's own voice.

Vendor-backed features depend on connectivity and release configuration. A next quality pass could review suggestions for inappropriate advice and check synthesis, interruptions, and repeated playback separately.

## Technical implementation

The app uses React Native, local file storage for voice recordings, and persisted app state. It separates recording and playback from text generation and voice synthesis. RevenueCat has supported subscription entitlements in released versions. This repository contains public documentation and media. The application source is private.

## Evidence and next steps

Google Play shows **10K+ downloads** for this app. The listing also contains the feedback thread about synthetic voices. Downloads describe store reach. Feature adoption, repeat use, and effects on well-being require separate evidence.

A follow-up could compare completion of the create-to-listen flow across self-recording and synthetic voice, with aggregate results by language and release.

## Screenshots and demo

[Browse screenshots](screenshots/) · [See the Google Play listing](https://play.google.com/store/apps/details?id=com.voiceapp.voice&hl=en)

https://github.com/user-attachments/assets/10256ce7-5a11-40ea-ad3f-d4766e777bd0

© 2026 Xenia Galaktionova. All rights reserved.
