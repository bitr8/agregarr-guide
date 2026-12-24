# Overlay Variables

Variables put information from an item onto its overlay, such as a release date or season number. This page covers the variables added by this fork. For the base set, including IMDb and RT ratings, title, and resolution, see the [upstream docs](https://agregarr.org).

## Using a variable

1. Open the overlay editor and add a **Variable** element.
2. Under **Text Segments**, click **Add Variable**.
3. Open **Select a variable...** and pick one. The names below match that list and use the same group headings.

![A Variable element showing IMDb Rating](images/overlay-variables.png)

Mix **Add Text** and **Add Variable** segments to build something like `SEASON 3 IN 12 DAYS`.

If an item doesn't have a value for a variable, Agregarr skips the whole template for that item, tiles and icons included. A Variable element whose own condition doesn't match doesn't count, so you can give each version of a text its own condition and only the one that shows needs its data. See [Overlay Conditions](Overlay-Conditions.md).

Most of these variables work in conditions too.

### Date Format

Date variables get a **Date Format** dropdown. It defaults to `MMM DD`, for example `DEC 20`. The dropdown shows each format as an example:

- **Short (No Year):** `DEC 20`, `20 DEC`
- **Short (With Year):** `DEC 20, 2025`, `20 DEC 2025`
- **Full Month Name:** `December 20, 2025`, `20 December 2025`
- **Month and Year:** `DEC 2025`, `December 2025`
- **Numeric:** `2025-12-20`, `2025/12/20`, `12/20/2025`, `20/12/2025`, `20-12-2025`, `20/12`, `5/12`, `12/20`, `12/5`
- **With Weekday:** `MON 20/12`, `MON 5/12`, `MON 12/20`, `MON 12/5`, `MONDAY`, `MON`

Dates and day counts use the server's timezone (the `TZ` setting of the container) and count whole calendar days. The editor previews dates the same way.

### Number Format

Variables that hold a whole number get a **Number Format** dropdown under the variable in **Text Segments**. It has three choices:

- **Plain (5)**: the number as it is. This is the default.
- **Pad to 2 digits (05)**: adds a leading zero up to two digits.
- **Pad to 3 digits (005)**: adds leading zeros up to three digits.

It is offered on these variables only: **Season Number**, **Episode Number**, **Total Seasons (TV)**, **Seasons in Plex (TV)**, **Missing Episode Count (TV)**, **Episode Count**, **4K Episode Count**, **HD Episode Count**, **SD Episode Count**, **Unknown Resolution Episode Count**, **HDR Episode Count**, **DV Episode Count**, **Multi-Version Episode Count**, **Versions**, **View Count**, **IMDb Top 250 Rank**, **Days Since Release (incl. release day)**, **Days Until Release**, **Days Until Next Episode (TV)**, **Days Until Next Season (TV)**, **Episodes Airing Today**, **Today's Season Number**, **Today's Episode Number**, **Last Aired Season Number**, **Last Aired Episode Number**, **Episodes on Last Air Day**, **Episodes on Next Air Day**, **Next Finale Season Number**, **Next Finale Episode Number**, **Next Undownloaded Season Number**, **Next Undownloaded Episode Number**, **Days Until Next Undownloaded Episode**, **Days Since Last Episode Aired**, **Days Until Next Finale**, **Days Since Last Finale** (all **(TV)**), **Days Since Episode Aired (TV) - Episode**, **Days Since Season Completed (TV) - Season Poster**, **Released Episodes (TV) - Season Poster**, **Released Episodes on File (TV) - Season Poster**, **Released Episodes Missing (TV)**, **Released Seasons (TV) - Show Poster**, **Complete Seasons (TV) - Show Poster**, **Released Seasons Missing (TV) - Show Poster**, **Partly Downloaded Released Seasons (TV) - Show Poster**, **Days Since Added**, **Days Since Last Played** and **Days Since Last Episode Added**. Most variables that can be negative or hold a fraction don't get it, such as the **Days Since ... Release (Movies, negative before the date)** counts, **Days Since Next Season Premiered (TV)** and **Days Until Maintainerr Action**. Neither do years, runtimes, vote counts, percentages, file sizes, video and audio details, resolution, dates, ratings, scores, text variables, the **Seerr** season counts or **Collection Rank**. If you change a segment to one of those variables, its format is reset to **Plain (5)**. A number that is already wider than the padding is left alone, so `123` stays `123` with **Pad to 2 digits (05)**. Negative numbers are never padded.

A variable left on **Plain**, and every template saved before this option existed, prints exactly as before. The canvas shows the padded number, including the sample value it uses when it has no real item to read.

For an episode code, build the Variable element from these segments. A new Variable starts with an **IMDb Rating** segment, so delete that first. Then **Add Text** and change `TEXT` to `S`, **Add Variable** and pick **Season Number** with **Pad to 2 digits (05)**, **Add Text** with `E`, and **Add Variable** with **Episode Number** set to **Pad to 2 digits (05)**. Episode 5 of season 1 shows `S01E05`. For long-running shows, use **Pad to 3 digits (005)** on **Episode Number** to get `S01E005`.

---

## Release dates (Coming Soon group)

Movie dates follow the country set in **Watch Provider Region** under **Settings > General**. If that country doesn't have a date of that type, Agregarr uses the earliest date from any country.

| Variable | What it contains | Applies to |
|----------|------------------|------------|
| **Release Date Is Estimated** | `true` when the release date is a guess (theatrical date plus 90 days). `false` when a digital or physical date has been published, or TMDB only has a single release date. Empty when the item has no release date. | Movies |
| **Theatrical Release Date (Movies)** | The theatrical date, for example `OCT 25`. | Movies |
| **Digital Release Date (Movies)** | The digital date, for example `DEC 25`. | Movies |
| **Physical Release Date (Movies)** | The physical date, for example `JAN 14`. | Movies |
| **Days Since Theatrical Release (Movies, negative before the date)** | Whole days since the theatrical date. `61` is two months ago, `-20` is 20 days away, `0` is the day itself. | Movies |
| **Days Since Digital Release (Movies, negative before the date)** | Same, for the digital date. | Movies |
| **Days Since Physical Release (Movies, negative before the date)** | Same, for the physical date. | Movies |
| **Days Since Home Release (Digital or Physical, negative before the date)** | Same, counted from the earlier of the digital and physical dates. | Movies |
| **Release Date Source (digital/physical/estimate)** | Where the release date came from: `digital`, `physical`, `estimate` (theatrical plus 90 days) or `tmdb` (a single date with no release types). | Movies |
| **Days Since Next Season Premiered (TV)** | Days since the most recent season premiere, for example `7`. Specials and seasons that have not aired are ignored. When Sonarr has the show, the count starts at the premiere's air time in your server's time zone, and it's empty if Sonarr has no air date for that premiere. Otherwise it uses TMDB's date, which is the day the network aired it, so outside that country it can be a day early. It keeps counting after the show's next episode moves on. The template card can't show a sample for it, so a template that needs it looks empty there. | TV shows |

For a Coming Soon movie, if Radarr has a digital or physical date, Agregarr uses the earlier one as the release date. **Release Date Is Estimated** is then `false`. A date Radarr doesn't have still comes from TMDB, so **Physical Release Date (Movies)** keeps TMDB's physical date when Radarr only knows the digital one.

For a TV show, the release date (and **Days Until Release** and **Days Since Release (incl. release day)**) is the show's first air date. When Sonarr has the show, that's the day episode 1 airs in your server's time zone, so a US show that airs on the evening of the 24th counts down to the 25th in Australia. Otherwise it's TMDB's date, the day the network aired it, which can be a day early outside that country.

---

## Seasons and episodes (also in the Coming Soon group)

| Variable | What it contains | Applies to |
|----------|------------------|------------|
| **Total Seasons (TV)** | The number of seasons the show has, for example `5`. | TV shows, and their seasons and episodes |
| **Seasons in Plex (TV)** | The number of seasons Plex holds for the show, for example `2`. A Specials season counts as one. | TV shows |
| **Season Number** | On a season poster, that season's number. On an episode card, the episode's season. On a show poster, the season of the next upcoming episode, for example `5`. | TV |
| **Episode Number** | On an episode card, the episode's number. On a show poster, the next upcoming episode's number, for example `16`. Empty on season posters. | TV |

On a show poster, the next episode comes from Sonarr when Sonarr tracks the show and has one scheduled, otherwise from TMDB. Specials are never treated as a season premiere. When nothing is scheduled, **Season Number** and **Episode Number** are empty on the show poster.

The built-in **Returning Soon (Monitored)** and **Returning Soon (Unmonitored)** banners use **Season Number** to show `SEASON 3 IN 12 DAYS`.

On an episode card, both numbers come from Plex, so Specials show season `0` (`S00E01`). The **Episode Info - Episode Card** preset uses them with **Number Format**. See [Overlay Examples](Overlay-Examples.md#episode-code-on-episode-cards).

### On season and episode artwork

Season and episode artwork get the today, last aired, finale and next undownloaded fields for their own season or episode, plus some fields of their own. See [the next section](#episodes-airing-today-last-aired-and-finales-also-in-the-coming-soon-group).

They also get the show's **In Sonarr**, **Is Monitored** and **Sonarr Tags**. These describe the whole show, not the season: a season you've unmonitored in Sonarr still reads as monitored when the show is. If Sonarr can't be reached, artwork whose templates use them is left as it is until the next run.

They don't get:

- the release date variables
- the next episode and next season dates and countdowns, or **Days Since Next Season Premiered (TV)**
- **Next Episode Already Downloaded (TV) - Show Poster** and **Next Season Premiere Already Downloaded (TV) - Show Poster**
- **Missing Episode Count (TV)**

The exception is a show that's only in Plex as a placeholder. Its **Specials** season stands in for the show, so it gets the first two groups in that list. It needs [a poster of its own](Placeholders.md#the-specials-season) to get overlays at all.

Otherwise, those fields stay empty. A template that displays one is skipped, but a **not equals** rule on one still matches. **Downloaded** isn't checked against Sonarr on season and episode artwork, so it reads `true` for anything that isn't a placeholder. **Total Seasons (TV)** and the show's TMDB details carry over from the show.

---

## Episodes airing today, last aired and finales (also in the Coming Soon group)

These fields come from Sonarr's episode list, so they only appear for shows Sonarr tracks. Shows that aren't in Sonarr get none of them. Specials don't count, and Specials seasons and episodes get no values. Episodes without an air date don't count either, except towards [season completion](#season-completion-and-missing-episodes). Days use calendar days in your server's time zone, the same as the other day counts.

Most of these fields work on show, season and episode artwork, and each one only looks at what the artwork is for:

- **Show posters** look at the whole show.
- **Season posters** look at their own season. **Episodes Airing Today (TV)** is the number of that season's episodes airing today.
- **Episode cards** look at their own episode. **Episodes Airing Today (TV)** is `1` on its air day and `0` on other days.

A field whose name ends in **- Show Poster**, **- Season Poster** or **- Episode** only has a value on that artwork.

Seasons and episodes are matched by their numbers in Plex. If Plex orders a show differently from Sonarr, as can happen with anime, a field can describe the wrong season or episode, or stay empty.

<a id="episodes-that-arrive-early"></a>

### Scheduled air dates, and episodes you already have

Every date and day count in this section follows the broadcast schedule in Sonarr, even when Sonarr downloaded the episode early. If an early streaming release lands on Friday for a Monday broadcast, Monday is still its airing day, and the countdown still counts to Monday. To tell whether you already have it, use these:

- **Next Episode Already Downloaded (TV) - Show Poster** and **Next Season Premiere Already Downloaded (TV) - Show Poster**: `true` when Sonarr already has a file for the episode the next episode or next season countdown points at. They don't check Plex, though Sonarr having the file usually means it's in Plex within minutes. They're empty when Sonarr doesn't track the show, when there's no countdown, or when the countdown's episode isn't in Sonarr's episode list, so use `not equals` `true` to hide a countdown, not `equals` `false`. These are yes/no fields for conditions.
- **Days Until Next Undownloaded Episode (TV)**, with **Next Undownloaded Episode Date (TV)**, **Next Undownloaded Season Number (TV)** and **Next Undownloaded Episode Number (TV)**: the next scheduled episode you don't have yet, skipping any that arrived early. If episode 2 airs in 4 days but is already downloaded and episode 3 airs in 11 days, this reads `11`, while **Days Until Next Episode (TV)** reads `4`. Episodes Sonarr isn't monitoring, or that belong to a show Sonarr isn't monitoring, are skipped because they won't download. An undownloaded episode scheduled today reads `0` all day, even after it airs. Missing episodes from earlier days aren't counted here; **Missing Episode Count (TV)** covers those on show posters, and **Released Episodes Missing (TV)** on show and season posters.

| Variable | What it contains | Applies to |
|----------|------------------|------------|
| **Episodes Airing Today (TV)** | The number of episodes airing today, for example `1`, whether they've aired yet or not. `0` on other days. A show at 20:00 still reads `1` at 21:00, then reads `0` once the poster is next processed after midnight. | Shows, seasons and episodes |
| **Today's Season Number (TV)**, **Today's Episode Number (TV)** | The first of today's episodes, for example `4` and `1`. Empty on days with no episode. | Shows, seasons and episodes |
| **Last Aired Episode Date (TV)** | When the most recent episode aired. It takes a **Date Format**. | Shows, seasons and episodes |
| **Days Since Last Episode Aired (TV)** | The number of days since that episode, for example `2`. `0` for the rest of the day it aired. | Shows, seasons and episodes |
| **Last Aired Season Number (TV)**, **Last Aired Episode Number (TV)** | The most recent episode's numbers. When a full season drops at once, this is the last one, for example `8`. | Shows, seasons and episodes |
| **Episodes on Last Air Day (TV)** | The number of episodes that aired on the same day, for example `8` when a whole season dropped together. | Shows, seasons and episodes |
| **Episodes on Next Air Day (TV)** | The number of episodes still to air on the next day that has one, for example `10`. Empty when nothing is scheduled. | Shows, seasons and episodes |
| **Next Finale Type (TV)** | `season`, `series` or `midseason`, for the next finale Sonarr knows about. Empty when none is flagged. | Shows, seasons and episodes |
| **Next Finale Date (TV)** | When that finale airs. It takes a **Date Format**. | Shows, seasons and episodes |
| **Days Until Next Finale (TV)** | The number of days until it, for example `6`. `0` for all of finale day, before and after it airs. | Shows, seasons and episodes |
| **Next Finale Season Number (TV)**, **Next Finale Episode Number (TV)** | Its numbers, for example `2` and `10`. | Shows, seasons and episodes |
| **Last Finale Type (TV)**, **Last Finale Date (TV)** | The type and date of the most recent finale that has aired. | Shows, seasons and episodes |
| **Days Since Last Finale (TV)** | The number of days since it, for example `3`. `0` for the rest of finale day. | Shows, seasons and episodes |
| **Episode Air Date (TV) - Episode** | When the episode airs or aired. It takes a **Date Format**. | Episodes |
| **Days Since Episode Aired (TV) - Episode** | The number of days since the episode's air day, for example `3`. Negative before it, and `0` for that whole day. | Episodes |
| **Episode Finale Type (TV) - Episode** | `season`, `series` or `midseason` when Sonarr flags this episode as a finale, before or after it airs. Empty on other episodes. | Episodes |

Finales come only from Sonarr's finale flag, which Sonarr gets from TheTVDB. Agregarr doesn't guess a finale from the show's status or the last episode listed. The flag is occasionally missing or attached to the wrong episode. Agregarr uses it as it is.

On finale day, the next finale fields point to today's finale all day. Once it has aired, the last finale fields point to it as well. That lets you show `FINALE TODAY` all day, then `FINALE 3 DAYS AGO` afterwards.

Sonarr's episode list is only fetched when a template for that artwork uses one of the fields in this section. On show posters, a next episode or next season field, the release date fields, **Season Number**, **Episode Number** and **Days Since Next Season Premiered (TV)** fetch it too. That's at most one episode list per tracked show per run, from each Sonarr instance that has the show, shared between the show, its seasons and its episodes. The two downloaded fields on their own only fetch it for shows with an upcoming episode. If Sonarr can't be reached, artwork that needs the list stays as it is until the next run.

A poster only changes when it's processed again, either by the full overlay run or when a collection sync touches the item. Quick sync only handles items that don't have overlays yet. With the full run's default schedule of 03:00, a `TODAY` badge can appear and clear up to three hours after midnight. If that matters, run it more often under **Settings > Jobs**.

### Season completion and missing episodes

These fields show whether a season has finished airing, and which released episodes Sonarr has no file for.

**Season Release Status (TV) - Season Poster** is one of:

- `upcoming`: none of the season's episodes have aired.
- `airing`: some of the episodes Sonarr lists have aired, but not all. An episode without an air date counts as not aired.
- `complete`: every episode Sonarr lists has aired, and either one of them is flagged as a season or series finale, or a later season has started.

It's empty when every listed episode has aired, but Sonarr flags no season or series finale and no later season has started. Sonarr may not list the rest of the season yet, so Agregarr doesn't guess. A `midseason` flag doesn't complete a season.

| Variable | What it contains | Applies to |
|----------|------------------|------------|
| **Season Release Status (TV) - Season Poster** | `upcoming`, `airing` or `complete`, as above. | Seasons |
| **Season Completed Date (TV) - Season Poster** | The scheduled date of the season's last episode. It takes a **Date Format**. Empty unless the season is `complete`. | Seasons |
| **Days Since Season Completed (TV) - Season Poster** | The number of days since that date, for example `12`. | Seasons |
| **Released Episodes (TV) - Season Poster** | The number of episodes that have aired, for example `10`. | Seasons |
| **Released Episodes on File (TV) - Season Poster** | How many of those Sonarr has a file for, for example `7`. | Seasons |
| **Released Episodes Missing (TV)** | How many released episodes Sonarr has no file for, for example `3`. A show poster adds up every season. | Shows and seasons |
| **Season Local Status (TV) - Season Poster** | `all`, `partial` or `none`, for how many of the released episodes Sonarr has. Empty until an episode has aired. | Seasons |
| **Released Seasons (TV) - Show Poster** | The number of seasons with at least one aired episode, for example `4`. | Shows |
| **Complete Seasons (TV) - Show Poster** | The number of seasons that are `complete`, for example `3`. | Shows |
| **Released Seasons Missing (TV) - Show Poster** | The number of released seasons with none of their released episodes on file, for example `1`. | Shows |
| **Partly Downloaded Released Seasons (TV) - Show Poster** | The number of released seasons with some of their released episodes on file, but not all, for example `1`. | Shows |

The counts include every released episode, whether Sonarr monitors it or not. **Missing Episode Count (TV)** only counts monitored ones. An episode counts as released from its scheduled air time, so an early download isn't counted until then. The files are the ones Sonarr has, not what's in Plex.

For ready-made rules, see [Overlay Conditions](Overlay-Conditions.md#season-complete).

---

## Other variables

| Variable | Group | What it contains | Applies to |
|----------|-------|------------------|------------|
| **TMDB Rating** | Ratings | TMDB's user score, for example `8.4`. | Movies, shows, seasons, episodes |
| **TMDB Vote Count** | Ratings | How many TMDB votes the score is based on, for example `1250`. | Movies, shows, seasons, episodes |
| **Streaming Provider** | Metadata | The streaming service for the item in your **Watch Provider Region**, for example `Netflix`. | Movies and shows |
| **Versions** | Video | How many versions Plex lists for the item, for example `2`. A movie split across two files is still one version. See [Overlay Conditions](Overlay-Conditions.md#items-with-more-than-one-version). | Movies and episodes. Empty on shows and seasons. |
| **Audio Profile** | Audio | Plex's audio profile, for example `truehd_atmos`. | Items with a file |
| **Edition** | File Info | The edition, for example `Extended Cut`. It reads the edition set in Plex first, then an `{edition-...}` tag in the file name. | Items with an edition. Not Coming Soon placeholders. |
| **Collection Rank** | Collection | The item's position in a collection, counting from 1, for example `3`. | Movie and show posters |
| **Missing Episode Count (TV)** | Status | Aired, monitored episodes in Sonarr that have no file, added up across all seasons except Specials, for example `3`. `0` when nothing is missing. Empty if the show is not in Sonarr. | TV shows |
| **Days Until Maintainerr Action** | Status | Days until Maintainerr deletes the item. See [Maintainerr Countdown](Maintainerr-Countdown.md). | Movies, shows, seasons |

### Edition

**Edition** works in conditions too, as **Edition** in the **Plex Data** group. You can also use it as the **Source Field** for a **Mapped** element, which picks an icon by edition name. Matching ignores upper and lower case.

### Collection Rank

Pick **Collection Rank** under the **Collection** heading, then choose a collection from **Rank within collection**. The list includes your Agregarr collections and Plex collections, with Plex collections marked **(Plex)**, grouped by library. It doesn't include filtered hubs, Coming Soon collections, or collections that create several Plex collections.

The rank follows the collection's sort order in Plex. Items outside the collection don't get a number. Ranks never appear on season or episode artwork. The editor previews the rank as `3`. Collection Rank isn't offered in conditions; use **Collection** in the **Collections** group to test membership.

### Seerr requests

These variables are in the **Seerr** group and come from Seerr's request list. They need [Seerr](services/seerr.md) connected. See [Overlay Conditions](Overlay-Conditions.md#seerr-requests) for how requests are matched and when the list is read.

| Variable | What it contains | Applies to |
|----------|------------------|------------|
| **Seerr Requested**, **Seerr 4K Requested** | `true` when there's a request for the item, otherwise `false`. Empty when Seerr isn't connected or can't be reached, or the item has no TMDB ID in Plex. | Movies, shows, seasons, episodes |
| **Seerr Request Status**, **Seerr 4K Request Status** | `pending`, `approved`, `declined`, `failed`, `completed` or `none`. | Movies, shows, seasons, episodes |
| **Seerr Requested Seasons (TV)**, **Seerr 4K Requested Seasons (TV)** | The requested season numbers, for example `1,2`. Declined seasons are left out. | Shows, seasons, episodes |
| **Seerr Pending Season Count (TV)**, **Seerr 4K Pending Season Count (TV)** | How many seasons are waiting for approval, for example `1`. | Shows, seasons, episodes |
| **Seerr Approved Season Count (TV)**, **Seerr 4K Approved Season Count (TV)** | How many seasons are approved but not completed yet, for example `1`. | Shows, seasons, episodes |
| **Seerr Media Status**, **Seerr 4K Media Status** | Seerr's own availability: `unknown`, `pending`, `processing`, `partially_available`, `available` or `deleted`. Empty when there's no request. | Movies, shows, seasons, episodes |

### Episode media

These variables are in the **Episode Media** and **Show Raw Values** groups. They only work when **Use episode files for quality badges** is turned on for the library. See [Episode Scanning](Episode-Scanning.md), which explains each one.

| Variable | What it contains | Applies to |
|----------|------------------|------------|
| **Episode Count**, **4K Episode Count**, **4K Episode %**, **HDR Episode Count**, **HDR Episode %**, **DV Episode Count**, **DV Episode %** | Counts and percentages over the episodes Agregarr scanned. | TV shows and seasons |
| **HD Episode Count**, **HD Episode %**, **SD Episode Count**, **SD Episode %**, **Unknown Resolution Episode Count** | Episodes by resolution group. 4K, HD, SD and unknown add up to **Episode Count**. See [how resolutions are grouped](Episode-Scanning.md#how-values-are-rolled-up). | TV shows and seasons |
| **Multi-Version Episode Count** | How many episodes have more than one version, for example `3`. A show leaves out Specials. A Specials season has no count. | TV shows and seasons |
| **Media Source** | `aggregated` when the poster used the episode roll-up, `show` when it used Plex's show details. | TV shows and seasons |
| **Last Episode Added Date** | The date the newest episode was added to Plex, including Specials. | TV shows |
| **Days Since Last Episode Added** | Days since that date, for example `3`. | TV shows |
| **Show Resolution (Raw)**, **Show HDR (Raw)**, **Show DV (Raw)**, **Show DV Profile (Raw)**, **Show Audio Codec (Raw)**, **Show Audio Channels (Raw)**, **Show Video Codec (Raw)**, **Show Bit Depth (Raw)** | Plex's own show-level values, before the episode roll-up. | TV shows |
