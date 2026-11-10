.. _greenlight-using:

Using Greenlight
================

These pages are common to every role.

The header
----------

The bar across the top shows the volunteer's display name and role (on a phone, only the role; tap it for the **Your Access** page, which
also has **Log out**), a notification bell, and a menu button.

Below it, a row of readouts shows:

* The tournament level in play
* The next match
* The match on the field now
* Whether the device is **Connected** to the field server

If the connection drops, the readout changes to **Disconnected** and a **Some information may be out of date**
warning appears. A page that fails to load shows what went wrong and a
**Retry** button.

The menu lists the pages for the volunteer's role first, then any **Reports** and **Settings** for the role, then an
**Event** group with the pages everyone shares. **Settings** is a group when the role can edit more than one settings
page, a plain link when it can edit one, and absent otherwise.
The **Language** setting at the bottom of the menu switches between English, Spanish, French, Portuguese,
Turkish, Simplified and Traditional Chinese, and Hebrew. Role names are not translated.

.. image:: images/menu.png
   :width: 280
   :align: center
   :alt: The Greenlight header and menu as seen by a Lead Queuer

Shared pages
------------

The **Event** menu contains:

Schedule
    The match schedule for a tournament level, with the estimated start time, status, and the red and blue
    teams. Enter a team number or name to show only that team's matches. **Robots can load** marks
    breaks during which robots may be loaded into the field. The **Current level** button returns to the level
    now in play.

Teams
    A searchable list of every team, with pit number, check-in status, and inspection status. Select a team for
    its location, rookie status, last and next match, and inspection status. The inspection roles also see the
    team's reinspections there.

Pit map
    A map of the pit area, when the Event Admin has made one. Each pit shows its team number, with the pit address
    smaller beneath it. Search by team number, team name or pit to highlight it. **Print** produces a one-page
    copy; choose Letter or A4 and leave scaling at 100% or Fit to page.

    Some roles see live status on the map. Lead Queuers and Queuers see the pits of teams that are queueing,
    marked *Queuing Soon*, *Now Queuing*, *On Deck* or *On Field*, with a **Queueing now** list below the map. The
    inspection roles see each pit colored by inspection status, with the same colors, symbols and key as the
    :ref:`inspection status board <greenlight-inspection-status-board>`. Every status has its own symbol as well as
    its color. If the live status cannot be loaded, the map is shown without it and says so.

Test Areas
    The queue and current occupants of each test area, with the estimated wait. Test areas are run by the :ref:`Test Area Manager <greenlight-test-area-manager>`.

Posted Announcements
    Announcements that have been sent to teams and to volunteers.

New user
    For the Lead Queuer, Inspection Manager and LRI only: a QR code that brings in Queuers or Robot Inspectors. See
    :ref:`Queuer <greenlight-queuer>` and :ref:`Inspection <greenlight-inspection>`.

Wherever a pit number is shown, such as on the Teams page, selecting it opens the pit map with that team's pit
picked out. Close it with **Close** or Escape.

.. image:: images/schedule.png
   :width: 280
   :align: center
   :alt: The Schedule page for the Qualification level

Notifications
-------------

The bell shows how many notifications are unread. Select it to open the notification list over the page, where you
can read them, mark one read, or **Mark all read**. Selecting a notification opens the page it is about. The list
closes when you select the bell again, press Escape, click outside it, or go to another page. Notifications are kept until the day after the event ends.

.. image:: images/notifications.png
   :width: 280
   :align: center
   :alt: The notification list with two unread entries

Each notification is addressed to everyone or to particular roles. A device lists the ones addressed to everyone and
to the role it is signed in as, so a volunteer who signs in under a different role sees that role's notifications, and
an Event Admin using **View as** sees those of the role being viewed. A notification is kept for the role, not for one
device, so a volunteer who signs in after it was sent still finds it. Read marks belong to the volunteer.

While Greenlight is open, the same notification also appears as a notice across the top of the page for everyone it
is addressed to, and fades after a few seconds. The person who posted an announcement does not get the notice for
their own post. The bell is the record to check if a notice was missed.

Notices without a bell entry
    A robot inspector who has a team's checklist open is told when that team is queued for a practice match.
    A save that failed also shows a notice.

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
     - The qualification schedule is posted in Event Manager.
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
   * - All teams queued
     - A Queuer marks the last team of a match present, and the match is due to start within five minutes.
     - Lead Queuer, Queuer
   * - Issue raised
     - Someone raises an issue about a team for a working group: **Request**, then a **Look at a team** choice or
       **Ask the LRI for help**, or **Ask a CSA** on a checklist item. Pit Administration, the FTA, FTAA and the
       inspection roles can raise them. It names the group, the team and the person
       asking, and opens the issue. The reason is not included.
     - The group the issue is for: robot inspector issues go to the Robot Inspectors, Inspection Manager and LRI; LRI
       issues to the LRI; CSA issues to the CSA
   * - Reinspection requested
     - Someone requests a reinspection because a team modified its robot. Pre-playoff reinspection requests do not
       create a notification.
     - LRI, Robot Inspector
   * - Ready to resume
     - Someone marks a paused team **Ready to resume**. Not sent when the inspector marked it themselves.
     - The one inspector who was working the team, whatever role they are signed in as
   * - Asked to come to the field: robot inspector
     - The FTA or FTAA chooses **Request**, then **Come to the field**, then **Robot inspector**. The reason, if
       given, is shown with it.
     - Robot Inspector, Inspection Manager, LRI
   * - Asked to come to the field: LRI
     - The FTA or FTAA chooses **Request**, then **Come to the field**, then **LRI**.
     - LRI
   * - Asked to come to the field: CSA
     - The FTA or FTAA chooses **Request**, then **Come to the field**, then **CSA**.
     - CSA

Each issue, reinspection and field request makes its own notification, so asking twice sends two.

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
     - Schedule updated, Time to queue a match, Backup team, All teams queued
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
     - Ready to announce
   * - FTA, FTAA, Volunteer Coordinator, Test Area Manager, Event Admin
     - Nothing beyond the three above
