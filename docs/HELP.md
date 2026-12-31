# FreePair user guide

**Applies to FreePair v0.176.20261231**

FreePair is a chess tournament pairing program for tournament directors.
It opens and saves `.sjson` event files, pairs Swiss and round-robin
sections, tracks results and standings, prints the paperwork, and
produces the USCF rating report at the end.

This guide describes what you see on screen and the order you are likely
to do things in. If you are looking for *why* the pairing engine made a
particular decision, that is a different document: open the **Why this
pairing?** dialog on any board and follow the rule citation, or read the
USCF rules reference that ships alongside this guide.

**To find something quickly, click the search box above the contents list
and start typing.** The contents narrow to the sections that mention what
you typed, so you can see where the answer lives before reading any of
it, and every occurrence is highlighted. **Enter** steps through the
matches, **Shift+Enter** goes back, and **Esc** clears. If your hands are
already on the keyboard, pressing **/** anywhere on the page jumps
straight to the box. Searching changes nothing about your event; it only
looks through this page.

---

## Getting started

### What FreePair does

FreePair runs an event end to end:

- Open or create an event, with one or more **sections**.
- Build each section's **roster**, verifying USCF/FIDE IDs and ratings.
- **Pair** each round, review the pairings before committing them, and
  intervene where the rules allow.
- Record **results**, and watch standings, tiebreaks and the wall chart
  update as you go.
- **Print** pairing sheets, standings, wall charts and prize lists.
- **Publish** pairings and results online, and file the rating report.

Two pairing engines are available. The **USCF (FreePair) engine** handles
USCF-rated Swiss events and is the default. The **FIDE (BBP) engine**
implements the FIDE Dutch system for FIDE-rated events. Round-robin
sections use FreePair's own scheduler and neither engine.

Each event picks its engine from its rating type, and a section can
override that choice on the **Event configuration** form or in the
section's own header. The override is only available until round 1 is
paired; after that the engine is locked for the rest of the event, so the
pairings you file in a rating report can always be reproduced. For a
USCF-rated event either engine's crosstable is accepted for rating
submission — the two differ only on edge cases such as colour repeats,
last-round prize protection and swap selection, and most weekend Swisses
pair identically.

### Installing and updating

The installer bundles everything FreePair needs, including the .NET
runtime and both pairing engines. There is nothing to install
separately. The Windows Setup executable uses the FreePair logo, matching
the application; older installers may show a generic program icon.
The icon identifies the app visually but is not proof of its publisher.

Windows releases are digitally signed. In the downloaded installer's
**Properties → Digital Signatures**, check that Windows reports a valid
signature; any Windows permission prompt should identify a **verified
publisher**, not an unknown publisher. The portable download and update
package also contain signed executables. Signing identifies the publisher
and detects changes to those files; it does not guarantee that SmartScreen
will never show a reputation warning, especially for a new release. If a
signature is missing or invalid, stop and download again from the official
FreePair release page rather than bypassing the warning.

FreePair can check for new versions on startup. Turn this on or off
under **⚙ Settings → Updates → Check for updates on startup**, or
use **Check now** at any time. If you want early builds, tick **Include
pre-release builds (beta channel)** — otherwise you only see stable
releases.

When an update is found, a banner appears across the top of the window.
**Release notes** opens that release's page in your browser, so you can
read the whole thing and keep it open while you decide. **Update
options** takes you straight to the update preferences. **Update now**
downloads it and restarts FreePair. There is nothing to save first —
FreePair writes your event as you work.

You can also install from **⚙ Settings → Updates**: press **Check now**,
and if there is an update an **Install update and restart** button
appears beside the result. Useful if you dismissed the banner, or if you
came here to deal with updates in the first place.

**✕** at the end of the banner puts the notice away for the rest of the
session. It is not a permanent answer: the banner comes back if a newer
version turns up later, so closing it during a round cannot leave you
unaware of some future release. If you want the checks themselves
stopped, that is **Check for updates on startup**, under Update options.

Your current version is shown in Settings, and in the main window title
bar. **Release notes**, beside **Check now**, shows what changed in the
version you are running — useful when a behaviour surprises you and you
want to know whether it was deliberate. The notes come from the published
releases feed, so the first press needs a connection; after that they are
already to hand.

### Going back to an earlier version

If a new version causes trouble, you do not have to live with it until
the next release. **⚙ Settings → Updates → Change version** lists every
FreePair release published for your platform — older ones included — and
will install any of them.

Press **List versions**, then pick one from the menu. Each entry says
where it stands: *running now*, *newer*, or *older*. Releases you have
used on this computer also show the date you last ran them, which is
usually how you will recognise the one you want — "the version I had
yesterday" is easier to remember than a number. FreePair starts keeping
that record the first time you run it, so the list fills up as you go.

**Every entry has its own Notes button.** Press it to read what changed
in that release without selecting it or installing anything. This is the
usual way to find the version you want: "the one before boards were
renumbered" is a better description of the release you are after than
any date, and you should not have to install a version to find out
whether it is the one.

A version you once ran that has since been withdrawn is still listed,
marked **no longer published**, but cannot be installed. It is shown so
you are told it is gone rather than left looking for it. Its **Notes**
button still works, but says only that the release has been withdrawn —
the notes went with it.

Going **back** asks you to confirm first, and the reason is worth
reading rather than clicking past. An older FreePair may not understand
an event file a newer one has saved. Anything the newer version added to
your event can be ignored, or lost, the next time the older one writes
the file. **Copy your `.sjson` somewhere safe before going back**,
especially part-way through an event. Moving *forward* again has no such
risk and asks nothing extra.

The download is a full one either way — going back does not reuse what
is already installed — so it needs the same connection an update does.
FreePair restarts into the version you chose. There is nothing to save
first.

### The main window

There are no app-level tabs. The window shows the event you have open,
with a single toolbar tucked just below the window title bar.

The event commands — **New**, **Open**, **Save**, **Close**, **Edit**,
**Sections**, **Rosters** and **Pairing** — run from the left.
**Edit** (pencil icon), immediately after Close, holds **Undo** and **Redo**
for changes made in this session; their `Ctrl+Z` and `Ctrl+Y` shortcuts still
work. **Sections** (file-dividers icon) has event-wide board renumbering,
merging and section deletion. **Current Section [name]** shows the selected
section's quick actions when a section is selected. **Sections → Sections**
lists every section, including soft-deleted ones, with its own quick actions:
pair or clear rounds when available, edit, copy, move players and soft-delete,
or restore and permanently delete a soft-deleted section. Clicking a section
name in this list focuses that section; its actions target it. **Rosters**
(two-person icon) has roster sync, ID checks, rating refresh and **Make Teams
With Same Family Name for All Sections**. Below a separator, **Current Section
[name]** shows the selected section's **Roster Update** actions when one is
selected. **Rosters → Sections** lists every section and its roster actions;
clicking a name there focuses that section too. Per-section actions include
sync when available, add, move, import, family teams, and selection-based bulk
edit, delete and restore (disabled until players are selected). **Pairing** holds
**Pair All Sections**, **Delete Pairings**, **Check Event**, event-wide
**Pairing Quality**, and **Decision Log** (when recording is on).
**Current Section [section name]** has the selected section's pairing,
round-board and review actions (and Bughouse section creation when available).
**Pairing → Sections** lists every section with those same actions; clicking
a section name focuses it before you use its actions. The current-section
submenu appears only when a section is selected. **Publish Pairing to NA Chess
Hub**, **Delete Pairing from NA Chess Hub**, and **Export Report** (USCF, FIDE,
NWSRS, PGN headers or engine TRF) remain at the top level. Roster sync is in
**Rosters** and section merging is in **Sections**. The section toolbar still
has a **Pairings** menu.

**Sections → Full Point Bye Side Sections** creates a side-game section from
players awarded a full-point bye in the *trailing paired round* of each
selected standard section. The dialog preselects eligible sections and shows
their own round numbers (for example, Open R5 and U1700 R7) and player counts.
Uncheck sections you do not want. The suggested name is **Sidegame - Round 5**
when all selected sections are on round 5, or **Sidegame - Rounds 5, 7** when
rounds differ; you can edit it. **Create Section** copies the selected players
into a new unpaired, one-round Swiss section and opens it for you to arrange
the side games. It does **not** move players, pair the games, or change their
original full-point byes or results. Earlier-round bye requests do not carry
into the new section. Sections without an awarded full-point bye in their
trailing round are not offered.

The controls at the right-hand end of the same row include:

- **🖥 View**, immediately before Share, has **📺 Scoreboard → Local Scoreboard**
  (opens the Live Score Board setup dialog, which can also close a running
  board) and **Scoreboard → Share Scoreboard to NACH** (opens the same Share
  window as the Share button, on Scoreboard Sharing). **Popup Windows** offers
  read-only Roster, Byes & Withdrawals, Pairings, Standings, Wall Charts and Prizes windows. Choose
  which sections to open; each window updates as the event changes. **QR Codes**
  at the bottom opens the QR tab in Share.
- **Share**, marked by three connected dots, shares the scoreboard with
  TVs and phones. Open its **QR Codes** tab to preview and share available codes.
- **🖨 Print** includes **Pairings in 1 page**, which lets you choose rounds
  and print one page per selected view, and the full **All Pairings**,
  **All Standings**, **All Wall Charts** and **All Crosstables** PDFs, plus
  **Print Quads Wall Chart**. To print one section rather than the whole event,
  use **Print as PDF** on its tab.
- View, Share and Print show an icon and text when there is room. In the toolbar's
  compact mode, labels hide but icons and tooltips remain. Hover for the full
  action name. Section tabs place their commands directly below the tab strip
  in a slim bar with equal-width buttons. If the labelled buttons do not fit,
  the bar switches to icons and keeps the tooltips. On very narrow windows
  controls can wrap so the commands remain available.
- **Log in**, immediately left of Settings, opens the NA Chess Hub account
  menu when signed out, offering **Account status** and **Log in to NA
  Chess Hub**. Before sign-in, **Account status** explains the free local
  limit (20 players and 4 rounds), then explains free Hub pairing after signing
  in as the event organizer or a player delegated as tournament director, when
  the roster is hosted on NA Chess Hub. The last bullet links to FreePair
  membership for unlimited pairing after sign-in and signed-access verification. Once
  signed in, the button reads **NA Chess Hub** and its menu offers **My Portal
  [account name]** (when the account type is known), **Account status**,
  **Log out**, and **Log in as a different user**. **Account status** shows
  who is signed in. Organizers see three bullets: free pairing of their own Hub
  events and the same free access for their event delegates when the roster is
  hosted on NA Chess Hub, the 20-player/4-round free local limit, and how to
  purchase membership and sign in as a player for unrestricted pairing.
  For players, the account panel omits the **Login** heading and shows
  their FreePair membership status. An active **FreePair membership** link
  opens its NA Chess Hub page. One-step indented bullets show membership
  expiry in UTC and local time (without the UTC offset), immediately followed
  by how to log out and back in to refresh membership status. The remaining
  bullets explain pairing any event hosted on or off NA Chess Hub when
  verified, and signed offline-access expiry and renewal steps.
  Players without active membership see separate, equally indented bullets
  for their membership status, the local limit and free pairing for Hub events
  delegated to them as tournament directors when the roster is on NA Chess Hub,
  and a purchase link. Registration in a section alone
  does not grant free pairing; FreePair checks event access online.
  **Refresh entitlement** requests new signed access from official NA Chess
  Hub without logging out. Signed-access warnings appear only if access
  needs attention,
  such as a missing proof for a reported active membership, an unavailable
  credential store, or a computer clock error. Membership information alone
  does not enable paid features. If the status says the entitlement endpoint
  returned 404 or 501, NA Chess Hub has not deployed or enabled the FreePair
  signing endpoint yet: logging in or buying membership cannot fix that
  server-side requirement. You can still use free local events and pair your
  own or delegated Hub events with Hub rosters after online authorization.
  If a signed entitlement fails verification, the status identifies whether
  its signing key, signature, account, membership, or time window failed;
  it never shows the token or account ID. For a "not valid yet" or "expired"
  reason, the status shows the signed start or expiry in UTC and this
  computer's current UTC **and local** date and time (including its local
  UTC offset). FreePair tolerates up to three hours of difference before the
  signed start time, but never extends the signed expiry or membership expiry.
  Confirm the displayed computer time is correct. The message
  gives clock-sync steps for the current operating system and tells you to
  select **Refresh entitlement** after correcting the clock. A signed
  entitlement is limited by its signed expiry and the membership expiry;
  FreePair accepts at most 14 days and stores a verified proof securely for
  offline use, including after a restart or normal app upgrade. NA Chess Hub
  now issues the longer-lived signed proof. FreePair automatically renews
  it while online. After expiry, reconnect and select **Refresh entitlement**;
  log in again only if signed out. **Account status** shows the proof's
  expiry in UTC and local time; if it warns that its signing key is not
  trusted offline, update FreePair before relying on offline access. Offline
  access requires the same computer account and a working credential store;
  signing out clears the saved proof. Expiry of signed access does **not** mean
  membership has ended.
  If the computer's UTC time is correct but refreshing still fails, ask NA Chess Hub to investigate; share the status text with support,
  never the signed token. A daylight-saving time-zone change alone does not
  affect the UTC clock used for verification.
- **⚙ Settings** opens the application preferences in a window of
  their own. See [Settings](#settings).
- **📖 Help** opens a short menu:
  - **About FreePair** — what the program is, **the version you are
    running**, its publisher **Chessnique LLC** and FreePair copyright,
    and the address to send a feature request or a bug report to. Existing
    third-party attribution and federation-disclaimer text is retained.
    If anyone ever asks you which version of FreePair you have, this
    is the answer — press **📋 Copy** beside it and paste. **📝 Change
    log** opens the list of every published release, newest first, in
    your browser.
  - **Using FreePair** — shows the free and membership scenarios in a table,
    with sign-in, purchase, and entitlement-check instructions. The same
    dialog opens with the reason when an access limit blocks an action; it
    is also available from **Account status → Free use & membership**.
    **Purchase membership** in the **Other events** row opens the NA Chess Hub
    membership page; the URL is also selectable in the dialog.
  - **User Guide** — this guide. F1 still opens it directly, without
    going through the menu.
  - **Keyboard Shortcuts** — every key FreePair responds to, what it
    does, and what it needs open to work. See
    [Keyboard shortcuts](#keyboard-shortcuts).

**Using FreePair: access at a glance**

| Scenario | Cost | Limits and how to use it |
|---|---|---|
| Local events | Free | Up to **20 players** and **4 rounds**; add players manually or import a CSV roster. No login needed. |
| Events on NA Chess Hub | Free | Event organizers and delegated tournament directors can pair their events for free after logging in when the roster is hosted on NA Chess Hub. Open through **My Events on NA Chess Hub…**, **My Events Saved on NA Chess Hub…**, or reopen a locally saved SJSON file. For a local file, FreePair checks the event ID, the account's director role, and Hub roster access online; the ID, passcode, or player registration alone does not grant access. No local size limit once verified. |
| Other events | Membership | To pair other NA Chess Hub events, events from external registration sites, or local events above the free limits, a tournament director must log in with an active membership. FreePair must verify the signed entitlement. Select **Purchase membership** in the dialog to open the membership page. |

If the local limit blocks pairing while you are signed out, **Using FreePair**
offers **Sign in to NA Chess Hub** right in the access dialog. Finish signing in
in your browser, then retry pairing; FreePair checks your director role and
the Hub roster online before allowing unlimited organizer pairing. If NA Chess
Hub rejects a saved sign-in, FreePair removes it from the signed-in display
and offers sign-in again. A passcode rejection or lack of access to one event
does not sign you out.

To log in, select **Log in** to the left of Settings, choose **Log in to
NA Chess Hub**, and finish signing in through your browser. Clicking **Log in**
always opens an explicit NA Chess Hub sign-in page so you can choose the account,
even if your browser was already signed in as someone else. A saved FreePair
sign-in can still be restored quietly when the app starts. For the official
hosts `nachesshub.com` and `www.nachesshub.com`, account sign-in uses the
**NA Chess Hub URL** selected in Settings, just as published pairing links do.
Switching between those hosts removes FreePair's saved sign-in; sign in again
on the new host. My Portal, membership links and signed-access requests use
the same official account host. Other subdomains, such as PPE, may be used for
publishing but not account sign-in: the account stays on the official `www`
host and Settings shows a warning. A browser signed in on `www` may not be
signed in on the separate `nachesshub.com` host. To purchase or
renew, select **Help → Using FreePair → Other events → Purchase membership**
and complete the purchase on NA Chess Hub; existing members can skip the
purchase. Then select **NA Chess Hub → Account status → Refresh entitlement**;
the **FreePair membership** section describes your pairing access once verified.
If the signed proof needs attention, the warning below it explains why. Sign
out and back in if the displayed membership details need refreshing. Signing
in or seeing an active membership alone does not unlock membership-only
features; NACH must issue a valid signed entitlement. If the
signing endpoint is unavailable, those features remain locked, but free
local use and authorized own/delegated events remain available.

**Synchronize the computer clock if entitlement time is wrong.** FreePair
checks signed access against UTC, not the displayed time zone. Keep the
computer online while syncing; after the time is corrected, select
**NA Chess Hub → Account status → Refresh entitlement** again.

- **Windows 11:** Press **Win + I**, open **Time & language → Date & time**,
  and turn on **Set time automatically**. Under **Additional settings**,
  select **Sync now**. Wait for **Last successful time synchronization**
  to update. This is the manual sync button shown in Windows Settings.
- **macOS:** Open **Apple menu → System Settings → General → Date & Time**
  and turn on **Set time and date automatically**. Mac settings do not
  provide a universal **Sync now** button. If the time remains wrong,
  turn automatic time off and back on while online (an administrator
  password may be required); if it still does not correct, ask the Mac
  administrator to check its network time source.
- **Linux with systemd:** Run `timedatectl status`. If network time is
  disabled, run `sudo timedatectl set-ntp true`. If NTP is active but time
  is stale *and the system uses systemd-timesyncd*, run
  `sudo systemctl restart systemd-timesyncd` to request a fresh sync.
  Run `timedatectl status` again and check for
  **System clock synchronized: yes**. On systems using chrony, ntpd,
  or managed time settings, use
  that service or ask the administrator instead.

With **Set time automatically** enabled, Windows normally syncs through
its configured time source, but there is no universal fixed interval:
polling depends on the network, time service, and any organization policy.
An administrator can inspect the last sync, source, and current poll interval
with `w32tm /query /status /verbose`; **Date & time** also shows the last
successful sync. Windows is not guaranteed to sync when FreePair opens or
when daylight saving time changes. If **Sync now** fails, check the internet
connection or ask the device administrator; do not manually change the
time zone to compensate for an incorrect clock.

View, Share, QR and Print appear only once an event is open; Settings
and Help are always there. The **Theme** picker is in **Settings → Display**
to leave more toolbar space for event commands.

**Warnings and errors appear below the entire toolbar**, including Share and
Print, rather than alongside the left-hand buttons.
Each notice is labelled **Warning** or **Error**, with matching colours.
Identical status and error/warning text appears only once. A rating refresh
that completes with some ratings unconfirmed is a **Warning**, not a failed
operation. Unconfirmed zero ratings get a red **!** before the value in the
Roster, with the lookup reason available on hover. Refreshes do not open a
results dialog. A failure that prevents completion is an **Error**. Saving or
other progress does not hide a distinct warning or error that still needs
attention.

Routine **Information** messages, such as a result accepted from a TD tablet,
appear as a bottom-right toast instead of pushing the workspace down. The
toast disappears by itself after about five seconds, or you can use
**Dismiss**. It does not interrupt your work or switch pages automatically.

Use **Dismiss** to hide any warning or error without changing the event or
cancelling an operation. When no warnings or errors remain, the area below
the toolbar takes no space. A brief overlay says **Message dismissed. Find
it in Event > Messages.** It disappears after a few seconds, or you can use
**Close**. **Open Messages** leaves focus mode and opens the event's
**Messages** tab.

To find history later, click the event card in the left navigation and choose
**Messages**. This is an event-level tab, not a tab in each section. Leave
focus mode first if the navigation is hidden. History scrolls within the page,
newest first, with each message's original time and severity. **Show again**
brings one past warning or error back below the toolbar, or one past
information message back as a toast; it does not repeat the operation,
duplicate history, or replace current status. **Delete all messages** clears
the tab and any active message from this window when the list has grown too
long. Active notices remain visible in focus mode too.

Message history belongs to the current application window's session. It
also retains messages whose operation has already cleared them. If no event
is open, use **Messages** on the empty-event page to see the same history.
It is not saved in the event file and does not survive closing the window.
A new occurrence of a dismissed or deleted message can appear again.

**On a narrow window the toolbar drops the labels and keeps the icons.**
The section tab action menus do the same when the section workspace is narrow;
hover over an icon for its full name. Filters and round selectors keep their labels.
On very narrow windows the event commands can wrap to another row. All toolbar
buttons, including QR, keep the same height; the right-hand controls stay aligned
to the top row instead of stretching across both rows. This sizing applies only
to the toolbar buttons; QR images inside the dropdown keep their full square size.
Nothing is removed: hover any icon and the tooltip names it, and
every button keeps its place, so a button you have learned the position
of is still in that position. Widen the window and the labels come back.

If an event is open, the title bar shows the event name and the file it
is saved to.

**Grid text controls are global.** The **Text**, **A− / A+**, size and
font-family controls sit at the far right of the section's tab-name row,
rather than repeating beside every table's filter. They apply to all grids
and are remembered. On narrower windows, the tabs scroll in their own area
without overlapping the controls or narrowing the table underneath. Focus
mode hides the tab strip and its text controls; leave focus mode to adjust
them, or use **Settings → Display**. A popped-out section window has one
shared text control in its own header.

**The big tables scroll inside the tab, not with the page.** On Roster,
Pairings, Standings and Wall Chart the table stretches to the bottom of
the window and scrolls within itself, so the filter box and the toolbar
above it stay put while you work down a long list. Make the window
bigger — or move it to a larger monitor — and the table grows to use the
extra room rather than stopping at a fixed size.

This is also why those tabs stay quick on a large event. The table only
draws the rows you can actually see, so a section with three hundred
players opens and switches as fast as one with thirty. Overview, Prizes
and Norms are stacks of cards rather than one big table, so those pages
still scroll as a whole.

### Keyboard shortcuts

The commands used most often during a round have keys. The full list is
in **Help (?) → Keyboard Shortcuts**, which is worth knowing about
because the moment you want it is usually the moment you are in a
playing hall with no internet. It sits under Help rather than in
Settings because there is nothing to change there — it answers a
question.

| Key | What it does |
|---|---|
| `Ctrl+N` | Create a new event |
| `Ctrl+Shift+N` | Browse events on NA Chess Hub and create one from them |
| `Ctrl+Shift+R` | Create an event from NA Chess Hub by ID and passcode |
| `Ctrl+Shift+W` | Create an event from a published one at a web address |
| `Ctrl+Shift+H` | Create an event from one your NA Chess Hub account runs |
| `Ctrl+Shift+V` | Open one of your events saved on NA Chess Hub |
| `Ctrl+O` | Open a saved event from this computer |
| `Ctrl+R` | Open a recent event |
| `Ctrl+Shift+O` | Browse events saved on NA Chess Hub |
| `Ctrl+S` | Save the event |
| `Ctrl+W` | Close the event |
| `Ctrl+Z` | Undo the last change (**Edit → Undo**) |
| `Ctrl+Y` | Redo it (**Edit → Redo**; `Ctrl+Shift+Z` does the same) |
| `Ctrl+A` | Open **Roster Update → Add** for the selected section (selects all instead when typing in a text box) |
| `F5` | On the event view, pair every ready section; on a section view, pair that section (for a Quad section, **Pair as Quads**) |
| `Shift+F5` | Pair the next round of every ready section, regardless of the selected view |
| `Ctrl+Shift+Delete` | Delete that section's last round — asks first |
| `Ctrl+Shift+K` | Choose sections and rounds to delete — asks first |
| `F6` | Sync all rosters with NA Chess Hub |
| `F7` | Publish pairings and results to NA Chess Hub |
| `F8` | Check the event over |
| `F9` | Pairing quality |
| `Ctrl+B` | Open the full-screen Live Score Board |
| `Ctrl+Shift+B` | Share the Live Score Board |
| `Ctrl+P` | Print what you are looking at |
| `Ctrl+Shift+P` | Print every section's pairings |
| `Ctrl+Shift+D` | Print every section's standings |
| `Ctrl+Shift+L` | Print every section's wall charts |
| `Ctrl+Shift+T` | Print every round-robin and quad section's crosstable |
| `Ctrl+Shift+Q` | Print the quads wall chart |
| `Ctrl+,` | Open Settings |
| `F11` | Focus mode — give the table the whole window |
| `Esc` | Leave focus mode |
| `F1` | Open this guide |

A few of these are worth a sentence:

- **`Ctrl+W` closes the event, not the window.** FreePair runs one
  window, and the event is the thing you open and close all day.
- **Opening has three keys, because it has three routes.** `Ctrl+O`
  browses this computer, `Ctrl+R` offers the events you had open
  recently, and `Ctrl+Shift+O` lists the events you have backed up to
  the cloud. One key could not have chosen between them.
- **Starting an event has five, for the same reason.** `Ctrl+N` for an
  empty one, `Ctrl+Shift+N` to browse a registration list,
  `Ctrl+Shift+R` for an event ID and passcode, `Ctrl+Shift+W` for a
  published event's web address, and `Ctrl+Shift+H` for one your own NA
  Chess Hub account runs. That looks like a lot of keys for one menu, and
  it is — but which route you use is decided by how your club registers
  players and then never changes, so in practice you learn the one you
  use every week and ignore the rest.
- **`Ctrl+Shift+V` is the odd one out and worth knowing.** It re-opens an
  event of yours already saved on NA Chess Hub, pairings and results
  intact. Every other key above *starts* an event; this one returns you
  to work in progress, which is why it sits under **Open** rather
  than **New**.
- **`Ctrl+Shift+N` is for starting an event from a registration list**,
  not for opening one you already have — it browses NA Chess Hub and
  builds a new event from what it finds, which is why it sits beside
  `Ctrl+N` rather than beside the opening keys.
- **`Ctrl+P` follows the tab you are on.** On Pairings it prints the
  pairings, on Standings the standings, and so on — the same PDF as the
  **Print as PDF** button on that tab. On Overview it does nothing,
  because there is nothing there to print.
- **`F5` follows the selected view.** With the event card selected, it
  pairs every ready section; with a section selected, it pairs only that
  section. `Shift+F5` always pairs every ready section, even while you
  are viewing a section. Likewise, `Ctrl+P` prints the tab in front of
  you, while `Ctrl+Shift+P` prints every section's pairings. Check the
  selected view before pressing `F5` during a round.
- **Only the operations repeated during a round have keys.** Event
  Operations holds a good deal more — merging sections, renumbering
  boards, rating reports. Those stay one click away in the menu, because
  a shortcut list long enough to need scrolling is a list nobody learns.
  Every key that does exist is printed beside its item in the menu.
- **A menu only prints a key that does exactly what the item does.** A
  section's **Pairing** menu shows `F5` beside *Pair Next
  Round* and `Ctrl+Shift+Delete` beside *Delete last round*, and nothing
  beside Check Section, Pairing Quality or Sync Roster — because `F8`,
  `F9` and `F6` act on the **whole event**, not on the section in front
  of you. Near enough to look like the same command, far enough to
  surprise you mid-round, so the menu says nothing rather than something
  almost true.
- **`Ctrl+Shift+Delete` is deliberately awkward**, and it still asks
  before deleting. It is the same confirmation the button shows; a
  keystroke is never a shorter route to throwing pairings away than the
  click it stands in for.
- **A shortcut that needs something does nothing until it has it.**
  `F5` without an event or section selected, or `Ctrl+S` with no event
  open, is silent rather than broken. **Help → Keyboard Shortcuts** says
  what each one needs.

Keys cannot be reassigned in this release.

### Focus mode

A round of twenty boards does not fit on a laptop screen underneath a
toolbar, a divider, a tab strip and a round selector — so entering
results means scrolling between the scoresheet in your hand and the row
you are filling in.

**Focus mode shows the table and nothing else** — no toolbar, no
section list, no tabs, and none of the setup controls. Press **F11**, or
the **Focus (F11)** button on the header of the table you are looking
at. The same button then reads **Exit Focus Mode (F11)**. In a narrow
section, the button shows only its fullscreen icon. **Esc** leaves too,
as does the button in the strip along the top.

Every tab except Overview offers it: Roster, Pairings, Standings, Wall
Chart and Prizes. Where a tab shows **two** tables it has two Focus
buttons, one on each — the Roster tab always does, because of the **Byes
& Withdrawals** panel, and in a team event so do Pairings, Standings and
Wall Chart, which show the team table above the individual one. Each
button fills the window with its own table and hides the other, and
focusing the byes panel opens it if it was folded away.

**The focused table takes the whole window**, not just the space it
happened to occupy. That is the point of the mode: a bye list that stops
a third of the way down the screen has not given you any more room to
work in.

The strip along the top names what you are looking at, and on the
Pairings tab it names the **round** as well — "Focus mode — Open —
Round 3 Pairings". Focus mode takes the round selector away with
everything else, so that line is the only thing left telling you which
round you are typing results into.

**On the Pairings tab it also puts away the bye list.** The list sits under
the board grid, so a late round with a lot of players paired out can leave you
four boards to look at above a screenful of byes — the opposite of what
you pressed F11 for. The panel header still says how many were paired
out, so you can see that byes exist; the roll call itself is a keystroke
away on leaving focus mode, and the Byes tab has it in full.

**The round's byes are a table of their own**, further down the Pairings
tab, with the same sorting, resizing and font control as any other. While
the board pairings are also open, the byes table is capped so it cannot
crowd the board grid down to only a couple of rows on a laptop screen.
They have their own **Focus (F11)** button too, so you can give the byes
the whole window when you are checking who is sitting out — the banner
then reads "Round 3 Byes" rather than "Round 3 Pairings", so there is no
doubt which table you are looking at. Requested byes for a future round
are tinted green, the same as on the wall chart.
Withdrawn players who have no board or bye in the selected round appear in
this table as **Withdrawn**, even if the round has no byes. Its header and
the board-pairings summary count them separately from byes, so you can
account for everyone without mistaking a withdrawal for someone paired out.

It keeps the tab you are on;
from Overview — a form rather than a table — it takes you to Pairings.

**Pairing a round brings its pairings to the front.** If you press `F5`
from the Roster, or use the Pair button beside a section, the section
switches to Pairings once the round is made — the round you just asked
for is the thing to look at, and staying put with nothing visibly
different is hard to tell from nothing having happened. If you were in
focus mode you stay in it.

That strip along the top is the one piece of chrome it keeps. It names
the section you are in and says how to leave, because an application
that has silently shed its toolbar looks broken rather than focused.

Nothing else changes: the same grid, the same editing, the same
shortcuts. It is not remembered between sessions — it is a posture for
a few minutes at the scoring table, not a preference, and finding the
toolbar gone the next morning would be alarming rather than helpful.

---

## Creating and opening events

### Creating a new event

Use **➕ New**. You will be asked for the event name, dates
and location, and then for at least one section. An event with no
sections cannot be paired, so it is normal to create the first section
immediately.

If you choose an existing `.sjson` in the save picker and confirm replacing
it, FreePair creates a fresh event file at that path. The old event's sections,
unmodeled metadata and hosted-results journal are not carried into the new
event. Choose a different filename to keep the old event.

### Opening an existing event

**📂 Open** offers the events you have worked on recently.
You can also browse the file system for an `.sjson` event file, or
browse events published to NA Chess Hub.

FreePair opens event files written by other programs and writes the same
format back, preserving anything it does not itself manage. See
[Compatibility with SwissSys](#compatibility-with-swisssys) for what does
and does not travel in each direction.

**An event reopens where you left it.** If you were on the U1200
section's Pairings tab when you closed, that is what you get back — no
navigating to the same place after every lunch break. If there is no
remembered section tab yet, sections open on **Roster** rather than
Overview, because that is usually the first working page once an event is
in progress. Because the remembered view is stored in the event file
rather than on the computer, it also follows the event to a second
machine at the other end of the table.

It is written only when you actually moved. Open an event, read
something, close it again, and the file is left exactly as it was — its
contents and its timestamp both. Browsing is not editing.

If the section you were on has since been renamed, merged or deleted,
the event simply opens normally.

**FreePair reopens your last event on startup — but only if it was still
open when you quit.** If you close the event first and then close
FreePair, it starts up empty next time. Closing an event is how you say
you are finished with it, and an event that came back on its own would
make the close look as though it had not taken. The event stays in
**Open Recent…** either way, so it is still one click from returning.

### Quick Event from a roster file

**➕ New → Quick Event from a Roster File …** is the fast route
when you already have the entry list as a spreadsheet. It reads the file,
makes one section, puts everybody in it, and hands you an event that is
ready to pair. A club night can go from a CSV to round one in well under
a minute.

**It is also the way in when nothing else works.** Reading an event
straight off a web address only works for sites FreePair knows how to
read. If your registration site is not one of them — or it is, and the
site has changed — this is how you get the roster in anyway, without
typing it. See [When FreePair cannot read your
site](#when-freepair-cannot-read-your-site) below.

**No sign-in is needed for a local event of up to 20 players and 4 rounds.**
For a larger local event, sign in with an active NA Chess Hub membership.
See **Help → Using FreePair** for the membership link.

**Two ways in**, on two tabs:

- **From a file** takes a `.csv`, a `.tsv`, or a `.txt` that is really a
  table. The separator is worked out from what is inside the file, not
  from its name, so a `.txt` full of commas is read correctly.
- **Paste the roster** gives you a box. Paste into it — or press **Paste
  from clipboard** — then press **Check this roster**. If an AI tool
  wrote the table its answer is already on the clipboard, and saving it
  to a file first is a detour through a text editor for no reason.

**The box can be edited before you check it**, and that is most of the
point of it: fix a name, delete a player who withdrew that morning, or
type the whole list yourself. Nothing is read until you press **Check
this roster**, so FreePair will not complain about a line you are still
halfway through typing. Edit after checking and the preview clears — it
belonged to the old text, and leaving it there would invite you to press
Create on something you are no longer looking at.

The event and section settings below the tabs are the same either way.

Either way, only these columns are read, and the header names are
matched loosely, so `Player`, `Name` and `Full Name` all work:

| Column | Needed? | Notes |
|---|---|---|
| **Player** | Yes | The only column that must be there. A row with a blank name is skipped. |
| **ID** | No | The US Chess ID. |
| **Rating** | No | Anyone without one comes in unrated, which pairs correctly. |
| **Byes** | No | Rounds the player has asked off. |

Anything else in the file is ignored, and FreePair says which columns it
ignored — so a registration export with thirty columns can be used as it
is, without editing.

**Copy generously; it sorts the rest out.** You do not have to select
exactly the table. FreePair finds the row that names the columns, throws
away anything above it, and drops the conversation underneath —
"Here is the roster you asked for", the ``` fences an AI tool wraps its
answer in, "Let me know if you would like me to adjust anything". It
tells you what it discarded, so you can check nothing of yours went with
it.

**There does not have to be a header row at all.** If the text is just
player rows, FreePair works out what the columns are from the values in
them, and says what it decided so you can check it:

```
"Tom Smith",7654321,1789,
"Jerry Jackson",6543217,2209,1
```

It can do this because the three numbers on a chess roster live in
ranges that do not overlap — a bye is a round number, a rating runs to
about 3000, and a US Chess ID is eight digits. **The order does not
matter**, so a site that puts the rating first is read just as well. A
column it cannot place confidently is left out rather than guessed at,
because an unread column costs you one edit and a wrongly-read one costs
you a pairing.

Two shorter forms work too:

- **Just names**, one per line. Everyone comes in unrated, which pairs
  correctly, and you can add ratings on the Players tab.
- **Name then rating**, as in `Tom Smith 1789` — the way most people
  type a list. The rating is only lifted off the end when *every* line
  has one; a half-filled column is more likely to be names that happen
  to contain a number.

The one thing to watch is a line that is a name and nothing else, with
no commas after it. FreePair keeps those, on the grounds that losing a
player is far worse than gaining a stray row — a missing player is not
obviously missing until they ask why they have no game, whereas a row
called "Thanks!" is plain to see in the preview.

**What it should look like.** The dialog shows this example under *"What
the file should look like"*, with a button to copy it — building a
spreadsheet from a worked example is quicker than reading a table of
rules:

```
Player,ID,Rating,Byes
"Tom Smith","7654321",1789,""
"Jerry Jackson","6543217",2209,"1"
"Jason Lee","4376521",1678,"2,3"
```

Tom has asked for no byes, Jerry wants round 1 off, and Jason wants
rounds 2 and 3. Quotes are only needed around a cell that contains a
comma, but they never hurt.

**The Byes column** takes round numbers and is not fussy about how they
are written: `1,3`, `1 3`, `1;3`, `R1 R3` and `round 1` all mean the same
thing. They become **half-point byes**, because a bye asked for in
advance on an entry form is a request, and that is what a request earns.
If a cell cannot be read at all, FreePair says so rather than quietly
dropping it — a bye that goes missing is a player who turns up to a game
they asked not to have.

**What it asks you.** Three things, all with defaults:

- **Event name** — filled in from the file's own name, so
  `Tuesday Swiss.csv` becomes *Tuesday Swiss*. Type over it and your
  version sticks, even if you then pick a different file.
- **Section** — name (**Open**), pairing (**Swiss**), rounds (**4**) and
  an optional time control. Round-robin, double round-robin and quad are
  also offered.
- Nothing else. Dates, location, prizes, ratings and the rest are all
  editable afterwards in the usual places.

**Check the names before you press Create.** The dialog lists the first
few players with their ratings and byes. This is worth two seconds: a
file with the wrong separator reads as one player with a very strange
name, and nothing else in the process would catch it.

**It does not ask where to save.** The event goes into your tournaments
folder under its own name — choosing a folder is the slowest part of
making an event and the part you care least about at five to seven. Use
**Save As** afterwards on the rare occasion it matters.

**Warnings you might see afterwards.** A bye for a round the section
does not have is dropped and named — usually it means the round count is
wrong, which is much better caught now than in round three. A name
appearing twice is kept, both times, and reported: two players really can
share a name, and only you know whether this is that or a double entry.

### When FreePair cannot read your site

If **Create New Web Event** fails — the site is not one FreePair knows,
or it is a PDF, or the roster only exists on paper — the dialog now
offers a way round it instead of stopping there. You do **not** have to
type the entry list in by hand.

1. **Screenshot or photograph the roster.** A phone picture of a printed
   sheet is fine. So is a screenshot of a web page that FreePair could
   not read.
2. **Press "Copy the instructions"** in the failure message. That puts a
   short, plain-English brief on your clipboard.
3. **Paste it into an AI tool along with the picture** — ChatGPT,
   Copilot, Claude and Gemini all do this, and all have a free tier that
   is more than enough. The panel has a link to each, so you can open one
   without going to find the address. It will reply with a table.
4. **Press "Open Quick Event"** in the same message. That closes the Web
   Event window and takes you straight there — you do not have to go
   back to the menu.
5. **Bring the roster in**, whichever way is easier:
   - The instructions ask the tool to produce a **downloadable
     `roster.csv`**. If it does, use the **From a file** tab.
   - Otherwise **copy its reply**, open the **Paste the roster** tab,
     paste, and press **Check this roster**. You do not need to select
     carefully — the fences, the "here you go" and the sign-off are all
     discarded.

The failure message in the Web Event window spells these four steps out,
so you do not have to remember them.

The same **Copy the instructions** button is at the top of the Quick
Event dialog, under *"No spreadsheet? Turn a photo of your roster into
one"* — so you can start there if you already know the site will not
work. The full text is shown on screen next to the button, and the box
grows with the window if you maximise it. It is worth reading once
before you send it anywhere, since you are about to hand a list of
players' names and ratings to somebody else's service.

**The instructions tell the tool not to guess.** Anything it cannot
actually read in the picture is left blank, because a plausible invented
rating is much worse than a missing one — it changes who plays whom, and
nothing downstream would catch it. That is also why the last step is
yours: **check the names and ratings against the original before you
pair.** The tool is doing the typing, not taking responsibility for the
event.

### Events from NA Chess Hub

If you are **signed in to NA Chess Hub** (see
[Signing in to NA Chess Hub](#signing-in-to-na-chess-hub)), the quickest
route is **➕ New → Create New Event using NA Chess Hub → My
Events on NA Chess Hub…**. That lists the events your account runs, including
events with no SJSON file saved on NACH. Pick one and FreePair uses your account
to retrieve its roster; you do not have to type a passcode.

For other events, **Browse Events on NA Chess Hub…**, **Browse NA Chess
Hub Saved Events…** and the Event ID + Passcode routes require sign-in
with an active NA Chess Hub membership. Your own or delegated events
remain free through **My Events on NA Chess Hub…** or **My Events Saved
on NA Chess Hub…** instead. On the paid by-ID route, the **Passcode**
caption links to the event's page so you can copy its passcode; both
fields have a 📋 button to paste from the clipboard.

When an event has no roster hosted on NA Chess Hub but includes an external
registration link, importing that roster requires an active membership,
even if the event appears under My Events. You can still use a CSV roster
for a small local event.
If not, FreePair tells you that the registration site is unsupported. The
created event retains its NA Chess Hub event ID and upload credential so
pairing uploads and scoreboard/results entry remain available.

### Web events

**➕ New → Create New Web Event …** builds an event from one that is
already published online. Paste the event's address and FreePair reads the
entry list and any rounds that have been played. There is a 📋 button
beside the address box, as there is on the Event ID and Passcode fields:
the address always comes from somewhere else — a browser, an email, a
message — so pasting it is the only way it ever gets there.

**This requires sign-in with an active NA Chess Hub membership.** Reading
public web rosters is part of broader event use, not the free local tier.
For a small event, use **Quick Event from a Roster File …** to import a CSV
without signing in. See **Help → Using FreePair** for membership details.

**If the address will not read**, the failure message offers a way round
it rather than leaving you stuck — see [When FreePair cannot read your
site](#when-freepair-cannot-read-your-site).

What you get is an ordinary event file — players with their IDs and
ratings, and a round history — so it opens, pairs and reports like any
other. **The event's own details come across too** where the source
publishes them: the dates, the city, state, ZIP and country, the
organizing affiliate, and the chief TD and assistant. They land in
**Event Configuration**, already filled in.

Where an event lists a different chief for each section, it is the
event's own pair that is taken — the ones its page prints at the top —
not whoever happens to run the first section. It is most useful for having a realistic finished event to look at,
which is exactly what the Norms tab wants.

**Every section is imported**, each under its own name, so a multi-section
event arrives whole and you do not have to run it once per group. If a
ChessReg event title says it is quads, the imported sections default to
FreePair's **Quad** pairing rule. If two sections happen to share a name,
the second is given a number, because elsewhere in FreePair a section's
name is how it is identified.

For ChessReg, FreePair takes the event name and advertised time control from
the event details page, not the roster page. A description such as
*"3 rounds time control G30+5"* fills both the event and section time controls
as **G/30;+5**. When a roster is reached through an NA Chess Hub event, its
NA Chess Hub name takes precedence for the event, folder and `.sjson` filename;
the registration site's title is not substituted.

A large event is a lot to read, so the dialog stays open and tells you
which section it is on. **Cancel** stops a read in progress.

Three other things to expect. Ratings come in on the scale the source
publishes — a US Chess crosstable brings US Chess ratings, and FreePair
records them as such rather than filing them as FIDE ratings. Colours are
recorded only where the source records them; where a crosstable gives the
result and the opponent but not who had White, FreePair leaves the colour
blank rather than inventing one that would look identical to a real one.
And an address FreePair cannot read is refused before anything is fetched.

**Some addresses are entry lists rather than results.** A registration page
knows who is playing but not what they played, so what you get is a roster
with no rounds — you pair round one yourself. That is still most of the
setting-up done for you, and an entry list often carries more than names:
requested byes, membership expiry dates, and which section and schedule each
player entered.

**A roster link also brings the event's dates.** Paste a roster address
such as `https://chessreg.com/gk911/roster` and FreePair reads the
event's own page as well, so the start and end dates arrive filled in.
That matters more than it sounds: without a start date FreePair will not
pair round 1, because the date decides which rating supplement the event
is seeded on — so an import that skipped the dates handed you an event
you could not pair until you went and found them yourself.

It reads the date the event is *played*, which is not the only date on
that page: registration and refund cutoffs sit beside it, and the refund
cutoff is usually the day before. If the page cannot be read, or states
no date, the entry list still imports and the dates are simply left for
you to fill in on **Event Configuration → Basic**.

**Where an event runs the same section on more than one schedule** — a
2-day and a 3-day entry into the same Under 1800 — those arrive as separate
sections, named for both. They are separate pairing groups until the
schedules merge, and putting them together would pair players against
opponents they are not yet due to meet.

Some entry lists sit behind an interface that only answers requests
coming from the event's own page. FreePair supplies that page — the one
you pasted — and still identifies itself as FreePair, so the site can see
what is calling. Use this only for sites you organise on or have
permission to read.

**An entry list is counted before it is accepted.** These pages state how
many entrants they hold, and FreePair compares that against what it actually
read. If the two disagree the import is refused rather than completed. A
roster that is quietly short is the worst outcome available: nothing looks
wrong, the event opens, and the missing players are discovered when they
turn up to play. ChessAction counts active players separately from withdrawn
ones; only active players enter the new event, and FreePair checks their count.
If none are active, it reports that there are no active entrants to import.
Other web sources still retain withdrawn entrants as withdrawn.

Where such a roster carries both a scholastic
(NWSRS) and a US Chess rating, FreePair works out per section which one the
section is actually run on, from the IDs the entrants have rather than from
which columns exist, and seeds on that. A section where nobody has a US
Chess ID is not a US Chess section, and seeding it on an empty column would
put the whole field at zero.

A rating of 0 on a roster means **unrated**, and FreePair keeps it that way
rather than treating it as a rating of zero — a player seeded at zero would
be paired bottom board against the field for want of a number nobody has
issued yet.

Titles and withdrawals are sometimes printed into the player's name. Both
are recognized: titles are kept separately from names, and ChessAction
withdrawals are left out of the new event.

**On a scholastic entry list, the school becomes the team.** Where players
register through a school, that school is what team standings, team prizes
and the team wall chart are computed from, so it lands in the **Team**
column rather than being filed as a club. A scholastic event therefore
arrives ready to score by school without your retyping a row of it.

Some of those sites publish **two ratings**: the official monthly
supplement and a live/post-event value that has moved since that
supplement. FreePair normally seeds and pairs on the **official** rating,
because that is the one the entry list everybody has read is sorted by,
and keeps the live figure in the rating breakdown so you can see both. If
NA Chess Hub marks a section **FreePair use USCF post event rating**, that
section instead uses the live USCF value for pairing order and quad
placement. The same option is shown beside **Rating System** on USCF-rated
event and section settings. When it is on, **ID and Rating → Refresh
Ratings** also pulls the matching USCF post-event value from the US Chess
sections API for the rating type used to pair the section; when it is off,
Refresh Ratings does not ask for post-event ratings.
For each successfully refreshed player, a green check appears beside the
active Rating and its monthly and post-event comparison values. A post-event
value that differs from the monthly supplement is highlighted in red. If a
zero rating cannot be confirmed, the Roster shows a red **!** before it; hover
over the mark for the lookup reason. The warning banner reports the number of
players affected.
The player editor's **USCF** tab shows monthly supplemental and post-event
values. If no post-event result is found in the recent US Chess history
window, FreePair treats the post-event value as the same as the matching
monthly supplemental rating. Entry-fee decisions still belong to the monthly
supplemental rating, not the live value. A player who has games but has not
yet appeared in a supplement is therefore **unrated** for those fee/official-
rating purposes rather than rated zero.

Entrants who have withdrawn, cancelled or expired arrive **withdrawn**.
So does anyone still on a **waiting list**: they have no place yet, so
pairing them would be wrong, but leaving them out altogether would hide
the people you promote when somebody drops. Withdrawn, they are visible
and one click from playing.

**NA Chess Hub events can be read without the passcode.** Publishing to NA
Chess Hub needs the event's passcode, which belongs to the organizer.
Reading does not: paste the address of the event's page —
`.../Events/Details/…` — or of its **Roster** or **Pairing** page, whichever
you happen to have open, and FreePair reads the two public pages. So a
player, a parent, or a director helping out at somebody else's event can
build the file without asking anyone for anything.

Two pages are read, once each. The event page supplies the dates, the
venue, the organizing affiliate, and each section's own round count, time
control and rating system — so a six-round event arrives as a six-round
event rather than defaulting to one. The roster page supplies the entrants,
already grouped into the sections the organizer created. **A section nobody
has entered yet is still imported**, empty, because it was created on
purpose and finding it missing later is a nastier surprise than finding it
bare.

Three things on that roster matter more than they look:

- **Withdrawals.** A withdrawn player arrives withdrawn and is visible in
  the **Byes & Withdrawals** panel on the Roster tab.
- **Requested byes.** The Byes column holds the rounds each player asked to
  sit out, and they come across as bye requests. That is the part you would
  otherwise be re-keying from a printout on the morning of round one.
  Where the column instead shows the word *Request*, nobody has asked for
  any.
- **What is not in a column.** The US Chess ID is in the link behind each
  name and the membership expiry is in its tooltip; a scholastic player's
  NWSRS ID, school code and grade are in the rating cell's tooltip. All of
  it is read, so the roster arrives ready to rate rather than needing every
  player looked up again.

Entries whose fee has not been paid are listed separately at the foot of
the roster, under a notice from the organizer saying they will not be
paired. FreePair leaves them out.

### Event details

The event's **Overview** covers the name, dates, location, time control
and the defaults new sections inherit. Time control and location appear
on printed reports, so they are worth filling in even though pairing does
not use them.

These settings are grouped into tabs, because there are more of them than
fit comfortably on one screen:

- **Basic** — title, dates and venue; the format, time control, rounds,
  half-point byes allowed, rating system, pairing rule and pairing
  engine; and the organizer's name and ID.
- **Team Event** — team and match size and the default board order. Turn
  on **Team Event** first; the rest of the tab stays hidden until you do.
- **Online** — everything about this event's dealings with the outside
  world. The **NA Chess Hub** event ID and passcode come first; the
  settings that depend on them stay hidden until both are filled in,
  because none of them can do anything without credentials. Those are:
  whether to **alert when the NA Chess Hub roster has updates to sync**,
  and whether to check NA Chess Hub for roster and bye changes before
  pairing. Underneath, **Before pairing** covers requiring players to check
  in before they are paired.

  The tab was called *NA Chess Hub*. It is called **Online** because the
  rating-database check on it is not a NA Chess Hub feature at all, and a
  tab named for one service is the wrong place to go looking for it.
- **Starting Boards** — the first physical board number for each section,
  and the board packing this event uses.
- **Options** — the decision log.
- **Coin Toss** — the one coin toss that decides board 1's colour for the
  whole event. See [The coin toss](#the-coin-toss).

Everything saves as you type, on whichever tab you are on.

### Sections

Each section is paired independently and has its own roster, rounds,
standings and prizes.

The section's **Overview** puts **Starting Board** directly below **Pairing
Rule**. Hover over the board number to see how changes affect future rounds.
The section's player, round and team counts appear below the editable settings.
The **Rating Limit** group shows both advisory entry-fee bounds on one row:
**From** 0 **to** 9999 **(inclusive)** by default. **Allow Unrated Player**
appears below the range. Checkbox changes save immediately;
a typed limit saves when you press Enter or leave the field. Invalid bounds show an error and do not save until
corrected. FreePair checks the
**Rating** used for pairing, regardless of the separate "Rating limit type"
stored in the NA Chess Hub file. That type is preserved on save, but is not
displayed or used for these checks for now. Negative limits or a lower limit
above the upper limit cannot be saved; invalid imported settings warn without
preventing the event from opening.

The **Overview** holds settings, not a player list. The **Roster** flags
individual ratings instead of showing a summary above the grid.
An out-of-range **Rating** turns red immediately; hover to see whether it is below
or above the inclusive rating range. The tooltip notes that this is advisory
and will not block pairing. An amber **?** beside a zero rating means an unrated
restriction cannot be verified from that number alone. Adding or importing a
player who falls outside the range shows an advisory without rejecting the
player. When adding manually, **Add** first warns if the pairing rating is out of range:
**Continue to add** accepts the player, while **Cancel** returns to the same
Add form with its entries intact so you can change the rating or choose another
player. Imported players are flagged on the Roster. **ID and Rating → Refresh
Ratings** updates the same check when the pairing rating changes; a refresh is
not required before a positive rating is flagged. A successful refresh keeps
its green check even when the rating is out of range; only the rating turns
red. Hover for the refresh and limit details. Before **Start Pairing R1**
opens its settings, a separate advisory dialog counts out-of-range players,
shows the inclusive range, and offers a collapsible table of names and pairing
ratings, with a reason such as "Above upper limit" or "Below lower limit".
The violation list opens expanded, with up to five players visible
without scrolling. You can collapse it or drag column edges to resize them.
Unable-to-verify checks appear separately. Choose **Continue to Pair**
to proceed normally, or **Cancel** to leave pairing without starting. The
review appears again if the roster or limits change before pairing. **Pair all
sections** summarizes selected round-1 sections. **Pair stays available**:
limits never withdraw, move or exclude anyone.

- **➕ Add section** creates one. You choose the number of rounds, the
  pairing kind (Swiss or round robin) and which rating is used.
- **🗑 Delete section…** is also on the section's **Overview** toolbar.
  After confirmation, it locks the section and hides it from publishing,
  but keeps all rounds and results. Use **Undelete** to restore it, or
  choose permanent deletion separately.
- **Copy section** duplicates a section's setup, which is useful when an
  event has several similarly configured sections.
- **🖥 View → Popup Windows** opens selected sections' Roster, Byes & Withdrawals, Pairings,
  Standings, Wall Charts or Prizes in read-only windows, so you can watch
  sections side by side without extra Window buttons on each tab.

A soft-deleted section shows a warning banner in its view.
only the warning; the section remains locked and excluded from publishing.
Use the restore or permanent-delete icon beside its name in the Sections list
to take action later.

Each row in the sections list collapses with the chevron on its right, so
 a long list stays scannable. A collapsed row shows the player count first,
 followed by the current round and total rounds in brackets. **⌛** marks the
 first unfinished round; **✔** means all games in the shown round are complete.
 In a pre-paired Quad or round-robin, the number advances as each round
 finishes: for example, `4 [ 1⌛/3]`, then `4 [ 2⌛/3]`, then `4 [ 3✔/3]`.
 A Swiss section with only
 round 1 paired shows `123 [ 1✔/9]` after its results are in, until round 2 is
 paired. With no rounds paired it shows `123 [ 0/9]`. Expanded rows spell out
 the same progress—for example, `4 players · 2⌛/3 rounds`—so both views agree.
 A pending NA Chess Hub roster alert appears before these counts so it is easy
 to spot.

**The whole sidebar collapses too**, with the chevron at the top of it.
It becomes a narrow rail showing the start of each section's name, and
the chevron brings the full list back. The rail is wide enough for about
six characters, which is what it takes to tell `U1700` from `U1200` —
and if your section names need more, **drag the divider beside it**. The
divider works in both states, and each state remembers its own width, so
widening the rail does not disturb the list you get back when you expand
it. Hovering any rail entry shows the full name.

Under the **Sections** heading is the event's own total — *4 sections ·
120 players* — so the size of the event is one glance rather than a
column of numbers added up by hand. Deleted sections are not in either
figure; they are struck through in the list because they are no longer
part of the event, and counting their players would say otherwise.

Sections are laid out so that no two share a physical board number.
FreePair works out each section's starting board from the ones before it
and **uses that recommendation automatically** — pairing a round does not
stop to ask. Sections therefore stack cleanly with no setup at all, which
is what most events want.

If you do set a board yourself — on the section's Overview tab, on the
event page's **Starting Boards** tab, or with **Renumber section starting
boards** — that number is yours and FreePair will not move it. A section
put in a different room on board 40 stays on board 40 for the rest of the
event. This is the distinction that matters: FreePair fills in the blanks
and never overrules a number you typed.

#### Loose, tight, or ask me

**Board number packing is a property of the event, and you have a default.**
Under **Settings → Boards** you set the packing every *new* event starts
with — your own preference, because one director runs a club night in one
room and a five-section weekend in three. Each event then keeps its own
answer. Changing your default never moves the boards of an event that
already exists.

To change it for the event in front of you, use the event page's **Starting
Boards** tab, **Pair all sections**, or **Renumber section starting
boards**. All three edit *that event*; only the Settings dialog edits your
default.

**Loose** is the default and reserves a board for every player in the
section, whether or not they play a given round. A board number then means
the same table for the whole event: board 12 is board 12 in round 5 however
many players took byes along the way.

**Tight** reserves room only for the players who will actually be paired
next round, so the event's boards run 1 to N with nothing empty in the
middle. This is what a small club or a weeknight event wants — they set out
physical tables, and a gap in the numbering is a table nobody sits at. The
trade is that a section's range can move between rounds as bye counts
change, which is fine if you renumber and re-post the boards each round and
confusing if you do not.

The two differ by the players sitting out. If Open has 24 players but four
have taken byes, it needs 12 boards loose and 10 tight — so under tight
packing U1700 starts on board 11 instead of 13. A seven-player section is
four boards loose (one of them empty) and three tight, with the odd player
out taking the bye instead of a table.

**Prompt for starting board** asks you for each section's number when it is
paired, rather than laying the event out for you. It sizes sections the same
way Loose does — it changes who decides, not how much room a section takes.

Whichever you pick applies to **both** ways of pairing: the Pair button
beside a single section and **Pair all sections** read the same setting, so
an event lands on the same tables either way.

**Allow overlapping board numbers across sections** turns off the overlap
warning. Overlap has never blocked anything — two sections in different
rooms can quite reasonably both have a board 1 — so this only decides
whether FreePair mentions it. It follows the same default-then-event rule.

#### Moving the boards of a round that is already paired

Changing a starting board normally affects only **future** rounds, so that
pairing sheets already on the wall stay true. When the round has not started
yet that is the wrong answer, and the only way round it used to be deleting
the round and pairing it again — which risks the engine returning a
different, equally legal pairing, so fixing a board number could change who
plays whom.

Three places do it without re-pairing. Only the numbers move: the pairings,
the colours and the results are untouched.

- **The section's Pairings tab → Pairings menu → Renumber Round N
  Boards…** Acts on the round you are looking at, and the menu names it, so
  there is no doubt which round is about to move. It asks which board first,
  opening on the number the section is on now, with a **Use recommended**
  button beside it and the same overlap notice you get when pairing. This is
  the quick one during an event.
**Sections → 🔢 Renumber boards** gives each section a **Renumber
  R*n*** button beside its row. That applies the number typed in *that row*
  and moves the section's latest paired round onto it in one go — so you can
  fix one section without touching the others. Sections that have not been
  paired yet show nothing there.

  Everything on that dialog takes effect as you use it — a starting board as
  you type it, the packing choice as you pick it, **Renumber R*n*** at once
  — so it has a single **Close** button and no Apply. There is nothing left
  to apply, and a Cancel would only have promised to undo work already
  saved.
- **Event page → Starting Boards → Apply to paired rounds** does every
  section at once, using the starting boards in the grid above.

Setting a starting board and moving an already-paired round are deliberately
two actions. Setting the board affects future rounds, which is what you want
once the sheets are posted; doing both at once would silently renumber rounds
players are already sitting at.

---

## Players

### Adding players to a roster

The **Roster** tab holds the players in a section. Use **Roster Update →
Add** (or `Ctrl+A` with a section selected) to open the Add-player form.
`Ctrl+A` still selects text while typing in a text box. The form opens on
**Required**, with the name, ID, ID2, Rating and Rating 2 used for pairing.

Use the **State** box beside the Roster's general **Filter** box to show
only players with that exact two-letter state code, regardless of names
containing the same letters. Both filters can be used together and cleared
independently.

The Roster's **Rating** and **Rating2** selectors show names such as
**USCF Regular** and **FIDE Rapid**. These display names do not change the
rating keys saved in the `.sjson` file.

Notes under the ID and rating fields name the federation or rating scale
expected by the section. If the values are in the wrong slots, use
**Swap ID / ID2** or **Swap Rating / Rating 2**.

The form keeps the other player details in their own tabs: **Bye Requests**
for past and future byes; **Affiliation & Contact** for Club, State, Team,
Email and Phone; **USCF** for the USCF profile, ratings and (when the section
uses them) post-event ratings; **FIDE**, **CFC** and **NWSRS** for the
corresponding federation fields. The USCF tab shows monthly and post-event
ratings together; the post-event columns appear only when the section uses
them for pairing. **USCF Membership Expiration Date** is at the bottom of the
USCF tab. Click its date field to choose an expiration from the calendar;
**Clear** removes it. NWSRS grade is selected as K, grades 1–12, Adult, or
Not set. In Edit, fields on all tabs can be changed manually.

The **USCF**, **FIDE**, **CFC** and **NWSRS** tabs have **Find ID by name**
next to their ID fields. When an ID or rating is missing, search for the
player's roster name in the NA Chess Hub database, compare the results,
and choose **This is me**. The selected federation's ID, available rating
and (for NWSRS) school code and grade fill missing fields. The roster name
and existing values are not replaced; review the form and press **Save**.
**Pull … Ratings** is beside the federation's rating fields. If that
federation's ID is available on the tab or in a typed ID/ID2 pairing field,
click the button to look up the player by ID. FIDE, CFC and NWSRS use the
NA Chess Hub player database: FIDE supplies
standard rating and profile details, CFC supplies regular rating, and
NWSRS supplies rating, school and grade. Rapid, blitz and K-values that
the service does not provide are left alone. If a record or rating is
missing, FreePair leaves existing values in place and reports it in the
form; **Save** is still needed to apply a successful pull. The FIDE tab
shows one ID, which is saved as both the player's FIDE ID and the FIDE
ratings ID. A pull does not change the name or pairing rating on
**Required**.

On **Required** in the Add form, **Search by ID** beside **ID** looks up
that player's profile in the section's ID federation. Pressing Enter in
**ID** does the same; choose **Add** in the search results to fill the form,
then review and press the form's **Add** to add the player. Where the section
knows the federation of **ID** or **ID2**, **Find ID by name** also searches
for the roster name and fills the selected missing ID (or a zero-only
placeholder) after you choose **This is me**. **ID2** still has **Verify**,
as does **ID** when editing an existing player. These Verify
buttons check the player's ID against NA Chess Hub. They can recognize an
NWSRS ID, including an alphanumeric full ID, and fill other federation IDs
from the same player's profile. A previous successful Roster check appears
when you open **Edit**;
its player-specific ID type takes precedence over the section's usual ID
type, so you can verify again to fetch linked IDs without guessing. The
form checks the name as well as the number and does not copy another
player's profile. When a short number matches multiple federations and
its type has not been verified, check the ID type in the Roster first.
Existing IDs are not replaced: a conflicting ID is reported for your
review. Available ratings fill empty pairing fields only for their known
rating scales; review all changes and press **Save** to apply them. Editing
the name or an ID clears that field's displayed verification.

**Search Player DB…** beside the **Name** box looks up the player online.
Pressing Enter in **Name** on the Add form opens the same search instead of
submitting the form. Results include NWSRS ID, grade, rating and school code when the player has
an NWSRS profile. Choosing a result fills the matching identity, rating and
profile fields on the tabs, including those NWSRS values; review them before
Add. The section's configured ID and Rating slots determine which matching
federation values are used for pairing, including a USCF post-event rating
when enabled and available. If a matching rich value is unavailable, a value
you entered directly in the pairing field is kept. Details you already entered
that are not supplied by the result, including affiliation, contact, check-in
and bye choices, stay in place. Nothing is added until you press the form's
**Add** button.

In the Roster grid, double-click a player's cell to edit them on the tab for
that field. Optional column headers have an **×** button: click it to hide the
column and update the saved roster-column choices. Fixed pairing columns
cannot be hidden, and USCF comparison columns needed for post-event pairing
stay visible while that option is in use.

Type the player manually if you already know the details, or press
**Search Player DB…** beside the **Name** box to look them up online.
The search opens on top of the Add-player form, starts from the name you
typed there, and **runs that search straight away** — you do not have to
retype the name or press **Search** again. Press **Search** when you want
to run a different query. On **Add** it copies the chosen player's IDs,
ratings and other published details back into the same form for review.
Your team,
club, state, contact details, check-in status and bye choices stay in place.
Nothing is added until you press the form's own **Add** button. Cancelling
the search leaves whatever you already typed unchanged; cancelling the
Add-player form discards the entire new entry, even after choosing a search
result. Search is available for individual-player rosters, not calculated
Bughouse team rows.

**A number is looked up as a member ID; anything else is a name search.**
The exact matches appear first. You can press **Add** as soon as you see the
right player; that cancels the still-running close ("fuzzy") search. If you
wait, the fuzzy matches join the list, duplicates are removed, and the
closest names move to the top. This matters because the player database's
exact match ignores middle names: searching *David W. Martin* can initially
show everyone called *David Martin*, while the fuzzy search may find the
*David W. Martin* you asked for. If the exact search finds nobody, the list
waits for the fuzzy search before showing "No players found." Fuzzy searches
can take longer than exact searches, so let the search finish before assuming
no match exists.

**Use the "Narrow results" box to sift a long list.** A common name can
come back forty or more players deep. Typing in that box filters the rows
already on screen — it does not run another search, so it is instant — and
it matches any column, so a middle initial, a state, an NWSRS grade or school,
or part of any ID works. Clearing the box brings the full list back.

Adding a player after the event has started is supported. For rounds already
paired, FreePair defaults the earliest missed rounds to half-point byes up to
the section's effective allowance, then uses zero-point byes for the rest. The
Add-player form shows each choice on **Bye Requests**, where you can change
any missed-round result before committing the player.

### Working on several players at once

**Ctrl-click or shift-click** rows in the roster to select more than one,
then use **Roster Update** — the menu shows how many you have selected,
so it is never a guess about what it will touch.

- **Edit selected players…** — changes the fields a group can genuinely
  share.
- **Delete selected players** — soft-deletes them all. They stay in the
  roster and file, with their byes preserved, and can be restored.
  Available before pairing starts and later for players with only byes
  or no games. If anyone selected has an opponent pairing or game,
  even with no result yet, deletion is blocked for the whole selection;
  hover over the menu item for the reason.
- **Restore selected players** — brings back the ones that were deleted.
  Deleted players stay listed in the roster, so you can select them the
  same way.

**Only the fields you tick are changed.** The edit window has a tick-box
beside each field, and anything you do not tick is left exactly as it is.
That is what makes it safe to set the club for eleven players without
disturbing the three of them who are on a team.

**A ticked field with an empty box clears it.** That is deliberate — it
is how you empty a placeholder that came in with an import.

**Byes replace rather than add.** Everyone selected ends up with exactly
the rounds you list, which is what "these six are all away on Saturday"
means. If you want to add a round to byes people already have, edit them
individually.

**Names, ratings and IDs are not offered.** They identify a player.
Applying one value across a selection would not be an edit, it would be
losing eleven players' details at once.

**Nothing is half-done.** If any part of the change cannot be applied,
none of it is, and FreePair says so. You never end up with the first four
players changed and the rest not.

### Deleting a player who never played

On **Roster**, open the player's **🗑** menu in **Actions** and choose
**Delete**. After confirming, the row stays visible with status
**Soft-deleted** and a **Restore** arrow. The trash icon turns **red** to
show that its next delete action is permanent; restoring the player turns
it green again. This first step is reversible:
the player's data and byes are still kept, but their byes are hidden from
pairing and bye displays and exports until restored. **Restore** brings
back their bye rows and points. Clear the roster search if you cannot
find the row. A popped-out roster is a read-only mirror;
make these changes in the main window.

To remove the player completely, open that row's **🗑** menu again,
choose **Permanently delete…**, and confirm **Permanently delete**.
This removes the player from the roster and future USCF exports, along
with their recorded and requested byes. Restore is no longer available;
you would need a backup to recover them. Already-exported files are not
changed — generate a fresh export.

**Bye-only players can be deleted after any number of paired or played
rounds**, including withdrawn players and players with manual full-point
byes. A player with any opponent pairing or game cannot be deleted,
including an unscored pairing or a forfeit. Hover over the trash button
or disabled menu item for the reason. FreePair does not delete or unpair
games to make a player eligible. Use withdrawal to keep a player's games
while excluding them from future pairing.

**Finish the two-step decision before pairing the next round:** restore
soft-deleted players or permanently delete them. Existing rounds and
other players' games remain intact. **Restore selected players** also
remains available from **Roster Update**. Team-wide deletion is still
limited to before round 1; the bye-only exception is for individual players.

### Verifying IDs and ratings

**ID and Rating** verifies USCF and FIDE IDs against the online player
database and fills in the current ratings. On the Roster header, the **✓**
button beside the **ID** selector runs **Verify IDs**, and the **↻** button
beside **Rating** runs **Refresh Ratings**. They are shortcuts to the same
menu actions, with the same checks, review dialogs and warnings.

**ID and Rating** → **Verify IDs** requires a known federation and a matching
name to verify an ID, because the same number can identify different people
in USCF and FIDE.

Repeated **Verify IDs** and **Refresh Ratings** checks only applicable ID or
rating columns that are not yet confirmed. An existing green check or manual
confirmation stays intact; an unresolved column can still be retried. If
some columns are already confirmed, choose **Check outstanding only** (or
**Keep confirmations (no lookup)** when all are confirmed). To deliberately
replace earlier evidence, tick the acknowledgement and choose **Recheck
all**. Cancelling leaves everything unchanged. An all-confirmed default
does not contact a rating service or replace warnings. NWSRS IDs are
classified locally; outstanding NWSRS ratings are fetched from the NWSRS
service, not from the US Chess/FIDE rating preview. The existing paired-round
and rating-supplement warnings still apply before a requested lookup.

**On a FIDE-rated section it also fills in the FIDE half of the roster.**
Plenty of events arrive with national IDs and national ratings and nothing
else — an event imported from a national source usually does. For each
player being checked who is still missing FIDE details, FreePair looks up their **FIDE ID,
rating, federation and title** and fills in whatever was blank. Without
them the Norms tab sees a field of unrated, untitled, federation-less
players and reports that nobody is near a norm, which looks like an answer
rather than missing data.

Three things it deliberately does not do. It never overwrites a value you
typed — if you corrected a federation by hand it stays corrected. It never
puts the FIDE rating in the pairing rating column, because a US Chess event
pairs on US Chess numbers and reseeding on a different scale would reorder
the whole field. And a player with no ID at all is skipped rather than
matched by name, since two players share a name often enough that guessing
would eventually attach the wrong title to somebody in a norm report.

The FIDE ID is written into the **ID2** column and the FIDE rating into
**Rating2**, which is where a dual-rated event keeps them and how they
travel back out to a SwissSys file. Both columns are then
labelled with the federation they hold — **ID2 [FIDE]** and **Rating2
[FIDE]** — so the FIDE export and the rating refresh will use them, and so
two ratings side by side cannot be mistaken for the same scale. Turn ID2 and
Rating2 on under **Optional Columns** if you do not already show them.

An ID2 already holding another federation's ID is never overwritten — the
FIDE ID is still recorded, just not in that column. And on a FIDE-only
event, where the first column already is the FIDE ID, nothing is copied to
ID2: it would show the same number twice.

A large section is one lookup per player, so it runs behind a progress
window you can cancel — one for the ID check, then one for the FIDE
lookup, each saying which it is. Cancelling keeps whatever had already
been found.

**Every name in the roster is a link.** Clicking one opens the player
database in your browser, searched for that exact name instead of the slower
fuzzy search. It is a search rather than a jump to one profile, because a name
can match nobody, one person or several — the identification is yours to make,
not FreePair's.

**The pairing Rating value opens the matching rating profile.** For USCF- and
FIDE-rated columns, click the number to open that player's federation profile.
**Use post-event rating** appears only when the primary **Rating** is set to
USCF Regular, Quick, or Blitz (including the online versions). When enabled,
the USCF Rating value opens the player's tournament ratings page instead.
If FreePair has no matching federation ID, the number remains plain text.

**Only national IDs are checked.** US Chess, FIDE and CFC IDs are digits
only, so an ID carrying letters is not one of them and is never looked
up as one — it is left unchecked and labelled as such rather than
guessed at. An ID with the shape of an NWSRS one is recognised and the
column is labelled **NWSRS**; use **Roster Update** to check those
against the NWSRS database instead. If a section was previously
mislabelled this way, running the check again corrects it.

**Roster Update** re-pulls live ratings for the whole section. It first
checks that every ID column holding data has a known federation, because
otherwise it cannot tell whether the number it is about to overwrite is a
USCF rating or a FIDE one. That classification is saved in the event file,
so once a section has been through **ID and Rating** it stays classified —
closing and reopening the event does not send you back to square one.
The refresh checks identities again where there is no matching verification
result, rather than treating a saved column label as proof of identity.

**No ID2 means no secondary lookup.** If a player has no secondary identity,
ID checking skips ID2 and Roster Update skips Rating2. A linked FIDE profile
alone does not trigger extra lookups or fill these absent fields. Existing
secondary values and manual confirmations are retained, not cleared. Primary
ID and rating checks still run normally. A stored NWSRS identity assigned to
the secondary column counts as ID2 even when the raw ID2 field is blank.
If the only identity present is a known FIDE ID in **ID2**, verification
checks FIDE directly; it does not send that number to US Chess first.

**The green tick beside Rating confirms the primary rating, not Rating2.**
It appears whether the primary number changed or was already current. A
confirmed USCF rating still gets its tick when an optional FIDE rating is
unavailable; a successful Rating2 lookup alone cannot tick an unchecked
primary rating. When post-event pairing is active, the same tick also appears
before the matching USCF monthly and post-event comparison values. The red
difference color remains independent of that confirmation. Hover over a tick
for the refresh outcome.

**Pairing does not undo your roster checks.** Saved
automatic ID-verification and rating-refresh indicators survive pairing,
unpairing or deleting a round (including Round 1), and reseeding. When the
same players' ID and rating contexts are unchanged, their ticks, warnings,
and column-heading all-clears stay in place; confirmation dropdowns do not
return merely because a round changed. Changing a rating invalidates that
rating's automatic tick, not its ID tick or an unchanged other rating.
An identity or federation change, ambiguous player/section identity, or a
subsequent unsuccessful lookup can invalidate the affected evidence.
**Automatic ID-verification and rating-refresh results are saved in SJSON**,
independently for ID, ID2, Rating and Rating2. Closing and reopening the file
keeps matching results and their original check times; hover over a tick to
see when it was checked. Reopening does not run a new lookup or pretend the
saved result is fresh. Any source-reported rating-list date is also retained.
Older files without this evidence start unchecked until a check is run and
saved. Restoring an earlier saved version restores that version's matching
evidence. Automatic results remain distinct from manual TD acknowledgements.

**To confirm a value yourself**, open the small dropdown beside **ID**,
**ID2**, **Rating**, or **Rating2** in the roster. The dropdown appears only
when that value still needs confirmation; it disappears once an automated
check or your manual confirmation marks it verified/refreshed. Choose **Mark as verified
(TD)** for an ID or **Mark as refreshed (TD)** for a rating. The green tick's
tooltip says **Manually confirmed by TD**, not that a database checked it.
This records your assertion without changing the number or running a lookup.
Blank IDs and missing ratings cannot be confirmed; unrated **0** can.

**An all-zero ID is a placeholder, not a federation identity.** For **0**,
**00000000**, or another all-zero value in either ID column, choose
**Confirm no ID (TD)**. Its tick means you reviewed **no federation ID on
file**; the tooltip makes that distinction explicit. The zeros stay exactly
as entered, no ID-0 lookup is made, and the acknowledgement does not authorize
a federation lookup. Replacing the placeholder with a real ID clears this
acknowledgement so the new identity can be checked.

Manual confirmations update the existing row in place, including hiding its
dropdown immediately. They do not reset your search, selection, sort order,
or scroll position, in either the main section or a popped-out section.

Manual confirmations are saved with the event and survive closing and
reopening it. Changing
the value or its identifying context invalidates it. A later completed ID
verification or rating refresh replaces the affected manual confirmations
with the new results, including an unconfirmed result when a lookup fails.
Unattempted columns, including a missing or zero-placeholder ID2, keep their
manual acknowledgements.
Manual marks do not bypass the database identity checks used by a refresh.

**A green check before a roster column heading means everyone applicable
is addressed in that column.** The heading's tooltip gives confirmed/total
counts for the **whole active roster**, not just your search results.
Withdrawn players count; soft-deleted players do not. Automated checks and
matching manual confirmations both count, including an explicitly reviewed
zero-ID placeholder or a confirmed unrated rating. Merely knowing a column's
federation is not confirmation.

A blank primary ID prevents the ID heading from getting a check. Players
without ID2 are excluded from both secondary headings, even if an old
Rating2 value is displayed. An explicit zero ID2 is different: it counts and
needs your acknowledgement; its Rating2 also needs confirmation if present,
and a missing Rating2 cannot earn a tick. An empty roster or a column with
no applicable players never gets a green check. Editing a confirmed value
or receiving an unconfirmed verification/refresh result removes the affected
all-clear. Rating headings name the recorded rating scale, falling back to
the adjacent ID federation only when the scale is unknown.

**Unrated can be a confirmed answer.** A primary USCF rating of 0 gets a
tick when the verified US Chess member's complete rating record confirms
that no regular rating is published (or explicitly reports regular 0).
When the member search has no rating, FreePair checks US Chess's detailed
member record rather than assuming that a missing number means zero.
An incomplete response, missing member, missing ID, unverified identity,
or unreachable service is not proof of being unrated and earns no tick.
A missing rating never clears a positive stored number: even a definitive
unrated response leaves it in place, unconfirmed, with an explanation.

**Refresh feedback stays in the Roster.** The warning banner reports how
many players' ratings could not be confirmed; it does not open a results
dialog. A stored zero that the lookup could not confirm gets a red **!** in
the theme's error color. Hover over it for the lookup reason. A zero is not
assumed to mean unrated: when US Chess authoritatively confirms an unrated
player, the rating gets the usual green check instead. Confirmed, unchanged
ratings also get green checks, while changed values remain highlighted as
usual. Running the refresh again still checks values that already match. A
preview with no differences skips only the review dialog, not the refresh.
Confirmations describe the returned rating data, not a guarantee that the
service has published the supplement your event needs — the timing warnings
still matter.

Two warnings exist here on purpose:

- Once a round has been paired, **Verify IDs** and **Refresh Ratings** show
  a warning naming the operation, section and paired-round count before
  starting. **Do not verify IDs** or **Do not refresh ratings** is the default
  button and leaves the roster unchanged; continuing
  requires acknowledging the risk and explicitly choosing **Verify IDs anyway**
  or **Refresh ratings anyway**. Save a copy or checkpoint first. Changed
  identities, names, or ratings can conflict with the published starting list.
  Existing rounds are not recalculated, and already-paired players are not
  reseeded or renumbered by these operations. Review the published roster
  against the new data. This safeguard applies when you explicitly request
  those roster operations. **Pair next round** does not automatically check
  or refresh ratings after round 1, and does not repeatedly open this warning.
  The event option **Check ratings against the rating database before the
  first pairing** applies only while that section has no rounds. Deleting
  all its rounds makes the first-round check eligible again.
- If the ratings a refresh would fetch are from a different supplement
  than the one this event is played on, FreePair says so — see below.

Both need an internet connection.

### Which rating supplement your event is paired on

US Chess publishes a rating supplement on the 1st of each month, and FIDE's
rating list works the same way. **The one your event uses is decided by the
date the event starts** — not by the date you happen to be sitting in front
of FreePair. Those two come apart around the 1st of a month, in both
directions, and each one breaks an event differently.

**An event that started last month keeps last month's ratings.** A weekend
event starting 30 August is still played on the August supplement when you
pair round 3 on 1 September. That is the point of pairing on the supplement
in force at the start: a player's rating cannot change in the middle of the
event they are playing.

Because the answer is always "change nothing", **pairing an event dated in a
past month raises nothing at all** — no warning, no rating comparison, no
dialog. That covers the ordinary cross-month weekend event and it covers the
much commoner case of opening an old file to rehearse or try something out.
A message you can only ever dismiss is not worth putting between a director
and a round. If it really is a *new* event rather than a continuing one, the
fix is to change the start date on the event page — the ratings follow the
date, not the other way round. (Asking for **Refresh Ratings** yourself on
such an event still warns, because there you have deliberately asked to
change something.)

**An event that starts next month is compared against today's ratings.**
Setting a 1 September event up on 30 August is normal, and so is pairing it
early. The September supplement does not exist yet, so August's are both the
newest anyone can get and what round 1 would be seeded on either way — which
makes them the right thing to check against. FreePair no longer lectures you
about the calendar here; it simply compares, and speaks up only if some
player's rating in your roster differs from the published one, listing who
and recommending the refresh.

**Round 1 will not pair without a start date.** This is the one case
FreePair refuses outright rather than warning. Every other situation is a
judgement you are entitled to make, but with no date there is no question to
answer — FreePair cannot tell which supplement the roster ought to hold, and
assuming "today" would quietly pair that 30 August event on September's
numbers. Set the date on the event page and pair again.

The comparison runs **before round 1 only**. After that the field is seeded,
and moving ratings would only make the standings argue with the wall chart.
Pairing all sections at once asks once for the event rather than once per
section, because the answer is a property of the event.

### NA Chess Hub roster sync does not compare ratings

FreePair no longer reports rating differences between your roster and the
NA Chess Hub event roster. A rating can differ because the TD intentionally
edited it, refreshed from a federation supplement, or chose post-event USCF
ratings for pairing. FreePair assumes the TD has reviewed ratings
deliberately and does not show a separate NACH rating-difference alert or
offer to overwrite roster ratings from NACH. **New registrants** do bring in
the player details available in the downloaded roster, including federation
IDs and ratings; existing players' edited values are not overwritten. In
USCF sections, a valid pairing ID also links the monthly and post-event
ratings to the player's profile when the separate USCF ID field is absent.
The import is not a database verification: run **ID and Rating → Verify IDs**
and **Refresh Ratings** when you want those checks.

### Checking ratings against the rating database

**Rating checks are manual roster actions.** FreePair no longer runs ID
verification or rating refresh automatically before pairing round 1. Use
**ID and Rating → Verify IDs** and **ID and Rating → Refresh Ratings** from
the roster when you want those checks; pairing assumes the TD has already
done that due diligence.

**Refresh Ratings** asks whether your roster matches the published rating
supplement. It is where a new federation rating supplement shows up, and it
is now run only when the TD chooses it from the roster.

For multi-section events, **Rosters → Verify Player IDs for All
Sections** and **Rosters → Refresh Ratings for All Sections** run
those same roster tools section by section. They skip sections where the ID
and rating tools do not apply.

An event can want either, both or neither, but both are now explicit roster
actions. A field seeded on last month's numbers is a mistake you normally
find out about from the player it cost, which is why **Refresh Ratings** is
there — but FreePair will not run it automatically during R1 pairing.

**Each rating is refreshed against the right federation.** A section's pairing
column is not always US Chess — a FIDE-rated section carries the FIDE ID and
FIDE rating in the pairing slots, with the US Chess pair in ID2 and Rating2 —
so FreePair reads the column's federation from the file (or from a *Verify
IDs* pass, which is sharper) and asks that federation. A FIDE section is
compared with FIDE, a US Chess section with US Chess, and an NWSRS section
with neither, because the NWSRS scale has no conversion to a national one.
Records are also matched back: the federations number their members
independently, so the digits of a FIDE ID are frequently a live US Chess ID
belonging to somebody else, and a record that turns out to be that other
person is discarded rather than reported.

When you choose **Refresh Ratings**, FreePair looks each player up and, if
anything differs, opens a review that answers the question a bare list of
numbers cannot: **which of the two is the one your event is played on.**

The header names the **event**, its **start date**, the **supplement being
compared against** — "September 2026 supplement [USCF]", or "[FIDE]" on a
FIDE-rated section — and **today's date**, so the two dates can be compared at
a glance. For an event set up months or years ahead, the supplement named is
the current one, because that
is the list the numbers beside it actually came from; naming an unpublished
future month there only made the table confusing. Under it is a
recommendation in plain words, and then a table: section, player with their
ID and federation, the rating in your roster, the supplement rating, the
difference, and what is recommended for that player. The ID and the label in
that table are always the ones belonging to the federation being compared, so
they agree with the numbers beside them.

**Both rating columns are checked.** On a dual-rated section the pairing
rating and Rating 2 go stale at the same time and for the same reason, so each
gets its own row and the **Column** tells you which is which. A player whose
FIDE and US Chess ratings have both moved appears twice; *Refresh* takes both,
and a column that already matches is left alone rather than listed. A blank
Rating 2 beside a published number counts as a difference too — it is printed
on the wall chart and goes into the rating report, and "unrated" there is
wrong in the same way a stale number is.

Only the **pairing** column decides the recommendation at the top. That verdict
is about the supplement your event is seeded on, and a second column whose
federation happens not to publish a list date must not be able to talk you out
of a refresh the seeding needs.

**When the rating database is behind, the header gains a "Database has"
row and the recommendation turns into "not yet".** A supplement is
published on the 1st, but the services that serve it do not all ingest it
that morning. Ask for September ratings on 1 September and you may be
handed August's — with no error, because as far as the database is
concerned it answered your question.

That is the one failure worth guarding against most carefully, because it
*looks like success*. You press refresh, numbers change, and you walk away
believing your roster holds the current ratings when it holds last
month's. So FreePair reads the rating list date that comes back with every
lookup and checks it is the list your event is played on. When it is not,
it names the month the database actually served — "August 2026 supplement"
— and recommends waiting rather than refreshing. There is nothing else to
do about it: the ratings you want do not exist on that service yet. Try
again in a day.

FreePair no longer runs this check automatically on the way to pairing. If
the rating database is behind, you see the explanation when you choose
**Refresh Ratings** yourself, before anything is written to the roster.

If most records come back on the right list and one straggles, that single
record does not change the headline — the month reported is the one the
database as a whole is answering from.

**A partial answer says so.** When some of the section could not be checked,
the review names the count — "28 of 33 player(s) checked — 5 could not be
looked up". A list of differences reads as a complete picture, and silence
about the rest is ignorance rather than agreement.

**The recommendation can also be "do not refresh" for the opposite
reason.** An event that began on 30 August is played on August's ratings
even once September's are published; refreshing then would move a running
event onto a list it is not being played under, and the standings would stop
agreeing with the seeding. FreePair says so, and the refresh button becomes
**Refresh anyway** — an explicit override behind a tick rather than the
obvious thing to press. You will only meet this by asking for **Refresh Ratings** yourself.

When refreshing *is* right, the tick guards the other button instead. The
discouraged action is always the one you have to acknowledge, whichever it
happens to be that day.

**Refresh ratings and pair** takes the published ratings and carries straight
on with the pairing — no cancelling, no going to the Roster tab, no starting
again. Sections not yet paired are re-seeded, because rating decides seeding.

**The same review appears on the Roster tab.** *ID and Ratings → Refresh
Ratings* shows it before it does anything, so the answer to "should I refresh
today?" is on screen at the moment you are asking it, rather than being
something you have to work out from the calendar. If every rating already
matches the supplement, it says so and does nothing.

If the database cannot be reached, the round pairs as though the check were
off; an outage must not be able to stop a round going out. Which supplement
applies is decided by the event's start date — see *Which rating supplement
your event is paired on*.

### Optional columns

**⚙ Optional Columns** chooses which columns the roster shows. By default
columns with no data are hidden so the grid stays readable; turn on the
"show empty columns" option when you are about to fill them in. The
Status column is also hidden by default because it is normally blank;
turn it on when you want a compact **Withdrawn**, **Soft-deleted**, or
**Byes** callout. **Email** and **Phone** are also hidden on a fresh
layout because they are contact details, not pairing/scoring columns; turn
them on when you need to work contacts from the roster. The choice is saved
with the section.

Use **Restore Default** in **Optional Columns** to reset the column order and
visibility, then click **OK** to save. The fixed **ID**, **Name** and **Rating**
columns stay visible; ID and Rating follow the section's slot metadata. The default layout
also enables **Title**, **State**, **Team**, **Score**, and half-, zero- and
full-point bye columns. Optional columns with no data remain hidden unless
**Show empty columns** is enabled.

**Title** is shown by default. On a FIDE-rated section it decides the
order of players on equal ratings, so it is worth seeing next to the
pair numbers rather than having to go looking for it. Untitled players
leave the cell blank. Turn it off in the chooser if you do not want it.

**FIDE Country** appears once two things are true: the section is FIDE
rated, and at least one player has a federation recorded. **Verify IDs**
fills the federations in.

It follows the **section's** rating system rather than the event's, which
matters more often than it sounds — a norm round-robin pinned to
USCF/FIDE inside an event still set to US Chess is an ordinary way to run
one, and the column belongs on it. If the column is missing on a section
you expect it on, check the section's rating system on the **Overview**
tab before suspecting the lookup: everything else FIDE about the tab —
the ID2 and Rating2 headings, the Norms tab — reads the same setting.

### Copying a player's details

The roster's **Actions** column — the icons at the far left, next to the
✏ pencil — has a 📋 button. It opens a short list of everything FreePair
holds for that player: name, ID, rating, title, club, state, team, email,
phone and score. Press **Copy** beside the one you want and the window
closes with that value on the clipboard.

The pair number and the status are deliberately not on the list. Neither
travels: a pair number belongs to this section's seeding and means
nothing outside it, and *Active* is FreePair's word for the absence of
news.

The copy buttons used to sit inside the ID, Name, Rating, Team, Email and
Phone cells themselves. Six icons repeated down every row cost more width
than the values beside them, and you read past all of them on every line
to reach the data. One button per row does the same job and gives the
space back to the roster.

**Phone numbers are shown grouped** — *(206) 555-1234* rather than the run
of digits a registration form collected — so a column of them can be read
and compared. Only numbers FreePair can recognise with certainty are
regrouped; an international number is shown exactly as it was entered,
because guessing at the grouping of a number whose country is unknown
produces something that looks authoritative and is wrong. Nothing is
rewritten in the event file either way.

### The counting column

The roster's leftmost column, headed **#**, is a plain running count of
the rows in front of you: 1 at the top, whatever the last number is at
the bottom. It is **not** the pair number, which lives in its own column
a little further right.

The difference matters as soon as you sort. A pair number is a player's
identity and stays with them, so once you have sorted by state, rating or
name, the pair numbers are scattered and nothing tells you how far down
the list you are. The **#** column renumbers itself with the sort, so
sorting by state and reading the first and last **#** of a run tells you
how many players are from that state — no counting rows with a finger.

Click a column heading to sort the roster by that field; click again to
reverse the direction. If you then edit a player (for example, add a team
name), the roster keeps your chosen column and direction instead of jumping
back to its starting order, even briefly. The same player stays selected,
not whichever player happens to occupy the old row position. Changing the
field you sorted by moves that player to the right place in the updated order.

Because it only ever describes the current order, it cannot be sorted by
and it is not printed on any report.

### The roster sorts itself before round 1

Until the first round is paired, the roster keeps itself in seeding
order. Add a player and they drop into their proper place rather than
onto the end; correct someone's rating, or give them a title, and they
move accordingly. Equal ratings are broken by the section's own rules —
including the title step on FIDE sections — so what you see is the
order the event will actually pair on.

Refreshing ratings re-sorts the roster the same way.

**Once a round is paired this stops**, and pair numbers are fixed for
the rest of the event. They have to be: the rounds already played refer
to players by those numbers, so renumbering would change who is
recorded as having played whom. Editing a player after that point still
works — the number just stays put.

### Check-in

Some events pair only players who have physically arrived. Turn on
**Players must check in before pairing** for a section, then use
**Check-In Player** and **Undo Check-In**. Players who have not checked
in are left out of the pairing pool.

**Checking in on site and checking in online.** If your event is on NA
Chess Hub, players can check themselves in there, and a roster sync
brings those check-ins across. Most players still check in with you at
the desk, and the website has no way of knowing that.

So a sync **never clears a check-in you made**. It reports the
difference — "checked in here, but not on NA Chess Hub" — as a note you
cannot apply, in the same way it reports a walk-up entrant the site has
never heard of. Your desk is the authority on who is standing in the
room.

If somebody is genuinely not there, clear their check-in on the roster.
That stays a deliberate click, because the two mistakes are not equal: a
player wrongly marked present is spotted at the board and costs a
minute, while a player wrongly marked absent is not paired at all, and
usually nobody finds out why until the round has started.

### Teams

For team events, **Team section** enables team handling, and
**Team Setup** and **Team Lineup** define the teams and board order.
FreePair can avoid pairing teammates against each other; where the rules
require it, that preference is relaxed rather than broken.

#### Making teams from family names

Scholastic and club events are full of siblings, and the usual wish is
that they do not meet in round 1. **👪 Make Teams With Same Family Name**
puts everyone who shares a surname onto one team, which is what
**Avoid pairing teammates** then works from.

It is in two places, and they do the same thing to different amounts of
the event:

- **Rosters → Make Teams With Same Family Name for All Sections** — every
  section, all ticked to start with. Untick the ones to leave out.
- **Roster Update → Make Teams With Same Family Name** in a section, or
  **Rosters → Current Section [name] → Make Teams With Same Family Name**, or
  **Rosters → Sections → [section name] → Make Teams With Same Family Name** —
  that section only. The section list is not shown, because there is nothing
  to choose.

**Nothing changes until you press Make teams.** The dialog is a preview:
it lists every player it would move, with the team they have now — shown
as *(none)* when they have none — and the team they would get. If the
list is empty the button stays disabled, and the line at the bottom says
why.

**A surname held by one player in a section is left alone.** There is
nobody for them to be kept apart from, so a team of one would be a label
that does nothing. For the same reason, families are worked out **within
each section**: two players in different sections can never be paired, so
calling them teammates would change nothing and would make the section's
own team count read wrong.

**Team name** is a pattern. `{family}` is replaced by the surname, so the
default `Team {family}` gives *Team Nguyen*. Type whatever your event
uses — `{family} family`, `{family}s` — and the example beside the box
shows the result as you type.

**Overwrite current team name** is off, and that is deliberate. A team
you typed in yourself, or that arrived with an import, is a fact about
the event; a family team is a convenience. Players who already have a
team are listed separately under **Left alone**, with the team they keep,
so you can see them and decide. Tick the box to replace those too — the
report then shows their old team in the **Previous team** column.

> **If the section is already paired and set to avoid teammates, you get
> a second warning, and you should read it.** Those two things together
> mean the pairing engine is using team membership right now. Changing it
> changes who can face whom from the next round on, and re-pairing a
> round you have already published will produce different boards. Rounds
> already played and results already entered are not touched, and
> **Undo** reverses the whole batch while the event is open.

You will not see that warning for a section that is unpaired, or one that
is not avoiding teammates — in neither case can this change a pairing, and
a warning that appears when nothing is at stake is one you learn to click
past.

### Merging sections

Large opens often run one event on two schedules — a 3-day and a 2-day
that starts a day later and plays its early rounds faster — and join them
into a single field partway through. **Merge Sections** does that. It
is on **Sections**, and on a section's **Pairing** menu
where that section starts already ticked.

The dialog lists every section with its pairing engine, pairing rule,
scheduled rounds, rounds paired so far and player count. Tick the ones to
combine, or use **Select All** and **Deselect All** above the list to change
all the ticks at once. These buttons only change the selection; they do not
merge or delete anything. The list fills the available window height;
resize the dialog to see more sections at once. If there are more than fit,
scroll the list. When duplicates or compatibility warnings need review,
those areas scroll separately so the section list remains accessible.

Sections can only merge when they agree on the things that would
otherwise contradict each other: the same pairing engine, the same
pairing rule, the same number of scheduled rounds, and — once any of them
has been paired — the same number of rounds played. If a combination is
refused the dialog says exactly which differences are in the way, so you
can see whether it is fixable.

**Every result must be in.** A section with a game still unscored cannot
be merged, and the dialog names the section and the rounds concerned. The
merged section pairs its next round straight away, and that pairing reads
scores, colours and float history from the rounds before it — so one
missing result does not simply leave a gap on the wall chart, it pairs
somebody against the wrong opponent. A forfeit counts as a result;
an unplayed game does not. The **Results** column shows each section's
state before you tick anything.

**Different time controls are fine.** A 2-day schedule playing quicker
early rounds is the reason this exists.

Everything is carried across: rosters, pairings, results and byes.
Pairing numbers are re-issued across the combined field, and every
reference to them moves too, so games stay attached to the players who
played them.

**Players entered on more than one schedule** are found for you, matched
by USCF or FIDE ID where they have one and by exact name otherwise — a
nine-round open on three schedules can have the same player entered three
times, having lost their way through the first, re-entered on the second
and finally started the third.

They are listed in a table: one row per player, one column per section
being merged. The row shows their **name, ID and rating** so you can
satisfy yourself these really are one person before withdrawing anybody.
**Matched on** tells you what the match rests on — an ID is good
evidence, a name alone is a guess and is flagged.

In each section's column you will see either:

- **Not in this section** — they never entered it; or
- a **Withdrawn** tick box.

**Tick Withdrawn until exactly one section is left unticked.** That is
the section they carry on in. The last column, **How to continue**, says
what the ticks currently mean:

- _Continues in merged section as a player from {Section}_ — settled.
- _Will withdraw from merged section_ — every section ticked. Right for
  someone who withdrew from every schedule and never came back.
- _Can't continue — active in multiple sections_ — more than one section
  is unticked. Merge stays blocked until you resolve it, because two
  active records would put the same person on two boards in the next
  round, against two different opponents.
- _They are different players_ — the **Different people** box is ticked.

**These tick boxes read one way.** They describe the merged section and
nothing else. A box starts ticked where that section already has the
player withdrawn, because that is your own most recent statement about
them and is nearly always still what you want — but it is only a starting
point. Unticking it carries that appearance forward into the merged
section **without** reinstating them in the section they left; ticking a
box withdraws them from the merged field **without** touching their
record in the section they played. The original sections are kept
untouched and marked deleted, and the merge never writes back to them.

Because the file usually already says which appearance is live, most rows
in this table need nothing from you.

If the match is wrong — two juniors who share a name, or two players
issued one ID — tick **Different people**. They then all carry on as
normal players, and nobody is withdrawn. The Withdrawn boxes on that row
grey out, because with no duplicate to resolve there is nothing left for
them to say.

Every appearance that is not carrying on is renamed
`{Player}-{Section}-Withdrew` and marked withdrawn. **Nothing is lost
either way**: every appearance stays in the merged section and keeps the
games it played, so those games still count and still rate.

The suffix is only for players who appear more than once — it exists to
explain why one person has several rows. Somebody who simply withdrew
from a single section keeps their name unchanged.

The merged section takes its settings — tiebreaks, prizes, time control,
first board, acceleration — from whichever source section you choose,
defaulting to the first.

**The original sections are kept but marked deleted.** They stay
available to look at and to restore, but they are left out of the USCF
and FIDE rating reports and out of publishing, because their games are
now being reported by the merged section and would otherwise be counted
twice.

### Deleting several sections

**Sections → Delete Sections** removes several sections at once —
for example, thirty quads you no longer need. **Nothing starts selected.**
Each row shows the section name, full **Roster size** (including withdrawn
and soft-deleted players), existing **Rounds**, and soft-deleted status.
The selected count stays visible below the list.

- **Select All Unpaired Sections** replaces the selection with sections
  that have **no rounds at all**. A paired round with no results is still
  paired and is not selected. Imported progress counters do not override
  the rounds that actually exist.
- **Deselect All** clears every tick.
- **Select All** is **red**: it selects every section, including those with
  played games and recorded results. You can also tick any row manually.
  Empty and soft-deleted sections are available too, unlike in the report
  chooser. Deleting every section is allowed and leaves an empty event.

**Delete selected...** is disabled until at least one section is selected.
It opens a **separate destructive confirmation**, listing exactly which
sections will go and warning that **the sections AND their entire rosters,
all pairings and results, and prizes are deleted** — this is not just
clearing pairings. Scroll the list for a large selection, then choose
**Delete selected sections** only if that is what you intend. **Cancel**
is the safe default in both dialogs and leaves the event unchanged.
The menu action is unavailable while the app is busy or loading.

The batch is one change: **Undo** restores all of it while the event is
open, and FreePair attempts to save an earlier-version checkpoint before
applying it. The updated event is auto-saved. Already printed or published
copies are not retracted. If the event changes while you are choosing or
confirming, deletion is cancelled; reopen **Delete Sections** and review
the current data rather than deleting anything you have not confirmed.

### Moving players between sections

**⇄ Move players…** transfers players between sections, carrying their
history with them. This is the correct way to handle a player who was
entered in the wrong section. Use **Copy (keep players in the source section too)**
when both sections should retain the player.

After a successful move or copy, FreePair opens the destination on
**Standings**. The crosstable makes new arrivals easier to distinguish from
players with history in earlier rounds. Switch to **Roster** or **Pairings**
when you are ready to review their details or pair them.

If the destination has paired rounds, FreePair defaults the earliest missed
rounds to half-point byes up to the destination's effective allowance, then
uses zero-point byes for the rest. Choose a result under **Result for
already-paired rounds** to change any default; that choice applies to each
selected player. The dialog content scrolls as needed; **Cancel** and **Move**
stay available at the bottom.

### Scholastic events rated by NWSRS

NWSRS is the NorthWest Scholastic Rating System used across Washington,
Oregon and Idaho. FreePair opens events rated `NW`, and events rated on
NWSRS alongside a national system (`USCF_NW`, `USCF_FIDE_NW`,
`CFC_FIDE_NW`, `USCF_CFC_FIDE_NW`).

**An NWSRS rating is on its own scale.** It is not a US Chess rating, not
a FIDE rating, and there is no conversion between them — the same child
is usually rated several hundred points lower on the NWSRS scale than on
the USCF one. FreePair never mixes them and never converts. The Roster
columns are named **NWSRS Rating**, **NWSRS ID**, **NWSRS School** and
**NWSRS Grade** for exactly this reason, and on an NWSRS-paired section
the pairing rating column reads **Rating [NWSRS]** so you can see at a
glance which scale you are looking at.

**Two forms of the ID, and only one of them is the player.** A child's
permanent NWSRS ID is four characters — `9717`. What coaches, wall
charts and the event file usually hand you is an eight-character form,
`TSTN9717`, made of the school code (`TST`), the grade letter (`N`) and
the permanent ID. **The first two parts change** — the school when a
child transfers, the grade every single school year — so the long form
is only good for one season. FreePair shows the last four as the ID and
matches players on them, which is why the same child appears once and
not twice when you open files from two different years.

**The grade is a letter, not an age.** `A` is kindergarten, `B` is grade
1, and so on up to `N`, which means beyond grade 12. FreePair reads the
explicit NA Chess Hub keys `NWSRSSchoolCode` and `NWSRS Grade` when they
are present, and falls back to SwissSys-compatible `Club` and `Age` on
NWSRS files. FreePair shows the grade the way you would say it — `K`,
`1` to `12`, or `Adult`. A letter outside `A`–`N` leaves the grade blank
rather than guessing, because a guessed grade puts a child in the wrong
section.

**Most players have no NWSRS record, and that is normal.** Nobody is
held out of a pairing for it, and no warning is raised.

**Clicking an NWSRS ID opens that player's profile.** The ID cell is a
link to the player's page on the NA Chess Hub player database, the same
way a US Chess ID links to its ratings page. This is the quickest way to
confirm you have the right child when two of them share a name.

#### Which rating a section is paired on

Every section has a **Rating System** setting on its **Overview** tab.
It starts on **Inherit from event**, and the grey text beside it tells
you what that currently resolves to, so an inheriting section still
states what it inherits.

**A file that names a rating system per section shows it.** Some event
files record a rating system on each section as well as on the
event.
than **Inherit from event**, and the grey text reads **Pinned** — the
combo reports what is in the file, not what FreePair would have guessed.
Earlier versions ignored the per-section entry entirely, so a section
could state NWSRS in the file and still be seeded from US Chess ratings
without saying so. Choose **Inherit from event** if you would rather the
section follow the event setting from here on; that also clears the
entry from the file, so it stays cleared next time you open it.

**Set it per section when the sections differ.** A scholastic weekend
routinely runs NWSRS-only novice sections beside USCF-rated championship
ones. Before this setting existed FreePair had one answer for the whole
file, which meant one of those groups was seeded on the wrong numbers.

**The section list and the event list are the same list.** Whatever you
can choose for the event on **Event Config**, or when creating an event,
you can choose for a section — same systems, same order, same names. The
two used to disagree, with the event screen showing raw codes like
`USCF_CFC_FIDE_NW` and sections showing a shorter list of friendlier
names, which made it hard to tell you were even looking at the same
setting. The only difference now is the first row: an event can be
**Not recorded**, a section can **Inherit from event**.

**Section ID / rating slot metadata is on the Roster tab.** NA Chess Hub can
summarize what the section's **ID**, **ID2**, **Rating**, and **Rating2** slots
contain. FreePair shows those controls in the roster-grid header beside
**Roster**. They are editable before round 1 is paired; after pairing starts
they are read-only because they define the roster columns the pairings were
seeded from. Each secondary selector appears only while its matching **ID2**
or **Rating2** roster column is visible. If rich NA Chess Hub data can populate
an empty secondary column, enable **Show empty columns** to reveal that column
while configuring its slot. Sparse sections without a secondary data source keep
both selectors hidden. Changing the selected slots before round 1 updates the Roster immediately: for
example, choosing **FIDEID** makes
the main ID column **ID [FIDE]** and fills it from each player's FIDE ID, with
a zero placeholder where no usable ID exists. If a Web-imported section has
unlabeled IDs, set **ID** to the correct type before pairing; FreePair keeps
the current IDs and records them under that federation for later refreshes.
If the same section has known USCF IDs but no rating-type labels, set
**Rating** to **USCFRegularRating** (or the matching USCF slot); FreePair keeps
the current pairing ratings and records the column as that USCF rating type.
Choosing a USCF rating type makes the main Rating column show that USCF
rating, or 0 when the player is unrated on that type. The **Use USCF
post-event rating** checkbox appears after **Rating** here only when the
selected slot has a matching USCF post-event value (Regular, Quick, Blitz,
or Online). When enabled, the main column uses that type's post-event value
and its header says **Rating [USCF Post Event Regular]**, **Quick**, **Blitz**,
or the matching **Online** type. The same type's monthly supplement and
post-event columns appear beside it, in that order. If a newly synced player
has not had their ID or rating refreshed yet, toggling this setting keeps
their existing pairing ID and rating instead of replacing missing federation
data with zero placeholders. Refresh Ratings to retrieve their federation
values. The effective Rating and post-event value are shown in red when they
differ from the monthly supplement; matching values remain in the normal
text color. Blank means no key is written; **custom** means the section is
mixed and FreePair falls back to each player's row-level labels. These fields
describe the file layout — they are not database verification. Missing-ID
flags are calculated when the file is saved, not edited by hand.

**Choosing "NWSRS only" moves the columns.** Each player's NWSRS ID and
rating move into the pairing **ID** and **Rating** columns, and their
national ID and rating move out to **ID2** and **Rating2**. This is not
cosmetic: the Rating column is what the engine seeds and pairs on, so
until the NWSRS number is in it, an event advertised as NWSRS-rated is
being run on US Chess ratings. Nothing is lost by the move — pick a
different rating system and the national values come back.

You will most often not have to touch this at all. An event whose rating
type is `NW` arranges its columns this way when you open it, because the
file itself usually arrives with the national pair in front.

Two details worth knowing:

- **A player with no NWSRS ID yet keeps the rating they have.** Mid-season
  there are always children waiting on one. Emptying their pairing rating
  to make the section tidy would seed them bottom board for a clerical
  reason, so their existing values stay put and **Check Section** reports
  the mixed scale instead.
- **A player who has an NWSRS ID but no NWSRS rating is unrated**, and
  shows a rating of 0. They are genuinely unrated on the scale this
  section is run on, and their US Chess number cannot stand in for it.

**Dual-rated sections move nothing.** `USCF_NW` and the other
combinations pair on the national rating; their NWSRS values stay in the
secondary columns for display, which is all they are for.

**The setting locks once round 1 is paired.** It decides the ratings the
existing pairings were seeded from, and those cannot be retro-fitted —
you would be left with a wall chart whose first round was computed from
numbers the file no longer contains.

#### What Check Section and Check Event look for

Run **Check Section** or **Check Event** after opening an NWSRS file.
The audit reports and never blocks — every one of these is survivable,
and none of them stops you pairing:

- **NWSRS ids are the right shape** — an ID that is neither 4 nor 8
  characters. The warning quotes the four characters FreePair used, so
  you can see what it assumed.
- **NWSRS ids agree with school and grade** — the school and grade
  inside an 8-character ID disagreeing with the ones recorded beside it.
  This means the file was built from a previous school year. FreePair
  uses the entry's own school and grade for sectioning and the last four
  characters for identity, so nothing is lost — but the file disagrees
  with itself and you should hear that from us rather than from a
  parent.
- **NWSRS grades are readable** — a missing or out-of-range grade
  letter.
- **Ids are in the column they belong to** — an NWSRS ID sitting in a US
  Chess column, or the reverse. This is the classic symptom of a
  mis-built file, and it matters: left alone, that value would be
  submitted to US Chess as a member number.
- **One rating scale per section** — a rating from one system seeding a
  section measured on another. This is the one worth reading carefully,
  because it is invisible on the pairing sheet: every number still looks
  like a rating, but the seeding order means nothing.
- **Each NWSRS player entered once** — the same permanent ID on two
  entries, including when the two carry different eight-character forms.

One case is deliberately **not** warned about. If your event was set up
to seed on the higher of a player's two ratings and the NWSRS one is
higher, the seed will equal the NWSRS number — which is what you asked
for, and is indistinguishable from a mistake. Warning about it would
train you to click past this check.

#### Refreshing NWSRS ratings

**Refresh ratings** on the Roster tab now reaches NWSRS sections, which
it previously skipped entirely. The NWSRS rating is written only to a
column the file says is NWSRS, so it can never land in a US Chess, FIDE
or CFC seeding.

Unlike US Chess, there is no second place to look a child up: if their
ID is not in the imported NWSRS rating file, the answer is simply "no
record". The rating already on file is left exactly as it was, the
player is noted as skipped, and nothing is erased.

---

## Pairing rounds

### Before you pair

Check that the roster is complete, IDs are verified, byes are requested
and — if you use it — check-in is done. Pairing is reversible, but it is
much less disruptive to get the pool right first.

### Pairing a round

When a **Due** column is visible, hover over one of its cells to see what
the colour-due codes mean. This also works in the Pairings pop-out window.

On the **Pairings** tab, **Pairing Mode** selects the engine and **Rule**
selects the pairing format. Click **Pair Next Round** (▶) beside **Round** to pair the
next round in the selected section, regardless of which round you are viewing.
In a narrow window, **Pair Next Round** shows only the play icon.
If it cannot be paired, a dialog explains why. The **Pairings** menu (⚔)
also offers **Pair Next Round** with the same play icon (▶). The same actions
are under **Pairing → Current Section
[section name]** on the event toolbar; the name follows the selected section.
To pair every section at once, use **Pairing → Pair All Sections** — see
[Pairing every section at once](#pairing-every-section-at-once).
**Sync Roster with NACH** is on the **Pairings** menu as well as the Roster
tab's **Roster Update** menu, since checking for late entries is
normally the step just before pairing. **Publish Pairing to NA Chess Hub** is
the last item in both the section and event-level **Pairing** menus. It sits
immediately after **Delete Pairing from NA Chess Hub**; a separator sets
these two Hub publication actions apart from the other menu items. Both
affect the whole event, not just the selected section.

**If "Pair Next Round" is greyed out, hover over it.** The tooltip names
the specific thing standing in the way and where to fix it, rather than
leaving you to guess. The usual answers are:

- **The section is scheduled for 0 rounds.** Set **Rounds** on the
  section's **Overview** tab. An imported file can arrive with this
  unset, which is easy to miss because nothing else looks wrong — the
  players are all there and no round has been paired.
- **A round still has results outstanding.** Finish entering them on the
  **Pairings** tab; the tooltip says which round.
- **All the scheduled rounds are complete.** Raise **Rounds** on the
  **Overview** tab if the event is playing another.
- **The roster is empty, or has one player.** Add players on the
  **Roster** tab.
- **A player is soft-deleted.** Restore them or delete them permanently
  on **Roster** before pairing the next round, not just round 1.

When selected in the screen column settings, the Pairings table shows **Results
From** and **Results Who** at the far right, after the **?** column. Their
visibility follows your selections even when local or NACH
result entry is stopped; sharing does not need to be running to inspect attribution.
Results entered on the TD laptop show **TD Computer** / **TD**. Results entered
from the local result-entry page show **Local Network** / **TD**, and hosted
TD-PIN entry shows **NA Chess Hub** / **TD**. Each source is recorded by its entry
path, not guessed from the PIN text. The PIN unlocks TD access, not a player
identity. Existing stored audit values are unchanged; FreePair updates their
display labels. These
columns are screen-only; they are not offered for printed pairing sheets.

**The first round opens “Start Pairing R1 for Section {section name}”.**
This is one place to review the section, prepare its roster and approve its
pairings. It applies only when pairing one section's first round; **Pair all
sections** and later rounds retain their own workflow.

Choose **Pairing engine**, **Pairing rule**, **Top seed color** and
**Starting board** across the first row. The dialog opens wider when the screen
has room; on narrower displays, settings wrap and content scrolls vertically
rather than showing a horizontal scrollbar. The second row holds **Re-seed
before R1**, **Avoid same team** and **Accelerate**, with **Cancel** and
**Start Pair Round 1** kept to the right. The action buttons are aligned to the
right edge with **Use recommended** above them. Starting board and round limits
are typed directly, without spinner buttons.

**Use recommended**, beside Starting board, recalculates the recommendation
from the current event without changing its board-packing policy. Hover over
the button to see the recommended number and the effective **Loose**,
**Tight**, or **Prompt** setting, including whether it was inherited from
app settings. Prompt uses Loose when calculating the recommendation.

**Avoid same team** uses **R1 to [x]**, where you type the last opening round;
for quads it separates teammates into different
quads instead. It is unavailable for a full round robin or a team-pairing
section. **Accelerate** also uses **R1 to [x]** and is
unavailable for fixed round-robin and quad schedules. Hover over a setting
for its explanation, including why it does not apply.
The pairing engine is disabled for fixed schedules; if a quad split includes
a mini-Swiss remainder, the engine choice applies to that remainder.

Leave **Re-seed before R1** checked unless you must
reproduce an externally assigned starting list. This uses the selected
engine's seeding order rather than hand-edited pair numbers. Its tooltip
shows that order: FIDE uses descending rating, then title, then name; USCF
uses descending rating, then name. Existing pair number breaks remaining
ties. For quads it remains available and controls the order used to form the
quad groups. The tooltip updates when the engine or rule changes and explains
fixed-schedule exceptions.

An inherited engine displays its resolved value, such as **Inherit (USCF)**,
instead of leaving you to guess the event default. The pairing rule is
stored as a concrete section setting and displays that rule directly.

For
**Top seed color**, **Coin toss** reuses
the event's single toss; **Top seed plays White** and **Top seed plays
Black** override it for this section only.
**Already tossed: White/Black** shows a recorded result; selecting Coin toss
uses that result rather than tossing again. Explicit color choices are
labelled as an override for this section and do not replace the event's toss.
Quads always group players by rating, so their re-seed checkbox is disabled.

Before any round 1 pairing dialog opens, FreePair shows reminder prompts.
If the event has a NA Chess Hub event ID, the first reminder says the event
uses NA Chess Hub registration and asks you to make sure the roster has been
synced. Choose **Continue** to proceed without running a sync, or **Cancel to
Sync Roster** to go back and run sync yourself. The next reminder asks you to
confirm that you have verified player IDs and refreshed player ratings for
pairing. Choose **Yes** to continue, or **Cancel** to return to the roster and
run those tools manually.

**The pairing safety checks are never skipped.** Check-in checks, final
validation and the pairing preview still run. The reminders do not run sync,
ID verification or rating refresh.

**Pair Round 1 and review pairings** is the actual pairing stage. Any
question opens above the R1 dialog, which stays open until pairing completes
or you cancel.
Fixed-schedule previews permit board reordering but not opponent, color or
bye changes. Team previews also keep the board order intact because the first
board determines each team's color history. Cancel to change the setup.

If you accept the re-seed, players are numbered strongest first — and
what breaks a tie between players on the **same** rating depends on the
section's engine:

- **USCF sections** fall straight to alphabetical order by name
  (USCF 28E).
- **FIDE sections** put **title** in between: GM, IM, WGM, FM, WIM, CM,
  WFM, WCM, then untitled, and only then alphabetical
  (FIDE C.04.2 2.2). The women's titles genuinely do interleave with the
  open ones — a WGM seeds above an FM — which looks odd but is what the
  rule says.

Only FIDE titles count for that ordering. A national title such as **NM**
is kept and shown on the roster, but seeds as untitled, because the FIDE
rule does not rank it and inventing a position for it would change who
plays whom.

This matters more than it sounds: in round 1 everyone is on zero and
nobody is owed a colour, so the seeding order is the **only** thing
deciding the boards.

### The coin toss

**One coin toss decides board 1 for the whole event, not one per
section.** US Chess rule 28J has you flip a coin to settle whether the
top seed on board 1 plays White, and the TD tip under 29E2 says every
section then follows that same toss. So if the coin gives White, the
top seed plays White on board 1 of Open, of U1600, and of every other
section.

FreePair makes the toss the **first** time it is needed — the first
round 1 you pair where you leave **Coin toss** selected — and records
it on the event. Every section paired afterwards reads it back rather
than flipping again. Their round-1 prompt says so, and choosing **Coin
toss** there no longer re-rolls.

You can see it, and make it in advance, on the event page's **Coin
Toss** tab. It shows what the coin gave and when it was tossed, which
is the line to read out if a board-1 colour is ever questioned. Before
anything is paired there is a **Toss for this event** button, and once
there is a result you can **Re-toss** or **Clear** it.

**The toss freezes as soon as any section pairs a round.** Re-tossing
after that would leave the section already paired on the old toss and
everything still to pair on the new one — which is the very
disagreement between sections that a single toss exists to prevent,
only now with a record claiming otherwise. The tab says as much when it
locks.

Choosing **Top seed plays White** (or **Black**) for one section is a
different thing: it is your decision about that section, so it is not a
toss and is not recorded on the event. Other sections are unaffected.
It also stays available on the round-1 prompt after the event has
tossed, for the rare case where you need to overrule the toss for one
section and can say why.

Events you had already paired before this existed have no recorded
toss, and nothing is changed retrospectively — their colours stay
exactly as they were paired.

### Pairing every section at once

**Pairing → Pair All Sections** on the event toolbar pairs the next round
of every section that is ready, without you visiting each one. A section
is ready when at least two players are active, the previous round's results are
all in, and more rounds remain; the others are listed for context and
skipped. When you open a freshly paired Double Swiss section, the **Pairings**
tab starts on game 1 while it is still in play, even though game 2 is already
paired. Once game 1 is finished, it starts on game 2; you can choose either
round in the **Round** dropdown at any time.

The bottom half is a table of the whole event, one row per section:
players, rounds paired, **pairing rule**, starting board and the board
range that implies, pairing engine, **Avoid same team**, **Accelerate**,
and why a section is or is not ready. On a narrow screen, scroll the table
sideways to see the remaining columns; the headings move with the rows.

- **Pair?** ticks the sections the run will pair. Every ready section
  starts ticked, so the default is still "pair everything"; untick the
  one that is waiting for a player who has not arrived, or that you are
  holding back a round. The **Pair?** heading itself is a button that
  ticks or clears them all. Sections that are not ready have no
  checkbox — there is nothing to pair.
- **Pairing rule** is how the section is paired — Swiss, Quad, Round
  Robin and so on — and you can change it here, for any section that
  has not paired round 1. It is worth reading first, because it decides
  what the rest of the row can do: a Swiss section runs the pairing
  engine and can be accelerated, while a quad or round robin computes a
  fixed schedule and cannot. After round 1 it is shown as plain text,
  because every operation that acts on the rule refuses a section that
  has already paired. **A rule you change here is saved to the
  section**, even if you then close the dialog without pairing anything
  — so setting Open to Quad and pairing it later from its own tab still
  pairs it as quads.
- **Start board** opens on the number each section *should* have. A
  section you have placed yourself keeps your number; one you have never
  placed gets its recommended board, so the sections stack end to end
  instead of all beginning at board 1 — the same rule the **Starting
  Boards** tab of Event settings describes. Any two sections whose
  ranges overlap are called out in orange. Overlapping ranges are not an
  error: two sections playing in different rooms may both start at board
  1. **Use recommended board numbers**, under the table, re-cascades
  them all.
- **Avoid same team** and **Accelerate** are per-section settings, shown
  together because they behave the same way — both are fixed once the
  section has paired round 1, and a section past that point shows what it
  is set to rather than a checkbox. Ticking either one reveals how many
  opening rounds it covers, so a tick never sits above a window you
  cannot see. Teammate avoidance defaults to the whole event;
  acceleration defaults to one round and is capped at half the section's
  scheduled rounds. Acceleration is per section rather than per event on
  purpose: a top section is normally accelerated precisely because the
  ones under it are not. Quads and round robins show a dash under
  Accelerate — their whole schedule is fixed in advance, so acceleration
  would do nothing.

> **In a quad, avoiding teammates means something different**, and the
> row says so: it reads **Pair teammates in different quads**, with no
> round count. The same checkbox is also in the **Pair Section as Quads**
> dialog, so you can make the choice at the moment the section is split. A quad is a
> four-player round robin, so two teammates in the same quad are
> *certain* to play each other and no later pairing decision can prevent
> it — "avoid for rounds 1–3" would be the whole event restated. Instead,
> FreePair separates them when it cuts the field up, moving the fewest
> players it can so the seeding stays as close to the ratings as the
> separation allows. Players left over in the mini-Swiss are not moved:
> when this checkbox is on, the mini-Swiss also avoids pairing teammates
> against each other for all three rounds. The quad separation happens at
> the split; the mini-Swiss uses the ordinary per-round pairing constraint.
>
> **Two cases cannot be fully separated, and FreePair tells you which.**
> A section of exactly four players *is* one quad — everybody plays
> everybody whatever their team, so there is nowhere to move anyone. And
> a team with more players than there are groups cannot be spread over
> them; there, the strongest players are separated first and whatever
> remains is left at the bottom of the field, where it affects the
> fewest results. In both cases the split still goes ahead, and the
> summary afterwards says what could not be done rather than letting it
> pass as a success.
>
> **The mini-Swiss counts as somewhere to move a player.** A section of
> eleven, say, becomes one quad and a seven-player group — so two
> teammates seeded 3rd and 4th are separated by moving the lower-rated
> one down into that group, where avoiding them becomes an ordinary
> pairing constraint.

**Every split reports what it made.** Pairing quads from the section's
own button opens **Pair Section as Quads**, where **Make Teams with same
family names** runs the same review-and-apply flow as **Roster Update → Make
Teams With Same Family Name** for that section. That button is enabled only
when **Pair teammates in different quads** is checked, because family teams
matter to the split only when teammate separation is on. The split ends with a
summary — how many quads, whether there is a mini-Swiss, and what happened to the teammate
separation: nothing to do, done by moving *N* players out of rating order, or
not fully possible and why. Once a quad section is paired, its **Rounds** count
is fixed at the generated schedule; Swiss sections can still raise **Rounds**
after pairing when the event adds another round. In a batch run the same summary appears on the
section's row in the dashboard.

**The mini-Swiss is paired too — its round 1.** A split leaves the quads
fully paired (all three rounds each) and the leftover group ready but
empty, which is easy to walk away from. FreePair pairs its first round
as part of the same operation, so nothing is left half-done. Splitting
a section from its own button and from the batch run the identical
code, so they cannot drift apart.
- **Pairing engine** can be set here for any section that has not paired
  round 1 yet. After that it is locked and shown with a padlock.

Above the table, **Batch options** opens expanded on larger screens, so you can
review round 1 and board settings at a glance. It starts collapsed on shorter
screens to leave room for the section list; select its themed header to show
all the options at once, then collapse it again to give the table more room.
The options are read-only while a batch run is in progress:

- **Review each round in the pairing preview before it is committed.**
  **Off** by default. Unticked, nothing stops between sections: each
  round is committed exactly as the engine produced it, which is what a
  button called *Pair all sections* implies. Nothing is lost — you can
  unpair a round afterwards. Tick it if you would rather see each
  proposed round, and swap colours or boards, before it reaches the hall.
- **Use the same round 1 settings for every section that hasn't paired
  yet.** **On** by default. Answers the round 1 colour question once for
  the whole event instead of once per section. **Coin toss** — the
  default — uses the event's single toss, making it the first time it is
  needed and reusing it for every section after that; **Top seed plays
  White** or **Black** fixes board 1 the same way everywhere. Sections
  that have already paired round 1 are untouched. Untick it and each
  first-round section asks individually, exactly as it would on its own.
- **Re-seed each roster before pairing round 1.** **On** by default, and
  recommended for the same reason the per-section prompt recommends it:
  the pairing rules assume the engine's own seeding order, so this is the
  numbering the engine is about to be given. Each section is re-seeded by
  **its own** engine's rule — a FIDE section ranks title before name, a
  US Chess section goes straight to name — so an event mixing engines or
  rating scales still gets the right order in each section. Untick it
  only when the pair numbers were assigned elsewhere and must be
  reproduced exactly.
- Before the Pair All dashboard opens for round 1, FreePair shows the same
  reminder prompts as single-section pairing: sync with NA Chess Hub first
  if the event has a NACH event ID, then confirm IDs and ratings are ready.
  These are reminders only. They do not run sync, ID verification or rating
  refresh from the pairing path.

  **If you choose Continue, Pair All uses the roster exactly as it is.** Run
  **Sync Roster with NACH**, **Verify IDs** and **Refresh Ratings** from the
  section's roster or **Rosters** before pairing when you need them.

**Pair ready sections asks you to confirm first.** The prompt lists
every ticked section and what will happen to it — *pairs round 1*,
*pairs round 3* — and says whether the rounds will be reviewed in the
preview or committed straight through. **Cancel** goes back to the
table with nothing changed; **Pair now** starts the run.

**A section set to Quad is called out in that prompt**, because it is
not paired as it stands: it is split into new sections. Each quad is
four players and a three-round round robin, all paired at once; any
players left over become a mini-Swiss whose round 1 is paired too. The
original section is kept but soft-deleted, so you can undo the split by
undeleting it and removing the generated sections. When it finishes,
that row reports what it made — *Split into 2 quads and 1 mini-Swiss —
all paired*.

> Pairing a quad section on its own asks you a second time, on the
> section itself, whether you meant a Swiss round instead. The batch
> does not: you answered that question when you set the rule in this
> table and confirmed the summary, and asking again per section is the
> interruption the batch exists to remove.

**The dialog stays open while the run works**, and it is where the
progress is: a bar, *Section 3 of 5 — Open*, and a line saying what is
happening right now — checking player IDs, calculating pairings, saving
the round. Each row updates as its turn comes and finishes with the
round it paired, or with why it did not. Pairing a large section takes
several seconds, and this is what those seconds are.

**Stop after this section** halts the run cleanly: the section being
paired finishes, and the rest are left alone. Rounds already committed
stay committed. The dialog cannot be closed while the run is going —
stopping it is the way out — and once it has finished, **Close** returns
you to the event with a summary of what was paired.

### Pairing as quads

**Pair as quads** divides a section into four-player round-robin groups,
seeded by rating: the top four, the next four, and so on. Each quad is
paired immediately — all three rounds at once, since in a four-player
all-play-all every game is known from the start. Any remainder becomes a
Swiss group you pair normally.

**A section of exactly four players is simply converted into a quad.**
It keeps its name, no new sections appear, and nothing is deleted — the
section already *is* the quad, so there is nothing to divide. Larger
sections do get split, and the original is kept but soft-deleted so its
players do not count twice; you can undo that by restoring it and
removing the generated sections.

When a split will create new quad sections, FreePair asks how to name
them before it changes anything. The default template is **Quads {x}**,
which creates short names such as **Quads 1** and **Quads 2**. Turn on
**Include parent section name** if you want names such as
**Friday Night Quads — Quads 1** instead. The template must include
**{x}**, which is replaced by the 1-based quad number; if a name already
exists, FreePair adds a deterministic suffix so no section is overwritten.
The leftover group defaults to **Mini Swiss**. With **Include parent section
name** checked, it becomes **Friday Night Quads — Mini Swiss**.

Either way the players are re-seeded by rating first, because the
round-robin schedule is built around the top seed. Generated quads and the
Mini Swiss inherit the parent's **Use post-event rating** setting, so
the split sections keep the same pairing rating source.

### Pairing as a round-robin

**Pair as round-robin** converts a section in place — its players and
ratings are kept — and pairs every round at once, because in an
all-play-all every game is known before a move is made.

The dialog asks two things. The **pairing table** is Berger (the FIDE
Handbook tables, which USCF also uses, and the standard for title-norm
events) or FreePair's own balanced schedule, which pairs the same
opponents but evens out the colours.

The **seed numbers** decide the whole schedule, so this is the part worth
reading. You can keep the current order, re-seed by rating, draw at
random (**🎲 Reshuffle** draws again), or **Assign manually** — click a
cell in the **Seed** column and type the number you want that player to
have. Every number from 1 to N must end up used exactly once; FreePair
checks that when you press **Pair round-robin** and tells you which ones
are duplicated or missing rather than pairing something half-seeded.

The table under the choices previews the result in every mode, and the
dialog can be resized if the field is large.

**An odd field is warned about**, because a round-robin then runs one
extra round and each player sits out exactly once on a full-point bye.

### Reviewing before you commit

Pairings are shown for review before they become final. In this preview
you can:

- See every board with colours and ratings.
- Swap colours on a board.
- Convert a pairing to a half-point bye.
- Force a specific pairing, or forbid one.

Each player's title is shown in front of their name — "GM Smith" — on
screen and on the printed pairing sheet. It is part of the player cell
rather than a column of its own, so it costs no extra width. The
pairing-columns chooser can turn it off per side.

Nothing is written to the event until you accept.

### Checking a round, a section, or the event

There are three ways in, all doing the same job at different sizes:

- **🔍 Check this round** — in the pairing preview, on the round you are
  about to accept.
- **🔍 Check Section** — Pairings tab → *Pairing*. Every round
  this section has, plus the things no single round can answer.
- **🔍 Check Event** — *Pairing* on the event toolbar. Every section, plus
  the checks that compare them. Worth a click before you print or publish.

It looks for:

- The same player on two boards, or both paired and given a bye.
- A withdrawn or deleted player who still has a game.
- A pairing against somebody who is not on the section's roster, or a
  player paired with himself.
- An active player with neither a game nor a bye this round.
- A **rematch** — it names the round the two already met.
- A **third game in a row with the same colour** (USCF 29E5f). A bye in
  between does not break the run, because a bye is not a game.
- Two games on one board, or a board below the section's own range.
- A **second full-point bye**, or more half-point byes than the event
  allows.
- A pairing your section is set to avoid — same team, same club, or a
  do-not-pair request the engine could not honour.
- A round still missing results, and results entered for a later round
  while an earlier one is unfinished.
- The **same person entered in two sections** and still active in both.
- A section that has fallen behind the rest of the event.

#### It shows what it checked, not just what it found

The panel has two tabs. **Found** lists the problems, ranked **Must
fix**, **Check** and **Note**, worst first. **Checked** lists *every*
check with what it examined — "Clear — 24 pairings checked", "2 found —
48 colour assignments checked".

That second tab is the point on a healthy event. "No issues found" asks
you to take the software's word for it; it also hides the case that
should worry you most, which is a check that never ran. Each line says
so plainly when it did not apply — "Not checked — this section does not
require check-in", "Not checked — the event has only one section" — and
a count far smaller than the round in front of you is how you catch a
check that quietly did nothing.

The severity bands are meant honestly: "Must fix" is for things that
cannot be played as written, not for anything unusual. A list that
shouts about everything is one you would learn to ignore.

**It never blocks you, and it never changes anything.** Even with a
"Must fix" on screen you can commit the round and publish it — you may
have a good reason, and there is no time to argue with software at
9:02am with a room waiting. FreePair reports; you decide. Equally,
nothing is repaired for you: no colour is flipped and no pairing is
rewritten behind your back.

**Copy report** puts the verdict, everything found and the full list of
checks on the clipboard, which is the quickest way to send it to another
TD or keep it with your notes.

### Pairing sheet columns

Which columns appear, in what order and under what heading, is yours to
set. On the Pairings grid, open **View → Display & Print Columns…** beside
Focus to configure the on-screen grid and printed sheet side by side, or use
**Page setup → Columns…** when the report is the pairing sheet to adjust the
printed sheet alone.

**These are app-wide preferences, shared by every section**, unlike the
advanced pairing options below. Save a column change from any section and
it applies to the others, including newly created quads and already-open
popped-out Pairings windows. Switching sections or rounds and entering
results does not change the chosen layout. The saved preferences also apply
the next time you open an event; grid and print layouts remain separate.
In a Pairings window, a bye row shows the player's bye message instead of
an opponent; its game-result cell stays blank because no game was played.

For a quick change in the on-screen Pairings grid, click the **x** at the
right edge of a White or Black player-column header. FreePair hides that
column and its matching column for the other player, then saves the change
in the screen layout. **Results From**, **Results Who** and **Pairing Rule**
have their own **x** because they have no paired counterpart. These changes
never alter the printed-sheet layout. Use **View → Restore Default View** to
bring back the Board and combined player blocks with Title, Rating, Score,
Color History and Due, followed by the result selector, result-attribution
columns and Pairing Rule at the end.

Each layout has two independently saved switches. Same columns for both
players is checked by default on screen and in print; Mirror display
columns is checked on screen but off on a new printed pairing sheet:

- **Same columns for both players** shows one choice per paired field:
  Rating, Title, Name, Player (combined), Pairing #, Team, Color History,
  Due Color, Score and Result (write-in). A visibility or custom-header
  edit applies to both White and Black. Uncheck it to see and edit **both
  sides separately**. Board, the central Result / Score Selector, the
  screen-only Results From / Results Who columns and Pairing Rule remain
  single choices.
- **Mirror display columns** places player names toward the center, with
  White's details in the opposite direction to Black's. The preview shows
  the actual order and combined text. Turn mirroring off to use your custom
  order; toggling it never discards that order. Up/Down (or the drag handle
  in Display & Print Columns) edits the saved custom order. While linked,
  moving one player field past another reorders their counterparts too.

**Turning linking on explicitly uses White's visibility and custom headers
for both sides.** Opening the picker does not synchronize an older saved
layout: different White and Black choices stay intact, even when the link
switch is checked. Uncheck it to inspect those differences, or switch it off
and back on to adopt White's choices. This avoids silently replacing a
custom layout just because you opened the window.

The combined **Player (combined)** choice absorbs its detail columns instead
of duplicating them. For example, **Rating** controls the rating inside both
player blocks while linked. With linking off, **White Rating** and **Black
Rating** control their own side independently. Renaming a linked field
shares the custom header too; clearing it restores each side's default
header.

**Restore Default** resets that layout to its own defaults;
**Restore default columns** does the same in the print-only picker. Neither
changes the other layout. The board column is labeled **Board** on screen and
in print by default; in the PDF it uses only enough width for its heading or
longest board number, leaving more room for player names. The printed default
prints **Board → Result (White) → White Player → Result (Black) → Black Player**,
with all table text (including Board numbers) in bold, following the
SwissSys-style score sheet. The
combined player blocks contain
Title, Rating, Color History, Due Color and Score. Pairing #, Team, separate
Name and the central result selector start hidden. Saved custom print layouts
keep their existing choices.

The two views want opposite things of the result columns, and FreePair
sets them up that way:

- **On screen** the **Result / Score Selector** is shown. That is the
  dropdown you enter results with.
- **On paper** the two **write-in** columns are shown instead — a blank
  box before each player, for the scorer to fill in by hand. The
  selector is left off, because on a blank sheet it prints a third,
  empty result column that belongs to neither side.

If you tick or untick one of those three against the recommendation,
FreePair explains why it is unusual and asks you to confirm. Every other
column is a matter of taste and is never questioned.

**Copy from grid** copies the grid's arrangement and both switches to the
printed sheet, but deliberately keeps the result columns' visibility, so copying a
layout across cannot cost you the write-in boxes. It ignores the screen-only
**Results From**, **Results Who** and **Pairing Rule** columns; none is offered
in either print-column list or printed preview.

### Advanced pairing options

**Pairing → Advanced Pairing Options…** holds the two settings
that change how a section is *paired*, rather than how it is displayed:
**Accelerate pairings** and **Avoid pairing teammates**. Set **for the first**
to the number of opening rounds each option should cover.

These are per-section, and they used to share a window with the column
layout above, which made it easy to miss that one applies to the section
in front of you and the other applies to every section. They are now two
menu entries.

The first note below these controls explains when they lock.
**The on/off switches lock once round 1 is paired.** Both change what
round 1 does, so switching either one on afterwards would describe a
tournament that had not been run. The round windows stay adjustable
until the rounds they cover have been paired, so you can shorten or
extend acceleration mid-event.

**Turning either one on fills in its round window for you.** A ticked box
above a round count of 0 would be a setting that is switched on and does
nothing at all, so **Accelerate pairings** starts at 1 round and **Avoid
pairing teammates** starts at the whole event. Both are only defaults —
change the number to whatever the event needs. If a round count is already
set, it is left alone.

**The same two settings appear in three places, and they are the same
settings.** Changing one changes all of them:

- **Pairing → Advanced Pairing Options…** — the window
  described above.
- **The section's Overview tab**, under *Advanced Pairing*. This is
  where to look when you want to know how a section is set up without
  starting to pair it.
- **The Edit Section dialog** (the pencil beside a section name), so the
  options are in front of you while you are setting the section up
  rather than something to remember afterwards.

**All three read the same way.** Same order — acceleration first — the
same two labels, and the same explanations underneath, including the
plus-two / minus-two note describing exactly when FreePair will accept a
teammate pairing rather than distort the standings. Wherever you happen
to open the setting, you get the same answer.

Once a section has started pairing, the Overview tab and the Edit
Section dialog still *show* both settings — greyed out, with a note
saying the section has started — rather than hiding them. "Is this
section accelerated?" is a fair question mid-event, and it deserves an
answer rather than an empty space.

**A section paired as quads reads differently, because it works
differently.** Acceleration is not shown at all: a quad's schedule is
fixed in advance, so there is nothing for it to accelerate. Teammate
avoidance *is* shown, but labelled **Pair teammates in different
quads** and without a round window — a quad is three rounds long and
everybody meets everybody, so a round count would restate the event
instead of settling anything. The explanation underneath is the quad
one rather than the plus-two / minus-two note, which describes a
decision only Swiss pairing makes.

**And a four-player quad shows neither.** Every quad produced by a
split is exactly four players, which *is* one quad: the four play a
round robin whatever their teams, so there is no grouping left to
decide and no acceleration to apply. Offering either would be a choice
that cannot change anything, and a director who ticked it would
reasonably believe they had prevented something.

### Why this pairing?

Every board has a **?** button. It opens the **Why this pairing?**
dialog, which explains the board in plain language:

- The **pairing reason** — why these two players were put together.
- The **colour assignment** — why each player got the colour they did.
- The **round context** — floats, byes and anything else that shaped the
  round.

Each line ends with the rule that drove the decision, as a clickable
citation that opens the rules reference at that exact rule. This is the
fastest way to answer a player who is questioning their pairing.

**Which rule book you see depends on how the section is paired.** USCF
sections cite the USCF *Official Rules of Chess* and open the USCF
reference; FIDE sections cite the FIDE Handbook's Dutch system (C.04.3)
and open the FIDE reference. The citation says which — `(USCF 29E5 — …)`
or `(FIDE 5.2.1 — …)` — so there is no doubt which book you are quoting.
Both are installed with FreePair and work with no internet.

**Why a USCF floater may keep a colour conflict.** When a score group
has an odd number of players, FreePair normally tries its lowest-rated
rated player first to move down to the next group (the *floater*), with
unrated players tried last. The natural floater is the first candidate
that leaves a legal pairing behind and permits the remaining score groups
to be paired under the engine's constraint checks — not necessarily the
absolute lowest-rated player. Finding just one legal opponent below is
not enough if that matchup strands the other players. A forbidden matchup
with the next group's highest-rated player alone does not force a different
floater if a legal completion remains available. Existing merge and
rematch-repair rules still handle deadlocks; colour limits are not simply
switched off when no completion is found.

Changing that floater **only to improve colours** is limited by the rating
difference between the natural and replacement candidates: **at most 80
points** for mild alternation preferences or no preference, or **200
points** if either candidate has a strong or absolute colour need
(equalisation or avoiding a streak). The engine keeps the natural floater
and tolerates colour conflicts when no alternative within that limit
meets its colour-improvement conditions. An ineligible alternative does
not prevent another eligible candidate from being considered.

These limits do **not** block a different floater needed to avoid a
rematch, satisfy pairing constraints or preserve score groups. If either
of the two floater candidates is unrated, the rating limit is waived.
This is neither a ban on a top-rated player floating nor an attempt to
minimise the rating gap between opponents. There is no new setting to
turn these limits off.

**Why two USCF players in the same rating half may meet.** FreePair tries
to fix colour conflicts without moving anyone across the rating halves.
If that still leaves at least two strong colour claims unmet in an
equal-score group with no incoming floater, FreePair may exchange one
player from each half. The exchanged players must be within **200 rating
points** of each other (or one must be unrated), and the new pairing must
honour all due colours without creating a rematch or breaking other
pairing constraints. This does not change who floats or who gets a bye.
"Why this pairing?" cites **USCF 29E5d** when this happens.

**When the nominal floater opponent is a rematch.** FreePair also checks
the actual resulting pairing before accepting a serious colour conflict.
It may choose a different floater within the same rating limits when the
complete alternative round is legal, keeps the same bye, does not enlarge
the score gaps, and reduces colour damage without adding third consecutive
colours. A forbidden nominal opponent alone is not a reason to switch.

**When the usual floater would force a third consecutive colour.** FreePair
can try a different floater within the same rating limits. It uses that
alternative only if the whole round has fewer colour streaks without making
colour preferences or score gaps worse, and the same player gets the bye.

**Equal colour claims can depend on an earlier round.** When equally
scoring players have equal colour balances and the same most recent
colour, FreePair looks back to the latest round where their colours
differed. The **Why this pairing?** explanation identifies that round;
rating is not the tiebreak when this history decides the colour.

For a FIDE section the dialog explains:

- which score group each player was in, and whether the pair crossed
  groups — and if so, who floated up and who floated down;
- what colour each player was due and how strongly (absolute, strong or
  mild), and whether they got it;
- who received the pairing-allocated bye, and who was not allowed one
  because they had already had it;
- whether a player is floating in the same direction they floated in a
  recent round.

**One honest limitation for FIDE sections.** FreePair pairs them with the
bbpPairings engine, which reports each player's situation and the pairing
it chose, but not its internal search. So the dialog can tell you why a
player was in a particular group, why they got a particular colour, and
why they floated — but it cannot tell you why they were paired against
*that particular opponent* rather than another player on the same score.
Nothing FreePair could say about that would be more than a guess, so it
does not say it.

It is also worth knowing that some FIDE rules are *preferences*, not
hard limits. The rules ask the engine to keep unmet colour preferences
and repeated floats to a minimum, not to eliminate them. So a line
saying a preference was not granted, or that a player downfloated twice
running, is reporting a deliberate decision where something of higher
priority took precedence — not a mistake.

### The pairing bracket diagram

Below the explanation, a FIDE board shows the **pairing bracket** it was
paired in — the group of players the engine was working with at that
point, and the pairs it made from them.

- Players are listed **in the engine's seeding order** — strongest first.
  That is how the Dutch system assigns pairing numbers before round 1, and
  it is what the engine pairs from. It usually matches the order of the
  pair numbers you see on the roster, but not always: a player added
  mid-event takes the next free pair number rather than the one their
  rating would earn, so they appear in the bracket at their playing
  strength, not at the end.
- **S1** and **S2** are the two subgroups the Dutch system splits a
  bracket into.
- Players shown in **brown moved down** from a higher score group,
  with the score they brought with them. This is what explains a board
  where the two players are not on the same score.
- The badge after each rating is the colour that player was due:
  `W`/`B` absolute, `(W)`/`(B)` strong, `w`/`b` mild, `A` none yet.
- Any player who took the bye out of this bracket is named underneath.

**Every line is drawn the same way, and that is deliberate.** The engine
does not report how it chose between the possible opponents inside a
bracket, so the diagram shows you which pairs were made — not which were
"expected" and which were not. Any such marking would be a guess dressed
up as a fact.

USCF sections show **Score-group comparison (reconstructed)**. It starts
from the recorded games and pre-round scores, removes actual outgoing
players and byes, and compares the remaining players with a rating-half
slide. It does not assume the lowest-rated player was the one floated.
**Black** lines match that reconstructed slide; **purple** lines differ.
Neither colour proves why the engine chose an opponent, that a transposition
occurred, or that every rule was satisfied. Engine annotations appear
separately above the comparison.

Incoming players, partners in the same rating half, accelerated scores or
incomplete records can make that comparison unsuitable. In those cases,
the dialog states why and shows **Recorded pairs and pre-round histories**
instead of drawing a partial graph that silently drops an opponent.
Player labels in these explanations use **pair numbers**, not Standings #.
New USCF engine annotations translate recognized player references back to
roster pair numbers; unrecognized external-engine wording is retained with
an explicit warning that its player identifiers are **engine ranks**.

The FIDE bracket and the USCF reconstructed comparison are not interchangeable.

### Pairing quality

*Why this pairing?* explains one board. **📊 Pairing Quality** does the
same job for a whole round, a whole section, or the whole event — the
numbers you need when a player is unhappy and "the computer did it" is
not going to be enough.

Two ways in:

- **📊 Pairing Quality** — Pairings tab → *Pairing*, for this
  section.
- **📊 Pairing Quality** — *Pairing* on the event toolbar, for every section
  at once. You get event-wide totals first, then each section underneath.

It reports on:

- **Colours.** How many players got the colour they were due, how many
  are level on colours, and how many are on a second or a third game of
  the same colour.
- **Floats.** Who was paired above their score and who below, and who
  floated the same way two rounds running.
- **Repeat pairings.** Any that had to be allowed, and how many were
  steered around.
- **Score groups.** How many boards were paired inside their own score
  group rather than across two.
- **Constraints relaxed.** The point of the whole thing — the rules that
  had to give, one by one, with the player names and the board.

**A zero here means measured and zero.** Each figure is shown against
what it was drawn from — "12 of 14 got the colour they were due", not
just "12" — so you can tell a clean round from a measurement that never
ran. Where something genuinely does not apply, you get a dash and a
reason rather than a nought: a round-robin section reports no floats,
because the schedule was fixed before a move was played and nobody
floated.

#### "Steered around" is a narrow count on purpose

The repeat-pairings figure counts pairs of players who went into the
round **on the same score**, had already played each other, and were not
paired together. Those are the repeats that were genuinely on the cards.
Two players who met in round 1 and are now three points apart were never
going to be paired anyway, and counting them would turn a useful number
into a meaningless one.

#### Where each figure came from

This is the part worth understanding before you quote the report at
anyone.

FreePair's pairing engines write notes as they pair — "no rematch-free
pairing existed in this score group", and so on — and those notes are
saved inside the event file. When a note is there, the report shows it
and marks the line **engine recorded**.

When it is not there, the report works the fact out from the pairings
themselves and marks the line **worked out afterwards**. Both are true;
one is the engine's own word and one is FreePair's reconstruction, and
the report will not blur them. You will see *worked out afterwards* on
everything in an event imported from other software, because another
program's reasons were never in the file to begin with. That is normal
and does not mean anything is wrong.

**It reports and nothing else.** It changes no pairing and stops you
doing nothing. A relaxed constraint is usually the rules working as
intended when something had to give — not a mistake.

**🖨 Print as PDF** writes the whole report — totals, every round, and
every relaxed constraint — and **Copy report** puts the same text on the
clipboard for an email.

### Adjusting pairings

After a round is paired you can still swap colours, force or forbid
pairings, and re-pair. Forced pairings and do-not-pair instructions apply
to the current session.

### Unpairing a round

A round can be deleted if you paired it too early or the roster was
wrong. The confirmation is deliberately hard to dismiss by accident: it
is red, **Cancel** is the default button so pressing Enter backs out,
and the button that goes ahead is red too. If results have already been
entered for that round, the warning says how many — those have to be
typed in again from the score sheets if you re-pair. A checkpoint is
taken first, so the round can still be recovered from **Earlier
versions**.

The event-wide **Delete Pairings…** flow instead distinguishes rounds with
recorded results from rounds that only have projected pairings.

#### Deleting pairings across the event

**Pairing → Delete Pairings…** on the event toolbar clears rounds in more
than one section at a time. It used to be all-or-nothing — every pairing
and every result in the event — which was rarely what anyone actually
wanted. You now choose.

The dialog lists every section with its rounds, and says of each round
whether it has **all results in**, **partial results** (with the board
counts), or was **paired with no results entered**. It opens with only
the last kind ticked, in each section, so pressing the delete button
straight away undoes a round paired too early and touches nothing that
was played.

**Rounds are removed from the last one backwards.** Each player's
history is stored in order, so round 2 cannot be deleted while round 3
stays — ticking round 2 therefore also ticks round 3 and everything
after it in that section. The dialog says so at the top. Unticking a
round releases the earlier ones in the same way.

Three buttons set the selection in bulk: **Rounds with no results**
returns to the safe default, **Select none** clears it, and **Select all
sections and rounds** ticks the entire event. That last one is red,
because it is the old all-or-nothing behaviour and it is now something
you have to ask for.

An amber warning appears as soon as the selection would discard results
you typed in, and says how many. The safe default shows no warning at
all, which is what makes the warning worth reading.

Pressing **Delete selected…** does not delete anything yet. It opens a
second confirmation that lists each section, exactly which rounds go,
and how many results each loses. A green banner says **No results are
affected** if the selected rounds have no results; a red banner warns
when results would be lost. The button to proceed says **Continue**;
**Cancel** is the default, so Enter and Esc both back out. A
checkpoint is taken before anything is removed, so the event can still
be recovered from **Save → Earlier versions**.

Players, their seeding and their requested byes are always kept, so you
can pair again from whichever round you cleared back to. Pairings you
have already printed or published are not retracted.

### PGN headers for recording games

**Pairing → Export Report → PGN headers** opens a chooser for sections
and their individual paired rounds. Tick the games you need, then **Export**
to save one `.PGN` file with game headers and **no moves**. All eligible
rounds in active sections start selected; unpaired rounds and deleted
sections are unavailable. You can use **All** or **None** on a section, or
**Select all** / **Select none** for the event. Open the file in a chess
program, find the game, and type the moves in.

The point is that everything tedious is already filled in: event name,
section, date, time control, board number, both players' names, titles,
ratings, and their USCF, FIDE and CFC IDs. That metadata is identical for
every game of a round, and nobody should key it eighty times.

The save dialog suggests `{Event}_Header.PGN` in the event's folder. Games
are ordered by section, round, then board.

Games that have not been played yet carry a result of `*`, so you can
export before the round starts and fill games in as they finish. Byes are
not included — there is no game to record. A player with no rating gets
no rating tag rather than a zero, which would read as a rating of nought.

### Round-robin sections

Round-robin sections are scheduled rather than paired: every player meets
every other player, and the whole schedule is produced at once. The
pairing engines are not involved.

---

## Byes and withdrawals

**Byes & Withdrawals** sits at the top of the **Roster** tab, folded away
until you open it. The heading shows bye counts by round (for example,
**R1: 4, R2: 3, R3: 0**) so you can see how byes are distributed without
opening the panel. It includes assigned byes and future requests for players
still in the roster; paired rounds with no byes show zero. Historical bye
rows for players no longer listed can remain in the expanded panel, but are
not included in the heading. It used to be a tab of its own; it moved because
it is a short list you consult while working on the roster, and having it
elsewhere meant leaving the roster to answer a question about the roster.

Use the panel's **State** box to filter by the player's exact two-letter state
code. It works alongside the panel's text search and does not filter the roster.

To open the list separately, choose **View → Popup Windows → Byes & Withdrawals**
and select the sections you want. Each section opens in a read-only window that
updates as you make changes in the main window.

- **Half-point byes** are requested in advance by the player. Record them
  and the player is withheld from that round's pairing pool.
- **Full-point byes** are assigned by FreePair when a section has an odd
  number of players. The rules decide who receives one; a player who has
  already had a full-point bye will not normally get another. Among
  players with the same score, FreePair prefers someone who hasn't had a
  bye over someone who already took a half-point bye. Separately,
  a TD can explicitly grant an exceptional full-point bye; this is a
  director-controlled award, not an ordinary player entitlement or the
  automatic odd-player allocation.
- **Zero-point byes** cover a player who is absent without a request.
- **Withdrawing** a player removes them from future rounds while keeping
  the games they have already played.

**The Kind column abbreviates**, matching the **HPB**, **0-PB** and **FPB**
columns on the roster itself: **HPB (½)** is a half-point bye, **0-PB
(0)** a zero-point one, and **FPB (1)** a full point. The value in
brackets is what the bye is worth on the scoresheet, so you can check a
bye before it becomes a score without having to remember which
abbreviation is which. Printed reports still spell the kind out in full,
since a sheet pinned to a wall is read by people who do not have the
rest of the screen for context.

**A zero-point bye is one round; withdrawing is the rest of the event.**
For the last round the two amount to the same thing, and FreePair pairs
them identically — the player stays in the record and is not paired. They
differ earlier on: a zero-point bye in round 2 leaves the player eligible
for round 3, whereas a withdrawal keeps them out until you reinstate them.

After you record a forfeit, FreePair offers **Withdraw** or **Keep in event**
for the player who forfeited. **Withdraw** is the primary action and the
default for Enter. A double forfeit opens the same prompt twice, for White
first and then Black. **Cancel** leaves the result and any decisions already
made in place and defers the rest. Before pairing, FreePair offers to review
outstanding forfeits in the sections you're about to pair. **Keep in event**
is remembered for that forfeit, even after reopening the file.

A withdrawal from this prompt leaves existing pairings and results alone.
As later rounds are paired, the withdrawn player receives zero-point byes
except for any already approved half-point byes. You can reinstate the player
from the Roster without having to clear future zero-point bye requests.

FreePair shows **Withdrawn** only when a withdrawal was explicitly recorded.
Zero-point byes and missed rounds never mark a player as withdrawn. Older
SwissSys files without a saved withdrawal flag keep their bye and result
history, but FreePair no longer guesses who withdrew. If a player really
left the event, mark them withdrawn on the **Roster** tab.

**Roster** and **Standings** show a red **Withdrawn** label beside the
player's name, even before the next round is paired. This remains visible
when the Roster's separate Status column is off screen and does not rely
on an empty future-round cell as the only indication.

To reinstate a player, open **Edit player** and clear **Withdrawn** on either
**Required** or **Bye Requests**. Both tabs show the same status. While the
box is checked, existing bye requests and already-paired byes are visible
but read-only. Clearing it lets you change byes in the same form. **Save**
reinstates the player and applies the edits; **Cancel** leaves them withdrawn
and keeps their byes unchanged.

Byes are shown on the Roster, on the Pairings tab with a count, and on
the Standings, so a bye is hard to miss. In Pairings, the preview, and the
bye lists and reports, **0-Point Bye (Withdrawn)** distinguishes a bye
recorded because of a withdrawal from a requested zero-point bye.

**Double-click any bye to edit that player's bye requests.** It works in
both lists — the Byes & Withdrawals panel on the Roster, and Byes this
round on the Pairings tab — and opens the player straight on their **Bye
Requests** tab. These lists are what you read just before changing
somebody's byes, so they now do something about it rather than sending
you back to the roster to find the player by hand.

**To grant a future full-point bye**, add or edit the player on **Roster**,
open **Bye Requests**, and under **REQUESTED BYES (FUTURE ROUNDS)** choose
**Full-point bye (1)** for the round. Press **Add** or **Save** to keep it.
**Cancel** discards the form changes. **No bye** removes a future request;
you can also change it to **Half-point bye (½)** or **Zero-point bye (0)**.
Already-paired byes are corrected under **BYES FOR ALREADY-PAIRED ROUNDS**,
not by scheduling another request.

**A future request is not a score.** It appears in **Byes & Withdrawals**,
the roster's **FPB** column, and as a green `B---` on **Standings** and
**Wall Chart**, including their PDFs. It awards no early standings points.
When that real round is paired, the manual full-point request keeps the
player off a board and awards exactly one point. It does not override the
existing restrictions for team matches, fixed round-robin schedules or
forced pairings. Withdrawal suspends future full-point requests: a withdrawn
player receives neither a new bye nor its point. Reinstate the player before
pairing the requested round to honour it.

**Manual full-point requests are FreePair-specific.** Saving stores them
under the player key `FreePair full-point bye rounds`. SwissSys may ignore
this key, so check the requests if you transfer the event to SwissSys.
Automatic full-point byes are not turned into pinned manual requests just
because you save or reopen the event, or open the player form without
changing anything.

It is a double-click, not a single one, because a single click selects
and selection follows the arrow keys — reading down the list would
otherwise open a dialog on every row.

**A requested bye survives unpairing the round.** Pair a round, look at
it, decide you want it again — the requests that were honoured the first
time are honoured the second time. This holds for a request that arrived
in the file you opened as well as one you entered here, and for
full-point and zero-point requests as well as half-point ones. A request only stops
being live once its round has actually been played.

It also holds across a save. Closing the event and reopening it later
does not lose the requests that have already been served, so unpairing a
played round still hands them back — the file keeps the record even
though the request is no longer live.

You can also assign a bye mid-event once a round is already paired.

---

## Results and standings

### Entering results

Results are entered on the **Pairings** tab, board by board. In a team
section, the top **Team Pairings** table summarizes team matches. Expand a
match and turn off **Team View** to enter individual board results there; with
Team View on, use the **Board pairings** grid to enter them. Team scores are
derived from those individual board results. The LAN and NACH result-entry
pages also accept results by individual board, not by team match. On the local
LAN page, team boards are listed in match/board order with labels such as **1.1**,
**1.2**, then **2.1**. These display labels can differ from physical board IDs,
but each still maps to its own board result. Standings, tiebreaks and the wall
chart update immediately.

The **Result** cell uses the same colors as NA Chess Hub: **purple** for any
forfeit (including a double forfeit), **red** when the lower-rated player wins,
and **yellow** for a draw when the ratings differ by at least 200 points.
Forfeits take priority over rating comparisons. A displayed rating of 0 is
compared like any other number; unplayed boards, byes and other results have
no color highlight. These colors describe the recorded result, not prize
eligibility: a forfeit or an unrated win does not qualify for Biggest Upset.

**A forfeit win counts as a full point for USCF pairing score groups,**
just as it does in the standings. Because no game was played, a forfeit
adds neither colour history nor a played opponent for repeat-opponent
checks, for either player. A forfeit loser can therefore later play the
original opponent. Under normal bye eligibility, a forfeit winner is
ineligible for an automatic full-point bye. The full pairing point does
not guarantee that leaders will meet: no-rematch rules and other pairing
constraints still matter.

**A forfeited round shows as `X` in the Colors column**, whichever
colour the player had been assigned, and the colour due beside it
ignores that round. A player who played Black in round 1 and took a
forfeit win as White in round 2 reads `BX` and is still due **W** — the
forfeit gave him a point, not a game. This is the same view both pairing
engines get, so the colour you are handed next round matches the one
shown here.

> **Record a forfeit as a forfeit.** The result box offers **1-0F**,
> **0F-1** and **0F-0F** alongside the ordinary **1-0** and **0-1**.
> Entering a forfeit as a plain win is not a cosmetic shortcut: the
> round then counts as a played game, so its colour goes into the
> player's colour balance and the two players are recorded as having
> met. Both of those change future pairings, under FIDE and USCF alike,
> and no later correction to the colour display will undo them.

**The Round list tells you where each round stands.** Every entry in the
**Round:** drop-down carries a mark:

- **✅** — every game in that round has a result.
- **⏳** — the round being played: some results are in, or none are yet
  but everything before it has finished.
- *no mark* — a round still ahead, waiting on the one before it.

This matters most in a round robin or quad, where the whole schedule is
paired at once and the list shows every round from the start. The
hourglass is the round to print, to call, and to collect results for;
the unmarked ones have not come round yet. Exactly one round is ever
marked with the hourglass, and once the last round is ticked the section
is done.

### Standings and tiebreaks

The **Standings** tab ranks players by score and then by tiebreak.
**🏆 Tiebreaks…** chooses which tiebreak systems apply and in what order
for this section. The selection affects standings order as well as which
columns appear. New sections created from a selected or source section
inherit its tiebreak selection, including an explicit choice to show none;
each section can then be configured independently. For new events, choose
**Settings → Pairing → Choose default tiebreaks...** to save an ordered
selection for future events. Select none there to start new events without
tiebreak columns; equal scores then rank by rating. The preference applies
when creating an event in FreePair or downloading a registration roster from
NA Chess Hub. It does not change events already open, local event files, or
working copies saved on NA Chess Hub. A section with its own saved choice
keeps it.
Tiebreak columns are sortable, and sort by the underlying value rather than
the displayed text.

Full-point, half-point and zero-point byes appear in their own columns,
including both upcoming requests and byes already awarded in paired rounds.
An awarded bye stays visible even if its original request no longer appears
in the event file. Check these columns against your written list at a glance.

**Show pending pairings**, after **Print** on the **Standings** and
**Wall Chart** toolbars, is on by default. It shows the assigned opponent and colour as soon as a
round is paired, before results are complete. For example, `?7B` means
the player has Black against opponent 7 in a pending round; the `?` is
not a result or an awarded score. In Standings, 7 is the opponent's
standings row; in Wall Chart, it is their pair number. Assigned byes keep
their usual `B---`, `H---` or `U---` codes.

The checkbox is shared between the two player tables for that section.
Turn it off to hide those pending round entries; completed results and
future requested byes remain visible. The choice survives section refreshes
during this session and resets to on when you reopen the event. Separate
windows and PDFs printed from these section tabs follow the same choice.
Whole-event reports and the Live Score Board retain their own existing
display behavior.

This option does not change any scores, tiebreaks or saved results.
Standings still rank completed rounds only. Until the whole round is
complete, its games remain marked `?`, even if some results have already
been entered; completing the round replaces those markers with result
codes. Deleting its pairings removes the pending entries. Fixed schedules
such as round robin can show several paired future rounds at once.

A **Title** column sits beside the rating, matching the roster.

**Round codes use standings numbers, not pair numbers.** `W7B` means a
win with Black against the player numbered 7 in **Standings #** on the
current table (**#** on the printed sheet). That number is separate from
**Pair #**, which identifies the player in pairings, and from **Place**:
places can tie, while an opponent reference must identify one row. The
standings number follows the current completed-round ranking, not the
ranking when that historical game was played. Sorting or filtering the
view does not renumber those references.

**Hover a round cell to identify the opponent.** The tooltip gives the
result, opponent's name, **Pair #** and **Standings #**. For example, a
player whose Pair # is 4 can legitimately have `L4W`: it means a loss to
Standings #4, not a game against themselves. A bye is explicitly described
as no game played. Pending-game tooltips identify the opponent while still
explaining that results are not yet included in completed-round standings.
The filter searches standings numbers too, so typing `7` helps find the
player referenced by `W7B`.

This is how US Chess prints its published crosstable and how NA Chess Hub
shows standings, so a player comparing the three sees the same number in
all of them.

**Team standings** carry the same **#** column, for the same reason: team
places tie just as player places do, and four teams level on match points
all show "1-4".

### Wall chart

The **Wall Chart** tab shows the traditional cross-table: every player's
round-by-round result, opponent and colour. It carries the same
**Title** column as the standings.
Its **Show pending pairings** checkbox is the same per-section choice
described above, not an independent setting.

**Here the round codes name the opponent's pair number**, not their
standing. The wall chart is ordered by pair number and shows that column,
so a reference points at a row you can find on the page; the standings
are ordered by score, where a pair number would point at nothing visible.
The games are the same on both sheets — only the way the opponent is
identified differs. Wall Chart round-cell tooltips identify the opponent
by name and **Pair #**; they do not substitute a standings position.

Pair numbers are what the pairing engine and the rating report use, so
they are what appears in the file you send to US Chess. Nothing about
this display choice changes what is submitted.

On the printed versions of both sheets the title column appears only
when somebody in the section actually has a title — these tables are
already wide, and a column of blanks would squeeze the round codes for
nothing.

### Crosstable

Round robin, double round robin and quad sections get a **🖨 Print
crosstable** button, on both the **Pairings** and **Wall Chart** tabs.
It produces the traditional all-play-all grid: one row and one column
per player, where the cell where a row meets a column is what that
row's player scored against that column's player — **1**, **½** or
**0** — followed by score and tiebreaks.

- **Rows and columns are both in pairing-number order**, and the
  opponent columns are headed by those same numbers, so the grid is
  read number against number.
- **The diagonal is shaded**, because a player cannot meet themselves.
  That is different from a blank cell, which means the game has not
  been played yet.
- **A double round robin shows both games in one cell**, in round
  order — so `1 ½` means a win in the first meeting and a draw in the
  second.
- **Title, name and rating share one column** — "GM He, Anthony 2500" —
  as on the pairing sheet. Whether the title and rating appear follows
  your pairing-column settings, so the two reports describe a player the
  same way. The score, colour and due-colour options are ignored here:
  colours vary by opponent on a crosstable, and the total already has
  its own column.

The button does not appear on Swiss sections. In a Swiss the players
never all meet, so a crosstable would be mostly empty; the wall chart
is the report for that format.

**The crosstable also shows in a window.** Use **View → Popup Windows →
Pairings** or **Wall Charts** and select the section; the crosstable appears
above the grid, with a **Show crosstable** tick box to hide it.
by default for round robin and quad sections, because for those formats
it is usually the view you want — the round below is one slice of it.

### Prizes

The **Prizes** tab is where the prize fund is declared, awarded, and
argued about. It handles place prizes, class and under prizes, and
special prizes — biggest upset, top female, top junior, top senior, top
unrated, top player from a named club or state, and director's awards
such as best game.

Its contents are grouped into collapsible panels — **Prize winners**,
**Not awarded**, **Prize projection**, **Prize fund**, and in a team
section **Team medals** and **Board prizes**. A panel appears only when
it has something to say, so a section before its prizes are calculated
shows just the fund. Each panel header carries a **Focus** button and a
**Filter** box with **Clear**. The shared **A− / A+** and font-family
controls are at the far right of the section's tab-name row.

The filters are per panel rather than shared, since the tables answer
different questions — filtering the winners for a player should not
quietly narrow the fund you are reading beside it. Each searches every
column of its own table, anywhere in the text and ignoring case, so
"Under 1600", "trophy" and a surname all work.

**Focus** fills the window with one panel, and each panel has its own
button, so you can put the winners on the screen for the room without
the fund and the projection underneath. **F11** from the keyboard cannot
say which panel you meant, so it takes the winners.

#### Declaring the fund

**✏ Edit prizes…** opens the prize editor. The fund is built out of
**groups**, and a group is one *ladder* of prizes: a set of places open to
exactly the same players, awarded in the order they are listed. "1st
Under 1600" and "2nd Under 1600" are two places on one ladder; "1st
Place", "2nd Place" and "3rd Place" are three places on another.

Press **➕ Add prizes** and pick what you want from the menu:

- **Place prizes** — 1st, 2nd, 3rd, open to everyone in the section.
- **Class prizes** — Class A through E, each arriving with the right
  US Chess rating band already set.
- **Under prizes** — Under 2200 down to Under 1000, plus **Under …** if
  you need a ceiling that is not on the list.
- **Special prizes** — Biggest Upset, Top Female, Top Junior, Top Senior,
  Top Unrated, Top Club player, Top State player.
- **Director's awards** — Best Game, Brilliancy, Sportsmanship, and
  Other.

Each one arrives complete except for the money, which is the only part
that varies by event. Adding **Class B** sets the 1600–1799 window for
you; you never type a rating band, and so you never mistype one.

Most groups arrive with **three places** ready for amounts, because that
is what an event usually announces. The ones that cannot be ranked —
Best Game, Brilliancy, Sportsmanship, Other, and Biggest Upset — arrive
with **one**, since "2nd Best Game" is not a prize.

#### Inside a group

Each group is a panel you can collapse. The header always shows what the
ladder is, who can win it and what it costs in total, so a fund with
every group collapsed still reads as a prize list.

Open a group and you can:

- Fill in the **amount** for each place. The ordinals are labels, not
  fields — 1st is whatever is at the top — so rank and order can never
  disagree.
- **➕ Add place** for a 4th place, a 2nd Under 1600, and so on. **✕**
  next to a place removes it. The last place cannot be removed; use
  **🗑 Remove group** to delete the ladder.
- Adjust **who can win it**, which is entered once for the whole ladder
  rather than repeated on every place:
  - **Name** — what the places are called. With more than one place they
    become "1st …", "2nd …"; a single place uses the name as it stands,
    so a lone Top Female prize is called exactly that.
  - **Rating ≥ / Rating ≤** — inclusive at both ends. "Under 1600" means
    a ceiling of 1599. Shown only where a rating window means something.
  - **Unrated eligible** — whether unrated players may win a
    *rating-restricted* prize. Off by default, because US Chess treats
    unrated players as eligible for place and unrated prizes only. A
    prize with no rating window admits everybody regardless.
  - **Age ≥ / Age ≤** — measured on the event's last day, not today, so
    a file reopened after somebody's birthday still shows the same
    winner. A player whose roster row has no date of birth is not
    eligible for an age-restricted prize; FreePair will not guess.
  - **Club / state** — which one, for those two prizes.
  - **Trophy or medal — not cash** — tick this for a prize that is an
    *object* rather than money: a trophy, a medal, a plaque, a title. It
    changes three things. There is no amount to fill in, so the amount
    boxes disappear and the group contributes nothing to the declared
    fund. A tie for it is settled by the section's **tiebreaks** instead
    of being shared, because an object cannot be cut in half (US Chess
    32C) — this is the one place in the whole prize system where
    tiebreaks decide anything. And winning it does **not** use up the
    player's one cash prize, so the same player can take the champion's
    trophy and the first-place money.

#### What you can only have one of

Some entries in the menu grey out once you have used them, with a note
saying why. The rules come from what the prizes mean:

- **One place ladder per section.** "1st place" is a fact about the
  section — a second place ladder would be a second first place. If you
  want more places, add them *inside* the group.
- **One ladder per class or under band.** Two Under 1600 groups would
  admit exactly the same players, so each would award its own prizes and
  the same money would go out twice.
- **Club, state and director's awards can repeat**, because something
  the menu cannot know tells them apart: which club, which state, which
  award. Add one Top Club player group per club.

A trophy and a cash prize for the same players are *not* duplicates and
both are allowed — a championship trophy beside a $500 first prize is an
ordinary prize list, and FreePair treats them as the separate things they
are.

These rules follow the eligibility, not the button you pressed, so they
keep working if you edit a rating window by hand. If you edit two groups
until they admit the same players, Save will refuse and name both.

#### How the prizes are shared out

Three checkboxes at the bottom of the editor control this, and the
shipped settings are the US Chess ones. Change them only if your
tournament announcement said something different — that is the condition
the rulebook itself puts on them.

- **A player wins only one cash prize — the largest they are eligible
  for.** With this on, a player who is top Under 1600 *and* wins the
  section outright takes first place, and the Under 1600 prize passes
  down to the next eligible player. That roll-down is the behaviour most
  directors are looking for.
- **Players tied on score add their prizes together and divide
  equally.** Tiebreaks are never used for cash. Two players tied for
  first with prizes of $500 and $300 take $400 each.
- **Within a shared pool, nobody takes more than the largest prize they
  personally qualify for.** This is what stops a class player drawing a
  share of a pool larger than the biggest prize they were ever eligible
  for; anything the cap frees up goes to the others in the tie.

When a group of tied players can reach more prizes than there are players
in the tie, FreePair chooses the combination that pays out the most,
which is what US Chess asks a director to do by hand.

**Biggest upset** is computed from the games: the largest rating gap in a
decisive win by the lower-rated player. Draws do not count, wins by
forfeit do not count, and a game involving an unrated player on either
side does not count — an unrated player has no rating to be upset by, and
counting a blank as zero would win every upset prize ever offered.

#### Checking the fund before the event

The **Prize fund** table on the Prizes tab lists everything you have
declared, and its **Eligible** column is worth a glance the moment you
finish setting the prizes up. It counts the players in the section who
could actually win each prize.

A prize reading **0 — nobody** is one no player in the section can win:
usually a rating window with a digit wrong, or an age prize in a section
where nobody has a date of birth on the roster. FreePair also names those
prizes in an orange line above the table, because a zero in a column only
helps somebody who is already looking at that column.

This is worth catching early. A prize nobody can win looks exactly like a
correct one — it has a name, an amount and a place in the list — and
nothing else will ever tell you otherwise. Without this check you find
out at the prize-giving, in front of whoever thought they had won it.

Director's awards are not counted, since nothing can work out who is
eligible for a best-game prize; a blank there means it is waiting for
you, not that it is wrong.

#### Awarding them

**🧮 Calculate prizes** works the fund out against the standings. It is
meant to be run once every round is complete; if the event is not over
you will be warned and can still go ahead, and the result is marked
provisional.

The **Prize winners** table lists one row per recipient, with the prize,
the amount, and a note saying why it is what it is — "Pooled and divided
equally", the upset that won an upset prize, or your own words on an
award you made by hand.

Below it, **Not awarded** lists every declared prize that nobody
received, and why: nobody in the section qualifies, there are fewer
eligible players than there are prizes in that group, no upset was
played, or it is a director's award waiting for you. A prize that quietly
vanished is money nobody notices until an entrant asks about it, so
FreePair shows them rather than hiding them.

#### Changing an award by hand

Select a row in either table and press **✍ Edit award…**. You can name
different recipients, change how the money is split, or press
**Withhold** to record that the prize is deliberately not being awarded.
Whatever you write in the note prints beside the award.

This is the escape hatch, and it is meant to be used. No rulebook decides
a best-game prize, a player who has gone home, or a residency condition
that was in the entry form. Withhold is a separate button from Cancel on
purpose: cancelling changes nothing, while withholding is a decision that
appears on the sheet the room reads.

**↩ Undo hand edits** drops every hand-made award in the section and
returns it to what the rules produce. **🗑 Clear prizes** discards the
calculation entirely but keeps the fund.

#### Prize projection

While rounds remain, the tab shows a **Prize projection** below the fund:
what the prize list looks like on the scores so far, and for each player
still in the money, three figures.

- **Projected** — what they would take if the event ended right now.
- **Best case** — if they win every remaining game and nobody else gains
  a point.
- **Worst case** — if they gain nothing and everybody else wins out.

The **Status** column turns those into a word. *Guaranteed* means the
worst case is still above zero, so they are in the money whatever
happens — which is the question players actually ask at the desk before
the last round. *In contention* means it depends on the games. Players
who cannot win anything under any result are left off the table
entirely, because in a large section they are most of it.

Best and worst case are **bounds, not forecasts**. They are not jointly
possible — everybody cannot win out, because they play each other — but
no real result can take a player above their best case or below their
worst. FreePair does not calculate odds, because it does not know any,
and a percentage it invented would be quoted back at it by somebody who
lost money.

Once the event is over the projection disappears. At that point the
winners table is the answer, and a "projection" sitting beside it would
only invite you to wonder whether the two might differ.

#### On the Live Score Board and in print

The Live Score Board has a prize screen, on by default and switchable per
section in **Live Score Board setup**. Until you press Calculate it shows the
prize **fund** — each prize, who can win it, and the amount — and after
you calculate it shows the winners. It will not name a winner before you
have, because a projector saying "1st Place — Ada Lovelace — $500" in
round four is read by a hall as a result, and players act on what it
says.

**🖨 Print** produces the whole thing as a PDF: winners, unawarded
prizes with their reasons, the fund with its eligibility column, and a
footnote stating the sharing rules that produced the numbers. In **Page
setup → Columns…**, you can choose, reorder and rename the printed columns
separately for each prize table, including projections and team medals.

---

## Printing and reports

**🖨 Print** produces a PDF of whatever you are looking at — pairings,
standings, wall chart, roster or prizes. Reports are landscape by default
because tournament tables are wide. The left side of the header shows the
event name followed by a compact date or date range in square brackets on top
(for example, `[10/09, 2026]`, `[Oct 6-7, 2026]`, or
`[09/30-10/02, 2026]`; a range crossing years shows both years). A larger
**Section** name sits below it for section reports, then the time control
(such as `G/30;+5`) on the third line. If there is no time control, that line
stays blank; location is not printed in the header. The event name and time
control have no labels; each line shrinks to fit beside the QR codes and logos
instead of wrapping. Event-wide reports omit the section and time-control
lines. The footer carries a page number and timestamp. When available, the organizer's
logo and name appear beside the FreePair logo; the product name and version
are centered on separate lines below it.

**Page setup** appears before printing. For **Player list**, **Standings**,
**Wall chart**, **Prizes** and the **Pairing sheet**, select **Columns…** to
choose which columns appear in the PDF, move them and rename headings.
These are print-only, app-wide choices saved per report; they do not change
on-screen grids. Roster printouts never include private contact or birth-date
fields. On team reports the column picker changes the individual player page
of the combined report, not the separate team page. With no saved choice,
existing printed layouts stay the same (the roster follows its section's
optional columns). Page options and grid and print fonts can be adjusted
independently, which is useful when a wall chart is one column too wide.

Pairing sheets start at a fixed 12 pt with **Fit the text to the page
automatically** off, so long lists can continue onto another page instead
of shrinking. Choose the font size in **Page setup**, or turn automatic
fitting on if you prefer it. A saved choice is kept; **Reset to default**
restores the fixed size.

### The colour-due legend prints only when it explains something

A pairing sheet can carry a boxed **Colour Due Legend** at the foot,
decoding the codes in the due-colour column — `w`/`b` a mild preference,
`W`/`B` one colour off balance, `WW`/`BB` a must-switch.

It now appears **only when a due-colour column is actually on the sheet**,
and only for sections paired as a Swiss. Out of the box the pairing sheet
does not print due colours at all, so on most events the legend simply
stops appearing — and that is the point. It is four lines of boxed text
under every round, which was enough on a long section to push a sheet that
fitted on two pages onto a third, to explain symbols that were nowhere on
the page.

To get it back, switch on **Due colour** for White or Black in the
pairings column setup before printing; the legend follows the column.

**Round 1 never prints it**, whatever the column setup says. Round 1 is
nobody's second game: no player has a colour history yet and no colour is
due to anyone, so those columns come out blank and a legend explaining them
would be explaining blanks. From round 2 the columns have something in them
and the legend follows as usual.

A round robin or a quad never prints it. Those take their colours from
the schedule rather than from a due-colour calculation, so the legend
would be describing a rule that did not run.

### A quad prints on one sheet

A quad is four players and three rounds of two boards, so a sheet per
round is three pages carrying six lines between them. FreePair prints the
whole quad on **one** page instead: rounds 1, 2 and 3 stacked vertically,
each in a full-width row with room between them to use the page. Extra space
below the page header leaves room to write the first round's start time. Each
round has a prominent centered heading such as **Quads 1 - Round 1**, with a
**Starting Time** write-in line at the far right. The **W#** and **B#** column
headings stay on one line. Ten quads costs ten sheets rather than thirty.

This is the default, and it does not matter how far along the section is.
All three rounds of a quad are paired the moment you pair it, so the
sheet is complete from the start, and rounds that have already been
played stay on it — a sheet that dropped finished rounds would renumber
itself as the day went on.

To print one round per page instead, untick **Print the whole quad on one
page** in **Page setup**. The option appears there only when the print you
are about to make covers a quad; it does nothing anywhere else, so it is
not shown anywhere else. The setting is remembered, like the rest of page
setup.

With it off, a quad prints the round it is **actually on** — the first one
not yet finished — not round 3 just because round 3 is the last one on the
schedule. The Round dropdown at the top of the Pairings tab opens on that
same round, and whatever you pick there is what prints.

The quad sheet uses the pairing sheet's chosen **Orientation**, including
portrait. Each round has the full page width for player names and results.
Landscape uses smaller gaps between rounds so all three tables still fit
when the sheet has long names or a QR-code header.

The file is named for the section rather than for a round — for example
`Quad 1-pairings.pdf` — because every round is on it.

A quad you have paired only part-way, and any other section, prints the
single round you are looking at exactly as before.

Under **⚙ Settings → Display**, **Use ASCII-only output** replaces
the ½ glyph with plain text for printers and downstream systems that
cannot render it.

### Printing the whole event at once

The **🖨 Print** button at the top right of the window holds the event-wide
print jobs, so a ten-quad scholastic does not mean ten trips through the
section tabs and ten save dialogs:

- **Pairings in 1 page** — opens a chooser with **Pairings by name** and
  **Pairings from all sections** both checked. Below them, every paired
  round is listed by section, with the latest round in each section
  checked by default. Check or uncheck rounds to include; you can choose
  several rounds from the same section. Select at least one round and one
  view, then choose **Print**. Each chosen view fits on **one landscape
  page**: with both checked, the PDF has two pages; with either alone, it
  has one. The section/board view groups rounds in event order, with
  boards in numeric order and results and byes alongside the players.
  The name view lists both players of each board alphabetically, with
  section, board, color and opponent; when multiple rounds of one section
  are chosen, its round number appears in the Section column. Both views
  include the same selected rounds. The PDF is saved next to the event
  as `[event]-pairings-one-page.pdf` and opened in your PDF viewer;
  save the event first. Cancel leaves the file untouched. If no rounds
  have pairings yet, FreePair shows an error instead of an empty PDF.
- **All Pairings**
- **All Standings**
- **All Wall Charts**
- **All Crosstables**
- **Print Quads Wall Chart**
- **Print QR Codes**

**Print Quads Wall Chart** lists only live quad sections. Paired four-player
quads start ticked; unpaired or incomplete quads are listed but disabled,
because their actual schedule is not yet available. The portrait PDF groups
three quads per page: each numbered player has columns for rounds 1–3 showing
**W#** or **B#** for their color and opponent's number within that quad. Played
results appear next to the opponent; unplayed games leave a blank box for
writing in the result. The PDF is saved beside the event as
`[event]-quads-wall-chart.pdf`. Save the event first. The header carries the
same pairing and scoreboard QR codes as other event prints when the event has
public links. After choosing sections, **Page setup** lets you choose portrait
or landscape, font, text size, row spacing and margins independently of the
ordinary wall chart. Portrait is the default and fits up to three quads per
page; landscape fits up to two.

The four **All** reports open a chooser listing every section. **Sections
that have been paired start ticked**; one that has not started yet is
listed but left unticked, because it would only add a page of empty rows.
Untick anything else you do not want on the wall — the side-game, the
practice group. A section that cannot go in this particular report at all
is listed but disabled, with the reason under its status, so you can see
FreePair left it out on purpose rather than wondering where it went.

**Continue** then shows the same **Page setup** you get from any other
print button, on the selected report. Cancel there abandons the print but
keeps any adjustment you made, because page settings save as they change.

**Print QR Codes** opens a dialog to select pairings/event files, scoreboard
links and any venue Wi-Fi QR you added, with the purpose text beside each code.
With an NA Chess Hub Event ID, both public pairings and scoreboard links are
built from that ID and the configured Hub URL, even before sharing starts. The
pages may not have content until published. The dialog starts with all available
codes ticked. Local-network codes appear only while their servers run. The
optional **Include venue Wi-Fi QR code** row lets you add a standard Wi-Fi QR
and the network name in text. **Show Password** is off by default; tick it only
if the QR and printed text should include the password too. Leave Wi-Fi
unchecked to print only selected FreePair links. On the sheet, the public
codes have prominent **Pairing** and **Scoreboard** titles above the QR images,
without URLs or extra text; venue Wi-Fi and local-network codes retain their
network details. The header centers the event name above a smaller date and
location line when those details are set. One or two codes are enlarged and
spread down the page; three
or four use a larger two-column, two-row grid, with a lone third code centered
in the second row. As the list grows, the sheet compacts the codes into multiple
columns so every selected code stays on one page.

The file is written next to your event file, named after it — for example
`MyEvent-all-pairings.pdf` or `MyEvent-qr-codes.pdf` — and opens in your PDF
viewer, where your printer's own dialog takes over. Printing again overwrites it, since the
report is rebuilt from the event each time.

**Which round gets printed.** Sections in a mixed event are rarely on the
same round number: the quads may be on 3 while the Swiss is on 2. So the
pairings print defaults to **the round each section is actually on** —
the first one that is not finished, or the last round once they all are.
Choosing a specific round number instead prints that same round
everywhere, and quietly skips any section that has not reached it yet.

That distinction matters for quads and round robins, which pair their
whole schedule in one go. Their *last* round is the end of a timetable,
not the newest thing that happened, so printing it would hand you the
round 3 sheet before anyone had played round 1.

**Quads ignore the round choice**, because their page carries all three
rounds whatever you pick — see *A quad prints on one sheet* above. Untick
the quad option in **Page setup** if you want the chosen round on its own
sheet instead.

**Several crosstables per page.** A quad's crosstable is four rows, so one
to a page wastes most of the sheet — ten quads costs ten sheets. Set
**Crosstables per page** to 2, 3 or 4 and they stack down each landscape
page instead. The type is sized so the fullest page still fits, which
means asking for more per page gives you smaller print and less room to
write results in by hand. That is the trade; if you want the write-in
room, print one per page.

Only round robins, double round robins and quads have a crosstable at
all. A Swiss field never meets everyone, so those sections are listed as
unavailable here — print their **wall charts** instead, which show the
same games.

### The Live Score Board

**View → Scoreboard → Local Scoreboard** opens the setup dialog for a
full-screen display on a projector or spare monitor — the screen in the
skittles room that stops players crowding round the paper on the wall.
`Ctrl+B` opens it too.

**Setting it up.** A short dialog opens first, and what you choose is
remembered for next time:

- **Sections** — which sections appear, and whether each shows pairings,
  standings, or both. Untick a side-game or a one-round exhibition to
  keep it off the screen entirely.

**A team event shows its team tables too.** Before the board pairings
for a team section, the rotation puts up the round's team match-ups —
match number, the two teams with their seeds, and the board score as it
stands. The board list follows in that same match-and-board order (1.1, 1.2,
2.1...), keeping each match together even when physical board IDs differ.
Before the player standings it puts up the **team standings** — place, team,
match points, board points, which is what the event is actually decided on.
That is the question a captain and a spectator are asking; the boards that
follow are how a player finds their own game. A running match shows its score
part-finished, because that is what a room watches; one where nobody has
finished a board shows a dash rather than 0–0, which would read as a set of draws.

On the **NA Chess Hub scoreboard**, team match-ups also show each side's
cumulative **match points** and average pairing rating. Team standings show
the official best-first order, tied-place range, cumulative **match** and
**board** points, and the result of each completed round from that team's
perspective. Match points are not the board score shown between the two
teams: a match win earns 2 match points, a draw 1, and a loss 0; team byes
use the section's selected bye policy. Both views calculate totals only
through the last *consecutively completed* round in that section. A match
still being played shows its board score so far, marked pending, but gives
neither side match points until its round finishes. A forfeit remains
identified as a forfeit; an unplayed game is not reported as a zero score.
Each completed **R1**, **R2**, etc. cell gives that team's board points first,
then its opponent's, followed by **W**, **D**, or **L** and the opponent's
**current Standing row** (for example, `4.0–0.0 (W5)`). The number can change
as standings change; it is not the opponent's seed or its standing in that
past round. Byes stay labeled as byes, and pending matches have no W/D/L.
Team names retain their seed numbers so similarly named teams can be
identified across views.

The displayed average rating is FreePair's **team seeding rating**, from
the section's selected primary pairing-rating slot: by default it averages
the highest-rated players up to the match size (or the whole squad if the
match size is unset or exceeds the squad). The **whole squad** setting
averages every active member, including reserves. Both use the same
round-to-nearest-integer, midpoint-away-from-zero calculation used for
team pairing. An explicitly unrated member counts as zero; if any rating
needed for that average was *not supplied*, the public average is left
blank rather than shown as a guessed zero.

- **Pairing columns** — the Live Score Board's own, separate from the grid and
  the printed sheet. A projector read across a room has far less width
  than a sheet of paper, so fewer columns and larger type. **Rule lines
  between cells** is on by default and can be turned off here.
- **Standings columns** — place, player, rating, score, optionally a cell
  per round, and optionally the section's own tiebreaks. Both of the last
  two are off by default: at this size they crowd out the names for
  numbers most of the room is not reading.

  **Round results** put `W18W`, `D7B`, `H---` on the screen, the same
  cells as the Standings grid, with opponents cited by their *standings
  position* so a player can find the row they point at. It is the most
  expensive thing you can add — one narrow column per round, growing all
  event, on the screen with the longest names. Worth it in a four- or
  five-round event, where players read across their own row to check the
  board agrees with them; think twice in a nine-rounder.

  **Rule lines between cells** is on this tab too, and on by default.
- **Display** — rows on each screen, text size, and typeface.
- **Timing** — seconds on each screen.

**About the rule lines.** Each column tab carries its own tick, and both
start on. A Live Score Board is read from a distance and at an angle by
somebody hunting one name among sixty; ruled cells keep the eye on a row
all the way across a wide screen, which is why paper pairing sheets have
been ruled for a century. They matter more on standings than pairings,
and more again once round results are shown. Turn them off if you want a
cleaner board — it does photograph better — but check from the back of
the room first. **Restore default columns** puts them back.

Both column tabs have a **Restore default columns** button. Worth knowing
if the screen does not look the way this guide describes: your saved
choices are remembered from last time, and they win over any default
FreePair ships later. That button is how you get back.

**Closing the panel keeps your settings.** It says at the top that they
are remembered, and they are — **Close**, Escape and the window's own
close button all keep what you have ticked; the only difference is that
no Live Score Board opens. **Restore default columns** is the way to undo.

Set the text size by walking to the back of the room and reading the
screen from there — it is the only test that matters. A condensed
typeface fits a long name that would otherwise be cut, and a heavier one
survives a washed-out bulb; leave it on **System default** unless the
screen tells you otherwise.

If your choices would leave the screen blank — every section switched
off, or no pairing columns ticked — the dialog says so before you start,
rather than leaving you looking at an empty projector.

It then cycles by itself, updating as you pair and score, and needs no
attention once it is up.

A long section is split across several screens rather than shrunk or
scrolled, and the header says **Screen 2 of 3** so a player who arrives
part-way through knows to wait rather than assuming their name is
missing. Byes are listed with the boards, since a player with a bye is
looking for their name too.

**The clock in the corner shows seconds.** It is a wall clock for the
room, but it is also the answer to the question a projector always
raises: is this screen live, or did it freeze twenty minutes ago? A
minute-only clock cannot tell you, because it looks identical either
way. A second ticking over says the board is current before anybody has
to check a board number against the sheet.

**Under the clock is when the event last changed** — *Last updated at
17:32:05*. That is not when the board last looked at the event, which it
does every couple of seconds and would always read as "now". It is the
last time a pairing or a result actually moved. The two lines sit
together because they answer different halves of the same question: the
clock says the screen is alive, and this says whether anything has
*happened*. 18:40 above *Last updated at 17:32* is an hour of scoresheets
that has not reached the desk — worth knowing, and invisible without it.

It covers the whole event rather than the screen in front of you, so a
result typed into a section two slides away moves it. That is deliberate:
the change is real and will be on screen shortly, and a stamp tied to the
current screen would reset every time the rotation moved on, which would
make the number mean nothing.

**Which round it shows.** For a Swiss section, the round you last paired
— those are the board numbers the room is looking for, and an earlier
round still missing a result from a game that ran long must not pull the
screen backwards.

**Nothing reaches the board until you accept it.** A round you are still
looking at in the pairing preview — swapping a colour, moving a board,
granting a late half-point bye — is not on the projector, is not on the
shared board, and is not on NA Chess Hub. It appears the moment you
accept the preview, and a preview you cancel never appears at all. The
hall should not be reading a pairing you have not finished deciding.

Round robins, double round robins and quads are different, because their
whole schedule is paired in one go. There the Live Score Board shows **the
first round that is not finished** — round 1 the moment the quad is
paired, then round 2 as soon as every round-1 result is in, and so on by
itself. Once the last round is complete it stays there, showing that
round with its results. Before, it showed the final round from the
moment the section was paired, which sent players to boards they were
not due at for another two hours.

**It uses columns you choose.** The Live Score Board has its own pairing and
standings columns, set in the dialog — deliberately not shared with the
printed sheet, because a projector read at thirty feet and a sheet of A4
read at arm's length have very different amounts of room.

**Pairings read outward from the result.** White's detail is printed
backwards — `[2.0 WB w] 1850 Stone, Andrew` — so that with the column
right-aligned it is the *name* that sits next to the result, not the
bracket. Black is printed the usual way on the other side. The row then
reads the way a pairing sounds when it is called: the two names either
side of the score, with ratings and colour history trailing off towards
the edges of the screen. The result column is given extra room on both
sides for the same reason — a score squeezed against a long name gets
read as part of it.

While it is open you can carry on pairing and scoring in the main
window. At the screen itself:

- **Esc** closes it.
- **Space** pauses, to leave a section up while people copy it down.
- **← →** step back and forward a screen.
- **F11** switches between full screen and an ordinary window.

**You can also close it from the desk.** Once a board is up, the setup
panel — opened from **View → Scoreboard → Local Scoreboard** or `Ctrl+B` —
shows a **Close Live Score Board** button beside its usual two.

That matters more than it sounds. The board opens full screen on the
display your working window is *not* on, which is the whole point of it;
but it meant the only way to stop it was to walk to that screen and press
Escape. Fine at a desk with two monitors, less so with a projector at the
far end of a hall. Nothing is lost by closing it — the board keeps no
state of its own and reopens in two clicks — so neither route stops to
ask.

Sharing to phones and televisions is a **separate** thing on its own
window, and closing the projector does not stop it. Turning the screen
off at the end of a round is not the same as asking the room to stop
following the event on their phones.

**Closing FreePair closes the board.** You do not have to remember to
shut the projector down first — quitting the application takes every one
of its windows with it. Previously the board was left running on a
display you could no longer see, still showing the last round, after you
had closed FreePair and packed up.

**Two screens or one.** If you have a second display, the Live Score Board
opens full screen on it and leaves your working window alone. If you
have only one, it opens as an ordinary window you can move and resize —
a full-screen display covering the grid you are trying to enter results
into would be no use to anybody. Press **F11** when you are ready to go
full screen, and again to come back.

Standings only appear once a round is complete — before that they would
be a list of zeroes in seeding order.

### Putting the Live Score Board on a TV or on phones

**View → Scoreboard → Share Scoreboard to NACH** opens the same **Share**
window as the Share button at the top right, with **Scoreboard Sharing**
selected. From there, you can share the scoreboard publicly on NA Chess Hub;
viewers can open it from phones or TVs without joining the venue network.
See *Sharing the Live Score Board on NA Chess Hub* below. Local-network
scoreboard sharing is retained internally but is not currently offered in
the Share window.

The **Share** window has **Scoreboard Sharing**, **Pairing sharing**, and
**Streaming to Smart TV** tabs. **Streaming to Smart TV** provides browser-specific
casting, screen-mirroring and venue-network guidance. Its link table lists the
active local-computer/network scoreboard addresses, the NACH scoreboard,
the NACH or custom pairing link from **Pairing sharing**, and the NACH **roster**.
Only scoreboard, pairing and roster links appear in this table.
The Share window opens wider to give these links more room.
Each bordered row has a shortened single-line URL, a copy
icon for the full address, and **Open in Browser**. Hover over a URL to see it
in full. NACH roster/scoreboard links need only the event ID in this table;
they use the event's selected NACH site. The scoreboard may be offline before
publishing and restricted pages may require login. Buttons use your default
browser; copy the link into another browser
if needed. Choose **Chrome**, **Edge**,
**Firefox**, **Safari**, **Fire TV** or **Tips** below the table instead of
scrolling through every browser's instructions. Start sharing first if no links
are listed; pairing links do not require scoreboard sharing.
`localhost` works only on the FreePair computer. Do not reveal or type private
login details or a TD PIN on a public TV.
**Pairing sharing** shows **Publish pairings and results to NA Chess Hub**,
editable Event ID and Passcode, **Auto-publish** choices, **Publish now** and
**Delete Pairing from NA Chess Hub**. The host comes only from
**Settings → NA Chess Hub → NA Chess Hub URL**; the Share window and the
separate Publish dialog have no destination or URL fields. Event ID and
Passcode changes save to this event's `.sjson` file when you leave either
field; if both are initially blank, enter both before leaving the second
field. The passcode is masked until you select the eye icon in its field,
including while scoreboard sharing is running; stop sharing to edit
credentials. You can also edit them on the Event tab. Auto-publish choices
save to the event when clicked.
With a valid app-wide NACH URL and Event ID, the calculated pairing-page
address appears as a clickable link. **Copy link**, **Open in browser**,
**Publish now** and **Delete Pairing from NA Chess Hub** sit beneath it.
The preview updates when the Event ID or the saved Settings URL changes;
the page may not exist until published. Event, pairing and scoreboard links
use the same saved Settings URL: `nachesshub.com`, `www.nachesshub.com`, or a
NACH subdomain such as `ppe.nachesshub.com` if selected. New installs
default to `https://www.nachesshub.com`; a previously saved host stays as
set. Changing the Settings URL updates an already-open event and stops
active scoreboard sharing and hosted results entry; start sharing again
on the new host. Official `www` and bare hosts also serve account sign-in;
Hub subdomains remain publishing-only. The pairing and scoreboard QR codes
on printed reports use the same host. FreePair opens links in your default
browser, which may use a different signed-in profile. The URL must be HTTPS
on `nachesshub.com` or a subdomain, with no path, query, or embedded
credentials. Settings refuses to save an invalid URL, and publishing
refuses to upload to one.
**Publish now** saves any pending credential edits before uploading the event
file and its results JSON. **Delete Pairing from NA Chess Hub** asks for
confirmation, then deletes only the published pairing/results JSON for the
selected NACH Event ID using its upload passcode. It does not remove the uploaded
tournament SJSON, other files, scoreboard, or local FreePair data. If automatic
publishing is enabled, a later pairing or result change can publish the JSON
again. The same delete action is available immediately below **Publish Pairing
to NA Chess Hub** in the event and section menus; it affects the whole event,
not just the current section. After a successful upload, one area shows the
NACH pairing-page QR, link, **Copy link** and **Open in browser**; an event ID
alone does not mean the page has been published. No upload passcode is needed
to share that public link. For an event without a NACH ID, paste a custom
pairing-page URL and click **Generate QR**; its QR and link actions appear
without publishing to NACH.
This custom link is only kept in the open Share window, not saved in the event file.
**Scoreboard Sharing** shows **Share Scoreboard on NA Chess Hub**, with
**⚙ Live Score Board settings…**, **Delete Scoreboard from NACH**, and
**Start Sharing** or **Stop** inside the scoreboard panel, below the sharing
status. **Close** remains at the bottom of the window. When sharing is stopped,
**Delete Scoreboard from NACH** asks for confirmation, then removes
the public scoreboard using this event's saved Event ID and upload passcode.
It does not delete the local event file or its credentials. Start sharing again
to republish the scoreboard. It also has an **Enable Results Entering** setting.
The NA Chess Hub URL for the scoreboard is set only under
**Settings → NA Chess Hub → NA Chess Hub URL**; the Share window has no
separate URL field. If you change it while sharing is active, the current
sharing session stops. Start sharing again on the newly selected host.
Set **Seconds on each screen** (2–120); leaving the control saves this
event's timing in its `.sjson` file. This is the same setting as
**Timing → Seconds on each screen** in Live Score Board setup.
**Include previous rounds** saves to the same file as soon
as you click it. Previous rounds with recorded results appear on NACH only; the
local board still shows the current round. The option is on for new events,
including events created from a NA Chess Hub roster. A registry seed with an
explicit choice keeps it; existing events and those saved on NA Chess Hub
keep their saved choice (older files without a saved choice remain off).
You can update timing and
previous rounds while sharing; the next NACH update picks up the change without
stopping and restarting sharing (normally after the 10-second publish debounce).
and hosted results entry are stopped. Stopping sharing alone only stops live
updates; it does not delete the last published board. The local-network
sharing card and **Open local board** button are hidden. While sharing is stopped,
changing **Enable Results Entering** does
**not** connect to NACH or prompt for credentials. It chooses whether protected
results entry starts when you press **Start Sharing**. While sharing is running,
the checkbox turns only results
entry on or off, leaving the public scoreboard running.
NACH uses the event ID and upload passcode configured for publishing.
No NACH login or installation-approval step is needed.
The scoreboard remains public and read-only unless result entry is explicitly
enabled and its private session is ready. Hosted result entry shows each player's
separate title and the pairing rating from the event roster, including custom or
regional ratings; an unknown rating stays blank rather than becoming zero.
If NA Chess Hub is not configured, **Start Sharing** explains what is missing
and prompts for the event ID and upload passcode. Cancel leaves sharing stopped.
Existing credentials are used without another prompt; invalid credentials are
reported in a dialog. If another FreePair instance already owns the event's
scoreboard, FreePair reports the conflict and stops trying until you start
sharing again. Each address
card has its own QR, **Copy link**, and **Open in browser** button. The QR says
**Score Board** in the center so it is not confused with result entry or
pairings.

**It is the same board as the projector.** The shared pages and the full-screen
Live Score Board use the same sections, columns, ordering and timing, except when
**Include previous rounds** adds scored history to the NACH rotation. The local
web page fits complete rows into the browser's available height and uses more
pages when needed, rather than leaving results below a vertical scrollbar. A TV
and a phone can therefore have different page counts while showing the same data.
On phones, the scoreboard hides the organizer and FreePair logos and moves the
QR links to the bottom of the page just above **Pre**, **Pause**, and **Next**.
Resizing, rotating a device, or changing the header or text size recalculates the
pages. Very short windows use a more compact header. If even one complete row
cannot fit, the page explicitly asks you to enlarge the window or reduce the text
size rather than hiding part of a row. **Display → Rows on each screen** controls
the native desktop window; it does not override the browser's height-based fit.

**Control this event's pace:** open **⚙ Live Score Board settings… → Timing →
Seconds on each screen**, choose 2–120 seconds, then press **Close**. This value
is saved in the event's `.sjson` file and does not change your app default. Shared
browsers and the native scoreboard pick it up on their next refresh; paused
screens remain paused.

**Default for new events:** in **Settings → Boards → Default scoreboard interval
(seconds)**, choose the starting value for future events. A fresh installation
starts at **8 seconds**; an existing saved preference (including 10 or 12 seconds) is
preserved. Each new event takes a snapshot of that default and keeps it even if
you later change the app setting. An older event file without timing adopts the
current default when first opened and is saved with that value.

The section/round title stays centered above the table. At the far right, a
countdown appears **before** the page count, for example **10s  6 / 10**. It
updates each second down to zero, turns the page, then starts the new page's full
countdown; zero does not add another second to the interval. **Pause** freezes
the countdown. **Resume**, **Pre**, **Next**, or a swipe starts a full interval;
ordinary feed refreshes and resizing do not reset the same page's timer. A single
page shows a dash rather than counting down to a rotation that will not happen.

The local scoreboard has **Pre**, **Pause**, and **Next** controls at the bottom
right. **Pre** goes back one page; **Pause** becomes **Resume** while stopped.
On a touchscreen, swipe **left** across the table for the next page, or **right**
for the previous page. Keyboard **← / →** and **Space** still work. Merely tapping
the page no longer pauses it, so a swipe cannot accidentally pause the rotation.
Manual navigation gives the newly selected page a full interval before rotating.

These responsive controls are implemented in FreePair's local page; the same
behavior is specified for NACH's separately maintained renderer.

**Step 1 — Open the scoreboard link in a browser.** Start sharing on NA Chess
Hub, then open its published scoreboard link. Put the casting device and receiver
on the same Wi-Fi, and keep FreePair running and the casting device awake.

**Step 2 — Follow the steps for your browser and receiver:**

| Browser | How to show the scoreboard on the TV |
|---|---|
| **Google Chrome (desktop)** | For Chromecast or a TV with Google Cast: **⋮ → Cast, save, and share → Cast… → Sources → Cast tab**, then select the receiver. Stop with the Cast icon → **Stop casting**. These steps are not Chrome-on-iPhone/iPad tab casting. |
| **Microsoft Edge (desktop)** | Use **… → More tools → Cast media to device**, if available. Select **Cast tab** under Sources if offered, then the receiver. If the option or Chromecast is unavailable, open the same link in desktop Chrome. |
| **Firefox** | There is no built-in Chromecast tab casting. Open the link in desktop Chrome for Chromecast, or use Windows screen mirroring to a compatible Fire TV as described below. HDMI also works. |
| **Safari** | There is no native Chromecast web-page casting. On Mac or iPhone/iPad, use **Control Center → Screen Mirroring** with an Apple TV or AirPlay-compatible TV. Standard Fire TV sticks are not AirPlay receivers; check the TV's stated support. On Mac, desktop Chrome is an alternative for Chromecast. |

**Amazon Fire TV:** the simplest option is to open **Amazon Silk** on the Fire TV
(install it from its app store if needed), then enter the public scoreboard URL.
Use the LAN address from Share for local viewing, not `localhost`. This opens
the page directly rather than casting a browser tab.

For Windows mirroring, on a supported Fire TV choose **Settings → Display &
Sounds → Enable Display Mirroring**, or hold **Home** and choose **Mirroring**.
On Windows press **Win+K**, select the Fire TV, and show the browser window.
Disconnect with **Win+K → Disconnect**. Both devices need Miracast support; if
the Mirroring option is absent, use Silk or HDMI. **Fire TV is not a native
Chromecast receiver.** A smart TV with its own browser can also open the link
directly.

Prefer casting only the scoreboard tab. Screen mirroring exposes the entire
screen, including notifications and any revealed PIN; hide private information
first. FreePair supplies the web page; casting/mirroring is handled by the browser
or operating system. Players can scan the scoreboard QR without casting at all.

**If nothing can reach it.** Most hotel and venue Wi-Fi deliberately
stops guests seeing each other, which blocks this — and blocks casting
too, so it is not something FreePair can work around. The reliable fix
is to stop using their network: turn on the laptop's own hotspot
(Windows: **Settings → Network & Internet → Mobile hotspot**) and join
the TV or the Chromecast to that. A phone hotspot does just as well. The
first time you start sharing, Windows may ask whether to allow FreePair
through the firewall — say yes, or nothing outside the laptop will
connect.

If the recommended address does not work, scan or type another card from the
same list. A laptop that is on Wi-Fi *and* in a dock has more than one address,
and only the one on the same network as the TV can work. These local-network
troubleshooting steps apply to an existing session; the current Share window
cannot start one.

### Local-network result entry (previously available in Share)

The local sharing card is hidden in the current Share window, so the following
instructions describe the retained local feature rather than an available way
to start it. Use **Share Scoreboard on NA Chess Hub** for current sharing and
hosted TD result entry.

The Live Score Board and TD result entry are two modes of **one local site**,
with the same address and port. Shared links and QR codes always open the
public, read-only scoreboard; nobody needs a PIN to view it. This works without
NA Chess Hub or internet access on the same Wi-Fi or hotspot as the TD laptop.

In **Share → Scoreboard Sharing → This network**, checking **Enable Results
Entering** prepares the TD PIN immediately, before **Start Sharing**, so the TD
can reveal, copy or change it before the public board goes live. FreePair
generates a random PIN with **two letters and four digits**, such as **NS4567**,
for this sharing session; you cannot choose or reuse a club PIN. Generated
letters are uppercase; the browser also accepts lowercase ASCII letters when you
type the PIN. The read-only PIN control is password-masked, with an **eye icon
inside its right edge** to reveal or hide it. **Copy PIN** copies the prepared or
active PIN without displaying it, and **Change PIN** generates a replacement. All
controls share the same height in one compact row. Treat the copied PIN as a
secret: your operating system's clipboard/history may retain it. Stopping and
re-enabling entry for the same event keeps the same PIN but revokes old unlocked
browser sessions; click **Change PIN** when you intentionally want a new one.
**Open local board** opens the public scoreboard. The header's mode switch has
exactly two choices: **Scoreboard** and **Results entry**. **Results entry** stays
visible but disabled until the TD enables it (allow up to 15 seconds for an
already-open board to refresh). Selecting it opens a PIN gate with
the centered **Results Enter and Edit Mode** heading and
**PIN** [Ask FreePair TD for the 6-alphanumeric PIN]. The outlined eye icon inside
the field reveals or hides the typed PIN. Enter the PIN and press **Confirm**
on the right; **Cancel** on the left returns to the scoreboard without unlocking entry.
**Scoreboard** on the
PIN gate returns to the public display without authentication. Wrong or missing
PINs cannot read the protected board feed or submit results, even with an old
four-letter link; switching modes never bypasses authentication.

**Keep the TD PIN private. Do not give it to players or put it on a QR sheet.**
This is TD access on a supervised score-table tablet, not player login. The PIN
is held only in memory, never saved to settings or the event file, and never put
in a URL, QR code, or public feed. It is hidden after generation, regeneration,
or closing the dialog. Reopening the dialog does not stop sharing or reveal it.
After **three consecutive incorrect attempts**, PIN entry is disabled for
**30 seconds**, with a countdown before you can retry. The server enforces this
for both entry and correction PINs, so refreshing the page does not bypass it.
A successful PIN entry resets the consecutive-attempt count.

**Change the PIN without stopping sharing:** click **Change PIN** to generate
a different random two-letter/four-digit code. All unlocked tablets and pending correction
authorizations are immediately revoked, while the local address and public
scoreboard stay running. Use the **eye icon** to see the replacement privately.
The old PIN no longer unlocks entry.

Local-network and NACH results entry have **separate PINs**. Use the eye and
**Copy PIN** in the card for the destination you intend. The local card's
**Change PIN** generates a replacement; the NACH card offers **Set PIN** for a
manually chosen code and **Generate** for a random replacement.
Newly generated PINs differ from the other active destination's PIN and from
the previous code for that destination. Local changes revoke local browser
credentials only; NACH changes synchronize through its existing private
configuration before hosted submissions can resume. Starting, reconnecting,
changing or stopping one destination does not rotate the other's PIN.

An open tablet shows an **in-place PIN form** on its next refresh (up to
15 seconds) or immediately when it attempts a submission, with the message
**PIN incorrect - maybe TD changed the pin**. It no longer leaves you on a blank,
disabled entry screen. The server rejects old credentials immediately, even
before the screen notices. Pending edits are
not automatically resubmitted: unlock with the new PIN, recheck the board and
enter the result again. A result already accepted before the PIN change may
finish saving; changing the PIN does not undo an accepted score. Refreshing the
page and selecting **Results entry** also lets the TD enter the new PIN.

Uncheck **Enable Results Entering** to immediately revoke all unlocked tablets
while leaving the public scoreboard running at the same address. Rechecking
while sharing is running enables local entry with a fresh local PIN, requiring
a fresh unlock. While stopped, checking merely selects entry for
the next **Start Sharing**. Reopening Share does not silently turn entry back on.
**Stop** under **Scoreboard Sharing → This network** stops
the whole local site, including result entry. Closing the event,
switching events, or closing FreePair also stops the whole site. Old write
credentials never carry into the next event.

The public scoreboard, private PIN gate, and unlocked entry page share one dark
header. The organizer logo comes first at the top left, followed by available
NA Chess Hub QR codes labelled **Results entry**, **Scoreboard**, and **Pairings**.
The scoreboard QR uses the published NACH destination when available; otherwise
the local page shows **Scoreboard (this network)** for the active LAN address.
That code works on the same network and does not require NACH publishing.
Pairings and supported Results entry links remain visible when available.
Results entry still requires an advertised NACH URL; FreePair does not guess one.
No Wi-Fi credentials are encoded in these QRs.
Click or tap a QR image to enlarge it in the center for scanning; use **Close**
or **Esc** to dismiss it. Click its purpose caption to open that NACH page in a
new browser tab without leaving the current scoreboard or results-entry page.

On a wide screen, the event name is centered on the screen, independent of the
width of the QR group or controls. The smaller **Scoreboard** / **Results entry**
slider shares its row. Small text underneath shows the organizer name, each QR's
purpose, and the event's date range and location beneath its title. Both organizer
logo and name open its NACH details in a new tab when an organizer ID is available;
missing metadata is omitted. The PIN gate avoids repeating the PIN-required
heading and hint; availability and connection warnings still appear when needed.

The FreePair logo has a white background beside the controls, with a **Powered by
FreePair** version caption using the running build's version, not a fixed release
number. Clicking the logo or caption opens FreePair's NACH help topic in a new tab.
On mobile, the event title and details come first, followed by a
centered row containing equal-height organizer, QR, and FreePair images, with
all their captions aligned underneath. The mode switch and PIN hint sit below;
multiple QR codes wrap within their group.
The section, round, and current screen sit **below the horizontal line**, immediately
above the content; the event header does not rotate with them. In scoreboard mode,
the page count is at the right of that row and connection warnings sit in the footer.

The selector works with touch or keyboard, not just dragging. Each selection of
**Results entry** requires a fresh private TD PIN before entering that mode; you
do not enter it again for each result while unlocked. The selector is disabled
while a result is saving or the tablet is locking. Late organizer logos and new
NACH links appear on the next branding check (about every 15 seconds), without
restarting sharing. Unchanged QR images and logos stay visible during refresh.

**Show Sections** and **Show Rounds of Current Section** remain separate entry
navigation controls, not modes in the header selector. Green checks mark recorded
boards, completed rounds, and sections whose paired rounds are complete; sections
with no paired rounds do not get a completion check.

The phone and iPad flow is deliberately narrow:

1. Scan the public **Score Board** QR, usually the recommended Wi-Fi one. Select
   **Results entry** in the header, enter the PIN from the TD, then **Confirm**.
   On phones, the PIN page also hides organizer/FreePair logos and keeps only QR
   links at the bottom. Only after a successful unlock do the section/round/board
   controls appear.
2. Tap **Show Sections** if needed, then choose a large section tile. The
   centered **Choose a section** card has a full-width section filter dropdown:
   **All Sections** is selected by default, with **Sections missing Results**
   and **Sections with complete results** available for late-round checks. The
   filtered section tiles stay the same width as the dropdown.
3. Choose the round. **Show Rounds of Current Section** stays visible in the
   entry navigation once a section is selected, so a TD can get back without losing
   their place. The round card uses the same full-width dropdown: **All Rounds**
   is selected by default, with **Rounds missing Results** and **Rounds with
   complete results** available for late-round checks. Completed rounds show
   green checks; any round with unrecorded games says **Tap to input results**,
   including earlier rounds in a Quads or round-robin schedule paired all at once.
4. The board-list tools sit on their own centered row under the section/round
   heading. The **Game filter** dropdown starts on **Games in Play** whenever
   any board still needs a result, so recorded games disappear after they are
   saved and the TD can focus on the remaining boards. When the last game in the
   round gets a result, FreePair automatically switches the filter to **All
   Games** so the completed round stays visible. Switch to **Games with
   Results** to review or correct recorded games before the round is complete,
   or **All Games** to see both. Use **Filter by name or board** beside it to
   narrow the visible list as you type. Text searches either player's name or
   title; numeric terms search **board numbers only**, never ratings. The **X
   inside the textbox** clears the filter. Ratings remain visible but are not searched.
   The filter stays through result updates and clears when you choose a new
   section or round. Player titles appear before names, with ratings underneath
   (**Unrated** when no positive rating is available). On desktop, the page header
   and navigation stay fixed while the board list scrolls. On phones, the compact
   header leaves more room for boards, QR links move to one responsive row at
   the bottom of the page without the organizer or FreePair logos, the whole page
   scrolls normally, and each card centers the board label above White, the result
   button or score, and Black. Team boards use labels such as **1.2** to show the
   match and board. Recorded forfeit scores and labels are red. Press **Tap to enter
   result** between White and Black for an unrecorded game. Touching player names
   or the surrounding row does not open entry, so TDs can scroll safely. Recorded
   scores appear in large type in the center.
5. Pick one result button. **White win (1-0)** and **Black win (0-1)** sit
   side by side, **Draw (1/2-1/2)** sits below them, and tapping any of the
   three regular results goes straight to **Confirm result**. For forfeits, tap
   **Game is forfeited?** under Draw to reveal **White won by forfeit**, **Black
   won by forfeit**, and **Double forfeit**, then tap the right one.
   If a TD entered a result too early, tap the recorded score, re-enter the TD
   PIN, and choose **Game still in play**. Confirming it clears the score back to
   not recorded so the game can be entered later.
6. Check the confirmation. On phones it is centered top to bottom: White,
   the score and outcome, Black, then **Confirm**, with **Back/edit** and
   **Cancel** underneath. Forfeit scores are red so they stand apart from
   played results. You do not re-enter the PIN for each result while the tablet
   is unlocked.
7. Tap **Confirm** to send the result. Server and network errors stay in the
   confirmation dialog. On success, the dialog closes, the same section and
   round list returns at the same scroll position, and the board shows a green check.
8. Before leaving the tablet or showing the public board, select **Scoreboard**
   in the header. FreePair waits for the server to confirm that this tablet's
   credential is revoked, then clears it from browser memory and returns to the
   public site. Other unlocked tablets are unaffected. If locking fails, the
   tablet stays in entry mode and an error asks you to retry or stop result entry
   on the TD computer before leaving the tablet. The mode selector is disabled
   while locking or saving a result. Browser Back, refresh, and closing the page
   discard its in-memory credential and attempt to revoke it; unlike the header
   selector, they cannot guarantee delivery during a network failure.
   Returning requires a new PIN unlock. Credentials expire after eight hours
   at the latest; there is no automatic inactivity lock. Never leave an unlocked
   tablet unsupervised.

The desktop **Pairings** grid updates when a result is entered, but the phone
receives success only after FreePair saves the event file. If saving fails,
changes can remain visible on the TD laptop without being saved; the error
asks for TD attention rather than another submission. The TD should
resolve the save error and save the event. A lost network acknowledgement is
also a reason to check with the TD before retrying.

**Correcting a recorded result:** tap the recorded score, re-enter the private
TD PIN, and press **Unlock correction**. Only then can you choose and confirm
its replacement. A fresh PIN is required each time you open a correction, even
on an already-unlocked tablet. This authorization is single-use, expires after
five minutes, and applies only to that board's current result. Cancel closes the
correction; reopening it asks for the PIN again. Wrong PINs are rate-limited.

An **unrecorded game in any paired round** can be submitted without another PIN
while the tablet is unlocked. Quads and round-robin sections often pair their
whole schedule in advance; later paired rounds do not lock earlier games.
Ordinary entry never overwrites a recorded score. If the result, opponents,
colours, or pairing change while a correction is open, refresh and authorize
it again rather than overwriting somebody else's newer entry. Saved corrections
update the desktop grid and standings through the normal TD scoring path.
Byes and team/bughouse results still require the desktop; forfeits remain allowed.

This page is for trusted LAN use, not remote publishing. It is plain HTTP, so
it is not encrypted: use a trusted private venue network, not public Wi-Fi or a
public tunnel. Anyone with the private TD PIN can enter any eligible board as
**TD**; no typed name or ID grants player identity. Team/bughouse games and byes
still require the desktop. This does not implement remote NA Chess
Hub player login; that needs verified identities and event registrations on the
Hub. Stop result entry during breaks or after the round if you do not want more
submissions. FreePair does not change router, NAT, firewall, UPnP, or
tunnel settings. If phones cannot connect, check that Windows allowed FreePair
through the private-network firewall, that every device is on the same SSID,
that guest/client isolation is off, and that the laptop stays awake. Try the
other listed addresses when the laptop has both Wi-Fi and Ethernet or a dock.

### Sharing the Live Score Board on NA Chess Hub

#### Hosted TD result entry

**This is a new TD-only integration.** Use a disposable test event for the first
connection with your NACH deployment. Player-account result entry is not enabled.
LAN sharing remains independent. NACH public publishing and hosted results
share one event-scoped ownership session, even when results entry is disabled.
Only one FreePair instance can share an event with NACH at a time.
To use a staging or other NACH deployment for a disposable event, set
**Settings → NA Chess Hub → NA Chess Hub URL** to its HTTPS origin
(for example, `https://stage.nachesshub.com`). Only `nachesshub.com` and
its subdomains are accepted; a different domain is rejected without saving
or uploading. The app-wide URL applies to every open event, including
publishing, scoreboard sharing, hosted TD results entry and public links.
Changing it while sharing stops the existing session on the old host;
start sharing again on the new host. Use only a service you trust with the
event upload passcode and result-entry credentials; paths, queries,
URL-embedded credentials and HTTP URLs are not accepted.
Account sign-in, membership verification and **My Events** follow the
selected official bare or `www` host. Staging and other subdomains are
publishing-only: account sign-in stays on official `www`, and FreePair
never sends its account token to a configurable subdomain. Use a staging
event passcode for staging files and publishing.

Save the event locally and open **Share → Scoreboard Sharing → Share Scoreboard
on NAChessHub**. **Enable Results Entering** is checked by default; uncheck it
before **Start Sharing** if you want a read-only scoreboard. The checkbox alone
does not connect while sharing is stopped, but it does prepare the NACH TD PIN
immediately so you can reveal, copy or change it before the public board goes
live. If the event's NACH ID or upload passcode is missing, Start prompts for
both; otherwise it uses the saved credentials directly. Start Sharing acquires
ownership, publishes the selected event's current board, and enables results
entry if requested. The toolbar's **Share** label turns bold and green, with a
📡 indicator after it, only while the board has been published and its NACH
connection is healthy; it returns to its normal appearance when sharing stops
or FreePair is reconnecting. If a fatal
error stops sharing, the dialog shows **Start Sharing** again after the run
finishes releasing; while FreePair is automatically retrying, **Stop** remains
available and the warning explains what is happening. A genuinely new accepted
run initializes fresh hosted sharing state once; retrying that same active Start
does not reset it again.
**No account login, installation approval page or extra confirmation is required.**
If public sharing is already running, the checkbox turns hosted entry on/off
without stopping that scoreboard or affecting LAN sharing. If private setup
fails, the public scoreboard can remain available and the failure is shown.
While NACH is reconnecting, an amber message explains whether FreePair is
retrying the connection, waiting for the previous sharing lease, or rebuilding
the page from the saved event. Leave sharing on; the message clears after the
scoreboard is republished. The same warning appears in the event's message
banner and remains in **Messages** session history after recovery. Any result
not yet saved in FreePair may need to be entered again.
**Enable Results Entering** is checked by default for a new event. Its
checkbox forms the heading of the NACH PIN group; uncheck it to share the
scoreboard without results entry. An explicit off choice is remembered for the
event in the current FreePair session. For a saved event with a NACH Event ID,
the numbered PIN-and-tag table is available before the first share, so you can
label the initial PIN or add more before the scoreboard goes live. Editing a
tag or PIN saves tagged assignments locally; NACH verifies tagged-PIN support
when sharing starts. If an older NACH server does not support tagged PINs, an
event with edited tagged assignments cannot start hosted entry on that server;
FreePair does not silently combine distinct PINs into a shared credential.
If you leave the initial table untouched, an older server uses the legacy
single-PIN row after the first connection. When NACH supports tagged PINs,
active PIN assignments remain in the table before, during and after sharing.
You can add, rename or delete assignments while the scoreboard and pairing
are ongoing; editing is briefly unavailable during the start and stop transitions.
Each assignment keeps its PIN, buttons, tag and actions on one
line at normal window widths; controls wrap if the window is very narrow.
The first newly assigned PIN is tagged **Venue iPad** (existing saved tags
are preserved). **Add PIN**, above the table, opens a dialog requiring
a unique tag and a PIN: type two letters followed by four digits or choose
**Generate PIN**, then select **Add PIN** in the dialog. The **PIN** column
has an eye icon to reveal/hide the secret and a **Copy** action. **Set PIN**
and **Generate** appear only for a PIN unavailable after reopening the event:
**Set PIN** re-enters its original value; **Generate** revokes that identity
and adds a new assignment with the same tag. Neither changes an active PIN.
The PIN and tag are display-only labels, not editable fields. **Change PIN**
replaces an available PIN with a new assignment under the same tag, revoking
the old PIN; use it to rotate a PIN before, during or after sharing. The **Tag**
column shows the assignment beside **Edit tag** (hover for the full tag if it
is long); the **Action** column offers **Delete**, which revokes the PIN after
confirmation. Up to 16 PINs can be active. Deleting the last PIN leaves entry
locked until another is added. An active PIN cannot be edited; delete it and
add a new one. Tag comparison ignores capitalization and surrounding spaces;
secrets must be distinct and different from the local-network PIN. A tag
labels a shared PIN assignment, **not proof of which person or device entered
a result**. Editing the tag changes only future **Results Who** values; it does
not rotate NACH PINs or sign out unlocked browsers. Previously saved results
retain their original tag even after a tag edit or revocation.

A PIN edit waits for any result already being saved; that saved result stands.
FreePair then blocks new local application under the old PIN configuration,
saves nonsecret PIN IDs and tags in the event file, and sends the complete active
PIN set to NACH. If the save fails, the edit can be retried and local intake
stays blocked. Remote revocation remains **pending** until NACH acknowledges it;
do not rely on remote revocation before that acknowledgement. Changes can require
**all** unlocked browsers to unlock again. Saved results and their receipts
remain intact. Secrets stay in memory, not in the event file. After reopening
an event, use **Set PIN** on each unavailable row to re-enter its original PIN
before enabling hosted results. **Generate** deliberately replaces an
unavailable assignment with a new PIN identity; FreePair does not silently
replace missing secrets.
An older NACH server without tagged-PIN support continues to use the legacy
single **Set PIN** / **Generate** row for events that have never used tagged
PINs. An event already using tagged PINs does not downgrade to single-PIN mode.
When NACH first adds tagged-PIN support to a previously saved single-PIN event,
**Set PIN** or **Generate** in the legacy row before starting if FreePair has
been restarted; it will not silently replace the old credential during migration.

In legacy mode, the hosted PIN row starts with a generated two-letter/four-digit
PIN. **Set PIN** chooses one in that format, and **Generate** replaces it. It
must differ from the local-network PIN. Changing it revokes existing hosted TD
unlocks; browsers must enter the new PIN. These controls remain available while
sharing is running, except during start and stop transitions. Secrets stay in
process memory.

Fresh web imports can enable hosted entry after saving, without closing and
reopening the event. For older events still open in memory, missing section IDs
are assigned when the first hosted journal is created and saved;
public-only sharing leaves those missing in-memory IDs untouched. Existing
journal identities are never reset. Blank or duplicate section IDs are ambiguous
and block hosted entry rather than silently changing identities.

The NACH server must support the matching **single-active-sharing-session**
protocol and **two-letter/four-digit PIN**. FreePair does not fall back to
unfenced passcode-only publishing or four-digit PINs for an older server.
Hosted capabilities must advertise **SharingSession** authentication and
**sharing-session-v1**, together with the existing scoring features. Player
account readiness is separate: `playerEntryReady: false` does not prevent TD-PIN
entry. If the capability check fails, the message names the unmet requirement;
an older FP build that still expects EventPasscode needs updating, not an event reset.

If NACH says **Another FreePair instance is sharing this event. Stop it first.**,
stop on that instance and wait for its
confirmed release before starting here. Two running copies on the same computer
still count as two instances. There is no takeover button or account-login step.
Ownership renews every ten seconds with a thirty-second lease. During a NACH
deployment, IIS reset, reboot, or other temporary outage, FreePair retries
connection and scoreboard publication automatically while sharing remains on.
If one ownership heartbeat fails temporarily, FreePair shows a retrying status
near the scoreboard sharing controls and an informational message at the bottom
right, not an error or warning banner. The status clears when the connection
recovers; a failure that actually stops sharing is still reported as an error.
It retries transient failures and a busy event with the same proposed run ID;
when NACH retires the run or replaces its session identity, FreePair establishes
the appropriate fresh generation and rebuilds
the hosted page and scoreboard from the event saved in FreePair. Results already
saved locally return on the rebuilt board. A result that existed only on NACH
may need to be entered again. Invalid event credentials and other protocol
errors are reported instead of retried as if they were an outage.

Do not click Stop just because NACH is temporarily unavailable. Stop cancels
automatic recovery; an intentional new share after Stop is a separate run.
If a temporary outage lasts past the sharing lease, FreePair keeps trying to
reconnect with the saved run ID. If NACH has retired that run, FreePair creates
a replacement and rebuilds the board from the saved event. There is no
30-minute cutoff: leave sharing on if you want it to resume when NACH
recovers, or click **Stop** to cancel further attempts.

On Windows, FreePair prevents automatic system sleep while NACH sharing is active;
the display may still turn off. This uses battery and does not override an explicit
Sleep command or lid-close power setting. On other platforms, system sleep is not
inhibited.

Within the active sharing run, FreePair verifies the private protocol,
sets up its writer, sends the already prepared PIN and publishes a fresh private
snapshot before reporting that TD entry is running. The **eye icon** in the NACH
card shows its own generated PIN, different from the local-network code. Open
the NACH results page and enter the NACH PIN. The upload passcode authorizes
management of this event, not another event or a named person's identity, and is
never sent to the browser's entry page.

On a compatible NACH server, a **Bughouse Pairing Section** using Double Swiss
can accept TD-PIN results for each of its two games independently. The paired
physical rounds keep their FreePair labels: **Round 1 · Game 1 of 2** and
**Round 2 · Game 2 of 2**. A not-yet-paired return game is not offered for entry,
and byes still require the desktop. Other Bughouse section types remain
ineligible. If NACH lacks the required bughouse and double-game capabilities,
FreePair leaves Bughouse Pairing entry disabled and warns in the hosted-entry
status; ordinary sections continue to work. The NACH results page must also
support these capabilities before the new grouping appears to viewers.

While hosted entry runs, FreePair refreshes the private snapshot well before it
expires so players can keep using the NACH results page. A temporary NACH outage
can still interrupt entry; keep sharing on so FreePair can retry automatically.

Keep the upload passcode private. If NACH rejects changed or revoked credentials,
correct the event ID/passcode and reconnect; a new connection must acquire
ownership before publishing or accepting new results. Local scores, receipts and
audit history are not erased to reconnect. Ordinary automatic sharing-token
renewal does not change the PIN. Within a run, uncertain submissions are handled
by the existing result acknowledgement/reconciliation flow, never blind replay.

When hosted entry stops normally, FreePair tells NACH that result entry is
disabled before releasing its writer, so the NACH page can show a stopped message
instead of accepting more TD submissions. A NACH server implementing the
result-entry error contract distinguishes inactive or expired sharing, disabled
entry, a TD session that needs reauthentication, an incorrect PIN, and PIN-attempt
cooldown; only an explicit incorrect-PIN message means the submitted PIN was
wrong. If re-enabling reports that NACH recovery data is missing a delivery ID,
FreePair blocks restart rather than guessing which saved result to acknowledge;
keep public sharing on and ask NACH to correct its reconciliation response. Do
not delete the local results journal. Stopping and reconnecting hosted entry for
the same event keeps the same NACH PIN unless you click **Set PIN** or **Generate**. The saved
writer and result history are resumed separately from that secret. The LAN PIN
and its unlocked browsers remain unchanged.
Do not use a second FreePair process or delete saved state to take over a writer.

FreePair contacts NACH over outbound HTTPS; no port forwarding or public tunnel
is needed. Hosted submissions stay pending until FreePair saves the official
score and acknowledgement receipt in the same `.sjson` file. The Pairings grid
shows **NA Chess Hub / TD**, including after reopening the saved event. Local TD
or tablet edits that win a race make an old hosted proposal conflict rather than
overwrite a newer result. A TD can correct a recorded hosted result, including
choosing **Game still in play** to clear it back to Unplayed; FreePair saves that
correction before acknowledging it, and the board becomes available for result entry again.

The event file contains a versioned **FreePair hosted results** block with durable
participant/round/game IDs, revisions, audit and applied-submission receipts.
It also records writer identity and pending configuration, snapshot and stop
operations, so interrupted requests do not silently reset recovery state.
There is **no SQLite database**. The block contains no PIN, bearer token or commit
permit. Receipt capacity is bounded; FreePair blocks new hosted intake instead
of deleting replay-protection records. Undo preserves receipt history and advances
result revisions. A different computer/profile or file path alone no longer
blocks sharing. **FreePair publishes the selected file's current contents**;
it does not compare alternate files to decide which is newest or merge offline
edits. Choose the correct event file before starting. A new sharing run does not
delete local scores or receipts, and you should not remove the journal manually.

Within an active run, a lost acknowledgement can be settled from the original
saved outcome without applying the score twice. An unresolved permit without a
matching saved receipt or a save that still fails after a brief retry stops
intake and surfaces a message. Brief Windows file-access interruptions (for
example, while OneDrive synchronizes the event file) are retried automatically;
FreePair does not acknowledge a hosted result until its score and receipt are
saved together. If the warning persists, check the board on the TD computer
before resubmitting a result, and check that the event file is writable.
FreePair never obtains a fresh permit merely to replay uncertain work. If NACH
Force Reset discards pending hosted state, an already-saved local score still
remains saved. Check the official score before submitting again; an interrupted
browser response is not proof that a result failed.
NACH communication is not a reason to hold FreePair open: if a remote result
does not arrive or its acknowledgement is interrupted, check the score in the
Pairings grid and enter/correct it on the TD computer as needed. Do not assume
an unconfirmed browser submission was recorded. Already-saved local results
remain intact.
Local scoring can continue while a snapshot acknowledgement is pending; its
older acknowledgement cannot rewind a newer local score or revision.

Sharing-session and recovery response fields are checked strictly. A `schema_error`
means FreePair could not accept the received response; share the safe field/code
with the developers rather than retrying score submission blindly. Older
FreePair builds incorrectly required a player-identity mapping for TD-PIN
deliveries (`deliveries.submission.identityMappingRevision`). Update FreePair
and reconnect the same event file before submitting again; that field is not
needed for TD entry. Check the existing submission's status after reconnecting
rather than assuming it must be sent twice. A hosted test against your deployment is still required
before relying on this path for a real tournament. If NACH still reports an
approval-related error or an unavailable sharing-session endpoint, its deployed
server needs the matching update; update/reconnect,
not follow the retired approval workflow.

**NACH diagnostics.** FreePair writes local-only JSONL diagnostics while NACH
sharing or hosted result entry is active. On Windows, find them in
`%APPDATA%\FreePair\Diagnostics`; the newest 14 diagnostic files are retained.
They record UTC times, safe protocol error codes/statuses, configuration and
PIN revisions, and SHA-256 hashes of event/opaque identifiers. They do not
contain the event ID, PIN, upload passcode, access token, commit permit, player
information or submitted scores, and FreePair does not upload them. For support,
share the relevant file rather than credentials. NACH support can correlate its
server-side entries using the lowercase SHA-256 of the trimmed event ID encoded
as UTF-8; FreePair uses the same hash for each event in its log.

**Share Scoreboard on NA Chess Hub** puts the board on a public web page —
one anybody can open from anywhere without being on the venue Wi-Fi.

It needs an **NACH Event ID and Passcode**. If either is missing, clicking
**Start Sharing** prompts for both, with any existing value prefilled and the
passcode masked. Cancelling does not start sharing. Those credentials prove to
the hub that you may publish this event.

Press **Start Sharing** in the NACH card. FreePair acquires ownership before
sending the first board, then keeps sending it as you pair and score.
NACH player standings include **Standings @** (each player's distinct row
number, even when places tie), Place, Title, Player, Rating, Score and a
result column for each paired round (`R1`, `R2`, etc.), even when the local
Live Score Board's optional **Round results** columns are off. Round codes
match the **Standings** tab, including byes and pending games; corrected or
cleared results are sent with the next scoreboard update.
For a Double Swiss or Bughouse Pairing encounter, the public pairing rotation
shows each physical game that has actually been paired, in round order: for
example, **Round 5 · Game 1 of 2** followed by **Round 6 · Game 2 of 2**.
Each keeps its own boards, colors, byes and pages. NA Chess Hub receives the
shared encounter number and game number on every pairing page, so it can group
the two games and show their combined score without replacing either game's
individual result. Return games can be later than the next round. If only the
first game is paired, the second is not shown; removing the return game removes
its screens on the next update. The local Live Score Board still shows the
current round.
Uncheck **Enable Results Entering** to share only the read-only scoreboard;
no hosted result-entry setup is needed, including for newly formed quads.
Once the first copy has landed you get the public link and a QR code for it,
and **Open in my browser** to check it looks right. Connecting and publishing
the first scoreboard is shown as information, not a warning; connection retries
and recovery still show warnings. While the first connection is retrying,
**Stop** remains available to cancel the attempt. It is temporarily unavailable
while hosted result-entry setup is still finishing.

**NA Chess Hub requires internet access.** The local-network sharing
implementation remains in FreePair but its controls are hidden in the Share
window. Public viewers can use the hosted link without connecting to the
venue Wi-Fi.

**Why the page says when it was last updated.** A board that has stopped
updating but still looks perfectly normal is the worst thing this
feature could do: it will seat twenty players at the wrong tables and
nobody will question it, because boards do not usually lie. So FreePair
keeps telling the hub it is still there, even when nothing has changed,
and the hub marks the page as no longer live within a few minutes of
FreePair going quiet — you closing the laptop, the internet dropping, or
the event simply being over. The page says so in words rather than
carrying on.

That is also why the window shows you a timestamp rather than a green
light. "Last sent at 14:52" is something you can check against your
watch.

**Going quiet does not take the board down.** This is worth knowing
before it happens to you. If FreePair stops sending — a closed lid over
a lunch break, a venue Wi-Fi drop between rounds — the hub adds a "not
updating, last updated …" notice after about five minutes, and **keeps
showing the pairings**. They stay readable for about six hours after the
last update. So a break does not clear the screen in the playing hall;
it only stamps what is on it as possibly out of date, which is exactly
what a player standing in front of it needs to know.

**Turning it off.** **Stop** in the NACH card stops accepting new hosted results
and makes a short, best-effort request to release ownership. NACH timeouts,
cancelled acknowledgements and remote reconciliation do not prevent closing
the event or application. FreePair still finishes any local file write already
in progress; a local disk-save failure is reported separately.

If release is not confirmed, sharing stops locally and lease renewal stops.
NACH may keep the old owner until its **30-second lease** expires, so another
instance may need to wait briefly before starting. FreePair does not falsely
report a pending result as recorded or a failed remote release as confirmed.
On confirmed release NACH retains the board marked offline with its original
last-update time. Closing the Share window alone does not stop sharing.

**Force Reset on NACH is different from Stop.** An authorized organizer/delegate
can clear hosted state, including its current sharing owner and pending/history
data. This does not change event details, sections, registrations, payments, the
upload passcode or scores already saved in FreePair. The old run becomes invalid;
choose **Start Sharing** explicitly to start a new run when the event is free.
FP does not invoke Force Reset automatically. No legacy-adoption or expanded
recovery workflow is required for a new run.

**If it will not send.** Three messages are worth knowing:

- *Rejected the event passcode* — this is the event's **upload
  passcode** from its page on the hub, not your account password. Fix it
  under Event Setup.
- *No event with this ID* — check the Event ID under Event Setup.
- *Too large for NA Chess Hub to accept* — showing fewer sections, or
  fewer rows per screen, in **Live Score Board settings** brings it down.
- *Not accepting the Live Score Board at this address* — nothing you have
  done, and nothing you can fix. NA Chess Hub is refusing the board, and
  the feature may not be live on their site yet. Sharing on the local
  network, above, is unaffected and is the thing to use meanwhile.
- *The live board was removed on NA Chess Hub* — somebody with access to
  the event pressed **Delete Live Board** on its page there. That might
  have been you, or another director. FreePair stops rather than putting
  it straight back; press **Start Sharing** in the NACH card again if it
  was not meant.

FreePair stops trying after any of those, because none of them fix
themselves and retrying a wrong passcode every few seconds all day is
not a polite thing to do to somebody else's server. A dropped network,
by contrast, can be retried while ownership remains valid. Once the ownership
lease expires, start a new sharing session instead of reviving the old one.

**What is on the page.** Exactly what the projector shows: names,
ratings, boards, results, standings. The same information that is pinned
to the wall. Nothing from the roster that is not — no email addresses,
no phone numbers — and never your passcode.

### QR codes for the live board

FreePair provides QR codes for available event links and shared boards,
so nobody has to read a web address aloud across a room.

**In the app.** Choose **View → QR Codes** to open the **QR Codes** tab in
**Share**, or open **Share** and select that tab. The tab lists every QR
code FreePair can currently offer: event pairings/files, scoreboard links,
and the venue Wi-Fi QR if you added one.
Web cards use the titles **Pairing and Results - NAChessHub**,
**Scoreboard - NAChessHub** and **Scoreboard - Local Network**. Under each title
is the link with a copy icon, followed by **Open in browser**. Long links
shorten to fit; hover for the full URL or copy it.
Clicking a QR opens a larger preview with the same title/link/copy controls.
The tab fits the window width without horizontal scrolling; long lists remain
scrollable by wheel or touch. **Add Venue Wi-Fi QR** asks for the network name
and optional password, then disappears while a venue Wi-Fi QR is already in the
tab. **Show Password** is off by default, and while it is off the Wi-Fi QR
includes only the network name. Tick **Save for future events** to remember
it in this user's app settings. The Wi-Fi row has **Remove**, which removes
it from the tab and clears any saved venue Wi-Fi settings. **Print QR
Codes** opens the same one-page QR sheet dialog as **Print → Print QR Codes**.
There is no unavailable-scoreboard row: with an NA Chess Hub Event ID, the
public scoreboard QR is shown even before sharing starts; the page may have
no content until published. To start sharing, use **Share → Scoreboard Sharing**.
If the event has no NA Chess Hub Event ID and Passcode, the pairings/event-files
QR shows a not-available action that switches to **Share → Pairing sharing**,
where you can enter the Event ID and passcode.
Click a QR code to open a large centered preview that takes most of the
window, so someone can scan it from a phone without leaning over the
director's keyboard.

**Open in browser.** The enlarged code has a button that opens the same
address on this computer. Useful for checking the board looks right
before the round starts, or for putting it on a projector — not everyone
who wants the board has a phone in their hand.

**On every printed sheet.** Pairings, standings, wall charts, prize
lists — all of them carry the **Score Board** codes in the header, beside
the event QR. Tape a pairing sheet to the wall and a player can scan it
and watch the rest of the round from their phone.

**There are two codes because they fail in opposite situations**, and a
player has no way of knowing which situation they are in:

- **"On Wi-Fi - …" / "Ethernet - …"** — served from your laptop through
  that adapter. The only one that works when the venue has no internet at
  all. Useless to somebody on mobile data or the wrong network.
- **"anywhere"** — the NA Chess Hub page. The only one that works when
  the venue Wi-Fi refuses to let devices see each other, which most hotel
  and school networks do.

Share both when you can, and let people scan whichever works. If you are
only sharing one, only that code appears.

**The printed codes are a snapshot.** The laptop's address stops working
once you leave the venue or join a different network — by which time the
sheet is last round's pairings anyway.

### Tidying up the name order

After **Verify IDs**, FreePair may offer to rewrite names as **"Last,
First"**. It only offers this for players whose ID verified — a name on
its own cannot say which word is the surname, but the record behind a
confirmed ID can.

`Gledura Benjamin` becomes `Gledura, Benjamin`. That is the form US Chess
and FIDE publish, the form SwissSys stores, and the form reports and the
wall chart sort by, so a roster typed the other way round sorts oddly
next to players entered conventionally.

**Only the order changes.** If the database spells a name differently
from you — `Illya` where you wrote `Illia` — your spelling is kept.
Reordering is a small, reversible tidy-up; replacing what you typed with
a foreign transliteration is a much larger decision, and not one FreePair
makes for you.

The prompt says how many players would change and shows the first few, so
you can decline if the order is deliberate. Nothing happens unless you
say yes.

### The event QR codes

When the event has an NA Chess Hub event ID, pairings, standings and wall chart
reports print a **Pairing** QR on one side of the logos and a **Scoreboard** QR
on the other. The pairing code is marked **Pairings** in its center and opens
the event's files page on a phone, so a player can check where they are sitting
without pushing to the front of the crowd around the wall chart. It needs no
sign-in.

An event ID alone is enough to print both codes,
whether or not the event files or scoreboard have been published yet.
Both use the event's selected NACH service and print at the same size, on
opposite sides of the organizer and FreePair logos so players can scan them
separately. A page may not be available until it is published or sharing
starts. Shared local-network scoreboards add their own QR beside the public
scoreboard; a shared public scoreboard does not add a duplicate. Events
without a NACH event ID get no public event QR.

Roster, prizes, byes and the crosstable do not carry the event QR. Those are
your documents rather than the ones players crowd around.

**View → Popup Windows** shows Roster, Byes & Withdrawals, Pairings, Standings,
Wall Charts and Prizes without QR codes; those remain available on printed reports.

---

## Saving your work

### FreePair saves as you go

FreePair automatically writes changes to your event file, and the **Save
event** dialog tells you where that file is. A cancelled or failed save can
leave changes only in memory: heed the save status or error, and make sure
the event is saved before closing it.

Routine autosaves show **Saving...** in the event card's **Last saved** line,
without opening a banner or moving the workspace. The timestamp updates
when the save completes. The folder icon beside the file name opens the
containing folder, and the copy icon copies the full `.sjson` path when you
need to paste it into another tool. Pending or cancelled saves and save
errors still show notices that need your attention.

The dialog is split into three tabs, because a save and a backup are
different things and mixing them in one list is what made TDs unsure
which file they were still working in:

- **Save** — where the event file is, and **Rename (Save As)…** if you
  want the event to carry on in a different file. Renaming leaves the old
  file exactly as it is; from then on every change goes to the new one.

  **The name is filled in for you, numbered.** Renaming
  `MCC - 2026-09` offers `MCC - 2026-09 - 001`, then `- 002`, then
  `- 003`, so keeping a numbered series through the day is Save As and
  Enter — no typing unless you want to. Anything you add of your own is
  kept and numbered from there: `MCC - 2026-09 - Mark - 001`,
  `- 002`, and so on.

  The number comes from what is **already in the folder**, not from the
  file you have open, so reopening an earlier snapshot and saving from it
  still continues the series instead of offering a name that exists.
  FreePair only treats a **three-digit** ending as a number, so an event
  named for a year — `MCC - 2026` — becomes `MCC - 2026 - 001` rather
  than `MCC - 2027`.
- **Backup** — write a frozen snapshot, either to a folder on this
  computer or to NA Chess Hub. A backup never becomes the file you are
  working in.
- **Earlier Versions** — open one of the checkpoints FreePair takes
  automatically.

Every backup confirms what it did with **two links**: the backup it just
wrote, and the file you are *still working in*. Click either one and
FreePair shows it in its folder, or — for a cloud backup — opens the
event's file list on NA Chess Hub. Two links rather than one because the
question a backup raises is "which file am I in now?", and naming only
the backup answers half of it.

The backup link carries the caveat that matters: the snapshot is frozen
at the moment you took it and will not follow later changes.

Two things to know about the NA Chess Hub link: the copy there is a
backup, not a publish — it does not show pairings to spectators — and you
have to be **signed in as the event organizer or a TD for that event** to
see the file at all.

### Earlier versions and undo

Before each significant change — pairing or deleting a round, importing
players, deleting a section — FreePair quietly saves a checkpoint. You
can open one to compare against your current event, or go back to it.

**↶ Undo** and **↷ Redo** cover ordinary editing within a session.

### The decision log

**Pairing → 📓 Decision Log** keeps a record of the
discretionary calls you make, with the reason you gave. It covers:

- Everything you change in the **pairing preview** — swapping colours,
  swapping boards, moving a player between seats, moving the full-point
  bye, turning a pairing into byes. A swap you made by overriding the
  rematch warning is recorded as exactly that.
- A **withdrawal** or a **reinstatement**.
- A **result changed after one had already been entered**.
- **Byes** granted, removed or changed.
- **Moving players** to another section.
- **Deleting** a round, a section's rounds, or a section.
- **Renumbering** starting boards.

When recording is enabled and you make one of these calls, FreePair asks
why. **You can always skip.** A prompt you cannot dismiss only ever gets
nonsense typed into it, which is worse than a blank, and a reason can be
added later: any entry without one shows *"No reason given — click to add
one"*, and clicking it opens the box.

For the pairing preview, the note you type into the **TD manual
override** box *is* the reason — it is not asked twice. If you skipped
that note, or changed something that does not raise it, you are asked
once when you accept the round, covering everything still unexplained.
If you **cancel** the preview, nothing is recorded, because the round
never existed.

Ordinary work is deliberately not recorded. Entering a result for the
first time, editing a phone number, checking a player in — none of that
appears. A log of everything is a log nobody reads.

The log is **saved inside your event file**, so it survives closing the
event, a restart, or a crash — which is exactly when you would want it.

**Entries go away with the thing they describe.** Undo removes an entry
along with the change it undid, and deleting a round removes the
decisions you made about that round — the entry recording the deletion
says how many went with it. The log always tells you what your event
actually contains, and never claims something that is no longer there. A
log that is confidently wrong is worse at a hearing than no log at all.

**Copy log** puts the whole thing on the clipboard, and **Save as PDF…**
writes it beside your event file — the version to attach to an appeal,
send to a rating official, or keep with your own records. The PDF names
every decision, its time and place, and either the reason you gave or
"No reason given", so a reader can tell a decision you chose not to
explain from one the printout left out.

#### Turning the log on or off

It is off by default, including for event files without a saved choice.
To start recording, tick **Record my decisions, and ask why** in **Event
Details → Options**. Once enabled, **Decision Log** appears in **Pairing**
and FreePair asks why when you make a discretionary change.
To stop, untick that option or tick **Stop recording decisions for this
event** on a "why?" prompt.

Turning it off stops **every** "why?" prompt, including the one for a
hand-edited pairing, and removes **Decision Log** from **Pairing**.
Hand-edited boards are still marked as a TD override in "Why this
pairing?", just without a note of your own.

It **does not delete anything already recorded**: turn it back on in
Event Details and your earlier decisions are still there.

The setting belongs to the event, not to FreePair, so an explicit opt-in
travels with the file when another TD opens it.

---

## Compatibility with SwissSys

### Why the file is called `.sjson`

Your whole event lives in one file whose name ends `.sjson`, and the name
is literal. It is **JSON** — a plain-text data format used across the
software industry — describing a **Swiss**-system tournament. Swiss
JSON. The "S" is the pairing system the file describes, not the name of
any program.

That matters mainly because it tells you what you are holding. An
`.sjson` file is data, not a document belonging to one piece of software.
You can open one in a text editor and read it: the sections, the players,
the rounds and the results are all in there as readable text. On the day
something goes wrong at an event, being able to look inside the file and
see what it actually says is worth a great deal.

### Opening events made in SwissSys

**FreePair opens events created in SwissSys.** Browse to the file with
**📂 Open → Open Locally Saved Event**, and it opens
like any other event: players, sections, pairings, results and
standings.

**Anything FreePair does not manage is kept, not discarded.** When you
save, FreePair rewrites only the parts of the file it understands and
leaves everything else exactly as it found it. Settings written by
another program survive a trip through FreePair even though FreePair
never shows them to you.

### Taking an event back the other way

**SwissSys opens events FreePair has saved.** Your players, sections,
pairings, results and standings are all recorded in the ordinary way, so
the event carries on there as you would expect and pairing is unaffected.

FreePair saves player records in pair-number order for SwissSys without
changing the numbers or results. If a copy saved by SwissSys already has
incorrect opponents, go back to the intact FreePair file and save it again
before opening it in SwissSys. Saving the damaged copy does not repair it.

**What does not travel is the part FreePair added.** A few things have no
standard place in the format — your decision log, accelerated-pairing
settings, display preferences and similar — so FreePair records them
under entries of its own. Another program ignores entries it does not
recognise. Nothing is corrupted and nothing is lost from your file; those
features are simply not available while the event is open elsewhere, and
anything that depends on them is not there to see.

The practical version: the event moves in both directions, and what you
give up going out of FreePair is FreePair's own conveniences, not your
tournament.

### A note on names

SwissSys is a separate commercial product, and FreePair is not affiliated
with it, endorsed by it, or derived from it. FreePair reads and writes
the same file format so that directors are not locked into one program by
their own event data. Product names are mentioned here only to describe
that compatibility.

---

## NA Chess Hub

### The NA Chess Hub badge on the event card

**An event linked to NA Chess Hub shows a logo on its card**, at the
top-right of the panel on the left. It is the quickest answer to "is this
the same event as the one on the site?" — a question that otherwise means
opening the Event Configuration page and reading a long identifier back
and forth.

**If the organising club has uploaded its own logo to NA Chess Hub, that
is what you see**; otherwise the NA Chess Hub logo. The club's badge is by
far the more useful of the two on a laptop that runs one organiser's
events all season, because the site logo is identical on every event — it
tells you the event is linked and nothing more.

FreePair keeps the club image at the resolution supplied by the site and
uses high-quality scaling for both logos in the compact badge, preserving
their proportions and transparency. Fine lettering can still be hard to
read at this size; enlarging a raster logo cannot add missing detail.

The club logo is fetched in the background the first time you open the
event and then kept on your machine for a month, so it costs nothing on
later launches and an event opens just as fast offline. **Click the logo**
to refresh it from NA Chess Hub, even if the cached copy is still fresh, and
to open that event's roster page in your browser without waiting for the
refresh. If the site is unreachable, the previous cached image remains. If
the organizer has removed their logo, the card shows the NA Chess Hub logo.
The roster page lists who has registered and their registered ratings.
That is the page worth reaching, rather than the event-details page — it
is where the numbers behind the red **!** actually live, so when FreePair
says a rating disagrees with the site you land on the disagreement itself.
The logo and roster link use this event's selected NACH site (initially from
Settings), including test sites such as PPE; they do not switch back to
production.

The badge appears as soon as the event has an **NACH Event ID**, whether
it came from opening the event off NA Chess Hub or from pasting the id in
yourself. It does not wait for a passcode: the id is what makes it the
same event; the passcode only decides whether FreePair may sync with it.

Clicking the logo does not select the Event Configuration page behind the
browser; the logo refresh runs in the background.

### Signing in to NA Chess Hub

**⚙ Settings → NA Chess Hub → NA Chess Hub sign-in.** Signing in once lets you
reach every event your NA Chess Hub account runs without typing a
passcode for each one.

Click **Sign in to NA Chess Hub** and your browser opens on NA Chess
Hub's own sign-in page. You sign in there, exactly as you would on their
website — **FreePair never sees your password**, and any two-factor step
stays between you and them. When it finishes, the browser says so and you
come back to FreePair, which shows which account is connected — by its NA
Chess Hub name, such as **PNW Chess Center (PNWCC - Organizer)**, rather
than the email address it was registered with. The window title also shows
**[Signed in to NA Chess Hub as 'account name']** after the FreePair version
and before the event name. If the Hub has not supplied an account name yet,
it simply says **[Signed in to NA Chess Hub]**. Worth a glance if you hold
both a personal login and a club one. The **Log in** button to the left of
**Settings**, marked with the NA Chess Hub logo, becomes **NA Chess Hub**
once signed in; its menu provides sign-in, sign-out and switch-account
actions without opening Settings. **My Portal [account name]**, the first
item when your account
type is known, opens the Player, Organizer or Admin portal on the official
NA Chess Hub site, regardless of the event URL selected under Settings.
The browser can ask you to sign in separately if it is using a different
account from FreePair. Paid features require a separately verified, signed
membership entitlement. Its signed expiry (shown in **Account status**) is
never more than 14 days after issue or later than the membership's expiry.
FreePair renews it online and keeps verified access in the operating system's
credential store for offline use across restarts and normal app upgrades. NA
Chess Hub now issues the longer-lived proof. Account status displays the
signed expiry in UTC and your computer's local time; if the offline proof
could not be saved or its signing key is not trusted, it warns you. If NACH
is unavailable, previously verified local pairing access works only until
the signed expiry; Hub roster sync and online publishing still require an
internet connection. Sign-out clears the proof immediately on this computer.

Once signed in, two menus list your own events, each with its own search
box that remembers what you last typed:

- **➕ New → Create New Event using NA Chess Hub → My Events on
  NA Chess Hub…** — start a *new* event from its NA Chess Hub entry list.
- **📂 Open → Open NA Chess Hub Saved Events → My Events Saved on NA Chess
  Hub…** — open an event you have already been running and saved to NA
  Chess Hub, with its pairings and results as you left them.

In **My Events Saved on NA Chess Hub**, **Saved by** and **Saved at** show
the latest cloud working-file upload when NA Chess Hub provides that
information. The time is shown in this computer's local time zone.
**Not recorded** means the Hub did not supply provenance; it does not
mean the event has no saved file. These columns do not describe when
FreePair last saved the file on this computer.

Both open the event you pick with no passcode, and both list events
delegated to you as well as ones you registered yourself.

The two are easy to mix up, so it is worth being clear about the
difference: the first builds a fresh tournament from the people who
signed up, and the second returns you to work already in progress. If
you are in the middle of an event, you want the second one.

Each list shows only your **current** events. Tick **Show all my events
on NA Chess Hub** to include finished ones too — useful for looking
something up after the fact, but left off by default so that a club with
years of history does not have to scroll past all of it to find
tonight's tournament.

**Uploading always uses the event passcode, however the event was
opened.** Publishing pairings and results, cloud backup and roster sync
are unchanged by signing in. This is deliberate: an upload works or
fails for the same reason every time, whether you are signed in or not.
NA Chess Hub supplies the upload credential for events you manage, and
FreePair keeps it with the created event even when the roster came from an
external registration site.

**Signing in is optional and changes nothing else.** Per-event passcodes
work exactly as before, which is what you still want when somebody hands
you a single event to run for them.

**Signing out removes the sign-in from this computer.** It does not
cancel it at NA Chess Hub — there is no way to do that from FreePair yet
— but it expires on their side on its own within two weeks. On a shared
or borrowed machine, sign out when you are done.

**Signing out of FreePair does not sign you out of your browser.** The
next time you click **Log in**, NA Chess Hub opens its sign-in page rather
than silently reusing the browser's account. If FreePair is already signed
in, use **Log in as a different user** in the toolbar's **NA Chess Hub**
menu, or **Use a different account…** next to the sign-in buttons in
Settings. Those actions first remove FreePair's current sign-in, then open
the same explicit sign-in page. This is useful if you hold both a personal
login and a club one.

**You can do all of this from the My Events window itself.** Both lists
show a **Signed in as …** banner naming the account whose events you are
looking at, with **Use a different account…** and **Sign out** beside it.
The list reloads as the new account, so you stay where you are.

That matters because the My Events window is usually where you *find out*
you are the wrong account — it is the only place your account's events are
listed, so a short list is the first sign that FreePair picked up a login
you did not choose. Having to close the window, cross the application to
Settings, switch, and come back to reopen it was a detour for a
realisation you had on that screen.

**Use a different account…** is offered there whether or not FreePair is
signed in, for the same reason it is in Settings: the account that will
not budge is your *browser's*, and it is still there after FreePair has
signed out — which is exactly the state you are in if you already tried
fixing it by signing out and back in.

You may occasionally be asked to sign in again. The sign-in lasts about a
fortnight, so coming back to a tournament after a few weeks away is the
usual reason.

### Roster sync

If your event is registered on NA Chess Hub, FreePair can pull the entry
list and keep it in step as players enter, withdraw or change section.

FreePair checks periodically and shows a red count beside any section
with changes waiting, and beside the Sections header for the event total.
Clicking a section's badge opens the review for that section; clicking
the header total opens the whole event. You review every change before
anything is applied. If an existing player's **Team** differs from NA
Chess Hub, the review offers a **Team** change showing both values. You
can deselect it to keep the local team; applying it updates only that
player's team, including clearing it when the Hub team is blank.

The review shows **Last edited on NACH** for each player's registration
when NA Chess Hub provides it, in your computer's local time. **Not
available** means there was no timestamp for that player (including
players found only in FreePair). This is the registration's most recent
edit, not necessarily the time of the particular bye or check-in change
shown on that row; a later edit may have updated it.
The newest edits appear first by default, with unavailable dates last.
Click **Last edited on NACH** to change the date order, or **Detail** to
sort by the numeric rating associated with each change. Sorting does not
change which boxes are checked or the order in which changes are applied.

Most of what is counted is something you can act on. A walk-up entrant
who is not on NA Chess Hub is a permanent difference, not a pending
change, so it does not sit there pinning the badge on forever. If a
check fails, the last known counts stay on screen rather than resetting
to zero — "no changes" and "could not check" are not the same thing.

**Bye changes for an already-paired round** are the exception. If NA Chess
Hub differs on a bye in a round you have already paired, it cannot be
applied as asked — the pairings for that round already exist. FreePair
reports it anyway, marked **Paired round** and with no Apply
checkbox, because you need to know the player asked. The note tells you
what the player actually got for that round, which is often not the same
thing: a player who asks for a half-point bye after the round is paired
may already have been given a full-point bye by the pairing, or may have
played a game. Review the award with the player. If appropriate, correct
an already-recorded bye in **Edit Player**, or delete and re-pair the
round if its pairings must change. Sync never changes a paired result.

If the Hub says half-point but the paired round records zero-point (or
vice versa), the review shows **one** informational row for the player
and round rather than separate add/cancel warnings. It does not replace
the TD's recorded result. **Paired round** describes the state of the
round, not when the player first committed to a bye. The Hub's **Last
edited** time cannot establish that earlier commitment deadline; a
later unrelated edit may have changed it.

A request that the file already satisfied is **not** reported. If the
player asked for a half-point bye and got exactly that, the two agree,
and the roster's HPB column shows that round whether the bye is still a
pending request or has already been played out.

**The roster's HPB, 0-PB and FPB columns show every bye on record**, not only the ones
a player asked for in advance. A bye you grant when adding somebody
mid-event — a half point for the rounds they missed — appears there too,
alongside the requested ones. Before this, those byes showed on the Byes
& Withdrawals panel but left the roster cell blank, so the same player
appeared to have a bye in one place and none in another.

Turn the alerts on or off, and set how often they run, under
**⚙ Settings → NA Chess Hub → Alert when NA Chess Hub roster has updates
to sync**.

**NAChessHub Roster Sync Alert** is off by default, including after
**Restore app defaults**. Turn it on to check for roster updates in the
background; an already saved choice is preserved. The control is part of the **Sections** heading and
section-count area, with a switch at the right. The bell icon in each
section's shortcut row turns the same alerts on or off — it does not change
just that section. A ringing
bell means alerts are on; a muted bell means they are off. Your choice
persists across events. Without an event ID, the label and switch are
hidden. With an ID but no upload passcode, the switch is off and
disabled; hovering explains the missing passcode. With both, it is enabled and
reflects your app-wide preference. The section bell also needs both credentials.
Click **Sections** to toggle all sections, or use the up and down arrows
beside the heading to collapse or expand them explicitly. An invalid
passcode or an unavailable Hub can still prevent a check
from succeeding; entering credentials alone does not verify them.

These are **read-only update alerts**, not automatic roster changes.
The separate **Check NA Chess Hub for roster and bye changes before
pairing** choice on the event's Online tab still controls the prompt
before pairing and can be overridden by each section.

**How often it checks** stays in Settings,
because it describes your network and the load put on somebody else's
service, neither of which changes from one event to the next.

**Play a sound when the count changes** sits under that option and is
off until you turn it on. It uses your computer's own notification
sound, so it follows the system volume and Do Not Disturb — handy when
you are working on pairings and not watching the badge.

**It plays when the number goes up, and stays quiet when it comes down.**
A rise means NA Chess Hub has something your file does not — an entry
arriving, an entry being withdrawn, a bye requested — and that is worth
looking at. A fall means you have just dealt with it, and being told so
is not news. Sounding at that moment would be making the "come and look"
noise at the point there was nothing left to look at, which is the
fastest way to learn to ignore it.

The dropdown beside it chooses **which** of your computer's notification
sounds to use — System default, Ding, Chimes, Chord or Alert. They are
all your machine's own sound files, so they follow the system volume and
are noises you already know; the point of the choice is telling
FreePair's alert apart from whatever else on the laptop already beeps.
Each is a different noise on Windows, macOS and Linux, so **Test** —
which plays whichever one is selected — is the honest way to find out
which is which.

**Custom… lets you use your own sound file.** Pick it and a **📁 Choose
sound file…** button appears. `.wav` and `.mp3` both work, along with most
other common audio files — and if you pick something unusual, FreePair says
it may not play rather than refusing. Nothing sounds until you press
**Test**, so choosing a file is safe to do mid-event in a quiet hall. This
is the option for a noise nothing else on the machine can make: a spoken
phrase, or something that carries across a hall.

Two things behave differently for a custom sound, and both are stated
beside the button:

- **It follows the system volume but not Do Not Disturb.** Your file is
  played as audio rather than as a notification, which is the price of it
  not being one of the machine's own sounds.
- **FreePair remembers where the file is, not the file itself.** Move or
  delete it and the alert falls back to a plain beep — never to silence,
  because an alert that goes quiet teaches you that nothing is happening.
  The line beside the button tells you when the file has gone missing, so
  you find out while setting up rather than during an event.

### Publishing pairings and results

Publishing puts pairings and results on the event's public page so
players can follow along. You can set new events to publish
automatically under **⚙ Settings → NA Chess Hub**.

To update NACH after scoring, open **F7 Publish pairing and results to NA Chess Hub**
and enable **Automatically publish results when an individual game result is
entered**. FreePair saves the result first, then uploads the refreshed
pairing/results JSON in the background. Results entered on the TD computer or
through the local-network page also upload the SwissSys file. Hosted NACH results
upload only the JSON because NACH already has the event file. If an upload fails,
FreePair shows an error; use **Publish now** to retry.
After a successful upload, **View published pairings and results on NA Chess Hub**
opens the page on the same host you selected for publishing, in your default
browser. Browser sign-in is separate from FreePair sign-in; use the browser
profile where you signed in to that host.

**Forfeits stay marked as forfeits in the published results.** The results
JSON uses `X` for a forfeit win and `F` for a forfeit loss, with board
results `(1X-0F)`, `(0F-1X)` or `(0F-0F)` for a double forfeit. The last
means neither player receives a point, not two ordinary played losses.
If an older upload showed forfeits as normal wins or losses, publish the
event again from the updated app to replace that results file; the saved
`.sjson` already retains the forfeit information.

**This is not the same as sharing the Live Score Board.** Publishing
uploads *files* — the pairing sheet, the standings, the event file — to
the event's page, where they sit until you publish again. Sharing the
Live Score Board sends the *live rotating display*, the one on the
projector, and keeps sending it so the page can say whether it is still
current. They are separate switches and neither replaces the other; see
[Sharing the Live Score Board on NA Chess
Hub](#sharing-the-live-score-board-on-na-chess-hub).

### Cloud backup

In **Save event → Backup**, **Save a copy to NA Chess Hub** stores a copy
of the event file in the cloud so you can open it from another computer.
It is a backup, not a publish — it does not make pairings visible to spectators.

To see the file on NA Chess Hub you must be signed in as the event
organizer or a TD for that event; it is not on the public event page.

It is a snapshot: if you keep working after saving one, the cloud copy is
out of date until you save another.

When you are signed in to NA Chess Hub, FreePair includes the account name
shown in the app with the cloud-copy upload. Without a sign-in, it sends no
name. NACH can show the latest save time for either kind of upload once its
server supports save details; the name is client-reported display information,
not proof of who performed the upload. The event passcode is still required.

The Settings option to prompt for this backup runs when you exit FreePair with an
open event. **Close** itself stays local and immediate; use **Save**
if you want to push a cloud backup before closing the event.

Your app-wide display preferences, such as theme, fonts and pairing columns,
stay on this computer. FreePair ignores display preferences embedded in older
event files and leaves them out the next time it saves those files.

---

## Choosing which sections to report

All three rating exports — USCF, FIDE and NWSRS — start by asking which
sections to include.

**This is there so a rating report contains the event and nothing else.**
Most events collect a section or two that are not part of what is being
rated: a side-game for players knocked out early, a practice group, a
section you made to try a setting out. Before, the only way to keep those
out of a submission was to delete them first, which meant losing them
from your own records too.

**For the USCF and NWSRS reports, everything that can be reported starts
ticked**, so if you have nothing to leave out, press Continue and you are
done. Untick anything that should not be submitted. Nothing is deleted and
your event file is not touched — the choice applies to this one export.

**The FIDE report and the TRF export are stricter**, because they take one
section rather than the whole event. They tick a section only when it is
FIDE-rated *and* every round has its results in. If none qualifies, nothing
is ticked and you choose for yourself — deliberately, because a default
that is wrong on a submission is the one a busy director accepts.

Sections you cannot tick are shown with the reason under their status:

- **Deleted** — its games are already being reported by whatever replaced
  it, such as the quads it was split into or the section it was merged
  with. Including it would submit those games twice.
- **No players** — there is nothing to report.

A section with **no results yet** can be included, but you will be warned
before you continue, because it is usually the practice group you meant
to leave out.

The FIDE report covers one section, so its chooser lets you pick exactly
one. It starts on the section you had open.

---

## Filing the USCF rating report

When the event is over, the USCF export produces the rating report.
FreePair asks which sections to include, fills in what it knows from the
event, and asks you for the affiliate and TD details it cannot infer.

The ID check that runs before the export looks only at the sections you
chose, so leaving a section out also stops it warning you about IDs in
it.

### Choosing the rating system

The **Rating system** field uses US Chess codes for over-the-board games:
**B** means Blitz (total 5–10), **Q** means Quick only (over 10, under 30),
**D** means both Regular and Quick (30–65), and **R** means Regular only
(over 65). For these ranges, add the main time in **minutes** to the delay
or increment in **seconds** as a number; do not convert the seconds to
minutes. For example, **G/27; d2** totals 27 + 2 = 29, so select **Q**, not
D. FreePair may prefill this field from the event; check the actual time
control before exporting. The dialog has a button to open the US Chess
rating-system specification (April 6, 2026) in your browser when online.

### Checking the affiliate and TD IDs

The affiliate ID and the two TD IDs are bare codes copied from somewhere
else, and a wrong one is invisible — the export succeeds and the rating
office rejects the submission days later, by which time you are running a
different event.

Click the **🔎** beside any of those three fields and FreePair names who
or what the ID belongs to, right there in the row: the club for an
affiliate ID, the director for a USCF ID. Reading a name you recognise
takes a second and settles it.

- **Nothing is checked for you automatically.** Each lookup is a click,
  because it goes out to the network and you may well be offline at the
  venue. The ID you typed is what gets exported either way.
- **Editing an ID clears the name.** That is deliberate. A name left
  sitting beside a number you have since changed is worse than no name,
  because it looks like the new number was checked.
- **"Not active" is not a typo.** If an affiliate comes back named but
  marked not active, the ID is right and the affiliation needs renewing
  before the report will be accepted.
- **"Couldn't reach…" is not a verdict.** It means the lookup failed,
  not that the ID is wrong. Try again when you have a connection.

A TD's USCF ID must be exactly **eight digits**. A partial or non-numeric
ID gets an immediate message instead of a slow lookup, and cannot be
exported as a TD ID. The optional Assistant TD ID follows the same rule
when filled in. Affiliate IDs are different and are checked separately.

**If you do not have a TD's ID to hand, press 🔎 with the box empty.**
It opens the player database in your browser so you can find them by
name and copy the ID back. You are already at that button when you
discover you do not know your assistant's number, and being told "Enter
a USCF ID first" is a dead end.

The affiliate 🔎 does not do this, because the player database holds
players — an affiliate code is not in there to be found. Affiliate codes
come from your club's US Chess account.

The **🔗** button beside each field opens the full US Chess page for that
ID in your browser. For TD IDs, an incomplete ID shows the same immediate
message instead of opening a blank profile page.

It writes **three files** next to your `.sjson`: `THEXPORT` (the event),
`TSEXPORT` (the sections) and `TDEXPORT` (the players and their games).
Each is a `.DBF` with your event name added on the end — for example
`TDEXPORT_Spring Open.DBF` — so several events can be exported into the
same folder without overwriting one another. Send all three; the rating
office reads them together, and the names before the underscore are what
it recognises them by, so do not rename them.

---

## Filing the FIDE rating report

**Pairing → 📤 Export Report → FIDE Rating Report** writes a TRF
report for one section,
ready to send for FIDE rating. FreePair asks which section, fills in
everything the event already knows and asks you for the rest: host city,
federation, chief arbiter and any deputies. Those are remembered for next
time.

You do not need a section selected first. The chooser lists every section
with its rating type, player count and round status, so you can see which
one is actually FIDE-rated before you file it. Nothing is ticked unless a
section is both FIDE-rated and has every round fully scored — if none
qualifies you pick one yourself, which is deliberate: a default that is
wrong on a submission dialog is worse than no default.

**This is not the same as "Sections to TRF (engine input)"** lower down
the same submenu, which now asks which section in the same way. Both write a
`.trf` file, but that one is *engine input* — what FreePair hands to the
pairing engine — and it contains only the players still being paired,
numbered the way the engine wants them. The rating report contains every
player who played a game, including those who withdrew, numbered the way
your wall chart numbers them, and carries the FIDE IDs, federations,
titles and birth dates FIDE rates people by.

If any player has no FIDE ID, the dialog lists them before you export.
You can still export — their games appear in the report — but **FIDE
cannot rate a player it cannot identify**, so it is worth fixing the IDs
first if you can.

FreePair knows which ID column is which. Event files store a player's
`ID` and sometimes `ID2` without recording which federation each belongs
to, so FreePair works it out during ID verification. The FIDE report
takes the FIDE ID from whichever column actually holds it, and the USCF
report does the same in reverse. Neither will guess: if verification has
not established what a column holds, the ID is left out rather than
filed against a stranger's record.

The dialog separates two things that look the same in the finished file:

- **No FIDE ID** — the player genuinely has none, or verification has
  confirmed their IDs are not FIDE ones. Nothing to fix in FreePair.
- **IDs not verified** — the player has an ID, but FreePair has not
  established what kind it is, so it will not be reported. **Cancel, run
  Verify IDs and ratings on the roster, then export again.** These
  players may well have a FIDE ID sitting in the file.

Ratings reported are FIDE ratings. If a player has a FIDE rating
recorded, that is what is sent; a player's USCF rating is never reported
to FIDE, and a player with no FIDE rating is reported as unrated.

---

## FIDE title norms

The **Norms** tab appears on FIDE-rated sections, and on any section you
have set to pair with the FIDE engine. Everywhere else it is not shown at
all — norms are a FIDE title matter, and a US-Chess-only event cannot
produce one, so there is nothing for the tab to say.

The tab answers three questions: does this event qualify for the large
Swiss exemption, who is in line for a norm, and what does the arbiter
still have to confirm before signing anything.

**The tab is three collapsible groups**: the event verdicts, the norm
candidates, and the arbiter's checklist. Each is read at a different
point in an event's life, so each folds away on its own. A fourth appears
in the one situation it is useful — see **What this game is worth**
below.

**The two event-level verdicts each take one line, with the working
behind a 🔍 Details… button.** The event requirements and the large Swiss
test — the one directors call the **Super Swiss**, which is why the
heading says both — are read closely once, when the event is set up or
when somebody disputes the answer, and glanced at every other time. Left
open on the tab they pushed the candidates table, which is what most
visits are actually for, below the fold. The line always states the
verdict; the button is there for the visit where you need to defend it.

**Everything here is read-only.** Nothing on this tab changes your event.

### What FreePair can and cannot decide

FreePair checks all of Article 1.4 of the FIDE Title Regulations — the
part that is arithmetic over your crosstable. Counted games, the opponent
rating floor, the average opponent rating, the performance rating, the
titled-opponent requirements, the federation rules: all of it, with the
article number against each check.

It cannot check most of Article 1.1, and neither could any program.
Whether the event was registered with FIDE thirty days ahead, whether the
chief arbiter held the right licence and was in the venue — none of that
is in an event file. Those are listed at the bottom of the tab as a
checklist for you to answer, and your answers print on every certificate.
**Anything you leave unanswered prints as outstanding, not as a pass**,
which is deliberate: a signed certificate should never claim something
was checked when nobody looked.

For the rules themselves, **📖 Norm rules** opens FreePair's full norms
reference — what each norm requires, worked through, per event type. It
works offline.

### Event requirements

The first line checks the two things that belong to the event rather than
to any one player, and says plainly which of them is wrong rather than
how many are. **🔍 Details…** opens both with the article number, what
was required, and what FreePair read.

**Rounds scheduled** against the nine games Article 1.4.1.1 asks for. A
shorter schedule is not fatal on its own — a player can still reach nine
games across two events — but it tells you at a glance that no norm will
be earned here alone.

**Time control** against Article 1.1.3, which wants each player to have
at least two hours for sixty moves. FreePair reads what you typed and
does the arithmetic, **and increments count**: `G/90;+30` is 90 + 60×0.5
= exactly 120 minutes and qualifies, while the same 90 minutes without
the increment does not. That thirty seconds is the whole difference
between a norm event and a nice tournament, and it is easy to miss.

Time controls are free text, so this one has three answers rather than
two. If FreePair cannot read what is written, or if the notation is
genuinely ambiguous about whether an increment runs from move one, the
result is **?** and the note under the 1.1.3 checklist item says what it
made of it. **It never ticks the box for you.** Calling an unreadable
control compliant would let an ineligible event look eligible; calling it
too fast would deny a norm somebody earned. The answer stays yours.

### Setting the host federation

FreePair fills this in from the event's own country, using **FIDE's**
three-letter code rather than the more familiar ISO one — they disagree
for a long list of chess countries, and it is FIDE's that players carry.
Germany is `GER` and not `DEU`, Switzerland `SUI`, the Netherlands `NED`.

Change it if the organising federation is not the one the event is being
held in. If FreePair leaves the box empty it could not place the country
with confidence and would rather you typed it than have it guess — the
United Kingdom is the common case, because FIDE has separate codes for
England, Scotland, Wales and Northern Ireland and none for the whole.

The large Swiss test counts rated players who are *not* from the host
federation, so nothing about it can be decided until this is set, and the
tab says as much until you do.

This is remembered for the session but is not saved into the event file.

**If every count reads zero,** the roster has no FIDE federations in it.
The whole rule is about which federation each player belongs to, so
without that FreePair can only report nobody. Run **Verify IDs** on the
Roster tab for a FIDE-rated section and it fills in each player's FIDE
id, rating, federation and title, and those are saved with the event.

Files saved by FreePair before this was fixed lost the federation and the
FIDE rating when they were closed — the ids and ratings in the ID2 and
Rating2 columns survived, but the federation was not written. Re-run
**Verify IDs** once on such an event and it will be right from then on.

### Is this a "Super Swiss"?

FreePair checks your section against **Article 1.4.3d**. It needs, in
every round, at least 20 FIDE-rated players who are not from the host
federation, from at least 3 federations, at least 10 of them holding GM,
IM, WGM or WIM. Players only count if they missed at most one round — a
pairing-allocated bye is not a missed round, since that was the
tournament's doing rather than the player's.

**The tab gives you the verdict and a line of counts** — how many of the
three thresholds were met, whether every round reached them, and how many
players do not count towards the total. That last number is the one that
decides whether the rest is worth reading, which is why it is on the tab
and not only inside.

**🔍 Details…** opens the working: the three thresholds, the field round
by round, every player who does not count, and the arbiter's notes. Each
threshold is listed with what it needs and what you have, so a section
that just misses tells you by how much. **Copy** puts the whole thing on
the clipboard for an email to a rating officer or a note in the file.

**The field, round by round.** Under the thresholds is a row per round
showing how many of the qualifying rated non-host players were in the
field that round, how many federations they came from and how many were
titled, and whether that round on its own cleared all three.

Two rules decide who is in the field for a round, and both come straight
from 1.4.3d. First, only players who count for the *event* appear at all
— someone who missed two or more rounds is excluded from every round,
**including the ones he played**, because the rule counts players rather
than seats. So one player with two requested byes takes a round of 20
down to 19 even in a round he sat down for.

Second, **a pairing-allocated bye still counts as being in the field**.
That is the rule's own parenthesis: a bye the pairing system handed out
because there was nobody to pair him with is the tournament's doing, not
the player's, and 1.4.3d declines to hold it against him. A requested
half-point bye or a TD-assigned zero-point bye is his own absence and
does reduce the round.

A round that falls below any of the three thresholds is shown **in red**
and **fails the whole section**. Article 1.4.3d asks for the field "in
every round", and FreePair reads that literally: one thin round is enough
to withhold the exemption, and the thresholds table carries a fourth row
saying which rounds were short.

This is the strict reading, and it is worth knowing that it bites. A
field of exactly twenty has no slack at all — a single player taking his
one permitted bye leaves nineteen at the board that round, and the
section fails on it. If you would rather that were advisory, say so; the
looser reading counts the qualifying players once across the event and
ignores which rounds they sat out.

Two things never put a round in the red. A **pairing-allocated bye** is
not an absence — that is the rule's own parenthesis. And a player who
missed more than one round is already out of the field entirely, so he
cannot make a round short by being absent again.

**Players who do not count.** Below the rounds is the list that makes the
totals auditable: every rated player from outside the host federation who
would have swelled the count and did not, with the reason and the number
of rounds they missed.

This is where "why is it 20 and not 24?" gets answered. A player who
missed more than one round is out of the field **entirely** — including
the rounds he did play — so a single name here can take a round of 20
down to 19 even in a round he sat down for. That is the rule's own
wording, and it surprises people, which is why the reason column says it
outright.

Two things are deliberately kept off this list. **Host-federation players
are not shown**: they are excluded by the rule's design rather than by
anything going wrong, and on a typical open they are most of the entry —
listing them would bury the handful of names worth reading. And a
**pairing-allocated bye is not a missed round**, so it never puts anybody
here.

If somebody appears with "No FIDE federation recorded" or "No FIDE rating
recorded", that is a gap in the roster rather than a verdict on the
player — he might be the twentieth. **Verify IDs** on the Roster tab
fills those in.

**If it qualifies, read what that actually buys you.** It waives one
requirement: that a norm-seeker face opponents from at least two
federations other than their own. It waives nothing else. The limits on
how many opponents may share one federation still apply, the
titled-opponent requirements still apply, and the average-rating and
performance thresholds still apply. This is the most commonly
misunderstood rule in the title regulations, and believing it relaxes
everything is how a director ends up promising a player a norm they
cannot earn. The verdict line says so on the tab, the dialog says it in
full, and it is on the printed summary.

### What this game is worth

Once the last round is **paired but not played**, a fourth panel appears
above the candidates: **Norm projection — round N**. It answers the
question a player actually asks at the desk on the last morning, and the
candidates table cannot, because that table reports games already played.

The opponent is now known — their rating, their title, their federation —
so nothing here is an estimate. Each of the **Win**, **Draw** and **Loss**
columns is the norm re-checked with that result written into the event, by
the same calculation that produces the certificate. **Needs** reduces the
three to the sentence you would say out loud: *Must win*, *Draw or
better*, *Already secured*, or *Not possible*.

**"Not possible" is the half worth having.** Some players cannot earn a
norm whatever happens on the board — the federation spread is not there,
or there were too few titled opponents, or the average opponent rating is
below the floor. Those are requirements a result cannot move, and the
**Why not** column names the article and the numbers. Telling a player
that before the round is kinder than telling them after it, and it stops
you promising something that was never available.

Rows are ordered with the players who have something to play for first,
then those already safe, then those who cannot get there. The panel header
carries **Focus** and a **filter**; the global font controls are on the
section's tab-name row. The filter matches either side of the board, so
typing a name finds that player's row and the row of whoever is playing
them, and typing `must win` lists everyone who still has something to
play for.

**Focus** on either of the Norms tab's two grids fills the window with
that one grid. The event verdicts and the arbiter's checklist step aside
while it does — both are sized to their content, and between them they are
most of the tab's height.

The panel disappears as soon as the results are in: the norms are then
decided, and the candidates table says so.

### Who is in line for a norm

**Norm candidates** is a collapsible panel, like the tables on the
Pairings and Standings tabs. It opens expanded — it is what most visits
to the tab are for — and folds away if you are here to read the event
verdicts instead.

The candidates table lists each player against the norms **they are
actually chasing** — not all four. A grandmaster needs no norm at all and
is left out entirely; a male international master is only shown the GM
norm, because IM is already behind him.

The rule is two ladders, and a player is offered a title only if it
stands above what they already hold:

- **Open ladder** — GM above IM above FM. Only open titles count here, so
  a WGM is still shown the IM norm.
- **Women's ladder** — WGM above WIM above WFM. An open title counts at
  its own rank, so a female IM is shown WGM but not WIM: she is already
  past the WIM title.

So a female FM, a WFM and an untitled woman are all shown all four; an
untitled man and a male FM are shown GM and IM; a WIM is shown GM, IM and
WGM.

**Only women can earn WGM and WIM norms**, so those rows appear only for
players FreePair knows are female. A women's title is proof on its own —
nobody holds a WIM by accident — and otherwise it comes from the sex
recorded on the roster.

If that is blank, the tab says so above the table rather than quietly
omitting the rows, because a woman with no sex recorded looks exactly
like a man to the filter and the norm she may have earned would simply
never appear. **Verify IDs** on the Roster tab fills it in from the
player's FIDE record.

By default the table shows only players who either have a norm or can
still get one; tick **Show every player**, in the panel's own header, to
see the rest. It sits there rather than in the tab toolbar because it
changes what this one table lists and nothing else — up there, beside the
host federation, it read like a setting for the whole event.

Beside it, the same controls every other table on the section has: a
**Focus** button and a **filter** that matches on name, pair number,
federation, title, norm code or result. The shared font controls are on
the section's tab-name row. Type `Norm` in the filter to see only the
players who have earned one.

**A row whose Result reads Norm is filled green.** It is the one outcome
on this tab worth spotting from across a room, and "Norm" sits in the
same column as "No" — same first letter, a glance apart.

For each row you get the games counted, the score, the average opponent
rating, the performance rating, and a verdict of **Norm**, **Possible**
or **No**, with what is still outstanding beside it.

**What "Possible" means.** It means the norm has not been earned yet but
can still be, arithmetically, in the rounds that remain — the score is
reachable, and the opponent mix can still be supplied by the pairings to
come. It is a live prospect, not a prediction: nothing about it says the
player will get there.

Once a section has no rounds left, nothing is Possible any more. Every
row is either **Norm** or **No**, because there is nothing left to
change. Some requirements can also be lost outright before the last
round — the 1.4.4 caps are maximums, so once a player has faced too many
opponents from one federation, further games cannot undo it and the
verdict turns to **No** immediately.

Select a row and the panel underneath explains where that player stands.
Mid-event that means what they still need: how many points from the
remaining rounds, how many more titled opponents, how many more
federations. If a norm has become impossible it says which requirement
can no longer be met, and it says so as early as the arithmetic allows —
telling a player on the last morning is kinder than telling them
afterwards.

**The full breakdown.** Double-click any row — or press **🔍 Full norm
breakdown…** — for the whole calculation in one window: the player's
score, Ra and Rp against what the title needs, every requirement of
Article 1.4 with its verdict, and every game the calculation counted,
with each opponent's title, federation, rating, colour and result.

This is the view to open when somebody asks *why*. The candidates table
has room for one phrase, which is enough to sort the list but not enough
to defend a decision. A norm is refused on a specific article with a
specific number, and both the director signing the certificate and the
player being turned away are entitled to see which one.

Three things in it are worth knowing about.

A requirement marked **exempt** in purple was **waived, not met**. That
happens when the event qualifies as a large Swiss under 1.4.3d, which
excuses the applicant from needing opponents of two other federations —
and excuses nothing else. It is shown as its own outcome rather than as a
tick because Article 1.4.3e requires at least one norm in a title
application to be earned *without* an exemption, so this is the first
thing a federation will query.

A game may be annotated **raised to floor (1.4.6.3)**. Exactly one
opponent — the lowest-rated — may be lifted to the title's rating floor
for the calculation, so the number shown is not that opponent's real
rating.

Byes and forfeits are absent from the games list on purpose. Only games
actually played count towards a norm, and a point awarded because an
opponent did not arrive says nothing about anybody's strength.

**Copy** puts the whole breakdown on the clipboard as text, for an email
to a rating officer or a note in the event file.

**Print norm report…** writes the signable norm certificate for that
player as a PDF — the same document as the **📄 Norm certificate…**
button on the tab toolbar, so there is only ever one norm report and it
cannot drift. It contains the verdict, the event and applicant details,
every counted game with the opponent's FIDE ID and the rating actually
used, the Ra / dp / Rp working, the requirements table, your Article 1.1
answers and signature blocks for the chief arbiter and the federation's
rating officer.

It prints for a player who **missed** a norm too, with a red banner and
the failing requirement named. That is deliberate: the commonest use of a
norm report is explaining a refusal, and a player who came close is
entitled to the same worked calculation as one who got there.

The PDF lands in the event folder and opens in your usual viewer, which
is where you print it on paper from.

**Treat the score figures as a guide, not a promise.** The remaining
opponents are not known yet, so the projection assumes the average
opponent rating stays where it is. In a Swiss a norm-chaser is usually
near the top and will meet stronger players than average, so what they
actually need often eases as the event goes on.

One difference worth knowing: in a **Swiss**, a norm once secured cannot
be lost — a player may ignore every game after a title result. In a
**round robin** it can, because a norm there must be based on all the
scheduled rounds. The panel tells you which case you are in.

### Printing

**🖨 Print** writes what the tab is showing, in the order it shows it: the
1.4.3d verdict with each threshold, then — while the last round is paired
but unplayed — the norm projection with the win / draw / loss columns and
the reason beside anyone who cannot get there, then a row per candidate
with the calculation and the outstanding requirements. The projection is
left out once the results are in, because there is then nothing to
project.

**📄 Norm certificate…** produces the signable document for the selected
player and norm. It carries the event and player details, every counted
game with both the published rating and the rating actually used in the
average, the Ra / dp / Rp calculation, every requirement with its article
and its numbers, your Article 1.1 answers, and signature blocks for you
and for your federation's rating officer.

The certificate shows its working on purpose. Where one opponent's rating
was raised to the norm's floor, that player is marked and named in a
footnote — only one opponent may ever be raised, and it must be the
lowest-rated, so it matters that you can see which one it was. Unrated
opponents are shaded and footnoted with the rating they were credited
with.

**It is not FIDE's IT1 form.** It carries every field the regulations
require, but the official form's layout is not reproduced, and it says so
at the foot of the page. Where your federation wants the IT1, use this as
the worked calculation to copy from and file alongside it.

Ctrl+P on the Norms tab prints the summary.

---

## Filing the NWSRS rating report

**🎒 NWSRS Report** on **Pairing → 📤 Export Report** writes the file NWSRS
needs to rate your event. It appears only when something in the event is
NWSRS-rated, so on a purely US Chess or FIDE event you will not see it.

**NWSRS rates from the event file itself.** There is no separate report
format to fill in, so the export asks you two things only: which sections
to include, and where to put the file. FreePair saves your event first,
then writes the report wherever you choose.

**The report is a clean copy, not simply your event file renamed.**
FreePair's file carries entries that are FreePair's business rather than
the rating system's, and the report is rebuilt without them so that
nothing but the event itself reaches NWSRS.

What that leaves out is exactly that: your decision log, your column
layouts, your USCF affiliate details, the display settings, your tiebreak
order, your half-point-bye allowance. The decision log in particular is
your own reasoning about calls you made during the event, which is
nobody's business outside the tournament.

What it keeps is the event, the players and every game: each player's
ID, rating, club, grade and contact details, and their result in every
round exactly as recorded — same opponent, same colour, same board,
same result. Nothing about the games is recalculated on the way out.

**Your NWSRS IDs are put where NWSRS reads them.** When a section is
paired on NWSRS ratings, FreePair keeps the NWSRS ID and rating in the
main **ID** and **Rating** columns, because those are the numbers it
pairs from. SwissSys arranges them the other way round — the US
Chess ID in **ID**, the NWSRS ID in **ID2** — and that second column is
the only place NWSRS looks for it. The report swaps them back for you.
If a player does not have an NWSRS ID yet, the report puts a starter
prefix such as `TSTN` in **ID2** when the school code and grade are
known. That prefix comes from `NWSRSSchoolCode` and `NWSRS Grade` when
NA Chess Hub exported them, or from the compatible `Club` and `Age` slots
on NWSRS files. It gives the rating team enough context to assign the
full ID to the right school-year bucket. You do not need to do anything
about this, and your event file is not changed; but it is worth knowing
that the report and your event will show those two columns the other way
round.

**FreePair will not export a report with no games in it.** If no section
has a completed round, the export stops and says so rather than writing
a file full of players and empty results. That file would look right —
correct size, correct name, opens fine — and would tell NWSRS nothing.
If a section will not pair, hover **Pair Next Round** to see why; a
section scheduled for 0 rounds is the usual reason.

**A save dialog opens with the name already filled in.** The report is
named `NWSRSReport_<your event name>.sjson`, and the dialog starts in
your event's own folder, so pressing Save without changing anything puts
it beside the event. Spaces in your event name become underscores so the
file survives being mailed and unzipped. Afterwards FreePair opens the
folder with the file selected, ready to attach to an email.

**Keep the name FreePair suggests.** You can rename it in the dialog,
but the name is how NWSRS matches the submission to your event, so
changing it makes more work at their end, not less. The part worth
changing is the folder.

**The report is a `.sjson`, the same as your event, and opens in
SwissSys like any other tournament file.** That is what NWSRS expects to
receive. It does mean the submission and the working event look alike,
so take the moment to notice which one you have open — if you find
yourself entering results into `NWSRSReport_…`, you are in the snapshot,
and the real event has not moved. Saving the report somewhere other than
your working folder is the simplest way to avoid the question.

Export it after the last result is in. The report is a snapshot: if you
enter another result afterwards, export again — the file already written
will not update itself.

**Withdrawals still show, but not as a flag.** A player who withdrew is
in the report with the games they played and the byes they took, exactly
as your wall chart shows them. FreePair's own "withdrawn" marking is one
of the private entries that is left out, so the results tell the story
rather than a separate field.

---

## Settings

Settings apply to the application, not to one event. Open them with
**⚙ Settings** at the top right of the toolbar. They open in a
window of their own. Most preferences save immediately; theme selection
is a temporary preview until you choose **Keep theme**. **Close**, the
window's **X**, and Escape discard any unkept theme preview without
undoing other preferences you changed.

Dialogs stay within the usable screen area, even at high display scaling.
Settings and Share have scrollable content while their bottom Close controls
remain in view.

Preferences are saved per user. On Windows the file is
`%APPDATA%\FreePair\settings.json`.
**Restore app defaults**, next to **Close** at the bottom of Settings, asks for confirmation, then
replaces saved preferences with the shipped defaults. This clears customized
columns, printing, fonts, theme, folder choices, recent-file history and saved
venue Wi-Fi details. Event files and the separately stored NA Chess Hub sign-in
are not deleted. Cancel leaves your preferences unchanged.
Settings controls and the open event's pairing layouts refresh immediately;
restart FreePair afterward to refresh other open windows and background services.

They are split across tabs:

- **Files** — where events are saved, and whether you are prompted for
  a folder each time.
- **Pairing** — pairing-engine behaviour, re-showing the pairing-engine
  notice, and the USCF and FIDE engine binaries. The binaries are
  bundled with the installer and normally need no attention.
- **Display** — theme, Windows DPI scaling, the size of app text and grid
  text, and ASCII-only output for printing.
- **NA Chess Hub** — publishing defaults, the NA Chess Hub address, and the
  service used to verify IDs and ratings.
- **Updates** — update checks, the release channel, your current
  version, and — when a check finds one — a button to install it without
  leaving the page. Also where you go back to an earlier release, and
  where any crash reports are listed.

**Choose a theme in Settings → Display → Theme.** The list is sorted
alphabetically by name, including **System**. Selecting one previews its
colours immediately across the application without saving it. **Keep theme**
saves that choice across launches; **Revert** restores the last kept theme.
Closing Settings without keeping the preview also restores that theme.
Changing another preference while previewing does not save the preview.
Themes change colours, not layout or how anything works. **System** follows
your system's light/dark appearance. The vivid accents — **Ocean Blue**,
**Emerald**, **Sunset**, **Grape**, and the eight choices below — also
follow your operating system's light/dark appearance rather than fixing
it to one or the other. These eight pair their vivid accent colours with
softly tinted surfaces:

- **Banana Red** — red (`#D4042D`).
- **Warm Sun Orange** — warm orange (`#DB7A0E`).
- **Cornflower Blue** — cornflower blue (`#5A92E5`).
- **Jade Green** — jade green (`#5E8034`).
- **Melo Pink** — pink (`#EB6D98`).
- **Azure** — turquoise (`#41B5C2`).
- **Lemon Yellow** — yellow (`#FACA2E`).
- **Royal Purple** — royal purple (`#722169`).

These eight themes adjust selected-tab text for readability in light and
dark mode while keeping the underline in the exact accent colour. Text on
the selected event card and section rows uses black or white to suit the accent fill.

Four coordinated palettes keep a fixed appearance even when that system
setting changes:

- **Sandstone** — warm ivory and sand with bronze accents; always **Light**.
- **Rose Quartz** — soft rose with berry accents; always **Light**.
- **Midnight** — navy and slate with cyan accents; always **Dark**.
- **Pine** — green-charcoal with jade accents; always **Dark**.

On Windows, **Settings → Display → Override Windows DPI scaling** is on by
default. FreePair keeps its window content near 100% physical size even if
Windows is set to 125% or 150%, leaving more room for pairing grids on a
1920×1080 display. Text and controls will be smaller; turn it off if you
prefer Windows' larger, more readable scaling. This app preference does
not change Windows settings or exported PDFs, and takes effect after
**restarting FreePair**. Window frames and Windows-owned menus can still
follow Windows scaling; FreePair's own popup menus keep their text in step
with the app. On macOS and Linux, FreePair continues to follow the desktop's
normal display scaling.

New installations start with **App text** and **grid text** at **16 pt**.
Existing saved font sizes remain as chosen. Grid text is a separate setting
controlled by each grid's **A- / A+** buttons and does not change when you
adjust App text under **Settings → Display**. Event and section toolbar
buttons are the same height and make room for the larger text without
cutting off letters; their menus use the same App text size.

Every tab here changes something. The keyboard-shortcut reference card
used to be a tab too, and has moved to **Help → Keyboard Shortcuts**,
where a question is a better fit than a setting. See
[Keyboard shortcuts](#keyboard-shortcuts).

---

## Troubleshooting

**FreePair closed unexpectedly.** It writes a crash report each time that
happens. The quickest way to them is **⚙ Settings → Updates**, which says
how many there are and when the most recent was, with a button to open
the folder. They live in **`%AppData%\FreePair\CrashReports`**.

The report holds the error, the FreePair version, your operating system,
and the file name of whichever event was open. It holds **no player
names, ratings, contact details or results**, and FreePair never sends it
anywhere. Whether it leaves your machine is entirely your decision;
attaching the newest one to a bug report is the single most useful thing
you can do. The twenty most recent are kept and older ones are discarded.

**The mouse pointer turned into an hourglass.** FreePair is working on
something that takes a moment — opening an event, or running the pairing
engine. The pointer goes back to normal on its own when the work
finishes. Opening a large event is the usual cause; nothing is wrong and
there is nothing to click.

**A dialog is too tall for my screen.** Dialogs scroll and can be
resized. The action buttons stay visible at the bottom.

**A rule citation opens the rules document at the top instead of the
rule.** The rules reference ships with the app and is opened in your
default browser. If it has been removed from the installation, FreePair
falls back to the online copy, which needs a connection.

**Ratings did not update.** Rating refresh needs an internet connection
and verified IDs.

**A player was paired against someone they already played.** Open **Why
this pairing?** on that board — the explanation names the rule and the
constraint that forced it. Genuine avoidable rematches are a bug worth
reporting.

**I paired the wrong round.** Delete the round. A checkpoint is taken
first.

### Reporting a bug or asking for a feature

FreePair is shaped by what directors report, and both are welcome at
**FreePairChess@Gmail.com**.

**Help → About FreePair** has the address as a link, a **Copy address**
button for machines with no mail program set up, and — more importantly
— the version you are running, with its own **📋 Copy** button so you can
paste it rather than transcribe a date-stamp. Include that version in
anything you send. Nearly every report that cannot be acted on is one
where the version is missing, because the first question is always
whether the behaviour still happens in the current build.

Also worth including: what you expected to happen and what happened
instead, the newest crash report if FreePair closed on you, and — for
anything about a pairing — the event file itself. A pairing question
without the file is usually unanswerable; with the file it is usually
answerable in minutes.

---

## About this guide

This guide describes FreePair **v0.176.20261231**. It is updated whenever a
change affects what you see or do.

The copy that ships with the app is the one that matches your installed
version. An online copy is published with each release; if you are
reading that one, check the version above matches the FreePair you are
running.
