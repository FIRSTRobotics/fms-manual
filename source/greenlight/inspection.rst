.. _greenlight-inspection:

Inspection
==========

The Robot Inspector, Inspection Manager and LRI (Lead Robot Inspector) roles use the **Inspection** pages to track
every team's inspection and to complete the checklist. All three open to the Inspection page. The Inspection Manager
and LRI have additional pages for reviewing the whole event.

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
     - No
     - No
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

Menu
----

The inspection roles' menu starts with **Status** (Inspection Manager and LRI), **Inspection**, **Issues** and,
for the LRI, **Inspectors**. The Inspection Manager and LRI also have a **Reports** group holding the **Inspection
log** and, for the LRI, **Inspection durations**, and a **Settings** group holding **Event settings** and
**Inspection settings**. **New user** is under the **Event** group.

Before inspections can start
----------------------------

The event's **unit system** (imperial or metric) must be saved first, because weights and dimensions are recorded
in it. Until then the Inspection page says that inspections cannot begin, and the Inspection Manager, LRI or Event
Admin sets it under :ref:`Event settings <greenlight-event-admin>`. A team also has to be checked in at the event
before its inspection can be completed.

The Inspection page
-------------------

The Inspection page has three tabs, each with a count of the work waiting in it:

**Inspections**
    Every team's first inspection, grouped by state.
**Reinspections**
    Every reinspection waiting (see :ref:`Reinspections <greenlight-inspection-reinspections>`).
**Pre-playoff**
    The pre-playoff inspection list (see :ref:`Pre-playoff inspection <greenlight-inspection-preplayoff>`).

Choosing **Inspection** in the menu opens the tab that has work: Inspections while any team is uninspected, then
Pre-playoff once it has teams to do, then Reinspections. On a phone the tabs read *Inspect*, *Reinspect* and
*Pre-playoff*.

The Inspections tab shows the number of teams inspected out of the total, above a bar split by state. **Details**
opens a key naming each state and its count. Teams are listed in groups, in this order:

.. list-table::
   :widths: 25 75

   * - Ready to resume
     - A paused team that has come back and is ready to continue. Listed in the order the teams came back.
   * - Not started
     - Checked in and waiting. Teams are listed in the order they became ready, unless the LRI has reordered the list
       (see :ref:`Reordering the Not started list <greenlight-inspection-reorder>`).
   * - In progress
     - An inspector is working with the team.
   * - Paused
     - Started, then stopped to wait for the team.
   * - Inspected
     - Complete. A completed inspection can be reopened if it was marked in error.
   * - Not ready
     - The team has not yet been checked in for inspection.

Each row shows how long the team has been in its state, the inspector, and how many checklist items are left and
waiting for a fix. A team with a reinspection waiting carries a **Reinspect** tag. A banner links to the checklist
items that are **waiting for a fix**. The Inspection Manager and LRI also see an **LRI items** link, to the
checklist items flagged for the LRI, and a tag on each team that has one.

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
    weight** is optional: the weight of the robot with any extra mechanisms it may use. It cannot be less than the
    robot weight, and is taken to be the robot weight when left blank. Once the team is checked in, the
    measurements fold into a **Measurements** drawer that shows them in one line; open it to correct one with
    **Save measurements**. The change is recorded in the history.

Undo check-in
    A team checked in by mistake can be returned to **Not ready** with **Undo check-in** while it is **Not
    started**. A reason is required, and is kept in the history.

Starting and pausing
    A team cannot be started before it is checked in. Once it is, the main button reads **Start inspection**
    (or **Continue inspection** once work has begun, and **Open checklist** once the checklist is done). Pressing
    it on a team that is Not started, Paused or Ready to resume assigns the inspection to you, moves the team to
    In progress, and opens the checklist. Opening the checklist of a team that is already in progress does not take
    it from its inspector. While the team is in progress, **Pause** beside it stops the inspection to wait for the
    team.

Other changes of state
    Buttons offer only the changes that make sense for the team's state:

    * In progress: **Return to queue** puts the team back in Not started.
    * Paused: **Mark ready to resume** when the team is back, usually at the inspection table, or **Return to
      queue**.
    * Ready to resume: **Back to paused** if the team leaves again, or **Return to queue**.
    * Inspected: **Reopen inspection** puts the team back in progress.

    Marking a team **Ready to resume** tells the inspector who was working it, with a notice and a notification
    reading "Team 254 is ready to resume inspection." that opens the team's page. They are not told if they marked
    it themselves. An inspector who finds the team in its pit can resume straight from Paused.

