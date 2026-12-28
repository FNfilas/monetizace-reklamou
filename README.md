# Fair Ad Monetization

A Claude plugin for people who build ad-supported apps: mobile games, AI chat apps, dating apps, streaming services and utilities. It contains one skill, `ad-monetization`, that helps Claude plan where ads go, set frequency limits, write the ad logic, estimate revenue and plan experiments.

It designs only honest mechanics. Whether an ad is loaded, or how much it pays, never changes the gameplay or a chatbot's answer.

## Example prompts

- "Plan ad placements for my block puzzle game and give me a starting config."
- "Add a rewarded ad that lets a player continue after losing, once per round."
- "Estimate monthly ad revenue for a photo cleaner app with 5,000 daily users in three scenarios."
- "My AI chat app has a free tier. Where could labeled ads go without affecting answers?"

## What you get

A one-sentence core loop, an ad map with limits, an adjusted config, a revenue estimate with stated assumptions, the first three tests to run, and the main risks by country and age group.

## What it does not do

- It shows no ads, has no sponsored content and contains no affiliate links.
- It runs no code by itself, connects to no service, and collects or sends no data. The plugin is text only.
- It does not give legal advice.

## Good to know

- Platform rules and laws in the skill were checked on 28 December 2026. Confirm the current wording before you release an app.
- Frequency limits are starting points to test, not proven standards.
- If Claude does not use the skill on its own, ask for it by name: "use the ad-monetization skill".

## Support

Report a problem or suggest a change in [Issues](https://github.com/FNfilas/monetizace-reklamou/issues).

## Česky

Česká verze skillu je v souboru [`cs/SKILL.md`](cs/SKILL.md).

- **Claude:** stáhni ho a nahraj mezi své skilly.
- **Jiný agent:** vlož jeho text do instrukcí agenta.

Plugin sám používá anglickou verzi, odpovídá ale v jazyce, kterým píšeš.

## License

[MIT](LICENSE)
