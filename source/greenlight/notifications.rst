.. _greenlight-notifications:

Notifications
=============

*FIRST* Green Light tells volunteers about things that need them in three ways: the bell in the header, a
notification on their phone or tablet, and, for some roles, a post to a chat channel.

In-app Notifications
--------------------

The bell in the header shows how many notifications are unread. Select it to open the notification list, where you
can read them, mark one read, or **Mark all read**. Select a notification to open the page it is about.

.. image:: images/notifications.png
   :width: 600
   :align: center
   :alt: The notification list with the Notifications on this device card above the unread notifications

While *FIRST* Green Light is open, the same notification also appears as a notice across the top of the page for everyone it
is addressed to. The notice fades after a few seconds.

Some roles can also have notices posted to a chat channel. That is separate from the bell and from phone
notifications. See :ref:`Chat Notifications (Webhooks) <greenlight-webhooks>`.

Notices without a bell entry
    A robot inspector who has a team's checklist open is told when that team is queued for a practice match.
    A save that failed also shows a notice.

.. _greenlight-phone-notifications:

Notifications on This Device
----------------------------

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
---------------------------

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
   * - Match is now queuing soon
     - *FIRST* Green Light moves a match to **Queuing soon** at its queue time, at an event whose queuers use Green
       Light. This is automatic, once for each match, at the practice, qualification and playoff levels.
     - Lead Queuer, Queuer
   * - Time to queue a match
     - A match reaches its queue time and is not already queuing, at an event whose queuers do not use Green Light.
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
   * - Event farewell
     - Access to the event ends. It thanks the volunteer and says that *FIRST* Green Light can be deleted from the
       device.
     - Everyone

Each issue, reinspection and field call makes its own notification, so sending twice sends two.
