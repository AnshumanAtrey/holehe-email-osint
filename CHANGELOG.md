# Changelog

## [1.2.0] - 2026-12-27

### Changed
- The Actor runs Holehe 2.1 (https://github.com/AnshumanAtrey/holehe), our maintained version, instead of the original
  from September 2024. 104 sites, all proven to tell a registered address from a made-up one except GitHub and Apple,
  which can only confirm an account. In the week to 2026-12-25, 65 of the old version's 123 sites gave no answer for any
  of the 23 emails checked.
- Much faster: one email takes about 6 to 25 seconds instead of 2 to 4 minutes, because its sites are asked at the same
  time and not one after another.
- More accounts are found per email, so a run can cost more. The price of an email and of an account is unchanged.
- A site that gives no answer is asked again from another address (Apify Proxy) instead of the same one.
- `category` is filled in, and `others` holds the details some sites show.
- `domain` is x.com for Twitter, gravatar.com for Gravatar and id.atlassian.com for Atlassian. `platform` is unchanged.
- `timeout` is 10 seconds by default instead of 30.
- `noPasswordRecovery` is still accepted and has no effect: no site is asked through password recovery any more.
- The example address is hello@example.org, which is on few sites, so a first run costs a few cents.

### Fixed
- Every Proton address was reported as registered at Proton. That check is gone.
- With `onlyUsed` off, the run now really returns a row for every site: `exists` is false where the address is not used
  and empty where the site gave no answer, with the `reason`. These rows are free.
- A run stops at the spending limit you set and says how many accounts and emails are missing.

### Removed
- Sites whose check no longer works, Instagram, Snapchat, Discord, Amazon, eBay, Imgur and Facebook among them. They
  gave no answer, or said "not registered" to everybody.

## [1.1.4] - 2026-11-19

### Changed
- holehe comes from its GitHub master, pinned to commit 14da70f (2024-09-10), instead of PyPI's 1.61 (2022), which
  is 33 commits behind: 123 sites instead of 121 (Duolingo and Facebook added), seven site checks fixed, and a check
  that breaks is reported as an error instead of a rate limit.
- Redirects are followed. holehe's site checks were written for an httpx that followed them by default; since httpx
  0.20 none were, so every site that answers with a redirect gave no answer. Measured from one address: 11 more sites
  answer, no answer changes, and a random never-used address is still found nowhere.
- A site that gave no answer is reported as what it is: `rateLimited`/`rateLimitedOn` for a site that blocked or
  limited the check, `errors`/`errorsOn` for a check that broke. Both get the one retry. The status message no longer
  says "run again later": measured, the retry recovers about 1 site in 78, and most of these sites block every
  automated check, from a home connection too, so a proxy would not bring them back either.
- Phone numbers typed instead of an address are named in the status message, with the Actor to use for them.

## [1.1.3] - 2026-11-14

### Changed
- A run given no email (a blank row, which Apify's input check lets through, or an API call without `emails`) no
  longer fails with "No valid email given". It checks the example address test@example.com, free of charge, and says
  so in the status message, so the run shows what it returns.
- A row holding an address followed by other text, or several addresses separated by spaces, is split, and every
  address in it is checked (a run with "test@example.com https://snapchat.com/..." in one row failed). The text that
  is not an address is reported as skipped. Rows with no usable address at all still fail the run with the reason.

## [1.1.2] - 2026-10-29

### Changed
- Apify Store discounts: on the Scale plan an email check costs $0.018 and an account found $0.009; on Business and above $0.016 and $0.008. Free and Starter prices are unchanged ($0.02 and $0.01).

## [1.1.1] - 2026-10-28

### Fixed
- Runs started from Apify's AI assistant no longer end as FAILED after delivering their results. The old Apify SDK rejected that run type when setting the final status message; the Actor now runs on Apify SDK 4.

## [1.1.0] - 2026-07-01

### Added
- Bulk mode: the new `emails` field accepts many addresses (up to 100 per run) and checks them concurrently, so a whole list can be processed in one run. This makes the long-standing "provide emails as an array" promise real.
- Email auto-clean: each address is trimmed, lowercased, and stripped of `mailto:` and `<>` wrappers before checking.
- Input validation: invalid entries are skipped with a warning instead of failing the whole batch; a run with no valid email fails fast with a clear reason.
- Clear end-of-run status message with per-run totals (emails checked, accounts found), including an explicit note when nothing was found.
- `recordType` field on every dataset item (`summary` or `account`) to make bulk output easy to split.

### Changed
- The single `email` field is kept for backward compatibility; the `emails` field is now the primary input.
- README input table and output example now match what the actor actually accepts and returns (was describing an `emails` array plus a `platforms` filter that did not exist).

### Notes
- Pricing is unchanged: pay-per-event, per email checked plus per account found. Bulk scales both linearly.
- Concurrency and a per-run email cap keep bulk runs inside the platform time and compute budget.

## [1.0.0] - 2024-11-10

### Added
- Initial release
- Support for 120+ platform checks
- Email validation
- Only show used accounts filter
- Skip password recovery option
- Configurable timeout
- Comprehensive error handling
- Progress logging
- Rate limit detection