Ask the LRI for help
    If a Robot Inspector needs help, choose **Request**, then **Ask the LRI for help**, pick the team and give a reason.
    This raises an issue for the LRI and sends every LRI an **Issue raised** notification naming the team, which
    opens the issue. It is also posted to the Inspector Slack channel if one is set up. The LRI and Inspection
    Manager work these issues themselves, so they are not offered **Ask the LRI for help**.
    They work it from the **Issues** page: **Start** (which assigns the issue to them), **Complete**, or **Dismiss**,
    each with an optional note, and **Reopen** for a completed issue.

Request reinspection
    When a team has modified its robot and needs it inspected again, choose **Request**, then **Reinspection (robot
    modified)**, or use **Request reinspection** in the **Reinspection** section of the team's inspection page. A
    reason is optional in both. Reinspection is offered only once the team has completed its first inspection;
    until then the Request menu explains why it is unavailable. Only one such request can be open for a team at a
    time. Pit Administration can ask too. The FTA and FTAA do not ask for reinspections; they raise a robot
    inspector issue. Anyone in the inspection roles approves a waiting reinspection with **Approve reinspection** on
    the team's inspection page when it is done, with an optional note. The team must be checked in.

    A request sends a **Reinspection requested** notification to the LRI and the Robot Inspectors, which opens the
    team's page. The Inspection Manager does not receive it. **Request pre-playoff reinspection for all teams** does
    not send notifications.

    The team's page under **Teams** (in the Event menu) lists every reinspection for that team, open or completed,
    with who asked, who approved it and when.

Robot inspector issues
    Issues from the FTA, FTAA, Pit Administration or another inspector asking for a robot inspector appear on the
    **Issues** page, which lists them with the notes. Filter by **Group** to see only these. Any robot inspector can
    work any of them, in the same way as an LRI issue. Each new one sends an **Issue raised** notification to the Robot
    Inspectors, Inspection Manager and LRI. Calls to the field from the FTA or FTAA appear as notices such
    as "Fran is asking for a robot inspector", followed by the reason when one was given, and in the Inspector Slack
    channel.

Notes
    Robot Inspectors, the Inspection Manager and the LRI can read and write notes about a team, on the **Issues** page
    and on the team's page. Their notes are shared with the technical roles; only the FTA can mark a note private.

The checklist
~~~~~~~~~~~~~

The checklist shows the inspection items in sections, with how many items are left in total and in each section.
Each item is one of:

* Unchecked
* Waiting for fix
* Checked
* Not applicable

Each state has its own color and mark. Select **Checked** or **Waiting for fix** on an item; **Waiting for fix**
takes an optional note. **Unchecked** puts a finished item back.

.. image:: images/checklist.png
   :width: 280
   :align: center
   :alt: A team's inspection checklist with remaining items only

Each item has a log of changes. Choose **Remaining items only** to hide finished ones, or **Only items flagged for
the LRI** to see just those. A robot without pneumatics can be marked as such, which removes those items.

The weight and frame perimeter items show the value recorded at check-in and take the measurement on the item
itself. Such an item cannot be checked until it has a value, and the inspection cannot be certified until every
measurement is recorded. Correcting a value here is the same as correcting it on the team's page, and is recorded
in the history.

**Request help** on an item offers:

* **Flag for LRI**, when the item needs the LRI's attention. A note saying what to look at is required.
* **Ask a CSA**, which raises a CSA issue linked to that item, with an optional reason. The item then shows a chip
  such as *CSA: Active* that opens the issue. A CSA does not need access to the checklist, because the issue shows
  the item and its rule.

When every item is done, the checklist offers **Certify and complete inspection**. The Team Captain and Team
Mentor each enter their initials, and the inspection moves to Inspected. A short celebration covers the screen for
ten seconds; tap anywhere, or press Escape or Enter, to close it sooner.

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
     - The FTA or FTAA uses **Request**, then **Come to the field**.
   * - Ready to resume
     - The inspector who was working the team
     - Someone else marks a paused team **Ready to resume**.

