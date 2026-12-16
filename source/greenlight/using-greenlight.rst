.. _greenlight-using:

Using *FIRST* Green Light
=========================

These features are common to every role.

.. _greenlight-install:

Install *FIRST* Green Light
---------------------------

While you can use *FIRST* Green Light in a browser, installing it on your phone or tablet is the best way to use it at
an event:

* It opens from its own icon, like any other app.
* It can send you :ref:`notifications <greenlight-phone-notifications>` when it is closed or the screen is
  locked. On an iPhone or iPad, notifications work only after you install it.

You sign in with a link that you get at the event. Queuers get it from the Lead Queuer, and Robot Inspectors from the
LRI or Inspection Manager. Other volunteers get it from the Event Admin. See :ref:`Turning On FIRST Green Light and
Access <greenlight-access>`.

After you sign in, a card at the top of the page offers the install. Follow it:

iPhone or iPad
    Update to iOS 26 or iPadOS 26, or later. In Safari, tap **Share**, then **Add to Home Screen**. Leave **Open
    as Web App** on, and tap **Add**. Open *FIRST* Green Light from the new icon. The Home Screen app does not share
    Safari's sign-in, so sign in once more there.

Android phone or tablet, or Fire tablet
    Tap **Install**. If the card has no **Install** button, open the browser menu, then tap **Install app** or
    **Add to Home screen**.

**Remind me later** hides the card for an hour. **Don't show again** hides it on that device for good. You can
still install from the browser menu, or from **Share** on an iPhone or iPad.

The card does not appear when *FIRST* Green Light is already installed, on a computer, or when the server does not
use a secure (HTTPS) address.

*FIRST* Green Light works only for the event you installed it at. After the event, delete it from your device like
any other app. At your next event, install it again from that event's link.

The Header
----------

The bar across the top shows the volunteer's display name and role (on a phone, only the role). It also shows a notification bell
and a menu button. Select the name and role to open **Your Access**, which shows the display name
and access level, with **Log out**.

.. note::
   At a multi-division event, a volunteer who signs in on the aggregator has a different header, showing their
   scope and each division in it. See :ref:`What Pooled Volunteers See <greenlight-multi-division-pooled>`.

Below the bar, a row of readouts shows:

* The match the field is on, such as Q12, and its state. The state is *Starts* and a time, *Queueing*,
  *Prestarting*, *Prestarted*, *Ready to start*, *Running*, *Waiting for commit* or *Will be replayed*.
* Whether the device is **Connected** to the field server

Select the match to see who is in it. The FTA and FTAA go to **Current Match**. Everyone else goes to that match on
the Schedule page. A test match has no link.

If the connection drops, the readout changes to **Disconnected** and a **Some information may be out of date**
warning appears. A page that fails to load shows what went wrong and a
**Retry** button.

The menu lists the pages for the volunteer's role first. Next come any **Reports** and **Settings** for the role, then
an **Event** group with the pages everyone shares. **Settings** is not available for roles that cannot make settings changes.
**Report a bug** is the last item in the menu. See :ref:`Report a Bug <greenlight-report-bug>`.
The **Language** setting at the bottom of the menu switches between English and other supported languages.

.. image:: images/menu.png
   :width: 280
   :align: center
   :alt: The *FIRST* Green Light header and menu as seen by a Lead Queuer

Shared Pages
------------

The **Event** menu contains:

Schedule
    The match schedule, with the estimated start time, status, and teams.
    Enter a team number or name to show only that team's matches. **Robots can load** marks
    breaks during which robots can be loaded into the field. The **Current level** button returns to the level
    now in play.

Teams
    A searchable list of every team, with its pit and an **Inspected** mark. A **Not checked in** chip marks a team
    that has not checked in. Roles that can read issues also see an **N open** chip, which counts the open issues
    they can read. Select a team for its location, rookie status, last and next match, and inspection status.

    Under **Issues and notes**, the team's page lists its issues and notes, with **Open** and **All** to filter them.
    **Add team issue** is in the heading, and a link opens the team on the Issues page. The inspection roles also see
    a **Reinspections** section, which opens by itself while a reinspection is waiting. See
    :ref:`Issues and Notes <greenlight-issue-management>`.

Pit map
    A map of the pit area, when one has been created for the event. Each pit shows its team number, with the pit address
    smaller beneath it. Search by team number, team name or pit to highlight it. **Print** produces a one-page
    copy. Choose Letter or A4, and leave scaling at 100% or Fit to page.

    Some roles see live status on the map. Lead Queuers and Queuers see the pits of teams that are queueing,
    marked *Queuing Soon*, *Now Queuing*, *On Deck* or *On Field*. They also see a **Queueing now** list below the map. The
    inspection roles see each pit colored by inspection status, with the same colors, symbols and key as the
    :ref:`inspection status board <greenlight-inspection-status-board>`.

