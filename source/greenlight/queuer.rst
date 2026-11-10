.. _greenlight-queuer:

Queuer
======

The Lead Queuer and Queuer roles use the **Queue** page to record which teams are in the queue for each match, and
the **Alliance Selection** page to check in alliance representatives. Both roles open to the Queue page.

.. list-table::
   :header-rows: 1
   :widths: 50 25 25

   * - Task
     - Queuer
     - Lead Queuer
   * - See the queue and the schedule
     - Yes
     - Yes
   * - Mark teams present
     - Yes
     - Yes
   * - Change a practice lineup
     - Yes
     - Yes
   * - Add a practice match
     - No
     - Yes
   * - Check in alliance representatives
     - Yes
     - Yes
   * - Send a representative
     - No
     - Yes

A Lead Queuer's access link works once, so it identifies one person. Queuer links can be shared by the whole crew.

New user
--------

The Lead Queuer's menu has a **New user** entry, under **Event**. It shows a QR code that signs a new volunteer in as a Queuer. Have
the volunteer scan it with their phone camera, enter a display name, and they land on the Queue page.

The same code works for everyone and as many times as needed; it is not used up. It is created the first time any
Lead Queuer opens the page, and every later visit, by any Lead Queuer, shows the same code. It is also printed on the
Event Manager's **Lead Queuer Greenlight Access** sheet. Under the code are the link as text,
with a **Copy** button for sending it to someone who is not standing next to you, and the time the code stops
working, in the device's local time. That time is when access to the event ends.

If the Event Admin revokes the code, or it has run out while access is still open, the next visit to the page creates
a new one. Once access has closed the page says so and shows no code.

.. warning::
    Anyone who sees the code can join as a Queuer until access ends. Show it only to the people who should join, and
    ask the Event Admin to revoke it if it ends up somewhere it should not be.

The Queue page
--------------

The page title names the tournament level, for example *Queue - Qualification*. Under it are the schedule pace
(minutes ahead, minutes behind, or **On Time**) and the clock. When Event Manager is running on a simulated clock
for testing, the page follows it and shows a **Simulated time** tag. Tap the title to scroll back to the next
match.

.. image:: images/queue.png
   :width: 280
   :align: center
   :alt: The Queue page during qualification matches

Each match is a card. The strip across the top of the card says where the match is, in words:

* Queueing soon
* Now queueing
* Prestarted, Running, Waiting for commit
* Played, or Will be replayed

The strip also shows the estimated start time. The original scheduled time is under the match number. Cards
follow the estimated order, so a replay or a schedule change moves them. Scheduled breaks appear between matches
with their start time, length or end time, and a **Robots can load** tag when that applies.

The **Pit map** page, under the Event menu, shows where the queueing teams' pits are; see
:ref:`Shared pages <greenlight-using>`.

Recording teams present
-----------------------

Each card shows the three blue teams on the left and the three red teams on the right. Tap a team to cycle it
through three states:

1. Not present
2. Present (check mark)
3. **Human player only** (person icon), for a team that has only its human player at the queue

A team that has not checked in at the event has a flag and cannot be marked present. A message under the card
names it. A team checks in at the event with Pit Administration.

Both Lead Queuers and Queuers can record presence. Teams can be marked only while the match is **Queueing soon**
or **Now queueing**. Before that, and once the match has prestarted, the team buttons are read-only.

Practice matches
----------------

At the practice level, the lineup can be changed while a match is queueing: press and hold a team to open a team
picker, then choose a team by number. A replay runs the original lineup, so it cannot be edited.

The picker shows some teams greyed out with the reason on the tile:

* **Already in** a station, such as *Already in Red 2*: a team can hold only one station in a match. Remove it from
  that station first.
* **Not inspected**: a team that has not passed inspection cannot fill in, unless the event allows uninspected
  robots in practice matches. A team already in the match keeps its place. Send the team to inspection first.

If a change breaks either rule anyway, for example because another Queuer changed the match first, it is refused
with a message naming the team and station. The Lead Queuer
also has **Add practice match**, which adds an open-period match to the practice schedule. Lineups for the other
levels are managed in Event Manager.

When the Scorekeeper presses Prestart on a practice match, Event Manager shows its team dialog and takes control of
that match's lineup. The card then shows **Locked: the Scorekeeper is setting up this match**, long-pressing a team
no longer opens the picker, and a lineup change that was already in progress is refused with the message "The
Scorekeeper has the lineup open; it can only be changed at the field." Tell the Scorekeeper in person if a team
needs to change. The lock lifts when the Scorekeeper closes the dialog without prestarting. Once the match has
prestarted, the lineup stays locked for good. You can still mark teams present, including as human player only,
while a lineup is locked; Event Manager reads those marks when it prestarts. If Event Manager stops responding,
the lock lapses by itself after two minutes.

Notifications
-------------

Lead Queuers and Queuers receive each of these as a notice across the top of the page and as a notification in the
bell:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Notification
     - When
   * - Time to queue a match
     - A match reaches its queue time and is not already queueing. It is sent automatically, once for each match. The
       queue time follows the Lead Queuer's override when one is set.
   * - Schedule updated
     - The Scorekeeper edits the schedule in Event Manager. Edits within the same minute make one notification.
   * - Backup team
     - The Scorekeeper brings a backup team into a playoff match at prestart. The notification names the team and the
       match.
   * - All teams queued
     - A Queuer marks the last team of a match present, and the match is due to start within five minutes. Marking
       teams present is the action that creates it.

Selecting **Schedule updated** opens the Schedule page; the others open the Queue page. Queuers also receive the
notifications addressed to everyone, such as announcements; see
:ref:`What each role receives <greenlight-notification-roles>`.

Alliance Selection
------------------

.. image:: images/alliance-selection.png
   :width: 280
   :align: center
   :alt: The Alliance Selection page, listing teams with Check in buttons

The page lists every team with a **Check in** button. Tap it as each alliance representative arrives; tap again to
undo. The page opens two hours before the last qualification match was originally scheduled to start, and before
then it says when it will open. The Lead Queuer also has **Send a representative** once the page is open, which
requests that the alliance representatives come to the queue.
