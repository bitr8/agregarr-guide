# Overlay sets

## How overlay sets work

An overlay set groups overlay templates that are designed to work together. For example, a score, format badge, and banner can each use their own part of the poster without covering the others.

Each set comes as one file containing:

- The templates and their art
- Their stacking order
- The media types each template supports, such as movies or TV shows

The file doesn't contain or name any of your Plex libraries.

Open **Posters** > **Poster Overlays** > **Overlay Templates** to find your sets. Each imported set has its own chip above the template grid.


## Ready-made sets

Three sets are ready to download. All three support movies and TV shows.

[**Selvedge**](https://github.com/bitr8/agregarr-guide/releases/download/sets-r1/selvedge.overlayset.zip) keeps everything on the poster's edge. A ribbon hangs from the top-left corner with the score, resolution, HDR, and audio. A flag appears along the top when the item has a release, availability, or leaving-soon date to show.

![Selvedge examples](images/selvedge-examples.jpg)

[**Atelier**](https://github.com/bitr8/agregarr-guide/releases/download/sets-r1/atelier.overlayset.zip) puts one large score on the right edge, a format rail at the top-left, and a banner along the bottom when there's news, such as coming, leaving, or awaiting.

![Atelier examples](images/atelier-examples.jpg)

[**Quiet Glass**](https://github.com/bitr8/agregarr-guide/releases/download/sets-r1/quiet-glass.overlayset.zip) uses dark glass chips with a single gold accent, a colour-banded IMDb tile, and a slim ribbon along the bottom for release and leaving dates.

![Quiet Glass examples](images/quiet-glass-examples.jpg)

Press a set's name above to download it. The sets live in this guide rather than in Agregarr releases, so a fix to a set can appear here at any time.

You can also use one as the base for your own design. Import the set, press **Duplicate** on the closest template, then edit the copy.

That copy is detached from the set. Set updates won't change it, and it isn't backed up unless you export it yourself.

## Import a set

1. Open **Overlay Templates**, then press **Import**.
2. Pick the file. **Import** accepts either a single template (`.zip`) or a complete set (`.overlayset.zip`).
3. For a set, the **Import overlay set** dialog opens. It shows the set name, revision, and every template marked **New**. Untick any templates you don't want. At least one must remain ticked. If none are ticked, nothing is imported and no set chip appears.
4. If a template needs a font you don't have, the dialog lists it. See "A font warning" below.
5. If a template refers to collections from the Agregarr install it was exported from, the dialog lists them. Those parts of the template won't appear on your install. Everything else works as normal.
6. Press **Import**.

Once the import finishes:

- A chip for the set appears above the grid, such as **Atelier**, with a small stack icon. Set chips are separate from ordinary tag chips. If you already have a tag called Atelier, both chips appear, and the stack icon identifies the set. If two installed sets have the same name, each chip also shows a short set ID.
- Every template in the set shows a badge with the set name.
- Season and episode templates remain season and episode templates.
- Art such as Atelier's band and rail icons is imported with the set and appears in the editor straight away.

Your posters don't change at this point. Importing doesn't touch a library or start a sync. The templates remain ready to use until you apply the set.

Single templates still import as before, with the message "Overlay template imported successfully". Files exported from older Agregarr releases still import.

The three ready-made sets only use data available on every install, such as IMDb Top 250 and Rotten Tomatoes Verified Hot. They won't produce a collections warning.

## Apply a set to a library

1. Pick the set chip. A set bar appears above the grid, for example:

   **Atelier · r3 · 14 templates · 2 edited by you**

   **Apply to library…** · **Export set** · **Export as new set…** · **Import newer…** · **Remove set…**

2. Press **Apply to library…**.
3. Under **Library**, pick a library. Only libraries supported by the set's templates are listed. A movie-only set won't offer a TV library. If the list is empty, the set has no templates for any of your library types.
4. Tick **Turn off the other templates on this library** to show only this set. Existing templates stay in the library's list but are turned off. You can turn them back on through **Configure Overlays**. Nothing is removed. Leave this unticked to keep your current templates enabled. The set is placed above them in the stacking order, so it may cover them.
5. **Also enable season/episode artwork** appears only when an on-by-default template draws on season posters or episode cards, and the library doesn't process that artwork yet. Tick it to add the artwork to the library's **Full sync** scope. If you leave it unticked, those templates remain enabled, but syncs skip them until the artwork is added.
6. Check the estimate below the options, such as "Re-renders about 1,240 posters on the next sync."
7. Press **Apply**.

The dialog then reports what it did. For example: "Applied Atelier to Movies: 6 enabled, 2 opt-in templates added but left off, 5 others turned off."

The set is placed above your existing templates as one block, using its own order. To use any opt-in templates, turn them on through **Configure Overlays**.

Posters update during the library's next overlay sync. To run one now, open **Library Configuration**, find the library card, such as **Movies** or **TV Shows**, then press **Sync**.

Press **Fine-tune order** to open **Configure Overlays** for that library. From there, you can drag templates into a different order or enable opt-in templates. Press **Done** to close the dialog.

For multiple libraries, apply the set to each library separately.

Applying the same set again doesn't create duplicates. It moves the set's block back to the top in the set's order while keeping the on and off choices you've made for its templates.


## Update a set

When a fixed revision is available, download it and import it as an update. Templates you've edited are kept unless you choose to replace them.

1. Pick the set chip, then press **Import newer…** in the set bar.
2. Pick the new file. The dialog shows what will happen to each template:
   - **Unchanged**: nothing changes.
   - **Update**: you haven't edited this template, so it's updated in place. Untick it to skip the update.
   - **update skipped: edited by you**: you've changed the template since importing it, so your version is kept.
   - **New**: the set contains a template that wasn't in the earlier revision. Untick it to skip that template.
   - **Retired: no longer in this set**: the template was removed from the set. Your copy stays exactly as it is.
3. Press **Import**.

Updated templates keep their position in every library where they're used. Their template IDs don't change, so unchanged templates shouldn't cause re-renders. Changed templates re-render the posters they draw on during the next sync.

For each edited template, the summary provides two options:

- **Replace with set version** replaces your edited template with the set's version. It stays in the same position on the same libraries. Agregarr asks for confirmation because your changes to that template will be lost.
- **Import as a copy** keeps your version and adds the set's version as an ordinary template, with a name such as "Atelier · Laurels (set r4)". The copy isn't linked to the set.

Changing a template's name or description doesn't count as an edit. Those templates still update and keep your name.

New templates from a later revision aren't added to libraries automatically. The summary shows: "New templates aren't on any library yet. Apply the set again to add them."

Updating a set never deletes a template. Retired templates continue working on their current libraries and show a **Retired** badge on the template card. Turn them off or delete them when you're ready.

Importing the revision you already have doesn't change anything. The exception is a set template you previously deleted. Agregarr offers it again as **New**. Deleting the original removed it from every library, so the restored template won't be added to any library until you apply the set again.

You can import an older revision, but it takes a deliberate extra step. The dialog warns: "This is revision 2 of Atelier. You have revision 3." It also lists what would change. Nothing is replaced unless you press **Import older revision**. Templates you've edited are still kept.

## Create and export a set

1. On **Overlay Templates**, press **Export set…**.
2. Enter a **Set name**, such as Lounge.
3. Under **Templates**, tick the templates to include. Built-in templates can't be added to a set and show "Built-in template. Duplicate it first." A template can belong to only one installed set. Templates that already belong to another set show "Already in {set}. Duplicate it first."
4. Under **Order**, drag the templates into their stacking order. As with **Configure Overlays**, templates at the top draw on top.
5. For each template, choose **Movies**, **TV shows**, or both. Then choose **On by default** or **Opt-in**. Agregarr suggests these values from your current libraries: every library type using the template, its lowest position in any library's order, and on by default if the template is enabled in any library. Check the suggestions before exporting.
6. **Fonts used** lists the fonts required by the templates. Fonts aren't included in the exported file. If the set uses a font you installed yourself, tell anyone using the set where to get it.
7. Press **Export**. Agregarr creates a file such as `lounge.overlayset.zip`.

**Revision** shows the revision number that will be stored in the file. New sets start at revision 1.

To publish a fix for an existing set, pick its chip and press **Export set** in the set bar. The dialog opens with the existing details filled in, keeps the set identity, and proposes the next revision. Anyone with an earlier revision can then update through **Import newer…**.

The new revision is recorded only after the export finishes. This also works for imported sets such as Atelier.

To make your own set from one you've imported, press **Export as new set…** instead. Agregarr creates a separate set at revision 1, so it won't be treated as an update to the original.

Uploaded icons and art are included in the file. Built-in icons, including Rotten Tomatoes and network logos, aren't included because every Agregarr install already has them.

If a template uses one of your collections, the file records that reference. People importing the set are warned that the affected part won't appear on their install.

## Remove a set

1. Pick the set chip, then press **Remove set…**.
2. Choose what to remove:
   - **Take it off libraries**: tick the libraries. The set's templates are removed from those libraries' lists. The set remains installed and can be applied again later.
   - **Uninstall the set**: removes the chip and set bar. The templates lose their link to the set.
3. When uninstalling, choose what happens to the templates:
   - **Keep them as ordinary templates** is the default. The templates stay on their libraries and continue working, but they no longer receive set updates.
   - **Delete them** removes the templates and takes them off every library.
4. Press **Remove**.

Templates created with **Duplicate** aren't linked to the set, so removing the set doesn't affect them.

To remove a set from one library by hand, open **Configure Overlays**, turn off the set's templates, then press **Save Configuration**.

## Using overlay sets on a phone

Importing, the set bar, and the apply dialog work on a phone. The apply dialog switches to one column, so you can pick a library and apply a set from the couch.

You can also fine-tune the order through **Configure Overlays** on a phone, though dragging a long list is easier on a desktop. Editing templates and exporting sets require a desktop-width screen.

## Troubleshooting

### An icon is missing after import

- Was the template imported using an Agregarr release from before overlay sets? Those releases could import a template without its bundled icons. Delete that copy and import the file again. Deleting a template also removes it from every library, so apply the set again to each library that used it.
- Does the template use a built-in icon that isn't available in your Agregarr release? Update Agregarr, then check the template again.
- If a fresh import of one of the three ready-made sets still has a missing icon, open an issue on the Agregarr GitHub and include the set name and template name. For a set made by someone else, contact its author.

### My posters haven't changed

- Importing a set doesn't change posters. Apply the set to a library first.
- If the set is applied but no sync has run since, press **Sync** on the library card in **Library Configuration**.
- Some templates only appear when there's relevant data. A Top 250 badge only appears on Top 250 films, while a leaving banner only appears on items that are leaving. Check the template's **Application Condition**.
- The template may be opt-in and still turned off. Check **Configure Overlays** for the library.
- If the import dialog listed collections from another install, the parts of the template using those collections won't appear.

### I've got templates that look like duplicates

- You may have imported the same templates earlier as single files. Those copies have no set badge and may end with "(1)".
- A copy made with **Duplicate** ends with "(Copy)" and has no set badge.
- A copy made with **Import as a copy** during an update ends with "(set r4)" or something similar.
- The set may have retired a template and added a replacement. The old template has a **Retired** badge.

Keep the templates with the set badge. Before deleting the others, open **Configure Overlays** for each library and check that none of them is still in use.

### A font warning

"Font not installed: Nope Sans. Templates that use it will draw in a fallback font."

The three ready-made sets only use fonts included with Agregarr, so this warning only appears for sets made by someone else.

Get the font from the set's author, place the `.ttf` or `.otf` file in the `fonts` folder inside your Agregarr config folder, then restart Agregarr. If you're running Agregarr in Docker, restart the container.

The templates use the font once it's installed. You don't need to import the set again.

### "This set needs season artwork"

This message appears in the apply dialog when an on-by-default template draws on season posters or episode cards, and the library doesn't currently process that artwork.

Tick **Also enable season/episode artwork**, or add **Season posters** or **Episode cards** to the library's **Sync scope** yourself through **Configure Overlays**.

Either option changes what future syncs process. It doesn't start a sync.

Atelier's season and episode templates are opt-in. With Atelier, the existing **Configure Overlays** warning appears when you enable one there instead.

### "This file isn't an overlay template or overlay set"

Agregarr doesn't recognise the file. The file may be damaged, or it may be another kind of zip. Download it again.

### "This set was made with a newer version of Agregarr"

Update Agregarr, then import the set again.

## Limits

- Each file contains one set.
- A set is applied to one library at a time.
- A template can belong to no more than one installed set.
- Importing never deletes or overwrites your own templates. If one of your templates has the same name, the imported template gets "(1)" on the end.
- Templates you edit stop receiving set updates until you press **Replace with set version**.
- Duplicated templates aren't linked to their set and don't receive updates.
- Applying a set again restores the set's template order. Your on and off choices are kept, but positions you've changed by hand aren't.
- Deleting a template removes it from every library. Restoring it from the set file doesn't add it back to those libraries. Apply the set again to do that.
- References to collections from another install aren't carried across. The affected parts of the template don't appear.
- Set files don't include fonts.
- Built-in templates can't be added to a set.
- Applying a set doesn't start a sync.
- Agregarr doesn't have an in-app gallery. Sets are distributed as files through this guide, or by whoever shared them.
- Agregarr rejects damaged files and unsafe SVG art, but it can't verify who made a set. Only import sets from people you trust.

## Appendix: UI text used by this guide

Only new and changed text is listed below. Existing labels (**Duplicate**, **Configure Overlays**, **Save Configuration**, **Sync**, **Full sync**, **Sync scope**, **Season posters**, **Episode cards**, **Movies**, **TV shows**, **TV Shows** on the library card, **Application Condition**, **Library Configuration**, "Overlay template imported successfully") stay as they are.

| Text | Kind | Where |
| --- | --- | --- |
| Import | Button (replaces "Import Template") | Overlay Templates toolbar |
| Export set… | Button | Overlay Templates toolbar |
| {Set} (with stack icon; short set ID added when two sets share a name) | Chip | Set chips, shown apart from tag chips |
| {Set} · r{N} · {count} templates · {n} edited by you | Set bar heading ("· {n} edited by you" hidden when 0) | Above the grid when a set chip is picked |
| Apply to library… | Button | Set bar |
| Export set | Button | Set bar |
| Export as new set… | Button | Set bar |
| Import newer… | Button | Set bar |
| Remove set… | Button | Set bar |
| {Set} | Badge | Template card in a set |
| Edited | Badge | Template card in a set, edited since import |
| Retired | Badge | Template card no longer in its set |
| Import overlay set | Dialog title | After picking a set file (Import or Import newer…) |
| Revision {N} | Label | Import dialog |
| New | Status | Import dialog row |
| Unchanged | Status | Import dialog row |
| Update | Status | Import dialog row |
| update skipped: edited by you | Status | Import dialog row |
| Retired: no longer in this set | Status | Import dialog row |
| These templates refer to collections from the install they came from: {collections}. Those parts won't show on this install. | Warning | Import dialog, when the file lists collection references |
| Font not installed: {font}. Templates that use it will draw in a fallback font. | Warning | Import dialog |
| Import | Button (disabled when nothing is ticked) | Import dialog |
| This is revision {old} of {Set}. You have revision {current}. | Warning | Import dialog, older revision |
| Import older revision | Button (replaces Import) | Import dialog, older revision |
| Replace with set version | Button | Import summary, edited template row |
| Import as a copy | Button | Import summary, edited template row |
| {Template} (set r{N}) | Template name | Copy made by Import as a copy |
| Replace your edits? | Confirm title | After Replace with set version |
| {Template} goes back to the set's revision {N}. Your changes to it are lost. It stays on the same libraries in the same place. | Confirm body | Replace confirm |
| Replace | Button | Replace confirm |
| New templates aren't on any library yet. Apply the set again to add them. | Message | Import summary, when New templates came in on a re-import |
| This file is {Other}, not {Set}. Use Import on the toolbar instead. | Error | Import newer… with another set's file |
| This file isn't an overlay template or overlay set. | Error | Import of an unrecognised file |
| This set was made with a newer version of Agregarr. Update Agregarr to import it. | Error | Import of an unknown format version |
| Apply {Set} to a library | Dialog title | Apply to library… |
| Library | Field | Apply dialog |
| No libraries match this set's templates. | Empty state | Apply dialog, no compatible library |
| Turn off the other templates on this library | Checkbox | Apply dialog |
| They stay in the list, turned off. | Help text | Under that checkbox |
| This set needs season artwork | Note (or "episode artwork", or "season and episode artwork") | Apply dialog, above the next checkbox |
| Also enable season/episode artwork | Checkbox | Apply dialog, only when needed |
| Re-renders about {N} posters on the next sync. | Estimate | Apply dialog |
| Nothing changes on this library. | Estimate | Apply dialog, when re-applying changes nothing |
| Apply | Button | Apply dialog |
| Applied {Set} to {Library}: {a} enabled, {b} opt-in templates added but left off, {c} others turned off. | Result | Apply dialog after Apply (zero parts left out) |
| Fine-tune order | Button | Apply result, opens Configure Overlays for that library |
| Done | Button | Apply result |
| Export overlay set | Dialog title | Export set…, Export set, Export as new set… |
| Set name | Field | Export dialog |
| Revision | Read-only field | Export dialog |
| Templates | Field | Export dialog |
| Order | Field | Export dialog |
| On by default | Option | Export dialog, per template |
| Opt-in | Option | Export dialog, per template |
| Built-in template. Duplicate it first. | Disabled reason | Export dialog, built-in templates |
| Already in {set}. Duplicate it first. | Disabled reason | Export dialog, template in another set |
| Fonts used | Label | Export dialog |
| Fonts aren't included in the file. | Help text | Under Fonts used |
| Export | Button | Export dialog |
| {name}.overlayset.zip | File name | Exported file |
| Remove {Set} | Dialog title | Remove set… |
| Take it off libraries | Option | Remove dialog |
| Uninstall the set | Option | Remove dialog |
| Keep them as ordinary templates | Option (default) | Remove dialog, when uninstalling |
| Delete them | Option | Remove dialog, when uninstalling |
| Remove | Button | Remove dialog |

### Decisions made here rather than in the plan

- ASSUMED: a single template still imports in one step with no review dialog, as today; only sets get the review dialog.
- ASSUMED: Import newer… only accepts a file for that set; another set's file is refused with a pointer to the toolbar Import.
- ASSUMED: apply doesn't start a sync; the guide points at the existing Sync button.
- ASSUMED: the library picker is one library per apply, and lists only libraries whose type the set has templates for.
- ASSUMED: re-applying turns on new on-by-default templates from a newer revision, keeps existing on/off choices, and resets the set's order.
- ASSUMED: "Also enable season/episode artwork" adds to Full sync scope only, not Quick sync.
- ASSUMED: a retired template stays on and working on its libraries, with a Retired badge.
- ASSUMED: "Import as a copy" on an edited template (from design A's conflict choices) sits beside "Replace with set version" in the import summary.
- ASSUMED: "Uninstall the set" with "Keep them as ordinary templates" leaves the templates on their libraries; "Take it off libraries" removes the set's entries from those libraries' lists rather than turning them off.
- ASSUMED: when two installed sets share a name, the chip adds a short set ID.
- ASSUMED: a missing font is fixed by dropping it in `config/fonts` and restarting Agregarr.
- ASSUMED: export and editing are desktop tasks; the export dialog isn't promised to work at phone width.
