# Product Analytics — PostHog

[PostHog](https://eu.posthog.com/) records what people do inside the two apps: which screens they open and which actions they take. Both apps write to **one PostHog project, hosted in the EU**, so a family's journey reads across them. The admin dashboard keeps the business KPIs; this is the product layer on top (parent-app#108 and its user-app companion; this page is user-app#330).

This page is the reference for every event. **Any change to an event ships with its line here, in the same PR.**

## Rules

| Rule | What it means |
|------|---------------|
| Identity | The person is our **backend user id** (the same id RevenueCat uses), sent with `identify()` after login and on a cold start with a session, and `reset()` on logout. Never an email, never a name. |
| Typed text | No property ever carries text the user typed. The only free text in the system, the "other" answer of the acquisition question, stays on our backend. |
| Session replay | **Off in both apps.** In the user app it stays off for good, because the users are minors. In the parent app it is a separate, later decision, and would need consent, masking, sampling and a retention period. |
| `app` property | Every event carries `app: parent` or `app: user`, registered once at setup. |
| No key, no events | The project key comes from the `POSTHOG_API_KEY` dart-define. A build without it sends nothing. |
| A switch per event | Since 23 December 2026 every event has a switch in Admin › Settings › App settings (one card per app, the lists in the backend's `App\Support\AppSettings`), the SDK's screen views, rage clicks and lifecycle events included: switched off, it is not sent at all. The defaults: everything on but those three SDK events and the user app's two telemetry events (`scroll_session_started`, `reels_protection_capture_ended`). An event the backend does not list yet goes out unswitched. |
| Backend events | One event comes from the backend, because no app sees that moment: `referral_reward_granted` for the referrer's month (section Referral). Same name, same person (the user id), same `app` property. The backend's key is `POSTHOG_KEY` in its `.env`; without it nothing is sent. |

The wrappers: [`lib/helpers/analytics.dart`](https://github.com/backtolife-app/user-app/blob/develop/lib/helpers/analytics.dart) in the user app and the same path in the parent app. Event names live there as constants, so a name typo is a compile error.

## Screen views

Screen views are automatic: PostHog's route observer sits on each app's root navigator and reports every named route as a `$screen` event with the route name. The first route, which Flutter names `/`, is reported as `/LoadingScreen`.

**Parent app**

`/LoadingScreen` `/OnboardingFlowScreen` `/LoginScreen` `/SignUpScreen` `/SignUpEmailVerifyScreen` `/EmailVerifyScreen` `/SuccessfulScreen` `/AcquisitionSourceScreen` `/ReferralWelcomeScreen` `/ForgotPasswordScreen` `/PasswordResetScreen` `/PasswordResetSuccessfulScreen` `/NavigationScreen` `/SettingsScreen` `/InviteFriendsScreen` `/LinkChildScreen` `/EnterCodeScreen` `/SetupWizardScreen` `/SetParentPasscodeScreen` `/ChildDetailScreen` `/EditProfileScreen` `/ChildErrorScreen` `/ChangePasswordScreen` `/NotificationsSettingsScreen` `/ParentPinScreen` `/ReportABugScreen` `/TalkToTeamScreen` `/AboutScreen` `/HowAppWorksScreen` `/HowWorksFiltersScreen` `/HowWorksScheduleScreen` `/HowWorksDailyLimitsScreen` `/HowWorksAlwaysOnScreen` `/HowWorksAlldayScreen` `/HowWorksBedtimeScreen` `/RuleStrictScheduleScreen` `/RuleAlldayFiltersScreen` `/AppBlockingSetupScreen` `/UnblockRequestsScreen`

**User app**

`/LoadingScreen` `/NavigationScreen` `/LoginScreen` `/SignUpScreen` `/SignUpEmailVerifyScreen` `/EmailVerifyScreen` `/SuccessfulScreen` `/ReferralWelcomeScreen` `/ForgotPasswordScreen` `/PasswordResetScreen` `/EditProfileScreen` `/ChangePasswordScreen` `/PermissionsScreen` `/InstagramWebViewScreen` `/YoutubeWebViewScreen` `/TwitterWebViewScreen` `/TikTokWebViewScreen` `/StrickScheduleScreen` `/DailyLimitScreen` `/DesiredUseScreen` `/AlwaysOnScreen` `/BlockScreen` `/LinkToParentScreen` `/LinkedParentsScreen` `/FamilyBlockPasscodeScreen` `/SetupGuideScreen` `/AndroidPermissionWizard` `/FiltersFeaturesScreen` `/HowAppWorksScreen` `/DailyLimitsHelpScreen` `/AlwaysOnHelpScreen` `/BedtimeHelpScreen` `/AlwaysHiddenHelpScreen` `/DigitalCleaningTipsScreen` `/HomeWidgetsScreen` `/InviteFriendsScreen` `/AnalyticsScreen` `/LearnMoreScreen` `/WhatsNewScreen` `/FaqScreen` `/AboutScreen` `/ReportABugScreen` `/TalkToTeamScreen`

## Events sent by the apps

Names are `snake_case`. "Parent" and "User" say which app sends the event.

### Onboarding

| Event | App | When | Properties |
|-------|-----|------|------------|
| `onboarding_step_viewed` | Parent, User | A step of a guided flow appears. Parent: the pre-signup onboarding flow and the setup wizard. User: the app tour and, since 9 December 2026 (user-app#569), the Android permission wizard, once per step shown. | `flow`: `onboarding`, `setup_wizard`, `tour`, `permission_wizard`. `step`: the step's name in code (wizard: `usage`, `accessibility`, `overlay`, `backgroundPopup`, `autostart`, `battery`). `index` (onboarding flow and wizard): 0-based position; `total` (wizard): the steps this phone has. |
| `onboarding_step_completed` | Parent, User | The user moves forward from a step. Fired for the last step too, so the flow's completion is its last step's completion. Wizard: a permission turned granted since the wizard last looked. | Same as above; wizard: `via`, `detected` on the return from the settings or `marked` on "I turned it on". |
| `youtube_page_reset` | User | YouTube's page inside the app came back from nothing (18 December 2026): the system took the page's process, or a resume found another page than the one left. | `cause`: `process_gone`, `came_back_elsewhere` |
| `protection_open_refused` | User | A protection's start (Reels, For You, Shorts) could not open the network: every URL form refused with the app active, as a hidden app does (18 December 2026). | `app`: `instagram`, `tiktok`, `youtube` |
| `webview_stuck` | User | A network's page drew nothing after its load and the stuck bar showed (18 December 2026; Instagram only today). | `network`, `strikes` (1 or 2), `offline` (bool) |
| `sign_in_loop` | User | Instagram's sign-in went round: the login page, its challenge, the login page again within five minutes; once per run (18 December 2026, support #1014). | `network`: `instagram`; `seconds` of the round |
| `onboarding_skipped` | User | The tour is skipped. | `flow: tour`, `step`: where it was skipped. |
| `acquisition_source_selected` | Parent | The "how did you hear about us" step is answered. Not fired on skip. | `source`: `reddit` `facebook` `instagram` `tiktok` `youtube` `press` `friend` `school` `search` `other`. Sent since 2 December 2026 (parent-app#138). |

### Sign-in (parent app, issue #107)

Screen views alone do not show where a parent gets stuck, so the outcome of each sign-in attempt is an event. A parent cancelling the Google or Apple sheet is not a failure and sends nothing.

| Event | App | When | Properties |
|-------|-----|------|------------|
| `signup_completed` | Parent, User | An account is created: the email code is accepted, or Google / Apple sign-in creates a new account. User since 2 December 2026 (user-app#410). | `method`: `email`, `google`, `apple`. |
| `login_completed` | Parent | An existing account signs in. | `method`: as above. |
| `login_failed` | Parent | A sign-in or sign-up call fails. | `method`: as above. `reason`: `invalid_credentials` (wrong email or password), `not_allowed` (unverified account or wrong account type), `invalid_input`, `too_many_attempts`, `offline` (no answer from the backend), `server` (backend error), `provider` (Google or Apple failed before the backend was called), `http_<code>`, `other`. Never the server's message text. |

### Paywall

The paywall in both apps is RevenueCat's own screen. Plan taps and the purchase start happen inside it, so the apps report that it was shown and how it ended; the purchase itself comes from RevenueCat (next section).

| Event | App | When | Properties |
|-------|-----|------|------------|
| `paywall_shown` | Parent, User | RevenueCat's paywall is about to be presented. User: sent before the sheet opens since 2 December 2026, so a kill while it is open still counts a view; skipped for a Premium person, whom RevenueCat shows nothing. Parent: sent after it closes. | `trigger`: what opened it. Parent: `premium_lock`. User: one name per entry, never a shared default: `filter_row`, `scroll_budget`, `locked_rule`, `locked_filter`, `post_mode`, `profile`, `family_premium`, `subscription_screen`, `tour_end`, each rule's own name and the Reels protection's. |
| `purchase_completed` | Parent, User | The paywall closed with a purchase, or (User) with a restore. | `result`: `purchased` or `restored`; `restored: true` on a restore (User); `trigger`. |
| `paywall_closed` | Parent, User | The paywall closed without a purchase. | `result`: `cancelled`, `error` (Parent also `restored`). `trigger`. |

### Linking a child and a parent

| Event | App | When | Properties |
|-------|-----|------|------------|
| `link_code_generated` | Parent, User | A linking code is produced. Parent: on the add-child screen. User: when the child shows their code, and again on regenerate. | `regenerated: true` on a regenerate (User). |
| `parent_link_created` | User | The child's app learns it now has a parent: the parents fetch turns "has parent" from false to true. This is the event to join the two apps' journeys on. | none |
| `link_code_redeemed` | Parent | The 8-character link code was accepted and the child is linked. Sent on the enter-code screen. | none |
| `link_failed` | Parent | The link code was refused or the call failed; the parent lands on the error screen with the same reason. | `reason`: `invalid_code` (wrong, expired or already used, one bucket on the backend), `own_account`, `already_linked`, `other_family`, `offline`, `server`, `other`. |

### Rules, blocks and limits

| Event | App | When | Properties |
|-------|-----|------|------------|
| `block_created` | Parent, User | An app block is turned on. Parent: the per-app toggle in App Blocking setup. User: the child's own self-block. | `where`: `app_blocking_setup` (Parent), `self` (User). |
| `block_removed` | Parent, User | An app block is turned off. | Same as above. |
| `schedule_created` | Parent, User | A rule is saved. Fired at the start of the save, so a failed save still counts as an attempt. | `rule`: Parent `bedtime` `screen_time` `strict_schedule` `allday_filters` `always_on`. User `strict_schedule`. |
| `filters_changed` | Parent, User | A content filter switch is flipped. User since 2 December 2026 (user-app#410): every flip of a network's toggle. | Parent: `filter`: the filter key. `enabled`: true/false. `where`: `school`, `night`, `setup_wizard`. User: `network` (instagram, youtube, twitter, tiktok, facebook), `filter`: the toggle's name, `on`: true/false. |
| `limit_enabled` | User | The child saves their own daily limit. | `enabled`: true when a limit is set, false when cleared. |

### Support

| Event | App | When | Properties |
|-------|-----|------|------------|
| `support_call_tapped` | Parent, User | "Book a call" is tapped on the Talk to the team screen, before the booking page opens. | `source: support_row`. |

### Referral

The invite funnel, from opening the screen to the two free months. The first three steps come from the apps: the inviter's for the screen and the share, the friend's for the attribution and their own month. The referrer's month is granted by the backend when the friend saves a first filter, so the backend sends that one (see Rules). Typing the code at signup is the only attribution method today.

| Event | App | When | Properties |
|-------|-----|------|------------|
| `referral_entry_viewed` | Parent, User | The Invite friends screen opens. | `source`: where from. Parent: `settings`. User: `profile`, `prompt` (the invite dialog after the first filter), `push` (the free-month notification). `other` when unknown. |
| `referral_share_tapped` | Parent, User | Share or Copy code is tapped on that screen. | `method`: `share_sheet`, `copy_code`. |
| `referral_attributed` | Parent, User | The friend's signup response says their invite code counted. Once per account, from the friend's app. | `method: code`. |
| `referral_reward_granted` | Parent, User, Backend | A free month is granted. The friend's: at the same moment as `referral_attributed`, since the month is granted inside the signup call. The referrer's: from the backend when the friend saves a first filter, keyed by the referrer's user id and with `app` from the referral. | `side`: `invitee`, `referrer`. |

### Scroll sessions

| Event | App | When | Properties |
|-------|-----|------|------------|
| `scroll_session_started` | User | A social platform is opened in the app's webview and the scroll probe starts a sitting. | `platform`: `instagram`, `youtube`, `twitter`, `tiktok`. |
| `scroll_session_ended` | User | The sitting ends and is reported to the backend. | `platform`, `seconds`: total time across the sitting's surfaces. |

### Scroll budget

| Event | App | When | Properties |
|-------|-----|------|------------|
| `scroll_budget_reached` | User | The posts seen in a sitting reach the feed's budget and the end-of-feed overlay goes up. Fires again if it is reached a second time after the extension. | `surface`: the probe surface, `ig_feed` or `x_timeline` (`yt_home` once it has numbers). `items`: posts seen. `extended`: true on the second time. |
| `scroll_budget_extended` | User | "Ten more posts" is tapped, once per sitting. | `surface`. |
| `scroll_budget_done` | User | "Done for now" is tapped and the webview closes. | `surface`. |

### Webview filters

| Event | App | When | Properties |
|-------|-----|------|------------|
| `filter_leak_suspected` | User | A filter that should hide a surface let it through, as the leak probe sees it: once per platform and surface per app launch. A heuristic, read in aggregate (a spike the day after a site redesign), never one by one. Until 2026-10-05 this went to Sentry as a warning. | `platform`, `surface`, `signal`, `within_article`. |

### Automatic

The SDK's own events. Off by default since 23 December 2026 (the month's million events had run out on 18 December with `$screen` at 55 % and the SDK's `$rageclick` autocapture at 11 %, read by nobody); the admin page switches them on per app.

| Event | App | When |
|-------|-----|------|
| `Application Installed` | both | First launch after install, as PostHog's SDK sees it; on some phones an update counts too. The install mark to read is the apps' own `first_open`, sent once per install. |
| `Application Opened` | both | Every launch and every return from the background. |
| `Application Backgrounded` | both | The app goes to the background. |
| `$screen` | both | A named route is shown. See the screen tables. |

## Events sent by RevenueCat

RevenueCat's PostHog integration is on in both RevenueCat projects and writes to the same PostHog project, keyed by the same user id. These are the money events; the apps never send them.

| Event | When |
|-------|------|
| `subscription_started` | First paid purchase. |
| `trial_started` | A free trial begins. |
| `trial_converted` | A trial becomes a paid subscription. |
| `trial_cancelled` | A trial is cancelled before converting. |
| `subscription_renewed` | A paid subscription renews. |
| `subscription_cancelled` | Auto-renew is turned off. |
| `subscription_uncancelled` | Auto-renew is turned back on. |
| `subscription_paused` | The subscription is paused (Android). |
| `subscription_expired` | Access ends. |
| `billing_issue` | A charge failed. |
| `product_changed` | The plan changed. |
| `purchase_started` | The user tapped buy inside the paywall (paywall event). |
| `purchase_cancelled` | The purchase was abandoned or failed inside the paywall (paywall event). |

Subscriber attributes are **not** copied to PostHog persons, so the email RevenueCat holds never reaches PostHog.

## Adding an event

1. Add the name as a constant in `AnalyticsEvent` in the app's `analytics.dart`, using the same name in both apps when the step is equivalent.
2. Call `Analytics.track(AnalyticsEvent.<name>, {...})` where the action happens. Do not await it.
3. Put values in properties, never typed text.
4. Add the row to this page in the same PR.
5. Add the name, a short label and its default to the backend's `App\Support\AppSettings` (`FEED_APP_EVENTS` or `PARENT_APP_EVENTS`), so the admin page can switch it off; an event off by default goes into the app's `AnalyticsSettings.offByDefault` too.
