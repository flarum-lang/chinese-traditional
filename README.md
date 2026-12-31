# Chinese (Traditional) language pack for [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/chinese-traditional?color=success&label=stable)](https://packagist.org/packages/flarum-lang/chinese-traditional)
[![License](https://img.shields.io/packagist/l/flarum-lang/chinese-traditional)](https://packagist.org/packages/flarum-lang/chinese-traditional)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/chinese-traditional)](https://packagist.org/packages/flarum-lang/chinese-traditional/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/chinese-traditional)](https://packagist.org/packages/flarum-lang/chinese-traditional/stats)

Chinese (Traditional) translations for Flarum and popular extensions ([full list](#translation-status)). Requires Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> or newer.

[閱讀繁體中文版](https://github.com/flarum-lang/chinese-traditional/blob/2.x/README-zh_Hant.md)

<!-- flarum-lines-start -->

You are viewing the language pack for **Flarum 2.x**. You can check which version your forum uses on the dashboard of the admin panel.

Does your forum use Flarum 1.x? [Go to the language pack for Flarum 1.x](https://github.com/flarum-lang/chinese-traditional/tree/master).

<!-- flarum-lines-stop -->


## Translating

**[Translate to Chinese (Traditional) on Weblate](https://weblate.rob006.net/languages/zh_Hant/flarum2/)**

Translations are made on Weblate, no coding or Git knowledge is needed. You can also open a pull request in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (`flarum2` branch, `translations/zh_Hant/` directory). Do not edit translation files in this repository, they are generated and your changes would be overwritten.


## Maintainers

<!-- maintainers-start -->

This language pack is maintained by [@efast1568](https://github.com/efast1568). New versions are published after a maintainer approves them, or automatically after about a week if nobody responds.

<!-- maintainers-stop -->


## Installation

With [Composer](https://getcomposer.org/), in the directory of your forum:

<!-- install-command-start -->

```console
composer require "flarum-lang/chinese-traditional:*"
```

<!-- install-command-stop -->

With [Extension Manager](https://github.com/flarum/extension-manager): find `flarum-lang/chinese-traditional` in the admin panel and install it.

Then enable the language pack in the admin panel. You can make it the default language on the *Basics* page.


## Updating

```console
composer update flarum-lang/chinese-traditional
php flarum cache:clear
```

Extension Manager clears the cache by itself.


## Unstable version

The unstable version has the newest translations, before they are reviewed and released. Install it with Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/chinese-traditional:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

To go back to stable releases, run the command from [Installation](#installation) and clear the cache.


## Problems and suggestions

Report them in [GitHub issues](https://github.com/flarum-lang/chinese-traditional/issues) or on the [forum](https://discuss.flarum.org/d/32373).


## Translation status

### Flarum core

| Component | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/zh_Hant/) |
| Validation | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/zh_Hant/) |

### Official extensions

<!-- flarum-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/zh_Hant/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/zh_Hant/) |
| [`flarum/audit`](https://github.com/flarum/audit) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-audit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-audit/zh_Hant/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/zh_Hant/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/zh_Hant/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/zh_Hant/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/zh_Hant/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-gdpr/zh_Hant/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/zh_Hant/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/zh_Hant/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/zh_Hant/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/zh_Hant/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/zh_Hant/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/zh_Hant/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/zh_Hant/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/zh_Hant/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/zh_Hant/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/zh_Hant/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/zh_Hant/) |

<!-- flarum-extensions-list-stop -->

### Friends of Flarum extensions

<!-- fof-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`fof/amazon-affiliation`](https://github.com/FriendsOfFlarum/amazon-affiliation) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-amazon-affiliation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-amazon-affiliation/zh_Hant/) |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-analytics/zh_Hant/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-anti-spam/zh_Hant/) |
| [`fof/badges`](https://github.com/FriendsOfFlarum/badges) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-badges/zh_Hant/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ban-ips/zh_Hant/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/zh_Hant/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/zh_Hant/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-byobu/zh_Hant/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-categories/zh_Hant/) |
| [`fof/checklist`](https://github.com/FriendsOfFlarum/checklist) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-checklist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-checklist/zh_Hant/) |
| [`fof/clockwork`](https://github.com/FriendsOfFlarum/clockwork) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-clockwork/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-clockwork/zh_Hant/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-cookie-consent/zh_Hant/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-group/zh_Hant/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-user-preferences/zh_Hant/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-language/zh_Hant/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-templates/zh_Hant/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-thumbnail/zh_Hant/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-views/zh_Hant/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-disposable-emails/zh_Hant/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-doorman/zh_Hant/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-drafts/zh_Hant/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-filter/zh_Hant/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-follow-tags/zh_Hant/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-formatting/zh_Hant/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-statistics-widget/zh_Hant/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-frontpage/zh_Hant/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-gamification/zh_Hant/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-geoip/zh_Hant/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-github-sponsors/zh_Hant/) |
| [`fof/horizon`](https://github.com/FriendsOfFlarum/horizon) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-horizon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-horizon/zh_Hant/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-html-errors/zh_Hant/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ignore-users/zh_Hant/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-impersonate/zh_Hant/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-linguist/zh_Hant/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/zh_Hant/) |
| [`fof/mason`](https://github.com/FriendsOfFlarum/mason) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-mason/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mason/zh_Hant/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/zh_Hant/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-merge-discussions/zh_Hant/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-notes/zh_Hant/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-warnings/zh_Hant/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-oauth/zh_Hant/) |
| [`fof/open-collective`](https://github.com/FriendsOfFlarum/open-collective) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-open-collective/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-open-collective/zh_Hant/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/zh_Hant/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/zh_Hant/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-profile-image-crop/zh_Hant/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwned-passwords/zh_Hant/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-reactions/zh_Hant/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-recaptcha/zh_Hant/) |
| [`fof/rich-text`](https://github.com/FriendsOfFlarum/rich-text) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-rich-text/zh_Hant/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-secure-https/zh_Hant/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sentry/zh_Hant/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/zh_Hant/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sitemap/zh_Hant/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/zh_Hant/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-split/zh_Hant/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-subscribed/zh_Hant/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-synopsis/zh_Hant/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/zh_Hant/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/zh_Hant/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/zh_Hant/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/zh_Hant/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/zh_Hant/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-webhooks/zh_Hant/) |

<!-- fof-extensions-list-stop -->

### Community extensions

<!-- various-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/zh_Hant/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-mobile-tab/zh_Hant/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/zh_Hant/) |
| [`anto0102/mailguard`](https://github.com/anto0102/MailGuard) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/anto0102-mailguard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/anto0102-mailguard/zh_Hant/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/antoinefr-money/zh_Hant/) |
| [`captchala/flarum`](https://github.com/Captcha-La/captchala-flarum) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/captchala-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/captchala-flarum/zh_Hant/) |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-likes-received/zh_Hant/) |
| [`clarkwinkelmann/flarum-ext-popular-discussion-badge`](https://github.com/clarkwinkelmann/flarum-ext-popular-discussion-badge) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/clarkwinkelmann-popular-discussion-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-popular-discussion-badge/zh_Hant/) |
| [`clarkwinkelmann/flarum-ext-prominent-post-numbers`](https://github.com/clarkwinkelmann/flarum-ext-prominent-post-numbers) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/clarkwinkelmann-prominent-post-numbers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-prominent-post-numbers/zh_Hant/) |
| [`clarkwinkelmann/flarum-ext-selective-mediaembed`](https://github.com/clarkwinkelmann/flarum-ext-selective-mediaembed) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/clarkwinkelmann-selective-mediaembed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-selective-mediaembed/zh_Hant/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-who-read/zh_Hant/) |
| [`dashzeveg/flarum-ads-manager`](https://github.com/dashzeveg/flarum-ads-manager) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/dashzeveg-ads-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/dashzeveg-ads-manager/zh_Hant/) |
| [`datitisev/flarum-post-galleries`](https://github.com/dsevillamartin/flarum-post-galleries) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datitisev-post-galleries/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-post-galleries/zh_Hant/) |
| [`datlechin/flarum-bbcode-hide-content`](https://github.com/datlechin/flarum-bbcode-hide-content) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-bbcode-hide-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-bbcode-hide-content/zh_Hant/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-birthdays/zh_Hant/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-copy-links/zh_Hant/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-discussion-overview/zh_Hant/) |
| [`datlechin/flarum-keyboard-shortcuts`](https://github.com/datlechin/flarum-keyboard-shortcuts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-keyboard-shortcuts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-keyboard-shortcuts/zh_Hant/) |
| [`datlechin/flarum-link-clicks`](https://github.com/datlechin/flarum-link-clicks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-link-clicks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-link-clicks/zh_Hant/) |
| [`datlechin/flarum-link-preview`](https://github.com/datlechin/flarum-link-preview) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-link-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-link-preview/zh_Hant/) |
| [`datlechin/flarum-mermaid`](https://github.com/datlechin/flarum-mermaid) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-mermaid/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-mermaid/zh_Hant/) |
| [`datlechin/flarum-more-discussions`](https://github.com/datlechin/flarum-more-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-more-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-more-discussions/zh_Hant/) |
| [`datlechin/flarum-oauth-envato`](https://github.com/datlechin/flarum-oauth-envato) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-oauth-envato/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-oauth-envato/zh_Hant/) |
| [`datlechin/flarum-oauth-spotify`](https://github.com/datlechin/flarum-oauth-spotify) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-oauth-spotify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-oauth-spotify/zh_Hant/) |
| [`datlechin/flarum-passkey`](https://github.com/datlechin/flarum-passkey) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-passkey/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-passkey/zh_Hant/) |
| [`datlechin/flarum-posted-on`](https://github.com/datlechin/flarum-posted-on) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-posted-on/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-posted-on/zh_Hant/) |
| [`datlechin/flarum-pronouns`](https://github.com/datlechin/flarum-pronouns) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-pronouns/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-pronouns/zh_Hant/) |
| [`datlechin/flarum-scroll-buttons`](https://github.com/datlechin/flarum-scroll-buttons) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-scroll-buttons/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-scroll-buttons/zh_Hant/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-signup-button/zh_Hant/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-silent-edit/zh_Hant/) |
| [`datlechin/flarum-simple-tour-guide`](https://github.com/datlechin/flarum-simple-tour-guide) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-simple-tour-guide/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-simple-tour-guide/zh_Hant/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-tag-passwords/zh_Hant/) |
| [`datlechin/flarum-title-length`](https://github.com/datlechin/flarum-title-length) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datlechin-title-length/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-title-length/zh_Hant/) |
| [`ekumanov/flarum-ext-forum-widgets`](https://github.com/ekumanov/flarum-ext-forum-stats-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ekumanov-forum-widgets/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-forum-widgets/zh_Hant/) |
| [`ekumanov/flarum-ext-markdown-tables`](https://github.com/ekumanov/flarum-ext-markdown-tables) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ekumanov-markdown-tables/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-markdown-tables/zh_Hant/) |
| [`ernestdefoe/calendar`](https://github.com/ernestdefoe/calendar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ernestdefoe-calendar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-calendar/zh_Hant/) |
| [`ernestdefoe/digest-mail`](https://github.com/ernestdefoe/digest-mail) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ernestdefoe-digest-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-digest-mail/zh_Hant/) |
| [`ernestdefoe/giveaways`](https://github.com/ernestdefoe/giveaways) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ernestdefoe-giveaways/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-giveaways/zh_Hant/) |
| [`ffans/geetest`](https://github.com/FFans/geetest) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ffans-geetest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ffans-geetest/zh_Hant/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flectar-turnstile/zh_Hant/) |
| [`forumaker/magicbb`](https://github.com/forumaker/magicbb) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/forumaker-magicbb/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicbb/zh_Hant/) |
| [`forumaker/magicread`](https://github.com/forumaker/magicread) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/forumaker-magicread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicread/zh_Hant/) |
| [`forumaker/magicslider`](https://github.com/forumaker/magicslider) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/forumaker-magicslider/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicslider/zh_Hant/) |
| [`glowingblue/author-filter`](https://github.com/glowingblue/flarum-ext-author-filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/glowingblue-author-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-author-filter/zh_Hant/) |
| [`glowingblue/password-strength`](https://github.com/glowingblue/flarum-ext-password-strength) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/glowingblue-password-strength/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-password-strength/zh_Hant/) |
| [`huoxin/auto-follow-discussion`](https://github.com/huoxin233/flarum-ext-auto-follow-discussion) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huoxin-auto-follow-discussion/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huoxin-auto-follow-discussion/zh_Hant/) |
| [`huoxin/relative-url`](https://github.com/huoxin233/flarum-ext-relative-url) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huoxin-relative-url/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huoxin-relative-url/zh_Hant/) |
| [`huseyinfiliz/awards`](https://github.com/huseyinfiliz/awards) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-awards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-awards/zh_Hant/) |
| [`huseyinfiliz/bump`](https://github.com/huseyinfiliz/bump) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-bump/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-bump/zh_Hant/) |
| [`huseyinfiliz/custom-profile-page`](https://github.com/huseyinfiliz/custom-profile-page) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-custom-profile-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-custom-profile-page/zh_Hant/) |
| [`huseyinfiliz/flarum-diff`](https://github.com/huseyinfiliz/flarum-diff) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-diff/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-diff/zh_Hant/) |
| [`huseyinfiliz/guest`](https://github.com/huseyinfiliz/guest) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-guest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-guest/zh_Hant/) |
| [`huseyinfiliz/leaderboard`](https://github.com/huseyinfiliz/leaderboard) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-leaderboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-leaderboard/zh_Hant/) |
| [`huseyinfiliz/modern-footer`](https://github.com/huseyinfiliz/modern-footer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-modern-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-modern-footer/zh_Hant/) |
| [`huseyinfiliz/notificationhub`](https://github.com/huseyinfiliz/notificationhub) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-notificationhub/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-notificationhub/zh_Hant/) |
| [`huseyinfiliz/pickem`](https://github.com/huseyinfiliz/pickem) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-pickem/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-pickem/zh_Hant/) |
| [`huseyinfiliz/private-profile`](https://github.com/huseyinfiliz/private-profile) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-private-profile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-private-profile/zh_Hant/) |
| [`huseyinfiliz/rewind`](https://github.com/huseyinfiliz/rewind) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-rewind/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-rewind/zh_Hant/) |
| [`huseyinfiliz/sort-changer`](https://github.com/huseyinfiliz/sort-changer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-sort-changer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sort-changer/zh_Hant/) |
| [`huseyinfiliz/stickiest`](https://github.com/huseyinfiliz/stickiest) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-stickiest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-stickiest/zh_Hant/) |
| [`huseyinfiliz/sticky-title`](https://github.com/huseyinfiliz/sticky-title) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-sticky-title/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sticky-title/zh_Hant/) |
| [`huseyinfiliz/traderfeedback`](https://github.com/huseyinfiliz/traderfeedback) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/huseyinfiliz-traderfeedback/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-traderfeedback/zh_Hant/) |
| [`ianm/boring-avatars`](https://github.com/imorland/flarum-ext-boring-avatars) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ianm-boring-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-boring-avatars/zh_Hant/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-follow-users/zh_Hant/) |
| [`ianm/gravatar`](https://github.com/imorland/gravatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ianm-gravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-gravatar/zh_Hant/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-html-head/zh_Hant/) |
| [`ianm/log-viewer`](https://github.com/imorland/flarum-ext-log-viewer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ianm-log-viewer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-log-viewer/zh_Hant/) |
| [`ianm/oauth-amazon`](https://github.com/imorland/flarum-ext-oauth-amazon) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ianm-oauth-amazon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-amazon/zh_Hant/) |
| [`ianm/oauth-reddit`](https://github.com/imorland/flarum-ext-oauth-reddit) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ianm-oauth-reddit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-reddit/zh_Hant/) |
| [`ianm/oauth-twitch`](https://github.com/imorland/flarum-ext-oauth-twitch) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ianm-oauth-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-twitch/zh_Hant/) |
| [`ianm/online-guests`](https://github.com/imorland/flarum-ext-online-guests-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ianm-online-guests/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-online-guests/zh_Hant/) |
| [`ianm/syndication`](https://github.com/imorland/syndication) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ianm-syndication/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-syndication/zh_Hant/) |
| [`ianm/twofactor`](https://github.com/imorland/flarum-ext-twofactor) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ianm-twofactor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-twofactor/zh_Hant/) |
| [`import-ai/flarum-webhook-notification`](https://github.com/import-ai/flarum-webhook-notification) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/import-ai-webhook-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/import-ai-webhook-notification/zh_Hant/) |
| [`jslirola/flarum-ext-login2seeplus`](https://github.com/jslirola/flarum-ext-login2seeplus) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/jslirola-login2seeplus/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/jslirola-login2seeplus/zh_Hant/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-welcomebox/zh_Hant/) |
| [`kbexit/birdseye`](https://linkrobins.com/KBExit/flarum-birdseye.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/kbexit-birdseye/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-birdseye/zh_Hant/) |
| [`kbexit/referral`](https://linkrobins.com/KBExit/flarum-referral.git) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/kbexit-referral/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-referral/zh_Hant/) |
| [`maicol07/flarum-ext-sso`](https://github.com/maicol07/flarum-ext-sso) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/maicol07-sso/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/maicol07-sso/zh_Hant/) |
| [`michaelbelgium/flarum-ai-autoreply`](https://github.com/MichaelBelgium/flarum-ai-autoreply) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/michaelbelgium-ai-autoreply/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-ai-autoreply/zh_Hant/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-discussion-views/zh_Hant/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-profile-views/zh_Hant/) |
| [`michaelbelgium/mybb-to-flarum`](https://github.com/MichaelBelgium/mybb_to_flarum) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/michaelbelgium-mybb-to-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-mybb-to-flarum/zh_Hant/) |
| [`migratetoflarum/fake-data`](https://github.com/migratetoflarum/fake-data) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/migratetoflarum-fake-data/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/migratetoflarum-fake-data/zh_Hant/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-hcaptcha/zh_Hant/) |
| [`ramon/avocado`](https://github.com/ram0ng1/avocado) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ramon-avocado/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-avocado/zh_Hant/) |
| [`ramon/canela`](https://github.com/ram0ng1/canela) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ramon-canela/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-canela/zh_Hant/) |
| [`ramon/stickers`](https://github.com/ram0ng1/stickers) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/ramon-stickers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-stickers/zh_Hant/) |
| [`rob006/flarum-ext-last-post-avatar`](https://github.com/rob006-software/flarum-ext-last-post-avatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/rob006-last-post-avatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/rob006-last-post-avatar/zh_Hant/) |
| [`shebaoting/flarum-dependency-collector`](https://github.com/shebaoting/flarum-dependency-collector) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/shebaoting-dependency-collector/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-dependency-collector/zh_Hant/) |
| [`shebaoting/flarum-money`](https://github.com/shebaoting/flarum-money) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/shebaoting-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-money/zh_Hant/) |
| [`shebaoting/flarum-repost`](https://github.com/shebaoting/flarum-repost) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/shebaoting-repost/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-repost/zh_Hant/) |
| [`sycho/flarum-advanced-extension-categories`](https://github.com/SychO9/flarum-advanced-extension-categories) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/sycho-advanced-extension-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-advanced-extension-categories/zh_Hant/) |
| [`sycho/flarum-github-milestone`](https://github.com/SychO9/flarum-github-milestone) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/sycho-github-milestone/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-github-milestone/zh_Hant/) |
| [`sycho/flarum-move-posts`](https://github.com/SychO9/flarum-move-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/sycho-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-move-posts/zh_Hant/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-private-facade/zh_Hant/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-profile-cover/zh_Hant/) |
| [`tpokorra/flarum-ext-post-notification`](https://github.com/tpokorra/flarum-ext-post-notification) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/tpokorra-post-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tpokorra-post-notification/zh_Hant/) |
| [`vlssu/flarum-cravatar`](https://github.com/vlssu/flarum-cravatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/vlssu-cravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/vlssu-cravatar/zh_Hant/) |
| [`walsgit/flarum-discussion-cards`](https://github.com/WalsGit/flarum-discussion-cards) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/walsgit-discussion-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/walsgit-discussion-cards/zh_Hant/) |
| [`walsgit/recycle-bin`](https://github.com/WalsGit/recycle-bin) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/walsgit-recycle-bin/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/walsgit-recycle-bin/zh_Hant/) |
| [`yippy/flarum-ext-auth-ldap`](https://github.com/Yippy/flarum-ext-auth-ldap) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/yippy-auth-ldap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/yippy-auth-ldap/zh_Hant/) |
| [`yippy/flarum-tag-with-themes`](https://github.com/Yippy/flarum-tag-with-themes) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/yippy-tag-with-themes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/yippy-tag-with-themes/zh_Hant/) |

<!-- various-extensions-list-stop -->

### Premium extensions

<!-- premium-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`datitisev/flarum-backup`](https://flarum.org/extension/datitisev/flarum-backup) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/datitisev-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-backup/zh_Hant/) |
| [`justoverclock/related-discussions`](https://flarum.org/extension/justoverclock/related-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/zh_Hant/justoverclock-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-related-discussions/zh_Hant/) |

<!-- premium-extensions-list-stop -->


## Credits

This language pack is part of the [Flarum translations collective](https://github.com/rob006-software/flarum-translations).

Translations of dates come from [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/zh-tw.js).
