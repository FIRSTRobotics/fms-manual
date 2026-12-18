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
   * - Move a match to **Queuing soon** or **Now queuing**, and undo it
     - No
     - Yes
   * - Check in alliance representatives
     - Yes
     - Yes
   * - Send a representative
     - No
     - Yes

A Lead Queuer's access link works once, so it identifies one person. Queuer links are reusable.

.. toctree::
   :hidden:

   queuing

Queuers record which teams are in the queue for each match on the **Queue** page. See
:ref:`Queuing <greenlight-queuing>`.

New User
--------

The Lead Queuer brings in Queuers with the **New user** QR code. See :ref:`New User <greenlight-new-user>`.

.. _greenlight-queuer-queue-times:

How Queue Times Are Worked Out
------------------------------

Every match has a queue time: when its teams are called to the queue. The Queue page, the pit display and the
notifications teams receive all use the same queue time, so they never disagree. The queue time follows the
schedule. When matches run early or late, it moves with them.

**The standard lead.** The event is configured with a **Max time from pit to field**, which is an estimate of
the number of minutes it takes for a team and robot to move from the most distant pit to the field.  To determine the lead time
for queuing, this value is added to the 
cycle time for two matches. With the default of 3 minutes and 8-minute cycles, that is 19 minutes.

**Queuing soon** starts five minutes before the queue time, and **Now queuing** at the queue time. When a match
waits for room (below), **Queuing soon** still starts five minutes before the time it would have queued.

**Breaks when robots cannot load.** During a break, such as an opening ceremony or speaker, robots cannot be 
loaded onto the field, so the
first two matches after it queue together. Their queue time is one cycle plus the pit to field time before the break
starts, while the last match before the break is being played. When the break opens the day, such as an opening
ceremony, the day's first two matches queue that long before the break, so the first match is loaded before it
starts. A break marked **Robots can load** does not change any queue times. A card whose queue time comes from a
break carries a **Before** tag, for example **Before Lunch**. Tap it to see the arithmetic.

**Room in the queue.** The field and its queue hold three matches at once: one on the field and two waiting. A
match is not called until the match three places ahead of it has started, even when its queue time
has passed. While it waits, its card says **Queuing soon – waiting for room**, and its teams are not yet told to
report. When the field frees up, the match is called then. This also keeps a backlog of overdue matches, such as
practice matches that were never played, from all showing **Now queuing** at once.

Notifications
-------------

Lead Queuers and Queuers receive each of these as a notice across the top of the page and as a notification in the
bell:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Notification
     - When
   * - Match is now queuing soon
     - *FIRST* Green Light moves a match to **Queuing soon** at its queue time. It is sent once for each match.
   * - Time to queue a match
     - A match reaches its queue time and is not already queuing, at an event whose queuers do not use Green Light. It
       is sent automatically, once for each match.
   * - Queue changed
     - A match that queues within the next hour is added, replayed or removed. Its queue time can also move 10 minutes
       or more since you were last told. One notification lists every change, such as *Qualification queue changed:
       Q12 about 10 min later; Q15 added; replay of Q9 added; Q20 removed.*
   * - Backup team
     - The Scorekeeper brings a backup team into a playoff match at prestart. The notification names the team and the
       match.
   * - Backup robot called in or removed
     - The Scorekeeper puts a backup robot into a playoff alliance, or takes it back out, in Alliance Selection. It
       names the team and the alliance.
   * - All teams queued
     - A Queuer marks the last team of a match present, and the match is due to start within five minutes. Marking
       teams present is the action that creates it.

Alliance Selection
------------------

.. image:: images/alliance-selection.png
   :width: 600
   :align: center
   :alt: The Alliance Selection page, listing teams with Check in buttons

This page takes attendance of teams participating in alliance select. Tap each team as each alliance
representative arrives. Tap it again to
undo. The page opens two hours before the last qualification match was originally scheduled to start. 
**Who can attend?** shows how many students and adults each team can send.

The Lead Queuer also has **Send a representative** when the page is open. It posts a priority team announcement
that asks teams that have not yet checked in for playoffs to send a representative. 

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

Entrance queuers receive **Match is now queuing soon**, **Time to queue a match**, **Queue changed**, **Backup team** and **All teams queued** for
their chosen fields, each labelled with the field. They cannot change lineups, add practice matches or work Alliance Selection.

Queue Display
~~~~~~~~~~~~~

The aggregator also serves a **Queue display** for a wall screen at the entrance. It needs no sign-in. Open
``/queue-display`` on the aggregator's address. Pick the fields the entrance queues (up to four), and select **Show
display**. The address remembers the choice, so bookmark it or make it the screen's start page.

Each field is a column
showing its next three matches to queue, with each team's check-in state. The screen needs a full-screen 1920x1080 window.

Finals queuers use new links from the finals event.