Test Areas
    The queue and current occupants of each test area, with the estimated wait. Test areas are run by the
    :ref:`Test Area Manager <greenlight-test-area-manager>`.

.. _greenlight-export:

Export
    For the FTA, FTAA and LRI only. Downloads a zip file of the event's records, for a report or a review after the
    event. Under **Include**, choose one or more parts, then select **Download**:

    * **Issues and notes**: the issues and notes you can read on the Issues and Notes page, in three CSV files for
      notes about the event, about a match, and about a team. Issues and notes that your role cannot read are left
      out.
    * **Match schedule**: every match and replay, with its teams, status, and estimated and actual times.
    * **Event schedule**: each day and break, with its planned, estimated and actual times, and the cycle time.

    The zip file also has a ``README.txt`` that says who exported it, how far the event has got, and what was left
    out. A JSON file holds the same data for use by programs. The **Export** button on the Issues and Notes page
    opens this page.

Green Light update
    For the FTA and Event Admin only. Shows whether a new version of *FIRST* Green Light is waiting. It also shows when the version installs: as
    soon as no match is running, at the next break, or overnight. **Install now** installs it as soon as no match is
    running. **Defer to tonight** holds it until overnight. Everyone gets a **Reload** prompt after *FIRST* Green Light has
    updated. The FTA and Event Admin are also notified when an update is ready, installed, rolled back or blocked.

Posted Announcements
    Announcements that have been sent to teams, to volunteers and to everyone, each labelled with who it was sent to.
    Announcements to teams only are listed here for reference; volunteers are not notified of them. **Priority
    announcements** are listed first, in
    their own section. Pit Administration, the FTA and the Volunteer Coordinator do not have this page. Each one's own
    announcements page lists and posts.

New user
    For the Lead Queuer, Inspection Manager and LRI only: a QR code that brings in Queuers or Robot Inspectors. See
    :ref:`Queuer <greenlight-queuer>` and :ref:`Inspection <greenlight-inspection>`.

Wherever a page shows a pit number, such as the Teams page, select it to open the pit map with that team's pit
picked out.

.. image:: images/schedule.png
   :width: 280
   :align: center
   :alt: The Schedule page for the Qualification level

.. _greenlight-offline:

When the Connection Drops
-------------------------

*FIRST* Green Light works only while your device can reach the FMS server. When it cannot, pages that are loading
show *Can't reach the field server. Check your connection.* Check that you are on the right Wi-Fi network, then
try again.

Some changes are kept on your device and sent when the connection returns:

* A note, from any page.
* An event or match issue that goes to nobody, from **Add event issue** or **Add match issue** on the Issues page, or
  from Current Match.
* Changes to those notes and issues: edits, **Resolve**, delete and replies.

Each one shows *Not yet sent* until it is sent. Current Match shows how many are waiting, for example *2 notes
waiting to send*. They are kept even if you close *FIRST* Green Light or reload the page, and they are sent only to
the event where you made them. If someone else changed the same note or issue first, it is not sent over theirs.
Instead, it waits for you to decide. If many are waiting, *FIRST* Green Light asks you to check the connection to FMS.

Everything else needs the connection at the moment you send it. This includes a team issue from **Add team issue**,
a field call, working an issue, inspection, check-in and queuing. If it cannot be sent, the form says so and keeps
what you entered. Send it again when the connection returns.

.. _greenlight-report-bug:

Report a Bug
------------

**Report a bug** in the menu opens **Report a bug or request a feature**.
The menu shows it only when the server is set up to send reports.

1. Under **This is a**, choose **Bug** or **Feature request**.
2. Check **Page it happened on**. *FIRST* Green Light fills it in with the page you were on.
3. Describe the problem or the feature.
4. Optionally, enter your email, so that someone can ask you about it.
5. Optionally, select **Attach a screenshot of the page I was on**. The screenshot shows what was on the screen,
   so attach it only if that is acceptable.
6. Select **Send**.

In-app Notifications
--------------------

The bell in the header shows how many notifications are unread. Select it to open the notification list, where you
can read them, mark one read, or **Mark all read**. Select a notification to open the page it is about.

.. image:: images/notifications.png
   :width: 280
   :align: center
   :alt: The notification list with two unread entries

While *FIRST* Green Light is open, the same notification also appears as a notice across the top of the page for everyone it
is addressed to. The notice fades after a few seconds.

Some roles can also have notices posted to a chat channel. That is separate from the bell and from phone
notifications. See :ref:`Chat Notifications (Webhooks) <greenlight-webhooks>`.

Notices without a bell entry
    A robot inspector who has a team's checklist open is told when that team is queued for a practice match.
    A save that failed also shows a notice.

