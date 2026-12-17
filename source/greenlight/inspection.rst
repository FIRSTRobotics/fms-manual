.. _greenlight-inspection:

Inspection
==========

The Robot Inspector, Inspection Manager and LRI (Lead Robot Inspector) roles use the **Inspection** pages to track
every team's inspection. They also use them to complete the robot inspection checklist. The Inspection Manager
and LRI have additional pages to review the whole event.

.. list-table::
   :header-rows: 1
   :widths: 56 14 15 15

   * - Task
     - Robot Inspector
     - Inspection Manager
     - LRI
   * - See the Inspection page and open a team
     - Yes
     - Yes
     - Yes
   * - Check a team in, undo a check-in, and record measurements
     - Yes
     - Yes
     - Yes
   * - Start, pause and resume an inspection, work the checklist, certify
     - Yes
     - Yes
     - Yes
   * - Mark a paused team **Ready to resume**
     - Yes
     - Yes
     - Yes
   * - Work issues raised to the robot inspectors, and ask a CSA from a checklist item
     - Yes
     - Yes
     - Yes
   * - Ask the LRI for help
     - Yes
     - Yes
     - Yes
   * - Work issues raised to the LRI
     - No
     - Yes
     - Yes
   * - Request a reinspection when a team has modified its robot, and approve any reinspection
     - Yes
     - Yes
     - Yes
   * - Work the pre-playoff list: notes, **Mark completed**, **Decline**
     - Yes
     - Yes
     - Yes
   * - **Request pre-playoff reinspection for all teams** and **Undo decline**
     - No
     - Yes
     - Yes
   * - Read the notes the FTA, FTAA and CSA record
     - Yes
     - Yes
     - Yes
   * - **Status** board, **Inspection log** and **LRI items**
     - No
     - Yes
     - Yes
   * - Event settings (unit system), the **Inspector notifications** webhook, and the **New user** code
     - No
     - Yes
     - Yes
   * - **Inspectors** page, **Inspection durations** report, and the CSV exports of notes, the log and durations
     - No
     - No
     - Yes

The Event Admin and the FTA can also change event settings.

Before Inspections Can Start
----------------------------

Weights and dimensions are recorded in the event's **unit system** (imperial or metric). The Event Admin chooses it
in :ref:`Event Setup <greenlight-event-admin-setup>`. Until the first weight or dimension is recorded, it can be
changed under :ref:`Event Settings <greenlight-event-settings>`.

The Inspection Page
-------------------

The Inspection page has three tabs, each with a count of the work waiting in it:

**Inspections**
    Every team's first inspection, grouped by state. The count and bar across the top show how many teams are
    inspected. Select it to open **Details**, a key to the colors.
**Reinspections**
    The reinspections teams have asked for.
**Pre-playoff**
    The pre-playoff inspection list.

Teams are listed in groups, in this order:

.. list-table::
   :widths: 25 75

   * - Ready to resume
     - A paused team that has come back and is ready to continue. Listed in the order the teams came back.
   * - Not started
     - Checked in and waiting. Teams are listed in the order they became ready, unless the LRI has reordered the list.
   * - In progress
     - An inspector is working with the team.
   * - Paused
     - Started, then stopped to wait for the team. The team that has been paused longest is listed first.
   * - Inspected
     - Complete. A completed inspection can be reopened if it was marked in error.
   * - Not ready
     - The team has not yet been checked in for inspection.

Each row shows how long the team has been in its state, the inspector, and how many checklist items are left and
waiting for a fix. A banner links to the checklist
items that are **waiting for a fix**. The Inspection Manager and LRI also see an **LRI items** link, to the
checklist items flagged for the LRI.

The LRI can change the order of teams in 'Not started' state.

The LRI and Inspection Manager can also switch the **Not started** list between **Queue order** and **Least
complete first**. The second view sorts by checklist progress, such as *40% complete*, and hides the reorder
controls. It does not change the stored order. Each browser remembers the choice.

A team in the **Not ready** or **Paused** group has an **Asked if ready** button. Select it after you ask the team
whether it is ready, and enter what the team said under **What did the team say?** if you want to. The row then shows
*Asked if ready at* a time and the inspector's name. Until then it shows *Not asked if ready yet*. The inspection log
records each ask.