The Inspection Manager does not receive **Reinspection requested** or the notifications meant only for the LRI. New
reinspections and LRI issues still show on the Reinspections tab and the Issues page. See
:ref:`What each role receives <greenlight-notification-roles>`.

.. _greenlight-inspection-reinspections:

Reinspections
-------------

The Reinspections tab lists every reinspection waiting, in the order asked. The kind of each is named:
*Pre-playoff* for those from the pre-playoff request, and *Team request* for those asked because a team modified
its robot. A team request shows who asked and when; a pre-playoff one shows the team's final qualification match,
its alliance and start time instead. Use the filter to show **All**, **Pre-playoff** or **Team request**; each
shows how many are waiting. A team can have one of each waiting at the same time. Waiting team requests also show
on the inspection status board, with a mark on the team's pit. The board shows the team, the pit and the kind, but
never the reason.

.. _greenlight-inspection-preplayoff:

Pre-playoff inspection
----------------------

The Pre-playoff tab lists the teams whose pre-playoff reinspection has been requested, ordered by final
qualification match, then red before blue, then team number. Each shows its final match, alliance and start time.
Any inspection role can save **Inspector notes** for a team, select **Mark completed**, or **Reopen** a completed
one.

The Inspection Manager and LRI have **Request pre-playoff reinspection for all teams**, which asks for all of them
at once and reports how many were newly requested, already requested, skipped because the team has not finished
its first inspection, or skipped because the team declined.

A team may decline its pre-playoff inspection. Any inspection role records it on the team's behalf with
**Decline** on the team's card, giving a reason if there is one. The team moves to its own *Declined* list, which
shows who recorded the decline, when, and why. A declined team counts as done: it is no longer waiting on the
Reinspections tab, the Inspections tab or the inspection status board, and the request for all teams skips it. A
team can decline until its reinspection is completed. If a request for the team is waiting, the decline cancels
it; a reinspection the team asked for because it modified its robot is not affected. A reinspection is approved in
one step, so it is never partly done: if it is approved just before the decline is recorded, the decline is
refused and the list reloads.

Only the Inspection Manager and LRI can take a decline back with **Undo decline**. The team returns to the state
it would otherwise be in: a request the decline cancelled is waiting again, and a team that had not yet been asked
is requested the next time the request for all teams is used. The decline and the undo are both in the inspection
log with who, when and why.

Inspection Manager and LRI
--------------------------

These two roles also have:

Inspection log
    Under **Reports**. Every certification, reinspection and status change, filterable by team. It includes the
    history of issues raised to the robot inspectors and the LRI. The LRI can download it with **Export CSV**.

LRI items
    Checklist items that inspectors have flagged for the LRI. Selecting one opens the team's checklist showing only
    its flagged items.

Status
    The first entry in the menu. The Inspection Manager gets the full-screen
    :ref:`inspection status board <greenlight-inspection-status-board>`; the LRI gets the
    :ref:`phone version <greenlight-inspection-status-phone>`.

New user
    Under **Event**. A QR code that signs a new volunteer in as a Robot Inspector. Have the volunteer scan it with
    their phone camera and enter a display name; they land on the Inspection page.

    The Inspection Manager and the LRI see the same code, and it works for everyone and as many times as needed. It
    is the same code printed on the Event Manager's **LRI Greenlight Access** sheet. It is created the first time
    either of them opens the page. Under the code are the link as text, with a **Copy** button, and the time the
    code stops working, in the device's local time. That time is when access to the event ends.

    If the Event Admin revokes the code, or it has run out while access is still open, the next visit to the page
    creates a new one. Once access has closed the page says so and shows no code.

    .. warning::
        Anyone who sees the code can join as a Robot Inspector until access ends. Show it only to the people who
        should join, and ask the Event Admin to revoke it if it ends up somewhere it should not be.

Settings
    **Event settings** sets the unit system, as the Event Admin can. **Inspection settings** has two Slack channel
    settings. Enter a channel and save, or empty the field to stop posting. Changes take effect after the next data
    sync.

    Inspector Slack channel
        Receives requests for robot inspectors and the LRI: issues, calls to the field, and reinspection requests.
        It is how the LRI hears when Greenlight is not open.

    CSA Slack channel
        Receives CSA issues and calls to the CSA.

    Posting is a courtesy on top of the notice in Greenlight. If the venue has no internet the request is still
    made and the notice still appears; only the Slack post is missed.

