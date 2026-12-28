# Fair Ad Monetization

A plugin for people who build ad-supported apps: mobile games, AI chat apps, dating apps, streaming services and utilities. It holds one skill, ad-monetization, that helps Claude plan where ads go, set frequency limits, write the ad logic, estimate revenue and plan experiments.

It designs only honest mechanics. Whether an ad is loaded, or how much it pays, never changes the gameplay or a chatbot's answer.

## Example prompts

- "Plan ad placements for my block puzzle game and give me a starting config."
- "Add a rewarded ad that lets a player continue after losing, once per round."
- "Estimate monthly ad revenue for a photo cleaner app with 5,000 daily users in three scenarios."
- "My AI chat app has a free tier. Where could labeled ads go without affecting answers?"

## What you get

A one-sentence core loop, an ad map with limits, an adjusted config, a revenue estimate with stated assumptions, the first three tests to try, and the main risks by country and age group.

## What it does not do

- It shows no ads, has no sponsored content and contains no affiliate links.
- It is text only. It collects no data and connects to no service.
- It does not give legal advice.

## Good to know

- Platform rules and laws were checked on 28 December 2026. Confirm the current wording before you release an app.
- Frequency limits are starting points to test, not proven standards.
- If an answer does not cover ads, mention ad monetization in your request.
- Claude answers in the language you write in.

## Sources

- [Google Play ads policy](https://support.google.com/googleplay/android-developer/answer/9857753)
- [AdMob interstitial guidance](https://support.google.com/admob/answer/6201362)
- [AdMob rewarded ads policy](https://support.google.com/admob/answer/7313578)
- [Google consent requirements for the EEA, UK and Switzerland](https://support.google.com/admob/answer/13554116)
- [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [Digital Fairness Act overview](https://en.wikipedia.org/wiki/Digital_Fairness_Act)
- [Personalized games, a field experiment on difficulty and retention](https://business.columbia.edu/sites/default/files-efs/citation_file_upload/Personalized_games.pdf)
- [Sensor Tower on ads and retention](https://investgame.net/wp-content/uploads/2026/03/2026-03-26-st-adhybrid-monetization_wp.pdf)

## Support

Report a problem or suggest a change in [Issues](https://github.com/FNfilas/monetizace-reklamou/issues).

## Czech version

An earlier Czech version is on the [cestina branch](https://github.com/FNfilas/monetizace-reklamou/tree/cestina).

## License

[MIT](LICENSE)