Once a qualification schedule exists, a team that is in no qualification match does not count as needing inspection.
It leaves the status board, the Not started list and the inspection counts.

.. image:: images/inspection.png
   :width: 280
   :align: center
   :alt: The Inspection page as seen by the Inspection Manager

Working with a Team (All Three Roles)
-------------------------------------

Select a team to open its inspection page. The card at the top shows the state, the pit, the inspector, when the
inspection was started, and how many items are left. A **Waiting on CSA** chip shows while a CSA issue for the team
is open or active. Below it is the history of every change, with who made it and when. The same page has **Asked if
ready** for a team that is **Not ready** or **Paused**.

Check in
    Enter the robot weight, bumper weight and frame perimeter, then select **Check in**. **Total inspected
    weight** is optional: the weight of the robot with any extra mechanisms it can use.

Undo check-in
    A team checked in by mistake can be returned to **Not ready** with **Undo check-in**, in the **Measurements** card,
    while it is **Not started**. A reason is required. After all three measurements are in, the card folds up and shows
    them in a line.

Upcoming match
    If a team's inspection is not finished, a warning appears on the team's page if they are due to play a match soon.

Starting and pausing
    Check the team in before you start. Then tap **Start inspection** to assign the inspection to you, move the
    team to In progress, and open the checklist. While the team is in progress, **Pause** stops the inspection.

Ready to resume
    When someone marks a team **Ready to resume**, the inspector who was working it gets a notice and a notification
    reading "Team 254 is ready to resume inspection."

Ask the LRI for help
    If an inspector needs help, choose **Add team issue**. Then choose the type **Ask the LRI for help**, pick the
    team and give a reason. This raises an issue for the LRI and sends every LRI an **Issue raised** notification naming the
    team.

    The Inspection Manager and LRI work these issues from the **Issues** page. They use **Start** (which assigns the issue to
    them), **Complete** or **Dismiss**, each with an optional note, and **Reopen** for a completed issue.

Request reinspection
    When a team has modified its robot and needs it inspected again, a reinspection recorded in either of two ways.
    Choose **Add team issue**, then the type **Reinspection (robot modified)**. Or use **Request reinspection** in the
    **Reinspection** section of the team's inspection page.

    Reinspection is offered only after the team has completed its first inspection. Until then, the form explains why
    it is unavailable. Only one such request can be open for a team at a time. A reinspection also appears on the
    **Issues** page as an issue for the robot inspectors.

    After the reinspection is done, anyone in the inspection roles completes it with **Approve reinspection** on the
    team's inspection page. If the team has not checked in at the event, *FIRST* Green Light asks you to confirm first.
    The form has an optional **New robot weight**. A weight replaces the recorded robot weight. If you leave it blank,
    the log notes that no new weight was collected. A weight above the recorded total inspected weight is refused,
    and the reinspection stays open. The team's page lists each weight under **Robot weight history**.

    A request sends a **Reinspection requested** notification to the LRI and the Robot Inspectors.

    The team's page under **Teams** (in the Event menu) lists every reinspection for that team, open or completed,
    with who asked, who approved it and when.

Pre-playoff reinspections
    Pre-playoff inspections typically occur as teams exit the field after their final match.
    **Request pre-playoff reinspection for all teams** queues a reinspection request
    for each team, and the requests are shown in match order. These reinspection requests do not send notifications.
    **Sort by** changes the list to **Final match** or **Team number**.

    The Scorekeeper's **Pre-Playoff Inspection** report in Event Manager lists every team with its pre-playoff status,
    who recorded it and when, and the reason for a decline.

    A team can decline its pre-playoff inspection. Any inspection role records it on the team's behalf with
    **Decline** on the team's card, giving a reason if there is one. Only the Inspection Manager and LRI can take a decline back
    with **Undo decline**. The team returns to the state it would otherwise be in. A request the decline cancelled is
    waiting again. A team that had not yet been asked is requested the next time the request for all teams is used. The decline and the undo are both in the inspection
    log with who, when and why.