LRI only
--------

Inspectors
    Lists every volunteer signed in as a Robot Inspector, and anyone else who has inspected a team, with the team
    and pit each is inspecting now and how many teams they have finished that are still Inspected. An inspector who
    has not started yet still has a row. Inspectors are listed by display name.

Inspection durations
    Under **Reports**. Lists each team's first inspection with when it was checked in and finished, the overall time
    (check-in to certification, waiting and pauses included), the active time (the stretches it was In progress),
    how many times an inspector took it up, and every inspector who took it up, worked its checklist or certified
    it. Sort by team number, longest overall or longest active. The page also gives how many are finished and under
    way, and the average times of the finished ones. **Export durations (CSV)** downloads it. Reinspections are not
    timed.

Export all notes (CSV)
    On the **LRI items** page. Downloads every inspection note.

Clearing a flag
    The LRI can clear a flag on a checklist item once it has been looked at.

.. _greenlight-inspection-reorder:

Reordering the Not started list
    The LRI decides which waiting team an inspector should take next. On the Inspections tab, each team under **Not
    started** has three buttons: **Move to the top**, **Move up** and **Move down**. They are ordinary buttons, so
    they work by keyboard and by touch, and each one names its team for a screen reader. Greenlight announces each
    change, for example "Team 254 moved to position 1 of 6."

    The Robot Inspectors and the Inspection Manager see the LRI's order, and see it change as soon as the LRI moves a
    team. They cannot change it. The inspection status board's Not started list shows the same order.

    Teams the LRI has not moved stay in the order they became ready. A team that becomes ready after the LRI has
    reordered the list goes to the end. A team that starts inspection leaves the list, and the others keep their order.
    A team returned to **Not started** goes to the end, wherever it stood before. Teams that are **Ready to resume**
    are listed separately, ahead of this list.

    If another LRI changes the list while you are reordering it, Greenlight shows the latest order and asks you to try
    again.

.. _greenlight-inspection-status-board:

Inspection status board
-----------------------

The inspection status board is a page for a wall display or monitor in the inspection area. It does not require
signing in. Open ``/inspection-status`` on the Greenlight address, or follow the **Inspection Status** link on the
Greenlight sign-in pages. Add ``?map=`` followed by a pit map's id to choose which pit map it shows.

The board shows:

* Across the top, how many checklist items are checked, and the number of teams inspected out of the total with a
  bar split by state. Once every team has had its first inspection and pre-playoff inspections have been requested,
  the count becomes playoff inspections done out of those requested.
* The pit map, cropped to the pits, with each pit colored and badged by its team's inspection status, and a bar
  along the bottom of each pit showing how much of its checklist is checked. A corner triangle shows that a group
  has work waiting on the team: lower left for the LRI, lower right for a CSA, upper right for the Robot
  Inspectors. A key below the map lists only what is in use. A team with a reinspection waiting is marked on its
  pit.
* Beside the map, the **Ready to resume** (when there are any), **Not started** and **Paused** lists, each with the
  team number, name, pit and how long the team has waited. Not started teams are in the order set on the
  Inspection page, including any reordering by the LRI. Long lists show the first teams and a count of the rest.
* **Pre-playoff inspections**, once any are requested: the teams still waiting, under a heading for each final
  qualification match.
* **Reinspection requests** that teams asked for, while any are waiting.

Once every team is inspected, the map is colored by reinspection instead and the first three lists give way to the
reinspection requests. The board shows only team numbers, names, pits, statuses and progress, never reasons or
notes. If the server cannot be reached, it shows **Disconnected** and keeps the last information it received.

.. _greenlight-inspection-status-phone:

Status on a phone (LRI)
~~~~~~~~~~~~~~~~~~~~~~~

The LRI's **Status** entry opens a phone layout of the board: the pit map with the same colors and marks, the two
progress values, and a **Legend** button that opens the key. Tap a pit to open that team. Below the map, **No
recent progress** lists inspections that are in progress but have had no checklist progress for 15 minutes, with
how long each has been idle, so the LRI can check on them.
