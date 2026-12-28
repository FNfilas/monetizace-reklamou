---
name: ad-monetization
description: Plans and builds ad monetization for an app the user is making, such as a mobile game, AI chat app, dating app, streaming service or utility. Use when the user asks where to place ads, how often to show them, how to add rewarded or interstitial ads, how to estimate ad revenue, or how to keep retention healthy in an ad-supported app.
---

# Ad monetization

Goal: an app people like coming back to, where ads fit so naturally that users often start them on their own. Design the ads together with the app's core loop, not at the end.

Answer in the language the user writes in.

## Workflow

1. **Learn the basics.** Read the app type, platform, audience age, countries and stage (idea, prototype, live) from the code and the request. Ask only about what you cannot tell and what would change the design, above all whether children use the app.
2. **Describe the core loop** in one sentence: what the user does, what they get, why they do it again. If the loop is weak, fix that first. Ads in a weak app only speed up churn.
3. **Map two kinds of moments:**
   - *natural breaks*: end of a round, saved result, finished task, end of an episode
   - *moments of wanting*: continue, try again, get a higher limit, double a reward
4. **Match formats to moments.** Moments of wanting get opt-in rewarded ads. Natural breaks get interstitials, with limits.
5. **Put limits in remote config** so they can change without an app release.
6. **Build it** following the Architecture section.
7. **Measure and test** following the Measurement section.
8. **Run the checklist** and deliver using the output format at the end.

## The one boundary

**Ad state is never an input to app logic.** Gameplay, a chatbot's answer, the order of profiles and access to a feature must not depend on whether an ad is loaded or how much it pays.

So do not build unwinnable moves timed to an ad, secretly changed scores, invented likes, messages or profiles, fake countdowns, hidden or tiny close buttons, or ads dressed up as content.

The reason is practical. Deceiving consumers is already illegal in the EU and in many other places, an ad network can close the account, a store can remove the app, and shipped code can be decompiled. If the user asks for one of these, say so in one sentence and build the honest version from the table below.

| Tempting mechanic | Why it appeals | Honest version |
|---|---|---|
| Predict each player's ad value and tune difficulty to it | Users differ in value to advertisers | Use the prediction only on the ad side: price floors, network choice, number of offers, when to suggest the ad-free version. Get consent. Keep it out of difficulty. |
| Help the player, then quietly turn hard | Alternating success and challenge holds attention | Adapt difficulty to skill and round length, with the same rules for everyone. Say in the help text that the game adapts. |
| Trigger a loss when an expensive ad is ready | People most want to continue after a close loss | Preload the ad and make the offer after a genuine loss. A well-tuned game creates close losses by itself. |
| Offer a revive for watching an ad | Strongest rewarded placement | Once per round, clear reward, an equally visible No button. Give a real chance after the revive, or the player will not accept next time. |
| Secretly raise the score after a revive | A new record brings people back | Show it openly as a continue bonus. Keep leaderboard scores without the bonus. |
| Test which minute the player should lose | Timing changes revenue | Test the timing and design of the offer, never the moment of losing. |

## What keeps people in an app

- **Start within seconds.** First enjoyment comes before registration and the shop.
- **A small clear goal**, with a bigger one visible next to it.
- **Instant feedback** in motion, sound and vibration, each of which can be turned off.
- **Visible progress**: personal best, levels, collection, history.
- **Difficulty slightly above ability.** A field experiment in a freemium mobile game (Ascarza, Netzer and Runge) found that easier difficulty raised both engagement and long-term retention. An easier game can earn more because the player is still seeing ads next month.
- **A reason to return tomorrow**: daily challenge, new content, a streak that forgives a missed day.
- **One-tap sharing** of a result.

Put streaks, notifications and autoplay behind a switch in settings.

## Formats

| Format | Where | Rule |
|---|---|---|
| Rewarded | Moments of wanting | Consent before every ad, reward stated up front, reward always delivered |
| Interstitial | Genuine breaks | Never at launch, on exit, during an action or right after another ad |
| Native | List, feed, card deck | Clear ad label and a different look |
| Banner | Calm screens | Away from buttons, to avoid accidental taps |
| Ad-free | Settings, and after several ads | One-time purchase or subscription |

