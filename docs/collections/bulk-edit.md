# Change many collections at once

Use **Bulk Edit** to apply the same options to a group of collections without opening each form. It works with Agregarr collections, Plex default hubs and Pre-Existing collections.

## Before you start

- At least two collections you want to change the same way.
- The setting you want to change, and its column name. **Bulk Edit** uses a table and some column names differ from the labels on the collection form. See [Columns with a different name](#columns-with-a-different-name).
- There's no undo. **Save Changes** writes the changes straight away.

## Set it up

1. Click **Bulk Edit** in a library's header on **Home**, **Recommended** or **Library**. You can also use the button at the top of **All Collections**.

    **Check:** a window titled **Bulk Edit Collections** opens with one row per item and one column per setting. Whichever header you use, the button opens the same window with every library in it.

    === "Desktop"

        ![Bulk Edit Collections with the filters, a table of settings and the Edit Selected row](../images/bulk-edit-table.png)

    === "Phone"

        ![Bulk Edit Collections on a phone, scrolled sideways](../images/bulk-edit-table-phone.png)

2. Narrow the list. The type list opens on **Agregarr Collections**. Change it to **Plex Hubs** or **Pre-existing Collections** to edit those instead. The library list starts on **All Libraries**.
3. Tick the rows you want to change. Click **Select All** to tick every row currently listed.

    **Check:** a count reads "N selected".

4. Use the **Edit Selected** row at the bottom to set a value under each column you want to change. Leave the other columns on **-** or empty.
5. Click **Save Changes**.

    **Check:** a message says "Successfully updated N collection(s)". The window stays open and the **Edit Selected** row clears.

6. Click **Close**, then **Sync Collections**.

**Check:** each changed row shows the red **Needs Sync** arrow until the sync finishes, then shows a tick.

## Check it worked

Open one of the collections with **Edit**. The option you changed has the value you set. Visibility and name changes appear in Plex after the sync runs.

## Add or remove "Collection" from names

The **Collection Suffix** column works on Pre-Existing collections only. It's the last column.

1. Change the type list to **Pre-existing Collections** and tick the rows.
2. In the **Edit Selected** row, under **Collection Suffix**, pick **Leave As Is**, **Remove " Collection"** or **Add " Collection"**.
3. Click **Save Changes**, then **Close**, then **Sync Collections**.

    **Check:** the column reads **Leave**, **Remove** or **Add** for each row. Plex shows the new names once the sync finishes.

Collections linked to a ticked row change too. **Leave As Is** stops further renaming. It doesn't undo an earlier rename. For names that are already taken or refused by Plex, see [Collection Suffix](form/basics.md#collection-suffix).

## Reset sort titles

**Reset Sort Titles (N)** clears the sort titles you typed in Agregarr, and replaces the ones on Pre-Existing collections. It acts straight away, without **Save Changes**, and ignores the **Edit Selected** row. There's no undo.

1. Tick the rows you want to reset.
2. Click **Reset Sort Titles (N)**. N is the number of ticked rows it can reset, including ticked rows the filters are hiding.

    **Check:** your browser asks "Reset N sort titles? Sort titles set in Plex or by another tool on pre-existing collections will be replaced."

3. Click **OK**.

    **Check:** a message says "Sort titles reset for N collection(s). Plex updates on the next sync."

4. Click **Close**, then **Sync Collections**.

**Check:** once the sync finishes, open a reset collection in Plex and look at its sort title.

??? note "What Reset changes"
    - **Agregarr collections:** any **Sort Title** you typed is cleared. A promoted collection gets its numbered sort title back. A collection in the A-Z section goes back to sorting by its name. If you never typed a **Sort Title** for it in Agregarr, a sort title set in Plex can stay. To replace one that's stuck, type a different **Sort Title** on the collection form and save, then clear the box, save again and sync.
    - **Pre-Existing collections:** the sort title is replaced, including one set by hand in Plex or by another tool. A promoted collection gets its numbered sort title. Others sort by name, following [Collection Sort Format](name-collections.md#collection-sort-format).
    - **Groups that share a sort title:** the shared base is cleared. Collections in the A-Z section go back to sorting under their own names. See [Sort title for groups](name-collections.md#sort-title-for-groups).
    - **Linked collections:** resetting one also resets the collections linked to it.

??? note "Rows Reset leaves out"
    Plex hubs are never counted. Neither are Pre-Existing collections that are excluded from ordering, or that Agregarr has no Plex collection for. The button is hidden when no ticked row can be reset, and while a save is finishing.

## Fit the table to your screen

Columns start at a width that suits their contents. Long names are cut off; hover over one to read it.

- Drag the divider at the right of a column heading to resize the column.
- Double-click the divider to fit that column again.
- Click **Reset Column Widths** to fit them all. The button appears once you've resized a column.

Your browser remembers the widths you set.

## Columns with a different name

The main columns are **Users Home**, **Server Owner Home**, **Library Recommended**, **Max Items**, **Download Method**, **Request Missing Movies**, **Request Missing TV Shows**, **Create Smart Collection** and **Collection Suffix**. Those match the collection form. **Create Smart Collection** doesn't change **Filter to Unwatched Items Only**. These ones use different names:

- **Sort Order** is **Item Order** on the form.
- **Randomize Home Order** is **Shuffle position on Home/Recommended screens**.
- **Max Position to Process** is **Skip item if position in list is greater than**.

See [Collection pages](pages.md#bulk-edit-collections) for the full list and the values each column accepts.
<!-- OPEN: M11 -->

## Variations

??? note "Hubs and Pre-Existing collections"
    **Users Home**, **Server Owner Home**, **Library Recommended** and **Randomize Home Order** apply to both. **Collection Suffix** applies to Pre-Existing collections only. Agregarr skips the other columns for these rows. **Reset Sort Titles (N)** works on Pre-Existing collections, not hubs.

??? note "Collections in a rotation"
    Visibility and **Randomize Home Order** changes are saved as the collection's own settings. While the collection is in a rotation, the rotation's own Home settings apply instead; its own values come back when it leaves the rotation. See [Rotation](../appear/rotation.md).

??? note "Clear a number"
    Type a number in a box in the **Edit Selected** row, then empty the box and click **Save Changes**. Each ticked collection loses that setting. This works for **Max Items**, **Max Seasons to Request**, **Seasons Per Show Limit**, **Max Position to Process**, **Minimum Year**, **Minimum IMDb Rating**, **Minimum RT Rating** and **Minimum RT Audience Rating**. **Season Grab Order** clears the same way when you pick a value and then pick **-** again. Plex hubs and pre-existing collections never receive a clear.

??? note "Sort the table"
    Click a column heading to sort by it. Click it again to reverse the order.

## What it doesn't do

- It doesn't change sources, libraries, posters or time restrictions. Open the collection to change those.
- It doesn't let you type a name or **Sort Title**. It can only add or remove " Collection" on Pre-Existing names, and reset sort titles.
- It doesn't delete or hide anything.
- It doesn't send changes to Plex. The sync does that.

## If it didn't work

- **Save Changes is greyed out.** No rows are ticked.
- **A message says "Failed to update NAME:" with an error.** That collection didn't save. The others did. Open it with **Edit** and save it there to see the cause.
- **A hub or Pre-Existing collection isn't in the list.** The type list is set to **Agregarr Collections**. Change it.
- **A column does nothing for a row.** The column is faded for that row because the setting doesn't apply to that kind of item.
- **A warning says "Couldn't save this collection's own visibility setting."** The collection is in a rotation and its own setting didn't save, so the old value comes back when it leaves the rotation. Try the change again.

## Related

- [Collection pages](pages.md#bulk-edit-collections)
- [Collection form](form/basics.md)
- [Visibility and time restrictions](form/visibility.md)
- [Rotation](../appear/rotation.md)
