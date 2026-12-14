.. _greenlight-using:

Using *FIRST* Green Light
=========================

These pages are common to every role.

The header
----------

The bar across the top shows the volunteer's display name and role (on a phone, only the role). It also shows a bug
icon, a notification bell, and a menu button. Select the name and role to open **Your Access**, which shows the display name
and access level, with **Log out**.

.. note::
   At a multi-division event, a volunteer who signs in on the aggregator has a different header, showing their
   scope and each division in it. See :ref:`What pooled volunteers see <greenlight-multi-division-pooled>`.

The bug icon opens **Report a bug or request a feature**. Choose **Bug** or **Feature request**, describe it, and
select **Send**. The form fills in the page you were on. You can add your email, and a screenshot of the page.

Below the bar, a row of readouts shows:

* The match the field is on, such as Q12, and its state. Across a break it names the next match and reads *Starts*
  and the time, then **Queueing** when its queue time arrives. During a match the state follows the field:
  **Prestarting**, **Ready to start**, **Prestarted**, **Running**, **Waiting for commit**.
* Whether the device is **Connected** to the field server

If the connection drops, the readout changes to **Disconnected** and a **Some information may be out of date**
warning appears. A page that fails to load shows what went wrong and a
**Retry** button.

Buttons such as **Save**, **Send** and **Post** stay available. If something is missing, the button shows what is
missing and moves to that field when you select it. A message that something worked appears in a bar at the bottom of the screen for
five seconds. An error shows next to what failed.

The menu lists the pages for the volunteer's role first. Next come any **Reports** and **Settings** for the role, then
an **Event** group with the pages everyone shares. **Settings** is a group when the role can edit more than one
settings page. It is a plain link when the role can edit one, and absent otherwise.
The **Language** setting at the bottom of the menu switches between English and other supported languages.

.. image:: images/menu.png
   :width: 280
   :align: center
   :alt: The *FIRST* Green Light header and menu as seen by a Lead Queuer

Shared pages
------------

The **Event** menu contains:

Schedule
    The match schedule for a tournament level, with the estimated start time, status, and the red and blue
    teams. Enter a team number or name to show only that team's matches. **Robots can load** marks
    breaks during which robots can be loaded into the field. The **Current level** button returns to the level
    now in play.

Teams
    A searchable list of every team, with pit number and **Checked in** and **Inspected** marks. Select a team for
    its location, rookie status, last and next match, and inspection status. Roles that work issues also see the
    team's issues there, and the inspection roles see its reinspections. **Add team issue** (and, for the FTA and
    FTAA, **Field call**) are at the top of the list and on each team's page. See
    :ref:`Issues and Notes <greenlight-issue-management>`.

Pit map
    A map of the pit area, when the Event Admin has made one. Each pit shows its team number, with the pit address
    smaller beneath it. Search by team number, team name or pit to highlight it. **Print** produces a one-page
    copy. Choose Letter or A4, and leave scaling at 100% or Fit to page.

    Some roles see live status on the map. Lead Queuers and Queuers see the pits of teams that are queueing,
    marked *Queuing Soon*, *Now Queuing*, *On Deck* or *On Field*. They also see a **Queueing now** list below the map. The
    inspection roles see each pit colored by inspection status, with the same colors, symbols and key as the
    :ref:`inspection status board <greenlight-inspection-status-board>`. 

Test Areas
    The queue and current occupants of each test area, with the estimated wait. Test areas are run by the
    :ref:`Test Area Manager <greenlight-test-area-manager>`.

Green Light update
    For the FTA and Event Admin only. Shows whether a new version of *FIRST* Green Light is waiting. It also shows when the version installs: as
    soon as no match is running, at the next break, or overnight. **Install now** installs it as soon as no match is
    running. **Defer to tonight** holds it until overnight. Everyone gets a **Reload** prompt after *FIRST* Green Light has
    updated. The FTA and Event Admin are also notified when an update is ready, installed, rolled back or blocked.

Posted Announcements
    Announcements that have been sent to teams and to volunteers.

New user
    For the Lead Queuer, Inspection Manager and LRI only: a QR code that brings in Queuers or Robot Inspectors. See
    :ref:`Queuer <greenlight-queuer>` and :ref:`Inspection <greenlight-inspection>`.

Wherever a page shows a pit number, such as the Teams page, select it to open the pit map with that team's pit
picked out. Close it with **Close** or Escape.