Issue management
    Issues for the robot inspectors appear on the **Issues** page, which lists them with the notes. The FTA, FTAA,
    CSA, Scorekeeper, Pit Administration and the inspection roles can raise them. Any robot inspector can
    work any of them. Field calls from the FTA or FTAA appear as notices such
    as "Fran is asking for a robot inspector", followed by the reason when one was given. A webhook can also post
    them to a chat channel. See :ref:`Chat Notifications (Webhooks) <greenlight-webhooks>`.

Notes
    Robot Inspectors, the Inspection Manager and the LRI can read and write notes about a team, on the **Issues** page
    and on the team's page. Their notes are shared with the technical roles.

The Robot Inspection Checklist
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The checklist shows the inspection items in sections, with how many items are left in total and in each section.
Each item can be in a state of:

* Unchecked
* Waiting for fix
* Checked
* Not applicable

Select **Checked** or **Waiting for fix** on an item. **Waiting for fix**
takes an optional note. It means that the robot failed that checklist item. **Unchecked** puts a finished item back.

On the **Main breaker accessibility** item, **Waiting for fix** also flags the item for the LRI, and its note is
required. The item says so: *Waiting for fix on this item also flags it for the LRI.*

An item tagged **New** or **Changed** has a rule that is new or different this season. The **Inspection Process** item
reminds you to tell teams that they can ask for a different inspector, or ask the LRI to take part in their
inspection. The header shows **Waiting on CSA** while a CSA issue for the team is open or active. Notes on an item,
and on the inspection, hold up to 4000 characters and several lines.

.. image:: images/checklist.png
   :width: 280
   :align: center
   :alt: A team's inspection checklist with remaining items only

Each item has a log of changes. Choose **Remaining items only** to hide finished ones, or **Only items flagged for
the LRI** to see only those. A robot without pneumatics can be marked as such, which removes those items.

The weight and frame perimeter items show the value recorded at check-in and take the measurement on the item
itself. A correction made here has the same effect as one made on the team's page, and is recorded
in the history.

**Request help** on an item offers:

* **Flag for LRI**, when the item needs the LRI's attention. A note saying what to look at is required.
* **Ask a CSA**, which raises a CSA issue linked to that item, with an optional reason. The item then shows a chip
  such as *CSA: Active* that opens the issue. A CSA does not need access to the checklist, because the issue shows
  the item and its rule.

When every item is done, the checklist offers **Certify and complete inspection**. The Team Captain and Team
Mentor each enter their initials, and the inspection moves to Inspected. If the team has not checked in at the event
with Pit Administration, *FIRST* Green Light first asks you to confirm. Select **Continue anyway** or **Cancel**.

Notifications
-------------

Besides the notifications addressed to everyone, the inspection roles receive:

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * - Notification
     - Who receives it
     - Created when
   * - Reinspection requested
     - Robot Inspector, LRI
     - A reinspection is requested because a team modified its robot.
   * - Issue raised
     - Robot Inspector and LRI for robot inspector issues; LRI only for LRI issues
     - Someone raises an issue for the robot inspectors or the LRI.
   * - Asked to come to the field
     - Robot Inspector, Inspection Manager and LRI when a robot inspector is asked; LRI only when the LRI is asked
     - The FTA or FTAA uses **Field call**.
   * - Ready to resume
     - The inspector who was working the team
     - Someone else marks a paused team **Ready to resume**.
   * - Flagged for LRI
     - LRI
     - A checklist item stays flagged for the LRI. The first notification comes when the oldest flag is 15 minutes
       old. It gives the number of flags and the age of the oldest, and opens the flagged items.
   * - Team list changed
     - LRI, Inspection Manager
     - Teams join or leave the event. It names them. This happens at every event.

The Inspection Manager does not receive **Reinspection requested**, **Issue raised**, or the notifications meant only
for the LRI. New reinspections and issues still show on the Reinspections tab and the Issues page. See
:ref:`What Creates a Notification <greenlight-notification-events>`.



Inspection Manager and LRI
--------------------------

These two roles also have:

Inspection log
    Under **Reports**. Every certification, reinspection and status change, filterable by team. It includes the
    history of issues raised to the robot inspectors and the LRI, including who took one over or released it.
    The LRI can download it with **Export CSV**.

