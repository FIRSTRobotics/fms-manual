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
   * - Event settings (unit system), the Inspector and CSA Slack channels, and the **New user** code
     - No
     - Yes
     - Yes
   * - **Inspectors** page, **Inspection durations** report, and the CSV exports of notes, the log and durations
     - No
     - No
     - Yes



Before inspections can start
----------------------------

Weights and dimensions are recorded in the event's **unit system** (imperial or metric). The Event Admin chooses it
in :ref:`Event setup <greenlight-event-admin>`. Event setup is finished before any other volunteer can use
*FIRST* Green Light, so inspectors find it already set. Until the first weight or dimension is recorded, it can be
changed under :ref:`Event settings <greenlight-event-settings>`.

When the event :ref:`checks teams in through *FIRST* Green Light <greenlight-event-settings>`, a team has to be checked in
before its inspection can be completed.

The Inspection page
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
waiting for a fix. A team with a reinspection waiting carries a **Reinspect** tag. A banner links to the checklist
items that are **waiting for a fix**. The Inspection Manager and LRI also see an **LRI items** link, to the
checklist items flagged for the LRI, and a **Flagged for LRI** tag on each team that has one.

The LRI can change the order of teams in 'Not started' state.

Pit numbers throughout the inspection pages are links. Selecting one opens the pit map with that team's pit
picked out, so an inspector can find the robot.

.. image:: images/inspection.png
   :width: 280
   :align: center
   :alt: The Inspection page as seen by the Inspection Manager

Working with a team (all three roles)
-------------------------------------

Select a team to open its inspection page. The card at the top shows the state, the pit, the inspector, when the
inspection was started, and how many items are left. Below it is the history of every change, with who made it and
when.

Check in
    Enter the robot weight, bumper weight and frame perimeter, then select **Check in**. **Total inspected
    weight** is optional: the weight of the robot with any extra mechanisms it can use.

Undo check-in
    A team checked in by mistake can be returned to **Not ready** with **Undo check-in**, in the **Measurements** card,
    while it is **Not started**. A reason is required. After all three measurements are in, the card folds up and shows
    them in a line.

Upcoming match
    If the team's first inspection is not finished, a warning on the team's page says so in two cases. In one, the
    team is due in a practice or qualification match soon. In the other, the match was due and has not been played.

Starting and pausing
    Check the team in before you start. After the team is checked in, the main button reads **Start inspection**. It
    reads **Continue inspection** after work has begun, and **Open checklist** after the checklist is done. When you
    press it on a team that is Not started, Paused or Ready to resume, it assigns the inspection to you, moves the
    team to In progress, and opens the checklist. If you open the checklist of a team that is already in progress,
    you do not take it from its inspector. While the team is in progress, **Pause** beside it stops the inspection to wait for the
    team.

Ready to resume
    When someone marks a team **Ready to resume**, the inspector who was working it gets a notice and a notification
    reading "Team 254 is ready to resume inspection." that opens the team's page. The inspector is not told if they
    marked it themselves.

Ask the LRI for help
    If an inspector needs help, choose **Add team issue**. Then choose the type **Ask the LRI for help**, pick the
    team and give a reason. This raises an issue for the LRI and sends every LRI an **Issue raised** notification naming the
    team, which opens the issue.

    The Inspection Manager and LRI work these issues from the **Issues** page. They use **Start** (which assigns the issue to
    them), **Complete** or **Dismiss**, each with an optional note, and **Reopen** for a completed issue.

Request reinspection
    When a team has modified its robot and needs it inspected again, request a reinspection in either of two ways.
    Choose **Add team issue**, then the type **Reinspection (robot modified)**. Or use **Request reinspection** in the
    **Reinspection** section of the team's inspection page. A reason is optional in both.

    Reinspection is offered only after the team has completed its first inspection. Until then, the form explains why
    it is unavailable. Only one such request can be open for a team at a time. A reinspection also appears on the
    **Issues** page as an issue for the robot inspectors.

    After the reinspection is done, anyone in the inspection roles completes it with **Approve reinspection** on the
    team's inspection page. A note is optional. A team that has not checked in at the event cannot be approved.

    A request sends a **Reinspection requested** notification to the LRI and the Robot Inspectors, which opens the
    team's page.

    The team's page under **Teams** (in the Event menu) lists every reinspection for that team, open or completed,
    with who asked, who approved it and when.

Pre-playoff reinspections
    Pre-playoff inspections typically occur as teams exit the field after their final match. **Request pre-playoff reinspection for all teams** queues a reinspection request
    for each team, and the requests are shown in match order. These reinspection requests do not send notifications.

    The Scorekeeper's **Pre-Playoff Inspection** report in Event Manager lists every team with its pre-playoff status,
    who recorded it and when, and the reason for a decline.

    A team can decline its pre-playoff inspection. Any inspection role records it on the team's behalf with
    **Decline** on the team's card, giving a reason if there is one. Only the Inspection Manager and LRI can take a decline back
    with **Undo decline**. The team returns to the state it would otherwise be in. A request the decline cancelled is
    waiting again. A team that had not yet been asked is requested the next time the request for all teams is used. The decline and the undo are both in the inspection
    log with who, when and why.

