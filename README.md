# Workplace Notes

A private, local, single-user place to find and organize Markdown notes. No server, account, installation, or internet connection is needed to run it.

## Get started

1. Save this folder somewhere you can keep it, such as your Documents folder. Do not put your notes inside this program folder.
2. Double-click **Open Workplace Notes.cmd**. Use a current version of Microsoft Edge or Google Chrome. If it opens in another browser, open `index.html` in Edge or Chrome instead.
3. On the home page, select **Choose folder** and choose an organization-approved folder for your notes. Windows may ask you to allow access. To change folders later, open **Settings**, select **...** beside the current folder, choose a folder, and select **Save and close**.
4. On the home page, choose **Add Note** or select a recent note to read it. You can also add existing `.md` files to the chosen folder using File Explorer or your approved Copilot workflow. Select the **Refresh** icon beside Home to update the list without closing your current note or losing edits. Reopen a note to see changes made to it outside the app.

The note, summary, group, and view actions appear after a notes folder is connected.
If a saved folder needs permission again, Home shows **Reconnect** and **Choose folder**.
While the app is connecting to a folder, refreshing its notes, or checking for
updates, a small animated strip appears across the Home action bar. It does
not appear for normal note or summary dialog actions. Reduced-motion browser
settings show a static strip instead.

To add a Copilot summary, save it as a Markdown (`.md`) file in your notes
folder or one of its folder subfolders, then select **Refresh**.
Select **Add Summary** on Home or in a view, then the **Copy Copilot Prompt**
icon beside the description to copy a ready-to-use prompt
for summarizing the current Copilot conversation in detail. Paste it into that session.
For long conversations, provide earlier summaries if Copilot no longer has the
full conversation available; the prompt asks it to identify missing context.
Copy the entire Markdown note Copilot returns, including its metadata comment.
Return to **Add Summary**, paste the note, choose a folder, and select
**Save Markdown**. The Add Summary window opens below the main header over the
action bar, with a compact Markdown field. The app saves the `.md` file and
opens it in preview.
All app dialogs, including Settings, start at the same position below the main
header and stay within the available screen height.
To create a folder while adding a note or summary, select **New folder** beside
the folder selector, enter its name, choose where to create it, and select
**Create folder**. The selected folder is the default parent; choose Home
to create a top-level folder. The new folder is selected automatically. It remains if
you later cancel the note or summary.
Valid metadata fills the note's tags, follow-up, and source fields. If the metadata
is invalid, correct it before saving. Select **Edit** to review or change
the fields. The file name defaults to the first Markdown heading.
The prompt puts known source references in the note itself and asks for dated
timeline entries only when the source explicitly gives a date; Workplace Notes
detects those dates in the saved note body. Only share notes with an
organization-approved Copilot service.

To import an existing Markdown note, open a note, select **Edit**, and drag
one `.md` file onto its editor. Choose a destination folder and select **Import note**. The app
copies it as a separate note, leaves the original unchanged, and does not
overwrite an existing note. If the open note has unsaved changes, choose
whether to discard them and open the imported note or keep editing. If you
keep editing, the imported note remains in the selected folder.
Separately linked pictures or other files are not imported. To add pictures or
attachments to an open note, continue to drop them onto the editor or use the
corresponding toolbar button.

The home page shows up to eight notes, ordered by when their files were last changed. The sidebar groups notes by folder and shows nested folders beneath their parent. Subfolders start collapsed; select a heading to expand or collapse it and its subfolders. Select the folder-plus icon to add a folder, and select a note to open it. The sidebar hides the `.md` extension, but the file name on disk is unchanged. Select the **Home** icon to return to the home page. Folders are folders, including existing nested folders. When creating a note, choose its folder; **Home** is the notes folder itself and the default when starting from the home page. Select the search icon to open or close search and folder filters. Closing clears the search text, but folder and tag filters remain active; the icon is highlighted while open or filtering. Search checks file names, folder names, note contents, tags, and source fields. Existing notes open in a read-only view. Select **Edit** to change the Markdown text, metadata, or pictures, then save changes and select **Preview** to return to reading. Preview does not save changes; it asks before discarding unsaved changes. New notes open in the editor. To move a note, select **Edit**, choose a destination under **Move to**, and select **Move**. The note stays open in its new folder.