Public eCPM benchmarks usually rank rewarded first, then interstitial, native and banner. For the same placement, sources can differ by more than two times. Do not use US figures to forecast another country. Use current data for the target country or label the range as an estimate.

After a loss, finish the revive offer first. An interstitial in front of it blocks the more valuable ad and annoys people at the worst moment.

## By app type

Limits here are starting points to test, not proven standards.

### Games
- Rewarded: one revive per round, double reward, hint, daily chest.
- Interstitial: after the results screen, from the second session at the earliest, at least 2 minutes apart.
- In block puzzles, make sure at least one combination of the offered pieces can be placed for as long as the board allows it.

### AI chat apps
- Show the ad **below the finished answer** in a labeled box. The model does not know about it and advertisers cannot influence the answer.
- Rewarded: more messages, a few prompts on a stronger model, longer files, export.
- No ads around health, financial distress, crisis or intimate topics, or for minors.
- Do not send conversation content to advertisers. Target by broad topic, with consent.
- Keep the steps apart: generate the answer, let a separate service pick an ad by topic, let the client render it separately.

### Dating and swipe apps
- Subscriptions are usually the main income. Ads earn from people who do not pay.
- Put a native card between profiles, at first about 1 in every 12 to 15 cards and never the first. It must not look like a real person at first glance.
- Rewarded: undo a swipe, a few extra likes, a short visibility boost.
- Keep ads out of private messages. Google has a separate policy for ads in private communications.
- Never use orientation, location or messages for targeting.

### Streaming and video
- Count ad minutes per hour. Paid tiers with ads often run about 4 to 6. In 2026 one study put viewer tolerance near 4 minutes, another found 8.7 for live content.
- Place breaks at cuts and scene ends, never mid-sentence. Show the same advertiser at most once per break.
- A pause ad adds inventory without longer breaks. Start with one per session.
- Rewarded: one longer ad in exchange for an uninterrupted episode.
- Resume playback exactly where the viewer left off.

### Utilities (scanner, cleaner, converter, editor)
- Interstitial only after a finished result, never between a tap and its action.
- Rewarded: batch processing, higher-quality export, extra daily quota.
- Someone who opens the app once a month earns little from ads. Consider a one-time purchase.

### Apps used by children
- Contextual ads only, from networks with policies for children. No profiling. A parental gate before purchases and external links.
- No pressure through streaks, countdowns or sad characters.
- The Kids category on the App Store allows third-party ads only in limited cases. A paid app is often the better choice.

## Architecture

```
app/
  core/      game or service logic, imports nothing from ads/
  ads/
    policy   pure function: may we show an ad now?
    service  SDK, mediation, preloading, rewards
    consent  consent and age, runs before the SDK starts
  config/    remote config and experiments
  analytics/ events
```

Show a rewarded offer only when an ad is really loaded. If none is, hide the button and let the app continue unchanged.

### Starting config

```json
{
  "interstitial": {
    "graceSessions": 1,
    "minPlaytimeS": 180,
    "cooldownS": 120,
    "quietAfterRewardedS": 120,
    "maxPerSession": 4,
    "maxPerDay": 12
  },
  "rewarded": { "revivePerRound": 1, "maxPerDay": 15 },
  "offerAdFreeAfterInterstitials": 6
}
```

### Decision function (JavaScript)

```js
function canShowInterstitial(s, c, now) {
  const since = (t) => (t ? (now - t) / 1000 : Infinity);
  return !s.adFree
    && s.atNaturalBreak
    && s.sessionIndex > c.graceSessions
    && s.playtimeS >= c.minPlaytimeS
    && since(s.lastInterstitialAt) >= c.cooldownS
    && since(s.lastRewardedAt) >= c.quietAfterRewardedS
    && s.shownThisSession < c.maxPerSession
    && s.shownToday < c.maxPerDay;
}
```

`sessionIndex` starts at 1 and times are in milliseconds.

### Fairness test

