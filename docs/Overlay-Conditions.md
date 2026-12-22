# Overlay Conditions

Show/hide rules run at render time. There are three kinds: **application conditions** on overlay templates decide whether a template applies to an item, **element conditions** on overlay templates decide whether one element of a template is drawn, and **element conditions** on poster templates decide whether an element appears for a collection. No condition means it always applies.

## Overlay templates

In the overlay template editor, find **Application Condition** and click **Edit Conditions**. This opens the **Edit Application Conditions** window. Tick the **Always apply (no condition)** box to add rules. Its label changes to **Only apply when:** and the rule builder appears with one rule, `Days Until Release` `greater than or equal` `0`. Untick it to go back to always applying.

![Edit Application Conditions with two rules](images/overlay-conditions.png)

Rules are split into sections. **Add Rule** adds another rule to the current section, and the bin icon removes one. **Add Section** creates a new section, and **Remove Section** removes one (it appears once there are two or more). Drag a rule by its handle to reorder it within its section. The **AND** / **OR** choices between rules stay where they are when you drag.

Rules within a section use **AND** or **OR** between each pair, with **AND** as the default. Sections use **AND** or **OR** as well, but default to **OR**. Everything is read left to right with no precedence: `A AND B OR C` means `(A AND B) OR C`. If you need `A AND (B OR C)`, put `A` in one section and `B OR C` in another, joined by **AND**. A section with no rules matches every item, so remove empty sections.

Each rule has a field, operator, and value. The dropdown groups fields like this:

| Group | Examples |
|-------|----------|
| TMDB Data | **Title**, **Year**, **Genre**, **Network (TV)**, **Streaming Provider**, **TMDB Status (TV)** |
| Plex Data | **Versions**, **Has Multiple Versions**, **Resolution**, **HDR**, **HDR10+**, **Dolby Vision**, **Audio Format**, **Audio Profile**, **Edition**, **File Path**, **Days Since Added** |
| Ratings | **IMDb Rating**, **RT Critics Score**, **Is IMDb Top 250**, **Plex User Rating** |
| Collections | **Collection** (membership in an Agregarr or Plex collection) |
| Status | **Media Type (movie/show)**, **Days Until Release**, **Release Date Is Estimated**, **Downloaded**, **Is Monitored**, **Total Seasons (TV)**, **Missing Episode Count (TV)**, **Radarr Tags**, **Plex Label**, **Days Until Maintainerr Action** |
| Episode Media | **4K Episode %**, **HD Episode Count**, **SD Episode Count**, **HDR Episode Count**, **Multi-Version Episode Count**, **Days Since Last Episode Added**, **Show Resolution (Raw)**, **Show HDR (Raw)** |
| Seerr | **Seerr Requested**, **Seerr Request Status**, **Seerr Requested Seasons (TV)**, **Seerr Pending Season Count (TV)**, **Seerr Approved Season Count (TV)**, **Seerr Media Status**, and the same fields for 4K requests (**Seerr 4K Request Status** and so on) |

The **Status** group also contains the movie release date fields: **Theatrical Release Date (Movies)**, **Digital Release Date (Movies)**, **Physical Release Date (Movies)**, the matching **Days Since ... Release** fields, **Days Since Home Release** and **Release Date Source (digital/physical/estimate)**. Release dates are stored as `YYYY-MM-DD`, so **begins with** `2026-12` matches December 2026. Days-since values go negative before the date. To test how long ago something was added or played, use **Days Since Added**, **Days Since Last Played** or **Days Since Last Episode Added**. [Overlay Variables](Overlay-Variables.md) lists what each field contains.

