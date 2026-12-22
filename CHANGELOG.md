# Changelog

All notable changes to this repository are documented here.

Each release's sections follow a fixed order: Added, Changed, Fixed, Removed, Security, Deprecated. This project adheres to [Date Versioning](https://datevers.ing) since v26.10.23 (`YY.MM.DD`, the UTC release date, with `-1`, `-2`… for later releases the same day); earlier releases used [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v26.12.22-1

### Changed

- Says "part of the Stux.Group brand of businesses" instead of "Brand of Companies" in CONTRIBUTING.md, matching the wording used everywhere else

## v26.12.22

### Changed

- StuxAPIs' new motto, "The Code That Connects.", replaces "Powering the Stux.Group Ecosystem" under the org profile's heading

## v26.11.15-1

### Changed

- GitHubStatsLegacy is marked as archived in the org profile: its repository is now archived (read-only) on GitHub

## v26.11.15

### Changed

- Releases now go live in two steps, each through a pull request: `test` into `staging`, then `staging` into `main`. `staging` is a new branch made from `main`, and nothing is pushed to `staging` or `main` directly. `commit.sh` / `commit.bat` refuse to run on `staging` or `main`, and print the push command and both `gh pr create` commands. CI also runs on `staging`. CONTRIBUTING's "Branches and going live" section and the README describe it

## v26.11.08

### Changed

- The status line says "checked regularly by GitHup" instead of "every 5 minutes" (GitHub runs the schedule best-effort, often less often)

## v26.11.07

### Added

- FlashView (flashview.stuxapis.net) in the profile's Our Services table

## v26.11.06-1

### Added

- `.github/workflows/ci.yml`, running `bash tests/version.sh` on pushes to `main` and `test` and on every pull request

### Changed

- `commit.sh` and `commit.bat` end by saying to push `test` and open a pull request into `main`
- README (Versioning) and CONTRIBUTING (a new Branches section) describe the `test` branch flow: work and releases happen on `test`, and reach `main` only through a reviewed pull request that needs CI to pass

## v26.11.06

### Added

- The organization profile lists StuxAPIs Services and StuxAPIs Status, SeasonalOverlaysLibrary, and the StuxAPIs
  Soonpage, Maintenancepage and Servicepage templates, with each service's site as well as its repo, and points to
  services.stuxapis.net for the full list
- A **Service Status** section on the profile, with the live status badge and a link to status.stuxapis.net

### Changed

- The profile and README headers use the light/dark StuxAPIs logo (`<picture>` with `logo-light.png` and
  `logo-dark.png`) instead of the plain `logo.png`
- GitHubStatsLegacy moved to its own Discontinued table, and GitHub Stats and GitHub Stats Action are listed by
  their real names (GithubStats, GithubStatsAction) and repo links
- Lunar Calendar is marked coming soon, since its site isn't live yet
- The README describes what this repository actually holds (the profile, the default `CONTRIBUTING.md`, the
  metrics workflow and the release scripts) instead of templates and policies it doesn't have
- The changelog intro gives the fixed section order instead of citing Keep a Changelog

### Fixed

- `CONTRIBUTING.md`'s Versioning section sat below the page's sign-off footer; the footer is now last

## v26.10.23

### Added

- `tests/version.sh`, which checks that `VERSION.md` is a valid Date Version, a real calendar date not in the future, and the same as the newest entry in this changelog

### Changed

- Switched from Semantic Versioning to [Date Versioning](https://datevers.ing): releases are numbered by their UTC release date as `YY.MM.DD`, with `-1`, `-2`… for later releases the same day. This release follows v1.1.8
- `commit.sh` and `commit.bat` refuse a `VERSION.md` that isn't a valid Date Version or is dated in the future (UTC), and warn when it's dated before today
- `README.md` and `CONTRIBUTING.md` describe Date Versioning and the release steps

## v1.1.8

### Added
- `profile/README.md` gained the "Our Services" table (Kittens, SecretGen, Lunar Calendar, GitHub Stats, GitHub Stats Action, GitHub Stats Legacy) and a `legal@stuxapis.net` contact line, matching the fuller template already used by Stux.Group's own profile.

## v1.1.7

### Fixed
- `README.md`'s copyright line named `Stux.Group` (a brand, not a legal entity) — corrected to `Stux Group Ltd`, matching the fix already applied to Kittens/SecretGen.

## v1.1.6

### Fixed
- `README.md` and `profile/README.md`'s Stux.Group brand icon URL had a leftover duplicated `/global/` path segment (`global.media.stux.group/global/icon.png`) — corrected to `https://global.media.stux.group/icon.png`

## v1.1.5

### Changed
- `CONTRIBUTING.md` and `profile/README.md`'s general contact address changed from `contact@stuxapis.net` to `hello@stuxapis.net`, matching the convention used across other StuxAPIs repos

## v1.1.4

### Changed
- StuxAPIs now has its own logo/icon (`https://global.media.stuxapis.net/logo.png` / `/icon.png`) instead of relying on a placeholder URL or the GitHub org avatar as a stand-in. `README.md` and `profile/README.md`'s header logo now points at the real hosted logo (was a broken/never-live `media.stuxapis.net/global/logo.png` URL), and both files' footer "Built & Maintained by StuxAPIs" icon now uses the real icon instead of `github.com/StuxAPIs.png`

## v1.1.3

### Changed
- `README.md` and `profile/README.md`'s footer brand-attribution block updated to the new two-line format (Built & Maintained by StuxAPIs, Hosted by Stuxedo / StuxAPIs is a part of the Stux.Group brand of businesses), replacing the older single-line disclaimer; `README.md`'s redundant separate "Made by StuxAPIs" line was also removed since the new footer already covers that

## v1.1.2

### Changed
- This changelog's preamble now uses the standard Keep a Changelog wording

## v1.1.1

### Changed
- `README.md` and `profile/README.md`'s "StuxAPIs is part of the Stux.Group Brand of Companies" line now includes the Stux.Group icon inline

## v1.1.0

### Added
- `LICENSE` (MIT, copyright Stux.Group) — this repo is StuxAPIs' own (not a fork), so it should carry an explicit copyright notice rather than the vague "open source and available for use and modification" line it had before

### Changed
- `README.md`'s License section now points at `LICENSE` and adds a dedicated Copyright section

## v1.0.1

### Fixed
- `generateMetrics.yml`'s `setup` job created the `metrics` branch by branching off `main`'s current commit, so
  it wasn't actually an orphan branch — it carried the whole repo history and file tree instead of starting
  empty. Now creates a true root commit (via the git empty-tree hash, no parents) and points `metrics` at that,
  so the branch only ever holds what the `gh-metrics/metrics` action commits to it. The already-created (wrong)
  `metrics` branch needs to be deleted so the next run recreates it correctly and regenerates the SVGs

## v1.0.0

### Added
- `VERSION.md`, `CHANGELOG.md`, `commit.sh`/`commit.bat` — brought the repo onto the standard StuxAPIs release flow (bump `VERSION.md`, update this changelog, run `commit.sh`/`commit.bat` to commit and tag `vX.Y.Z`)
