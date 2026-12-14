# Workplace Notes

A private, local, single-user place to find and organize Markdown notes. No server, account, installation, or internet connection is needed to run it.

## Get started

1. Save this folder somewhere you can keep it, such as your Documents folder. Do not put your notes inside this program folder.
2. Double-click **Open Workplace Notes.cmd**. Use a current version of Microsoft Edge or Google Chrome. If it opens in another browser, open `index.html` in Edge or Chrome instead.
3. On the home page, select **Choose folder** and choose an organization-approved folder for your notes. Windows may ask you to allow access. To change folders later, open **Settings**, select **...** beside the current folder, choose a folder, and select **Save and close**.
4. On the home page, choose **Add Note** or select a recent note to read it. You can also add existing `.md` files to the chosen folder using File Explorer or your approved Copilot workflow. Select the **Refresh** icon beside Home to update the list without closing your current note or losing edits. Reopen a note to see changes made to it outside the app.

To add a Copilot summary, save it as a Markdown (`.md`) file in your notes
folder or one of its section subfolders, then select **Refresh**. If Copilot
cannot save there directly, save the file elsewhere and copy it into the folder
using File Explorer.

To import an existing Markdown note, open a note, select **Edit note**, and drag
one `.md` file onto its editor. Choose a destination section and select **Import note**. The app
copies it as a separate note, leaves the original unchanged, and does not
overwrite an existing note. If the open note has unsaved changes, choose
whether to discard them and open the imported note or keep editing. If you
keep editing, the imported note remains in the selected section.
Separately linked pictures or other files are not imported. To add pictures to
an open note, continue to drop them onto the editor or use **Add picture**.

The home page shows up to eight notes, ordered by when their files were last changed. The sidebar groups notes by section; select the folder-plus icon to add a section, select a section heading to expand or collapse it, and select a note to open it. Select the **Home** icon to return to the home page. Sections are folders, including existing nested folders. When creating a note, choose its section; **Home** is the notes folder itself and the default when starting from the home page. Select the search icon to open or close search and section filters. Closing clears the search text, but section and tag filters remain active; the icon is highlighted while open or filtering. Search checks file names, section names, note contents, tags, and source fields. Existing notes open in a read-only view. Select **Edit note** to change the Markdown text, metadata, or pictures, then save changes and select **Preview** to return to reading. Preview does not save changes; it asks before discarding unsaved changes. New notes open in the editor. To move a note, select **Edit note**, choose a destination under **Move to**, and select **Move**. The note stays open in its new section.

Press **Ctrl+Shift+F** or **Ctrl+F** to open note search. Press **Ctrl+Shift+N**
or **Ctrl+Alt+N** to start a new note. Edge and Chrome may use Ctrl+Shift+N to
open a private browser window instead; if so, use Ctrl+Alt+N or **Add Note**.
While editing, select **Save** or press **Ctrl+S** to save changes. Shortcuts do
not override open dialogs.
Select the printer icon on an open note to print it or save it as a PDF. The
printout includes the note title and formatted text, including unsaved edits,
but not the app controls or note details.

Use the formatting toolbar above Note text for H1, H2, and H3 headings, bold, italic, underline, lists,
and links. Select text first to format it; list and heading buttons apply
to the selected lines. Web links are displayed but are not clickable in the
preview. Underline uses `<u>` tags, which may display differently in other Markdown viewers.
In Note details, choose Email, Chat, or Meeting under **Source**, or
choose Other and type a source. Select a chosen icon again to clear it. Add
optional details such as the sender, date, or subject. Save the note to keep them.
On a narrow screen, scroll Note details sideways to see all its fields.
Source fields are stored in the note's metadata; older versions of the app may
show that metadata as text rather than recognizing the fields.
Use **Insert link** in the toolbar, then choose **Website link** or **Existing
note**. You can switch between them without losing what you entered. For an
existing note, search by name or section and select a result.
Link text is required for a web address; a note link uses the note's name when
link text is blank.

On Home, drag a section's grip onto another section to reorder Favorites,
Follow-ups, Recent notes, and your groups. Drop a section into a column to move
it there, including an empty column. To use the keyboard, focus a grip and
press the left or right arrow to change columns, or Enter or Space to move it
later within its column. In Settings under **Appearance**, choose 1, 2, or 3
under **Home layout columns**. Narrow windows stack the columns. Drag
the handle at the bottom of a section to change its height; on wider screens,
drag the divider between the columns in the two-column layout to change their widths. The resize handles
also support arrow keys; Home resets the selected size. The column setting,
column positions, order, and sizes are saved in this browser on this computer;
clearing site data may reset them.

