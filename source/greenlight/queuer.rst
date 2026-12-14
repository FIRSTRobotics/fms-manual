.. _greenlight-queuer:

Queuer
======

The Lead Queuer and Queuer roles use the **Queue** page to record which teams are in the queue for each match, and
the **Alliance Selection** page to check in alliance representatives. 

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

New User
--------

The Lead Queuer's menu has a **New user** entry, under **Event**. It shows a QR code that signs a new volunteer in as a Queuer.
Have the volunteer scan it with their phone camera and enter a display name. The volunteer then lands on the
Queue page.

The same code works for everyone and as many times as needed; it is not used up. It is also printed on the
Event Manager's **Lead Queuer Green Light Access** sheet. 

If the Event Admin revokes the code, or it has run out while access is still open, the next visit to the page creates
a new one. After access has closed, the page says so and shows no code.

.. warning::
    Show the code only to the people who should join. Anyone who sees it can join as a Queuer until access ends. If
    it ends up somewhere it should not be, ask the Event Admin to revoke it.

The Queue Page
--------------

The page title names the tournament level, for example *Queue - Qualification*. Under it are the schedule pace
(minutes ahead, minutes behind, or **On Time**) and the clock. Tap the title to scroll back to the next
match.

.. image:: images/queue.png
   :width: 280
   :align: center
   :alt: The Queue page during qualification matches

Each match is a card. The strip across the top of the card shows the scheduled start time, and where the match is:

* Queueing soon
* Now queueing
* Prestarted, Running, Waiting for commit
* Played, or Will be replayed

Cards follow the estimated order, so a replay or a schedule change moves them. Scheduled breaks appear between matches
with their start time, length or end time, and a **Robots can load** tag when that applies.

Recording Teams Present
-----------------------

Each card shows the blue alliance teams on the left and the red alliance teams on the right. Tap a team to cycle it
through three states:

1. Not present
2. Present (check mark)
3. **Human player only** (person icon), for a team that has only its human player at the queue

A team that has not checked in at the event has a flag, and a line under the card says so. By default such a team
cannot be marked present. If the Event Admin has turned off the check-in requirement, it can, and the flag stays. A
team checks in at the event with Pit Administration.

Both Lead Queuers and Queuers can record presence. Teams can be marked only while the match is **Queueing soon**
or **Now queueing**. Before that, and after the match has prestarted, the team buttons are read-only.

Practice Matches
----------------

At the practice level, you can change the lineup while a match is queueing. Press and hold a team to open a team
picker. Type or tap a team number, then select the check mark. The picker names the match and station. **Remove
team** leaves the station empty, which a practice match allows. After a change, a confirmation with **Undo** appears.

A team that takes the place of a scheduled team shows *for* and the scheduled team's number on its station. A team
put into an open station shows *Filler*.

The picker shows some teams greyed out with the reason on the tile:

* **Already in** a station, such as *Already in Red 2*: a team can hold only one station in a match. Remove it from
  that station first.
* **Not inspected**: a team that has not passed inspection cannot fill in, unless the event allows uninspected
  robots in practice matches. A team already in the match keeps its place. Send the team to inspection first.

A team that has not yet been in a practice match is marked *No practice match yet*.

A replay runs the original lineup, so it cannot be edited. A team that was bypassed at the start of the original
match is marked *Bypass* on the replay. A line under the match names it, because it must be bypassed again.

*FIRST* Green Light refuses a change that breaks either rule anyway, for example because another Queuer changed the match
first. The message names the team and station. Lineups for the other levels are managed in Event Manager.

The Lead Queuer also has **Add practice match**, above the board, which adds open-period matches to the practice
schedule. It asks **How many matches** (use **Fewer** and **More**) and lists when each **Would start**. It warns when
any would begin within five minutes of the end of the open period. Select **Add** *n* **matches**, or **Add** *n*
**matches anyway** after a warning.

When the Scorekeeper prestarts the match, the FMS takes control of
that match's lineup. The card then shows **Locked: the Scorekeeper is setting up this match**. A long press on a team
no longer opens the picker. *FIRST* Green Light refuses a lineup change that was already in progress, with the message "The
Scorekeeper has the lineup open; it can only be changed at the field."

Tell the Scorekeeper in person if a team needs to change. The lock lifts when the Scorekeeper closes the dialog
without prestarting. After the match has prestarted, the lineup stays locked for good. You can still mark teams present, including as human player only,
while a lineup is locked; Event Manager reads those marks when it prestarts. 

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
   * - Backup robot called in or removed
     - The Scorekeeper puts a backup robot into a playoff alliance, or takes it back out, in Alliance Selection. It
       names the team and the alliance.
   * - All teams queued
     - A Queuer marks the last team of a match present, and the match is due to start within five minutes. Marking
       teams present is the action that creates it.

**Schedule updated** opens the Schedule page; the others open the Queue page. Queuers also receive the
notifications addressed to everyone, such as announcements and a posted practice or qualification schedule; see
:ref:`What Each Role Receives <greenlight-notification-roles>`.

Alliance Selection
------------------

.. image:: images/alliance-selection.png
   :width: 280
   :align: center
   :alt: The Alliance Selection page, listing teams with Check in buttons

The page lists every team with a **Check in** button. Tap it as each alliance representative arrives. Tap it again to
undo. The page opens two hours before the last qualification match was originally scheduled to start, and before
then it says when it opens. **Who can attend?** shows how many students and adults each team can send.

The Lead Queuer also has **Send a representative** when the page is open. It posts a priority team announcement
that asks teams that have not yet checked in for playoffs to send a representative. The page shows when and by whom
teams were last called.

.. _greenlight-queuer-multi-division:

Multi-Division Events
---------------------

.. note::
   This section covers what changes for queuing at a multi-division event. For how such an event is
   organized, see :ref:`Multi-Division Events <greenlight-multi-division>`. For what pooled volunteers see, see
   :ref:`What Pooled Volunteers See <greenlight-multi-division-pooled>`.

A multi-division event queues in one of two ways, and can use both.

A Queuing Team per Field
~~~~~~~~~~~~~~~~~~~~~~~~

The Lead Queuer and Queuers belong to one division and work as at a single-field event. Their links, and the Lead
Queuer's **New user** code, point at the aggregator's front door, which passes them through to the division.
Queue control, practice lineups, **Add practice match** and Alliance Selection stay with each division's Lead Queuer.

Entrance Queuers
~~~~~~~~~~~~~~~~

An **entrance queuer** works an entrance that serves two or more fields. They sign in on the aggregator with a link
from the aggregator's Event Admin.

1. On first sign-in, choose the fields you are working and select **Save fields**. Nothing shows until at least one
   field is chosen. Select **Change fields** at the top of the page to change them when you move.
2. The **Entrance queue** page combines the chosen fields' queues in queue-time order. Each card names its field in
   the strip.
3. Tap a team to mark it present, as on the Queue page. The mark goes to that field's division.

Entrance queuers receive **Time to queue a match**, **Backup team** and **All teams queued** for their chosen fields,
each labelled with the field. They cannot change lineups, add practice matches or work Alliance Selection.

Queue Display
~~~~~~~~~~~~~

The aggregator also serves a **Queue display** for a wall screen at the entrance. It needs no sign-in. Open
``/queue-display`` on the aggregator's address. Pick the fields the entrance queues (up to four), and select **Show
display**. The address remembers the choice, so bookmark it or make it the screen's start page.

Each field is a column
showing its next three matches to queue, with each team's check-in state. The screen needs a full-screen 1920x1080 window
and says so when the window is smaller.

Finals queuers use new links from the finals event.