To change a note's file name, open it and select the pencil beside its name. Save or discard
unsaved changes first. The app preserves its contents and updates Home groups,
view groups, and supported links inserted by the app.
It reports references or files needing review; link text is not renamed. Other
Markdown link formats may need manual updates. If the rename is interrupted,
check any recovery copy named in the error. As with moves, the collision and
outside-change checks are not atomic against other programs or sync clients.

The sidebar calls the notes folder **Main**. Empty folders have no expand
triangle; a folder containing subfolders can still be expanded. In folder
selectors, the notes folder is called **Home**. A folder actually named
`Main` appears as `Main\` in the sidebar.

Press **Ctrl+Shift+F** or **Ctrl+F** to open note search. Press **Ctrl+Shift+N**
or **Ctrl+Alt+N** to start a new note. Edge and Chrome may use Ctrl+Shift+N to
open a private browser window instead; if so, use Ctrl+Alt+N or **Add Note**.
While editing, select **Save** or press **Ctrl+S** to save changes. Shortcuts do
not override open dialogs.
Select the printer icon on an open note to print it or save it as a PDF. The
printout includes the note title and formatted text, including unsaved edits,
but not the app controls or note details.

Use the formatting toolbar above Note text for H1, H2, and H3 headings, bold, italic, underline, checklists,
block quotes, code, horizontal rules, lists, tables, links, and **Paste from Word**.
The Word icon opens a paste area and converts copied headings, emphasis, links,
lists, and tables to Markdown at the cursor. Select text first to format it; list and heading buttons apply
to the selected lines. Web and email links are clickable in the preview. Web links open in a new tab,
email links open the default email app, and links to notes open inside Workplace
Notes. Unsafe protocols are displayed as text. Underline uses `<u>` tags, which
may display differently in other Markdown viewers.
In Note details, choose Email, Chat, Meeting, AI, or Other under **Source**.
Select a chosen icon again to clear it. Put any source references, such as
the sender, date, or subject, in the note itself. Existing source details remain
in the note's metadata, appear in preview, and are searchable. Existing custom
source names are preserved unless you change the source selection.
On a narrow screen, scroll Note details sideways to see all its fields.
Source fields are stored in the note's metadata.
Use **Insert link** in the toolbar, then choose **Website link** or **Existing
note**. You can switch between them without losing what you entered. For an
existing note, search by name or folder and select a result.
Link text is required for a web address; a note link uses the note's name when
link text is blank.

On Home, drag a folder's grip onto another folder to reorder Favorites,
Follow-ups, Recent notes, and your groups. Drop a folder into a column to move
it there, including an empty column. To use the keyboard, focus a grip and
press the left or right arrow to change columns, or Enter or Space to move it
later within its column. In Settings under **Appearance**, choose 1, 2, 3, 4, or 5
under **Home layout columns**. The Home actions span the columns at the top.
Narrow windows stack the columns. Drag
the handle at the bottom of a folder to change its height; on wider screens,
drag the divider between the columns in the two-column layout to change their widths. The resize handles
also support arrow keys; Home resets the selected size. A group cannot be
resized so small that its first available note is cut off. The column setting,
column positions, order, and sizes are saved in this browser on this computer;
clearing site data may reset them.
In a view, use the same grips to move its panels and groups independently.
Each view starts with the Home layout; once moved, its positions are saved
separately for the selected number of columns in this browser.
Long Follow-up folder paths show their ending with `../` at the beginning;
hover over the path to see the full folder.

Browser or mouse Back returns from a note opened on Home to Home; Forward opens
it again. This also works for notes opened from the sidebar or note links.
Unsaved changes still require confirmation.

Select **Add Group** on Home, enter a name, and choose the notes to show in the
group. Use the pencil button on a group to rename it, change its notes, or delete the
group. Deleting a group does not delete its notes, and a note can appear in
more than one group. Group membership is saved in
`.workplace-notes-settings\.workplace-notes-home.json` in the selected notes
folder; include it in your approved notes-folder backup. The file contains group names and note paths, not
note contents, and needs the same privacy protections as your notes. Moving a
note within the app updates its group entries. If a note is moved or renamed
outside the app, its old group entry is shown as unavailable; edit the group
to remove that entry and choose the note in its new location. Trashed notes
remain in their groups as unavailable until restored or removed from the group.
If group information changes outside the app, refresh before saving group
changes. The check cannot prevent another program changing the file at exactly
the same time. If groups cannot be loaded, select **Home groups unavailable**
on Home for details. The app leaves the file unchanged and disables group
changes until the issue is resolved.

The app keeps these organization files in the reserved
`.workplace-notes-settings` folder, which is not shown as a folder. If the
reserved folder contains other items, or an organization file is found in the
notes folder instead, the app leaves them untouched and reports the problem.
Check the files in File Explorer before continuing. Theme and layout preferences
remain in the browser.

Select **Add View** on Home to make a workspace for one or more folders and
their subfolders. Home includes every folder. A view has its own Favorites,
Follow-ups, Recent notes, groups, and timelines. A new view gets a timeline
for all its selected folders and separate timelines for included subfolders.
When multiple folders are selected, each selected folder also gets its own
timeline. Timeline lists show the folder name without parent names; hover over
it to see the full path. Custom timeline names remain unchanged. These timelines
are created when the view is added; adding folders later does not create more
timelines automatically.
Existing timelines and their names do not change. Add notes, summaries, or
groups from the view. **Add Summary** starts in the view's first available
folder; you can choose a different folder before saving. To keep the note in
the view, choose one of its folders or subfolders. View groups do not change
Home groups or move notes. Deleting a view leaves its notes
untouched and keeps its timelines as standalone timelines.
To change a view or timeline, hover over its name and select the pencil; the
pencil is also available by keyboard and on touch screens. Press Enter in the
view name field to save, or Escape to cancel. A view's name and
folders appear separately below its Add controls.
Saved views share one Views panel on Home, and standalone timelines share one
Timelines panel, apart from the Add buttons. Drag a panel's grip to reorder
it or move it between columns; the same keyboard controls used for other
Home panels work here. Long timeline lists on Home and in views scroll within
their panels; focus a list to scroll it with the keyboard.
Views follow Home's one- through five-column setting. Until arranged separately,
their built-in panels follow Home's positions and order, and view groups
appear in the last column. Drag a view panel's bottom handle or use its arrow
keys to change its height; Home resets it. Sizes are saved in this browser for
each view. Narrow windows stack the columns, as on Home.

Existing standalone timelines remain available on Home. A subfolder timeline
shows notes in that folder and its subfolders; other view timelines use the
view's folders. Standalone timelines
use all notes in the selected folder unless they retain a subfolder scope from
a view. If a scoped folder is missing or no longer included in its view, the
timeline shows a warning. Its heading shows the included folders
in parentheses, or "All folders" when it includes every folder. Timelines automatically show lines in
saved notes containing valid dates such as `2026-03-05` or `3/5/2026`, including
the year. A dated line can be a date reference rather than a separate occurrence.
Select a timeline item to read its context. Edit the note to change an
automatic entry; refresh after changes made
outside the app. The browser or mouse Back button navigates from a note to its
timeline, then to the previous view or Home; Forward retraces those steps.
Unsaved note changes still require confirmation.
The horizontal axis is spaced by date and labeled with months
and years. Scroll vertically within the timeline; zoom and scroll controls stay
visible. The bottom scrollbar is hidden; drag **Scroll timeline**, use its
arrow keys, or hold **Shift** and turn the mouse wheel to move sideways.
Use the zoom buttons or hold **Alt** and
turn the mouse wheel up to zoom in or down to zoom out, down to 10%. No AI or outside
service is used to find the dates.

Use **Add Note** on a timeline to create a Markdown note with a date, title, and optional
details. Choose its folder; the file name is made from the date and title, and
an existing file will not be overwritten. Select the timeline item to open and
edit the note. Changing or removing its dated line changes or removes the
automatic timeline entry. Deleting a timeline does not delete its notes.

Views, their groups, and timelines are stored in
`.workplace-notes-settings\.workplace-notes-views.json` in the selected notes
folder. Include it in an approved backup and protect it like the notes: it can
contain note paths. Timeline notes and dated entries are not copied into this
file. Moving a note in the app updates related view-group references when
possible. A moved note outside a view's folders is shown as unavailable in
that view's group. If a note is moved or renamed outside the
app, edit affected groups to choose its new location. Refresh if
the views file changes externally; the conflict check cannot prevent another
program changing it at exactly the same time.
If views cannot be loaded, select **Views unavailable** on Home for details.
The app leaves the file unchanged and disables view changes until the issue is resolved.

Use the sidebar button beside the title to collapse or expand the sidebar. On
wider screens, drag its right edge to resize it, or focus the edge and use the
arrow keys, Home, or End. Its width and expanded state are saved in this browser
on this computer; clearing browser site data may reset them. The width is
temporarily limited when the window is narrow and restored when space permits.
The Home button is beside the Settings gear.
The sidebar sort control shows the current order: Aâ€“Z, Zâ€“A, Newest, or
Oldest. Newest and Oldest sort by the notes' last-modified times.
Hover over or focus a note to see its folder and a short preview of its saved
text. Press Escape to hide the preview.

Set a follow-up date in a note and save it to show the follow-up on the home
page. Select **Completed** there to save its completion without opening the
note, or reopen it in the editor. The list shows at least four follow-ups
before scrolling. Follow-ups are not notifications and do not run while the
app is closed.

Messages appear over the page instead of moving its contents; use the close
button to dismiss them.

Select the note-plus icon beside a folder to start a new note with that folder selected.
The editor shows the file's last-modified date and time. The browser does not
provide the file's creation date.
To add a subfolder, select the folder-plus icon, enter its name, and choose
the parent folder under **Create in**. Choose **Home** for a top-level
folder. The sidebar shows nested folders under their parent; hover over a
folder name to see its full path.

To add a picture, open a note and drop a picture file onto the editor, or select
the **Add picture** icon on the formatting toolbar. Select **Save** to keep it. Pictures appear below the
note text; select the **X** on a picture and save to remove it. PNG, JPEG, GIF, WebP,
BMP, and AVIF are supported, up to 10 MB per picture and 20 MB per note.
To change a picture's description, edit `Picture` in `![Picture][picture-1]`
in the note text, leaving the picture reference unchanged.
To attach any file type, open the note, select **Edit**, and drop the file
onto the editor or use the paperclip icon. Attachments are stored inside the
Markdown note and can be opened from the attachment list in edit or preview
mode. The browser opens files it can display, such as PDF, text, or images, in a
new tab. Unsupported types, including Word documents, are downloaded with the
original filename because the browser has no built-in viewer. Each attachment can be
10 MB and attachments can total 20 MB per note. Attachment file names must be
unique in that note. The attachment tooltip shows its file name and whether
the browser will open or download it.
Pictures added this way are embedded in the Markdown file, so they move with
the note and are deleted with it when Trash is cleaned. Embedded pictures make
the file larger; some other Markdown viewers may not display them. Pictures
already linked as separate files are not displayed or moved by the app.

To delete a note, hover over it in the sidebar and select its trash icon (on a
touch screen, the icon is always visible). Or, while editing a note, choose
**Trash (deleted notes)** under **Move to** and select **Move**. Confirm to move the note to the
collapsed **Trash** folder. If you have unsaved edits, you can keep editing
instead of discarding them. Expand Trash and select the restore icon to return a
note to its original folder, provided that folder exists and no file with
the same name is there. Hover over the restore icon to see the destination folder.

Trashed notes are kept for 30 days by default. Change the number of days in
**Settings** and select **Save and close**. The setting is stored with the notes
folder and applies to notes already in Trash. Once their time is up, notes are
**permanently deleted** when the folder is opened, refreshed, or during an
approximately hourly check while the app is open and idle. Cleanup does not run
when the app is closed.
Trash is stored in the reserved `.workplace-notes-trash` folder; do not edit its
files manually. If it contains unexpected or incomplete items, cleanup stops
and Trash displays an error. Moving a note to Trash does not move linked images
or other files. Confirm your organization's retention and legal-hold rules
before using automatic deletion.
Moving a note, or restoring it from Trash, can change its filesystem timestamps.

Open **Settings** to choose a color theme. Choices include Rose gold, Lavender,
Blush, Sage, Plum, Coral, Champagne, Ocean, and Periwinkle. Select the moon or
sun icon beside the color to switch between Light and Dark modes. Both settings
are stored in this browser on this computer; clearing browser site data may
reset them.
The **App and note font** setting offers 17 common system font choices. It
changes the interface and formatted note preview; Markdown text remains
monospaced while editing.
Changes in Settings are saved with **Save and close**. Press **Escape** to
discard changes, including a newly selected folder.

On the hosted HTTPS app, the update icon in the upper-right of Settings requests
a fresh copy without clearing browser settings. A temporary timestamp is
included in the request and removed from the address bar after the app loads.

A folder folder named `Home` is shown as `Home\` to distinguish it from the notes folder itself.

The app remembers your selected folder in this browser and opens it automatically when permission remains available. Settings shows the current folder's name; the browser does not provide its full path. If the browser needs permission again, select **Reconnect** and approve access; you should not need to browse for the folder again. Browser settings, clearing site data, or switching browsers may require choosing it again. If storage or folder access is blocked by your organization, contact your IT team. The app does not bypass browser or workplace restrictions.

Temporary folders may contain other files or be cleaned up. Do not rely on one for confidential or permanent notes without confirming its permissions, retention, and backups with IT.

The app's note, folder, and unsaved-change dialogs match the page. Folder permissions and warnings when closing the browser are controlled by Windows or the browser.

## Open after signing in

1. Double-click **Enable startup.cmd** and check for the confirmation message.
2. Sign out and back in to check it. Windows opens the app after this Windows account signs in, not before sign-in. If the program folder moves, run **Enable startup.cmd** again from its new location.

If the button is blocked by your organization, press **Windows+R**, type `shell:startup`, and press Enter. In another File Explorer window, right-click **Open Workplace Notes.cmd**, select **Create shortcut**, and move the shortcut into the Startup folder. Contact IT if needed.

To stop it opening automatically, open `shell:startup` and remove only the **Workplace Notes** shortcut. You can still open the app manually.

## Privacy and important limits

- The app runs in the browser, reads only the folder you select, and has no network connection or external libraries. It does not publish a site or share notes with other computers.
- This is **not encryption or access control**. Other people or software with access to your Windows account, the selected folder, backups, or a synchronized drive may be able to read the files. A shared computer or shared Windows account is not private. Use an organization-approved protected location and device; ask IT about disk encryption, backups, retention, legal holds, and access permissions.
- Avoid shared folders and cloud-synced locations unless your organization approves them. Browser extensions, endpoint tools, and operating system administrators may have access. Lock your computer when away.
- Copilot or another AI service may send note contents outside your computer. Use it for private or legal material only if your organization has approved that service and its data handling. This app does not control Copilot.
- Back up your notes separately using an approved method. The app has no version history, undo after saving or moving, or automatic backup. It detects ordinary external edits before saving or moving, but cannot prevent another program changing a file at exactly the same time.
- Notes are not kept in this repository by default. Do not commit notes or private content to Git, GitHub, or another repository. The ignore rules are a precaution, not a security boundary.

## Troubleshooting

- **The folder button is unavailable:** use a current Edge or Chrome and check whether your organization permits local folder access.
- **Changes do not appear:** select **Refresh** to update the list, then reopen the note to see its latest contents.
- **A save or move reports an external change:** copy any unsaved text somewhere safe, refresh, and reopen the note to review the current file before retrying.
- **A move reports that both copies may exist:** check both folders in File Explorer. The app does not overwrite an existing destination.
- **Access is denied:** check Windows permissions and your organization's policies. Choose a folder you are allowed to edit.

