# sacco-handset-tuning

![Android 7+](https://img.shields.io/badge/Android-7.0%2B-3DDC84) ![on-device](https://img.shields.io/badge/inference-on--device-orange)

## What's new

**0.1.0** — first cut

- Pairwise comparison across a batch
- FAR and FRR for every threshold
- Equal-error and strict-FAR suggestions
- Maths is unit tested without a phone

**Unreleased** — planned

- CSV export of the sweep
- Plot FAR/FRR curves
- Separate runs per lighting condition
- Pick the threshold for a target FAR automatically

## About

Helps you pick a match threshold for the members from your own photos instead of guessing. Confirms a savings-group member before a withdrawal at the monthly meeting.

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android

## Getting started

- [ ] The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`.
- [ ] Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
- [ ] Sync Gradle in Android Studio (JDK 17).
- [ ] Deploy to a phone, not an emulator.
- [ ] Select a folder's worth of photos named `person_1.jpg`, `person_2.jpg`... and read the table.

## Links

For the server-side version of this whole flow, see https://github.com/faceonlive/idv-agent.