Issue management
    Issues from the FTA, FTAA, Pit Administration, the LRI, or another inspector for the robot inspectors appear on
    the **Issues** page, which lists them with the notes. Filter by **Group** to see only these. Any robot inspector can
    work any of them. Field calls from the FTA or FTAA appear as notices such
    as "Fran is asking for a robot inspector", followed by the reason when one was given. They also appear in the
    Inspector Slack channel.

Notes
    Robot Inspectors, the Inspection Manager and the LRI can read and write notes about a team, on the **Issues** page
    and on the team's page. Their notes are shared with the technical roles.

The robot inspection checklist
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The checklist shows the inspection items in sections, with how many items are left in total and in each section.
Each item can be in a state of:

* Unchecked
* Waiting for fix
* Checked
* Not applicable

Select **Checked** or **Waiting for fix** on an item. **Waiting for fix**
takes an optional note. It means that the robot failed that checklist item. **Unchecked** puts a finished item back.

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
Mentor each enter their initials, and the inspection moves to Inspected. A team must be checked in at pit admin before its inspection can be completed.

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
     - Robot Inspector, Inspection Manager and LRI for robot inspector issues; LRI only for LRI issues
     - Someone raises an issue for the robot inspectors or the LRI.
   * - Asked to come to the field
     - Robot Inspector, Inspection Manager and LRI when a robot inspector is asked; LRI only when the LRI is asked
     - The FTA or FTAA uses **Field call**.
   * - Ready to resume
     - The inspector who was working the team
     - Someone else marks a paused team **Ready to resume**.

The Inspection Manager does not receive **Reinspection requested** or the notifications meant only for the LRI. New
reinspections and LRI issues still show on the Reinspections tab and the Issues page. See
:ref:`What each role receives <greenlight-notification-roles>`.



Inspection Manager and LRI
--------------------------

These two roles also have:

Inspection log
    Under **Reports**. Every certification, reinspection and status change, filterable by team. It includes the
    history of issues raised to the robot inspectors and the LRI, including who took one over or released it. The LRI can download it with **Export CSV**.

Status
    The first entry in the menu. The Inspection Manager gets the full-screen
    :ref:`inspection status board <greenlight-inspection-status-board>`, and the LRI gets the mobile board.

New user
    Under **Event**. A QR code that signs a new volunteer in as a Robot Inspector. Have the volunteer scan it with
    their phone camera and enter a display name. The volunteer then lands on the Inspection page.

    The Inspection Manager and the LRI see the same code, and it works for everyone and as many times as needed. It
    is the same code printed on the Event Manager's **LRI Green Light Access** sheet.

    If the Event Admin revokes the code, or it has run out while access is still open, the next visit to the page
    creates a new one. After access has closed, the page says so and shows no code.

    .. warning::
        Show the code only to the people who must join. Anyone who sees it can join as a Robot Inspector until access
        ends. If it ends up somewhere it does not belong, ask the Event Admin to revoke it.

Settings
    **Event settings** sets the unit system. **Inspection settings** has two Slack channel
    settings. Enter a channel and save, or empty the field to stop posting. Changes take effect after the next data
    sync.

    Inspector Slack channel
        Receives requests for robot inspectors and the LRI: issues, calls to the field, and reinspection requests.
        It is how the LRI hears when *FIRST* Green Light is not open.

    CSA Slack channel
        Receives CSA issues and calls to the CSA.

    Posting is a courtesy on top of the notice in *FIRST* Green Light. If the venue has no internet the request is still
    made and the notice still appears; only the Slack post is missed.

LRI only
--------

Inspectors
    Lists every volunteer signed in as a Robot Inspector, and anyone else who has inspected a team. Each row gives the
    team and pit the person is inspecting now, and how many teams they have finished that are still Inspected. An inspector who
    has not started yet still has a row. Inspectors are listed by display name.

Inspection durations
    Under **Reports**. Lists each team's first inspection with when it was checked in and finished. It gives the overall time
    (check-in to certification, waiting and pauses included) and the active time (the stretches it was In progress).
    It also gives how many times an inspector took it up, and every inspector who took it up, worked its checklist
    or certified it. Sort by team number, longest overall or longest active. The page also gives how many are finished and under
    way, and the average times of the finished ones. **Export durations (CSV)** downloads it. Reinspections are not
    timed.

Export all notes (CSV)
    On the **LRI items** page. Downloads every inspection note.

Status map
    The LRI's **Status** entry opens a phone layout of the board: the pit map with the same colors and marks, the two
    progress values, and a **Legend** button that opens the key. Tap a pit to open that team. Below the map, **No
    recent progress** lists inspections that are in progress but have had no checklist progress for 15 minutes. It
    gives how long each has been idle, so the LRI can check on them.

.. _greenlight-inspection-status-board:

Inspection status board
-----------------------

The inspection status board is a page for a wall display or monitor in the inspection area. It does not require
a sign-in. Open ``/inspection-status`` on the *FIRST* Green Light address, or follow the **Inspection Status** link on the
*FIRST* Green Light sign-in pages. Add ``?map=`` followed by a pit map's id to choose which pit map it shows.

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
reinspection requests. The board shows only team numbers, names, pits, statuses and progress, never reasons or
notes. If the server cannot be reached, it shows **Disconnected** and keeps the last information it received.

.. _greenlight-inspection-multi-division:

Multi-division events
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