Select **Add Group** on Home, enter a name, and choose the notes to show in the
group. Use the pencil button on a group to rename it, change its notes, or delete the
group. Deleting a group does not delete its notes, and a note can appear in
more than one group. Group membership is saved in
`.workplace-notes-home.json` in the selected notes folder; include it in your
approved notes-folder backup. The file contains group names and note paths, not
note contents, and needs the same privacy protections as your notes. Moving a
note within the app updates its group entries. If a note is moved or renamed
outside the app, its old group entry is shown as unavailable; edit the group
to remove that entry and choose the note in its new location. Trashed notes
remain in their groups as unavailable until restored or removed from the group.
If group information changes outside the app, refresh before saving group
changes. The check cannot prevent another program changing the file at exactly
the same time.

Use the sidebar button beside the title to collapse or expand the sidebar. On
wider screens, drag its right edge to resize it, or focus the edge and use the
arrow keys, Home, or End. Its width and expanded state are saved in this browser
on this computer; clearing browser site data may reset them. The width is
temporarily limited when the window is narrow and restored when space permits.
The Home button is beside the Settings gear.
The sidebar sort control shows the current order: A–Z, Z–A, Newest, or
Oldest. Newest and Oldest sort by the notes' last-modified times.
Hover over or focus a note to see its section and a short preview of its saved
text. Press Escape to hide the preview.

Set a follow-up date in a note and save it to show the follow-up on the home
page. Select **Completed** there to save its completion without opening the
note, or reopen it in the editor. The list shows at least four follow-ups
before scrolling. Follow-ups are not notifications and do not run while the
app is closed.

Messages appear over the page instead of moving its contents; use the close
button to dismiss them.

Select the note-plus icon beside a section to start a new note with that section selected.
The editor shows the file's last-modified date and time. The browser does not
provide the file's creation date.
To add a subsection, select the folder-plus icon, enter its name, and choose
the parent section under **Create in**. Choose **Home** for a top-level
section. The app shows nested sections by their folder paths.

To add a picture, open a note and drop a picture file onto the editor, or select
the **Add picture** icon on the formatting toolbar. Select **Save** to keep it. Pictures appear below the
note text; select the **X** on a picture and save to remove it. PNG, JPEG, GIF, WebP,
BMP, and AVIF are supported, up to 10 MB per picture and 20 MB per note.
To change a picture's description, edit `Picture` in `![Picture][picture-1]`
in the note text, leaving the picture reference unchanged.
Pictures added this way are embedded in the Markdown file, so they move with
the note and are deleted with it when Trash is cleaned. Embedded pictures make
the file larger; some other Markdown viewers may not display them. Pictures
already linked as separate files are not displayed or moved by the app.

To delete a note, hover over it in the sidebar and select its trash icon (on a
touch screen, the icon is always visible). Or, while editing a note, choose
**Trash (deleted notes)** under **Move to** and select **Move**. Confirm to move the note to the
collapsed **Trash** section. If you have unsaved edits, you can keep editing
instead of discarding them. Expand Trash and select **Restore** to return a
note to its original section, provided that section exists and no file with
the same name is there. Hover over **Restore** to see the destination section.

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

Open **Settings** to choose a color theme. Select the moon or sun icon beside it to switch between Light and Dark modes. Both settings are stored in this browser on this computer; clearing browser site data may reset them. The previous Dark theme becomes Light blue in Dark mode.
Changes in Settings are saved with **Save and close**. Press **Escape** to
discard changes, including a newly selected folder.

On the hosted HTTPS app, **Settings > App > Check for app updates** requests
a fresh copy without clearing browser settings. A temporary timestamp is
included in the request and removed from the address bar after the app loads.

A section folder named `Home` is shown as `Home\` to distinguish it from the notes folder itself.

The app remembers your selected folder in this browser and opens it automatically when permission remains available. Settings shows the current folder's name; the browser does not provide its full path. If the browser needs permission again, select **Reconnect** and approve access; you should not need to browse for the folder again. Browser settings, clearing site data, or switching browsers may require choosing it again. If storage or folder access is blocked by your organization, contact your IT team. The app does not bypass browser or workplace restrictions.

Temporary folders may contain other files or be cleaned up. Do not rely on one for confidential or permanent notes without confirming its permissions, retention, and backups with IT.

The app's note, section, and unsaved-change dialogs match the page. Folder permissions and warnings when closing the browser are controlled by Windows or the browser.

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
- **A move reports that both copies may exist:** check both sections in File Explorer. The app does not overwrite an existing destination.
- **Access is denied:** check Windows permissions and your organization's policies. Choose a folder you are allowed to edit.