.. image:: images/schedule.png
   :width: 280
   :align: center
   :alt: The Schedule page for the Qualification level

Notifications
-------------

The bell shows how many notifications are unread. Select it to open the notification list, where you
can read them, mark one read, or **Mark all read**. Select a notification to open the page it is about.

.. image:: images/notifications.png
   :width: 280
   :align: center
   :alt: The notification list with two unread entries

While *FIRST* Green Light is open, the same notification also appears as a notice across the top of the page for everyone it
is addressed to. The notice fades after a few seconds. Notifications sent before a volunteer signed in start out read.

Notices without a bell entry
    A robot inspector who has a team's checklist open is told when that team is queued for a practice match.
    A save that failed also shows a notice.

.. _greenlight-phone-notifications:

Notifications on this device
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A volunteer can also get notifications on their phone or tablet when *FIRST* Green Light is closed or the screen is
locked. A volunteer turns them on from the **Notifications on this device** card at the top of the Notifications page.
While *FIRST* Green Light is on screen, the bell shows the notification instead.

To turn them on, select **Turn on**. The device then asks for permission to show notifications. Allow it. The device
asks only when you select **Turn on**, never on its own. When they are on, the card has:

* **Notify me about**, a checkbox for each kind of notification your role gets: **Announcements**, **Schedule**,
  **Queue**, **Field calls**, **Issues**, **Inspection**, **Teams and pit map** and **Green Light updates**.
* **No sound or vibration**, to show notifications quietly.
* **Turn off**.

These settings belong to the device, so a volunteer with a phone and a tablet sets each one.

Which devices can get them
    * Android phones and tablets in Chrome, and Fire tablets in Silk, work in the browser. You do not have to add *FIRST* Green Light
      to the home screen.
    * An iPhone or iPad needs iOS 16.4 or later, and *FIRST* Green Light added to the Home Screen. In Safari, tap
      **Share**, then **Add to Home Screen**. Open *FIRST* Green Light from that icon. Return to the
      Notifications page. The Home Screen app does not share Safari's sign-in, so sign in once more there. In Safari
      itself, the card explains this and does not offer **Turn on**.
    * Phone notifications are not available to volunteers signed in through a
      :ref:`multi-division aggregator <greenlight-multi-division-pooled>`, or on devices that cannot receive
      notifications while the app is closed. Their notifications still appear under the bell.

When they stop
    * Each volunteer gets notifications on up to five devices. When a volunteer turns them on for a sixth device, the device used
      least recently loses them.
    * When a volunteer signs out, they stop on that device. On a shared tablet, they start off for the next volunteer, who selects
      **Turn on** for themselves.
    * They end with the event. Turn them on again at the next event.
    * If the device clears *FIRST* Green Light's data, or the app is removed from the home screen, the card shows
      **Off** the next time *FIRST* Green Light opens. Select **Turn on** again.

If notifications are blocked
    If permission was refused, the card says notifications are blocked, and *FIRST* Green Light cannot ask again.
    Change the setting on the device, reopen *FIRST* Green Light, and select **Turn on**:

    * **Android, in Chrome**: tap the icon to the left of the address, then **Permissions**, **Notifications**,
      **Allow**. For *FIRST* Green Light added to the home screen, long-press its icon, then **App info**,
      **Notifications**.
    * **iPhone or iPad**: open **Settings**, **Notifications**, **Green Light**, and turn on **Allow
      Notifications**. If *FIRST* Green Light is not listed, delete its Home Screen icon, add it again, and select
      **Turn on**.
    * **Fire tablet, in Silk**: open the Silk menu, then **Settings**, and allow notifications for the
      *FIRST* Green Light site under its site permissions.

If notifications do not arrive
    * Focus and Do Not Disturb hide them.
    * Battery saver on Android can delay them.
    * The event's *FIRST* Green Light server sends them over the internet, so they need the venue network to reach the
      internet. Without it, notifications still appear under the bell.

.. _greenlight-notification-events:

What creates a notification
~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1
   :widths: 24 50 26

   * - Notification
     - Created when
     - Sent to
   * - Announcement
     - Pit Administration posts an announcement to teams, or a scheduled one is released. Saving a scheduled
       announcement, editing, cancelling or withdrawing one does not create a notification.
     - Everyone
   * - Ready to announce
     - An announcement held for manual release reaches its scheduled time. It names the announcement and its time,
       and opens the Announcements page. If it is still not released five minutes later, one more notification,
       *Still waiting to be announced*, follows.
     - Pit Administration
   * - Volunteer announcement
     - The Volunteer Coordinator posts an announcement to volunteers, or a scheduled one reaches its time.
     - Everyone
   * - Schedule posted
     - The practice or qualification schedule is posted in Event Manager.
     - Everyone
   * - Schedule updated
     - The schedule is edited in Event Manager. Edits within the same minute make one notification.
     - Lead Queuer, Queuer
   * - Time to queue a match
     - A match reaches its queue time and is not already queueing. This is automatic, once for each match, at the
       practice, qualification and playoff levels.
     - Lead Queuer, Queuer
   * - Backup team
     - The Scorekeeper brings a backup team into a playoff match at prestart.
     - Lead Queuer, Queuer
   * - Backup robot called in or removed
     - The Scorekeeper puts a backup robot into a playoff alliance, or takes it back out, in Alliance Selection. It
       names the team and the alliance.
     - Lead Queuer, Queuer
   * - All teams queued
     - A Queuer marks the last team of a match present, and the match is due to start within five minutes.
     - Lead Queuer, Queuer
   * - Issue raised
     - Someone files an issue about a team for a working group with **Add team issue**, or uses **Ask a CSA** on a
       checklist item. Pit Administration, the FTA, FTAA and the inspection roles can file them. It names the group,
       the team and the person who files it, and opens the issue. The reason is not included. A reinspection sends
       **Reinspection requested** instead.
     - The group the issue is for: robot inspector issues go to the Robot Inspectors, Inspection Manager and LRI; LRI
       issues to the LRI; CSA issues to the CSA
   * - Reinspection requested
     - Someone files a **Reinspection (robot modified)** issue, or uses **Request reinspection** on the team's
       inspection page, because a team modified its robot. Pre-playoff reinspection requests do not create a
       notification.
     - LRI, Robot Inspector
   * - Ready to resume
     - Someone marks a paused team **Ready to resume**. Not sent when the inspector marked it themselves.
     - The one inspector who was working the team, whatever role they are signed in as
   * - Asked to come to the field: robot inspector
     - The FTA or FTAA uses **Field call** and chooses **Robot inspector**. The notification shows the reason, if one is given.
     - Robot Inspector, Inspection Manager, LRI
   * - Asked to come to the field: LRI
     - The FTA or FTAA uses **Field call** and chooses **LRI**.
     - LRI
   * - Asked to come to the field: CSA
     - The FTA or FTAA uses **Field call** and chooses **CSA**.
     - CSA
   * - Pit map needs updating
     - Teams join or leave the event, and the event has a pit map. It names them, and any new team left without a
       free pit, and opens the pit map.
     - Event Admin, Pit Administration
   * - Green Light update
     - An update is ready, installed, rolled back or blocked. It opens the Green Light update page.
     - FTA, Event Admin

Each issue, reinspection and field call makes its own notification, so sending twice sends two.

.. _greenlight-notification-roles:

What each role receives
~~~~~~~~~~~~~~~~~~~~~~~

Every role receives the three notifications addressed to everyone: **Announcement**, **Volunteer announcement** and
**Schedule posted**. The roles below receive more.

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Role
     - Also receives
   * - Lead Queuer, Queuer
     - Schedule updated, Time to queue a match, Backup team, Backup robot called in or removed, All teams queued
   * - Robot Inspector
     - Issue raised (for the robot inspectors), Reinspection requested, Asked to come to the field (robot inspector),
       Ready to resume (for a team they were working)
   * - Inspection Manager
     - Issue raised (for the robot inspectors), Asked to come to the field (robot inspector), Ready to resume (for a
       team they were working). Not Reinspection requested.
   * - LRI
     - Issue raised (for the robot inspectors or the LRI), Reinspection requested, Asked to come to the field (robot
       inspector or LRI), Ready to resume (for a team they were working)
   * - CSA
     - Issue raised (for the CSA), Asked to come to the field (CSA)
   * - Pit Administration
     - Ready to announce, Pit map needs updating
   * - Event Admin
     - Pit map needs updating, Green Light update
   * - FTA
     - Green Light update
   * - FTAA, Volunteer Coordinator, Test Area Manager
     - Nothing beyond the three above