.. _greenlight-phone-notifications:

Notifications on This Device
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

Which devices can get notifications
    * Android phones and tablets in Chrome, and Fire tablets in Silk, work in the browser. You do not have to add *FIRST* Green Light
      to the home screen.
    * An iPhone or iPad needs iOS 26 or iPadOS 26, or later, and *FIRST* Green Light
      :ref:`installed <greenlight-install>`.
      Open it from its Home Screen icon and return to the Notifications page. In Safari itself, the card explains
      this and does not offer **Turn on**.
    * Phone notifications are not available to volunteers signed in through a
      :ref:`multi-division aggregator <greenlight-multi-division-pooled>`, or on devices that cannot receive
      notifications while the app is closed. Their notifications still appear under the bell.

When they stop
    * When a volunteer signs out, they stop on that device. On a shared tablet, they start off for the next volunteer, who selects
      **Turn on** for themselves.
    * They end with the event.
    * If the device clears *FIRST* Green Light's data, or the app is removed from the home screen, the card shows
      **Off** the next time *FIRST* Green Light opens. Select **Turn on** again.
    * Each volunteer gets notifications on up to five devices. When a volunteer turns them on for a sixth device, the device used
      least recently loses them.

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
    * Check internet connectivity from the FMS. Without it, notifications still appear under the bell.

.. _greenlight-notification-events:
.. _greenlight-notification-roles:

What Creates a Notification
~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1
   :widths: 24 50 26

   * - Notification
     - Created when
     - Sent to
   * - Announcement
     - Pit Administration, the FTA or the Volunteer Coordinator posts an announcement to **Everyone**, or a scheduled
       one is released. Announcements to teams only create no notification.
     - Everyone except the volunteer who posted or released it
   * - Ready to announce
     - An announcement held for manual release reaches its scheduled time. It names the announcement and its time,
       and opens the Announcements page. If it is still not released five minutes later, one more notification,
       *Still waiting to be announced*, follows.
     - Pit Administration
   * - Volunteer announcement
     - The Volunteer Coordinator posts an announcement to volunteers, or a scheduled one reaches its time.
     - Everyone except the volunteer who posted or released it
   * - Schedule posted
     - The practice or qualification schedule is posted in Event Manager.
     - Everyone
   * - Queue changed
     - A match that queues within the next hour is added, replayed or removed, or its queue time moves 10 minutes or
       more since the last notice. One notification lists the changes at one level.
     - Lead Queuer, Queuer
   * - Match is now queueing soon
     - *FIRST* Green Light moves a match to **Queueing soon** at its queue time, at an event whose queuers use Green
       Light. This is automatic, once for each match, at the practice, qualification and playoff levels.
     - Lead Queuer, Queuer
   * - Time to queue a match
     - A match reaches its queue time and is not already queueing, at an event whose queuers do not use Green Light.
       This is automatic, once for each match, at the practice, qualification and playoff levels.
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
     - Someone files an issue for a team with **Add team issue**, or uses **Ask a CSA** on a
       checklist item. Pit Administration, the FTA, FTAA, CSA, Scorekeeper and the inspection roles can file them. A
       reinspection request sends **Reinspection requested** instead.
     - The group the issue is for: robot inspector issues go to the Robot Inspectors and LRI; LRI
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
     - Robot Inspector, LRI
   * - Asked to come to the field: LRI
     - The FTA or FTAA uses **Field call** and chooses **LRI**.
     - LRI
   * - Asked to come to the field: CSA
     - The FTA or FTAA uses **Field call** and chooses **CSA**.
     - CSA
   * - Asked to come to the field: FTAA
     - The FTA or FTAA uses **Field call** and chooses **FTAA**.
     - FTAA, except the one who made the call
   * - Coming for your field call
     - Someone selects **I'm coming** on a field call. It names who is coming.
     - The FTA or FTAA who made the call
   * - Team list changed
     - Teams join or leave the event. It names them. This happens at every event, with or without a pit map.
     - LRI, Inspection Manager, Pit Administration
   * - Pit map needs updating
     - Teams join or leave the event, and the event has a pit map. It names them, and any new team left without a
       free pit, and opens the pit map.
     - Event Admin, Pit Administration
   * - Flagged for LRI
     - A checklist item stays flagged for the LRI. The first notification comes when the oldest flag is 15 minutes old.
       It gives the number of flags and the age of the oldest. It repeats every 30 minutes while the flags change, and
       every 2 hours if they do not. It opens the flagged list.
     - LRI
   * - Green Light update
     - An update is ready, installed, rolled back or blocked. It opens the Green Light update page.
     - FTA, Event Admin

Each issue, reinspection and field call makes its own notification, so sending twice sends two.