Status
    The Inspection Manager gets the full-screen
    :ref:`inspection status board <greenlight-inspection-status-board>`, and the LRI gets the mobile board.

New user
    Under **Event**. A QR code that signs a new volunteer in as a Robot Inspector. Have the volunteer scan it with
    their phone camera and enter a display name.

    .. warning::
        Show the code only to the people who must join. Anyone who sees it can join as a Robot Inspector until access
        ends. If it ends up somewhere it does not belong, ask the Event Admin to revoke it.

Settings
    **Event settings** sets the unit system. **Notifications** sets the **Inspector notifications** webhook, which
    posts requests for robot inspectors and the LRI to a chat channel. It is how the LRI hears when *FIRST* Green
    Light is not open. See :ref:`Chat Notifications (Webhooks) <greenlight-webhooks>`.

LRI Only
--------

Inspectors
    Lists every volunteer signed in as a Robot Inspector, and anyone else who has inspected a team. Each row gives the
    team and pit the person is inspecting now, and how many teams they have finished that are still Inspected. An inspector who
    has not started yet still has a row. Inspectors are listed by display name.

Inspection durations
    Under **Reports**. Lists each team's first inspection with when it was checked in and finished. It gives the overall time
    (check-in to certification, waiting and pauses included) and the active time (the stretches it was In progress).
    It also gives the checklist time, from the first checklist change to the last. It gives how many times an
    inspector took it up, and every inspector who took it up, worked its checklist or certified it. Sort by team
    number, longest overall, longest active or longest checklist. The page also gives how many are finished and
    under way, and the average times of the finished ones. **Export durations (CSV)** downloads it, with the checklist
    time after the active time. Reinspections are not timed.

Export all notes (CSV)
    On the **LRI items** page. Downloads every inspection note.

Event export
    The LRI can also use **Export**, under **Event**, to download the issues and notes the LRI can read, and the
    schedules. See :ref:`Export <greenlight-export>`.

.. _greenlight-inspection-status-board:

Inspection Status Board
-----------------------

The inspection status board is a page for a wall display or monitor in the inspection area. It does not require
a sign-in. Open ``/inspection-status`` on the *FIRST* Green Light address, or follow the **Inspection Status** link on the
*FIRST* Green Light sign-in pages.

The board shows:

* Across the top, how many checklist items are checked, and the number of teams inspected out of the total with a
  bar split by state. After every team has had its first inspection and pre-playoff inspections have been requested,
  the count becomes playoff inspections done out of those requested.
* The pit map, cropped to the pits, with each pit colored and badged by its team's inspection status. A bar
  along the bottom of each pit shows how much of its checklist is checked. A corner triangle shows that a group
  has work waiting on the team. It is lower left for the LRI, lower right for a CSA and upper right for the Robot
  Inspectors. A key below the map lists only what is in use. A team with a reinspection waiting is marked on its
  pit.
* Beside the map, the **Ready to resume** (when there are any), **Not started** and **Paused** lists, each with the
  team number, name, pit and how long the team has waited. Not started teams are in the order set on the
  Inspection page, including any reordering by the LRI. Long lists show the first teams and a count of the rest.
* **Pre-playoff inspections**, once any are requested: the teams still waiting, under a heading for each final
  qualification match.
* **Reinspection requests** that teams asked for, while any are waiting.

After every team is inspected, the map is colored by reinspection instead and the first three lists give way to the
reinspection requests.

.. _greenlight-inspection-multi-division:

Multi-Division Events
---------------------

.. note::
   This section covers what changes for inspection at a multi-division event. For how such an event is
   organized, see :ref:`Multi-Division Events <greenlight-multi-division>`.

At a multi-division event, inspection is per division and works as at a
single-field event. The only change is the address. The division's links and the **New user** code point at the
aggregator's front door, which passes the device through to the division.

* An Inspection Manager, LRI or Robot Inspector belongs to one division. Someone asked to help in another division
  needs a link from that division, and signs in there as a new person.
* The inspection status board for a division is under that division's path on the front door, for example
  ``https://gl.example.org/d/arc/inspection-status``, where ``arc`` is the division's event code in lower case.
* Finals inspection uses new links from the finals event.