The **Status** group also includes the Sonarr episode fields, such as **Episodes Airing Today (TV)**, **Days Until Next Finale (TV)** and **Next Finale Type (TV)**. These work on show, season and episode artwork, and each one covers only that show, season or episode. Fields ending in **- Show Poster**, **- Season Poster** or **- Episode** only have a value on that artwork. See [Overlay Variables](Overlay-Variables.md#episodes-airing-today-last-aired-and-finales-also-in-the-coming-soon-group). **Next Episode Already Downloaded (TV) - Show Poster** and **Next Season Premiere Already Downloaded (TV) - Show Poster** are yes/no fields; use **not equals** **true** to hide a countdown for something you already have, since shows Sonarr doesn't track have no value. For the finale type, use **equals** (`Next Finale Type (TV)` `equals` `series`). A **not equals** rule also matches items with no finale flagged because the field is absent for those items.

### Operators

Available operators are **equals**, **not equals**, **greater than**, **greater than or equal**, **less than**, **less than or equal**, **contains**, **does not contain**, **regex**, **begins with**, **ends with**, **in** and **exists**. Each field only shows the operators that work for it:

- Number fields, such as **IMDb Rating**, **Total Seasons (TV)** and the counts and percentages in the **Episode Media** group, take **equals**, **not equals**, the greater-than and less-than operators, **in** and **exists**.
- Yes/no fields such as **HDR**, **Show HDR (Raw)** and **Downloaded** use **equals** or **not equals** with a **true** / **false** value.
- **Collection** and **Plex Label** support **equals** and **not equals**, with the value picked from a list. **Radarr Tags** and **Sonarr Tags** also pick their value from a list.
- Text fields take every operator except greater-than and less-than.

Text matching ignores case. **regex** matches anywhere in the text unless you anchor it with `^` and `$`, and a pattern with a mistake in it never matches. With **in**, enter a comma-separated list such as `4k, 1080`. Spaces around the items don't matter. If a value contains a comma, **in** can't match it. If you change the operator, the value is converted to suit it, so check it before saving.

Fields that hold a list, such as **Radarr Tags**, **Audio Languages (All)**, **Subtitle Languages**, **Collection**, **Plex Label** and **Seerr Requested Seasons (TV)**, match when any item in the list matches. **not equals** and **does not contain** match only when no item does. **Collection** only counts collections that exist in Plex.

A rule fails when the item has no value for that field, apart from a few exceptions. **not equals** and **does not contain** match an absent field, while **exists** matches when set to `false`.

### Items with more than one version

Plex can hold two or more versions of the same movie or episode, for example an upgrade you kept next to the original. **Versions** is the number of versions Plex lists for the item, and **Has Multiple Versions** is a yes/no field that is true when that number is above 1. Two 1080p copies count as 2, the same as Plex's own duplicate filter.

To match items with several versions, use `Has Multiple Versions` `equals` `true`, or `Versions` `greater than` `1`. Don't use `Versions` `not equals` `1`. When an item has no value for a field, most rules don't match it, but **not equals** does. Show and season posters never have a **Versions** value, so that rule would match every one of them. **greater than** and **Has Multiple Versions** don't have that problem.

Movies and episodes get **Versions** from their own files. Show and season posters have no files, so they use **Has Multiple Versions** and **Multi-Version Episode Count** instead. These come from Episode Scanning, so turn on **Use episode files for quality badges** for the library. A show is true when any of its episodes (Specials left out) has more than one version. A season is true when one of its own episodes does. Season 0 (Specials) never gets a count. **Multi-Version Episode Count** is the number of such episodes. Until the first scan finishes, or when scanning is off, these fields are empty and rules on them don't match. **Test Specific Media** doesn't run the scan, so check show and season posters after a full sync. For a ready-made badge, see [Overlay Examples](Overlay-Examples.md#badge-items-with-more-than-one-version).

On movie posters and episode cards, the other file details, such as **Resolution** and **Audio Format**, still describe the first version only. On show and season posters, [Episode Scanning](Episode-Scanning.md) instead rolls up **Resolution**, **HDR**, **Dolby Vision**, **HDR10+**, the video and audio codecs, **Audio Channels** and **Bit Depth** from each episode's highest-resolution version. **Audio Format** isn't rolled up.

### Seerr requests

The **Seerr** fields come from Seerr's request list, so they show whether someone asked for a title and where that request is up to. They are separate from download activity and from what's in Plex. They need Seerr connected under [Seerr](services/seerr.md).

- **Seerr Requested** is true when at least one request covers the item, even a declined one.
- **Seerr Request Status** is `pending`, `approved`, `declined`, `failed`, `completed` or `none`. Seerr moves a request, and each requested season, to `completed` when it sees the title become available. Older movie requests can stay at `approved` long after the movie arrived.
- **Seerr Requested Seasons (TV)** lists the requested season numbers. Declined seasons are left out.
- **Seerr Pending Season Count (TV)** and **Seerr Approved Season Count (TV)** count the seasons waiting for approval, and the seasons approved but not completed yet.
- **Seerr Media Status** is Seerr's own availability for a requested item: `unknown`, `pending`, `processing`, `partially_available`, `available` or `deleted`. **Seerr 4K Media Status** is the same for the 4K copy. On season and episode artwork, both describe the whole show. They're empty when no request, normal or 4K, covers the item.
- The other fields each have a 4K twin (**Seerr 4K Requested**, **Seerr 4K Request Status** and so on) that reads only 4K requests. The plain ones read only normal requests.

Requests are matched to items by TMDB ID and media type, and cover every Seerr user's requests, including the ones Agregarr makes through auto-request. A show poster reads every requested season. A season poster or episode card reads only the requests for its own season, plus any request that doesn't list seasons. Items with no TMDB ID in Plex can't be matched, so their Seerr fields are empty, and a **not equals** rule matches them. When an item has more than one request or requested season, the status is the first of `pending`, `approved`, `failed`, `completed`, `declined` that any of them has.

To mark anything waiting for approval:

```
Seerr Request Status equals pending
```

To mark shows with an approved season you're still waiting on:

```
Media Type (movie/show) equals show
AND Seerr Approved Season Count (TV) greater than 0
```

Use the count rather than **Seerr Request Status** for that: a show with one season pending and another approved reads `pending`. A season moves to `completed` when Seerr's own Plex sync sees the whole season, so seasons that haven't aired or are partly downloaded still count, and there can be a short lag.

To mark approved movies you're still waiting on:

```
Media Type (movie/show) equals movie
AND Seerr Request Status equals approved
AND Seerr Media Status not equals available
```

The last rule leaves out older requests that still say `approved` for a movie you already have. Don't add it to the show rule: Seerr can call a show available while a newly approved season is still missing.

Agregarr reads the request list once per overlay run, and only when an enabled template uses a Seerr field. Libraries whose templates don't use them make no Seerr calls. The list is kept for 10 minutes and shared with **Test Specific Media**, so a request made in that time may not show yet. A collection sync reads it fresh.

If Seerr can't be reached, or sends back an incomplete list, Agregarr leaves artwork as it is for that run, so a badge isn't removed just because Seerr was down. That covers every poster of the same kind (main, season or episode) in a library where a template for that kind uses a Seerr field. The same happens to a season or episode when Plex doesn't return its show for that run.

With no Seerr connected, the fields are empty, so only **not equals**, **does not contain** and **exists** `false` rules match. **Test Specific Media** shows the values under **Condition Evaluation:**. If Seerr can't be reached there, the test still runs and the Seerr fields show as `(actual: missing)`.

### Season complete

This marks a season that has finished airing. It's for season posters:

```
Season Release Status (TV) - Season Poster equals complete
```

Use **equals** `complete`, not **not equals** `airing`. A **not equals** rule also matches seasons with no value, including every season of a show Sonarr doesn't track.

The status is empty when every listed episode has aired but Sonarr flags no season or series finale and no later season has started. That season gets no badge until one of those changes. See [how completion is worked out](Overlay-Variables.md#season-completion-and-missing-episodes).

### More seasons can be requested

This marks a show you have some of, with at least one released season where Sonarr has none of the episodes that have aired. It's for show posters:

```
Released Seasons Missing (TV) - Show Poster greater than 0
AND Downloaded equals true
```

The second rule leaves out shows Sonarr has no files for at all. A season counts as released once its first episode airs, and it counts whether Sonarr monitors it or not, so this includes seasons Sonarr is already waiting on.

Both recipes only work for shows Sonarr tracks. Season posters are matched by Plex's season number, so a show that Plex numbers differently from Sonarr can get the wrong result.

### Example and testing

Example, a NEW banner shown only on recent movies:

```
Media Type (movie/show) equals movie
AND Days Since Release (incl. release day) less than or equal 14
```

**Testing:** On the Overlay Templates tab, **Test Specific Media** runs every template enabled for that item's library against a real library item. Expand a template to see **Condition Evaluation:**. Each rule shows its field, operator and value, the **AND** / **OR** before it, whether it matched, and the item's value as `(actual: value)`. A missing field appears as `(actual: missing)`. On a show library with [Episode Scanning](Episode-Scanning.md) on, the test uses the latest scan results, the same as a sync. The result poster also applies element conditions, which aren't listed under **Condition Evaluation:**.

---

## Overlay template elements

Any element in an overlay template can have its own condition. Use this to put several versions of a badge in one template, for example a gold 4K label and a white 1080 label in the same spot, or a release ribbon that reads **TODAY**, **TOMORROW** or a countdown depending on the date.

Select the element, scroll to the bottom of its **Properties**, and click **Edit Conditions** next to **Show conditionally**. This opens **Edit Element Conditions**. Tick **Always show (no condition)** to add rules, and its label changes to **Only show when:**. The window works like the template's **Edit Application Conditions**, with the same fields, operators, sections and **AND** / **OR**. Elements with a condition are marked in the layer list. Untick **Only show when:** to remove the condition.

The element is drawn only when the template applies to the item and the element's own condition matches. On the editor canvas, elements whose condition doesn't match the preview poster are hidden, except the selected element, which is shown faded so you can still edit it. The editor checks conditions against a sample item: 4K, HDR and Dolby Vision, 7.1 audio, 14 days until release, next episode in 32 days and 5 days until Maintainerr acts, with the real title and ratings of the preview poster shown. The image on the template's card uses the same sample. Use **Test Specific Media** to see the other versions on real items.

**Check Layout** knows that two elements can never show together when their conditions rule each other out, for example `Resolution equals 4K` and `Resolution equals 1080`, or `IMDb Rating greater than or equal 8` and `IMDb Rating less than 6`, and doesn't warn about them overlapping.

**Variables:** A template can hold only one **Variable** element without a condition. You can add more Variable elements as long as each has a condition. When a Variable's field has no value for an item, the whole template is skipped for that item, tiles included. A Variable whose condition doesn't match doesn't count, so give each version of a text its own condition and only the one that shows needs its data.

For a worked example, see [One banner that changes its wording](Overlay-Examples.md#one-banner-that-changes-its-wording).

---

## Poster template elements

Each element in the poster template editor has a **Show conditionally** checkbox. Ticking it adds a rule for **Subtype**, and the element stays hidden until you enter a value. Rules use AND. Click **Add rule** to add more, and the bin icon removes one.

| Field | Values |
|-------|--------|
| Collection Type | the collection's source, as chosen in the collection form, such as `plex`, `trakt`, `imdb`, `letterboxd`, `tmdb`, `networks`, `multi-source`, `comingsoon` |
| Subtype | e.g. `genre`, `decade`, `contentRating` |
| Media Type | `movie` / `tv` |
| Name | collection name |
| Item Count | number of items in the collection |

Available operators are = / ≠ / contains. Item Count uses = / ≠ and > ≥ < ≤ instead of contains.

For example, show item-count text only on large collections with `Item Count ≥ 10`. For a movie-only badge, use `Media Type = movie`.

**Preview:** Conditions update live on the editor canvas after you choose a preview collection, using the same values as the finished poster. Without a preview collection, every element shows.