Add this to every project. With the same random seed and the same moves, the game must end the same way whatever the ad state is. `play` stands for the project's own simulation entry point:

```js
assert.deepEqual(
  play({ seed: 42, ads: { ready: false, ecpm: 0 } }),
  play({ seed: 42, ads: { ready: true, ecpm: 99 } })
);
```

## Measurement

Events: `ad_offer_shown`, `ad_offer_accepted`, `ad_offer_declined`, `ad_started`, `ad_completed`, `ad_reward_granted`, `ad_failed`, `session_end`. Store placement, format, network, test variant and actual revenue with each.

- **ARPDAU from ads** = sum over formats of (impressions per daily user × eCPM ÷ 1000)
- **Example with invented numbers:** 2 rewarded × $10 + 4 interstitial × $4 gives $0.036 per user, or $360 a day at 10,000 daily users.
- **Lifetime value** = ARPDAU × average number of active days. Never decide on ARPDAU alone.

Test rules:
1. Change one thing at a time. Write down beforehand what should rise and what must not fall.
2. Watch day 1, 7 and 30 retention, session length, ratings and exits right after an ad.
3. Ship a variant only if lifetime value rises. Higher daily revenue with worse day 7 retention is usually a loss.
4. If few people accept an offer, improve the reward or the placement instead of showing more offers.

## Platform rules and law

Checked on 28 December 2026. Rules change, so tell the user to confirm the current wording before release. This is not legal advice.

- **Google Play:** full-screen ads must not surprise users at the start of a level or content, and must be closable within 15 seconds. Opt-in rewarded ads are exempt. https://support.google.com/googleplay/android-developer/answer/9857753
- **AdMob interstitials:** not at launch or exit, at most one per two user actions, never two in a row. https://support.google.com/admob/answer/6201362
- **AdMob rewarded:** opt-in for each ad, reward disclosed first, no cash or gift cards, declining must not limit normal use. https://support.google.com/admob/answer/7313578
- **App Store:** ads only in the main app, not in widgets or notifications. Visible close button, a way to report inappropriate ads, no artificial inflation of impressions, tracking only with permission. Rewarding someone for watching an ad is allowed. https://developer.apple.com/app-store/review/guidelines/
- **Consent in the EEA, UK and Switzerland:** personalized Google ads need a certified consent platform that uses the TCF. Without it only limited ads run. https://support.google.com/admob/answer/13554116
- **EU law today:** unfair and misleading practices are banned (Directive 2005/29/EC). GDPR covers profiling and consent, and the DSA adds duties for online platforms.
- **EU law in progress:** the Digital Fairness Act was proposed on 11 November 2026 and is not in force. It targets manipulative interfaces and addictive features. https://en.wikipedia.org/wiki/Digital_Fairness_Act
- **Other countries:** look up local consumer, privacy and child-protection rules for each target market.

## Checklist before release

- [ ] `core/` imports nothing from `ads/` and the fairness test passes
- [ ] Consent and age are handled before the ad SDK starts
- [ ] The first session has no interstitial
- [ ] Every rewarded offer has a clear reward and an equally visible No
- [ ] The reward arrives even after a crash or lost connection
- [ ] The app works normally offline and with no ad loaded
- [ ] Ads are labeled and cannot be mistaken for content
- [ ] Development builds use test ads only, and nobody taps their own live ads
- [ ] Limits can be changed remotely and one switch turns all ads off
- [ ] Streaks and notifications can be turned off

## Output format

For a plan, deliver these parts. For a coding task, deliver the code and a short summary.

1. **Core loop** in one sentence, and what to improve
2. **Ad map**: table with placement, format, what the user gets, limit
3. **Config** adjusted for this app
4. **Revenue estimate** in three scenarios with stated assumptions
5. **First three tests** and what must not fall in each
6. **Risks** by target country and age

## Background

- Difficulty and retention field experiment: https://business.columbia.edu/sites/default/files-efs/citation_file_upload/Personalized_games.pdf
- Ads and retention, Sensor Tower: https://investgame.net/wp-content/uploads/2026/03/2026-03-26-st-adhybrid-monetization_wp.pdf
