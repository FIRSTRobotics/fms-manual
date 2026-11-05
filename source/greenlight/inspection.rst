.. _greenlight-inspection:

Inspection
==========

The Robot Inspector, Inspection Manager and LRI roles use the **Inspection** pages to track every team's
inspection and to complete the checklist. All three open to the Inspection dashboard. The Inspection Manager and LRI
have additional pages for reviewing the whole event.

.. list-table::
   :header-rows: 1
   :widths: 56 14 15 15

   * - Task
     - Robot Inspector
     - Inspection Manager
     - LRI
   * - See the dashboard and open a team
     - Yes
     - Yes
     - Yes
   * - Check a team in and record measurements
     - Yes
     - Yes
     - Yes
   * - Change status, work the checklist, certify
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
   * - Pre-playoff inspection, including **Request pre-playoff reinspection for all teams**
     - No
     - Yes
     - Yes
   * - Record that a team declines its pre-playoff inspection (**Decline**)
     - Yes
     - Yes
     - Yes
   * - Take a decline back (**Undo decline**)
     - No
     - Yes
     - Yes
   * - Read the notes the FTA, FTAA and CSA record
     - Yes
     - Yes
     - Yes
   * - Inspection log and **Flagged for LRI**
     - No
     - Yes
     - Yes
   * - Event settings (unit system)
     - No
     - Yes
     - No
   * - The Inspector and CSA Slack channels
     - No
     - Yes
     - Yes
   * - Export all inspection notes
     - No
     - No
     - Yes

Before inspections can start
----------------------------

The event's **unit system** (imperial or metric) must be saved first, because weights and dimensions are recorded
in it. Until then the Inspection page says that inspections cannot begin, and the Inspection Manager or Event
Admin sets it under :ref:`Event settings <greenlight-event-admin>`. A team also has to be checked in at the event
before its inspection can be completed.

The dashboard
-------------

The Inspection page shows the number of teams inspected out of the total, with the teams grouped by status:

.. list-table::
   :widths: 25 75

   * - Not ready
     - The team has not yet been checked in for inspection.
   * - Needs inspection
     - Checked in and waiting. Teams are listed in the order they became ready, unless the LRI has reordered the list
       (see :ref:`Reordering the Needs inspection list <greenlight-inspection-reorder>`).
   * - In progress
     - An inspector is working with the team.
   * - Paused
     - Started, then stopped to wait for something.
   * - Inspected
     - Complete. A completed inspection can be put back to In progress if it was marked in error.

Banners at the top show how many checklist items are **waiting for a fix**, and how many reinspections and LRI
flags are waiting. Greenlight also warns when a team's match is about to start, or is overdue, and the team has not
finished its first inspection.

.. image:: images/inspection.png
   :width: 280
   :align: center
   :alt: The Inspection dashboard as seen by the Inspection Manager

Working with a team (all three roles)
-------------------------------------

Select a team to open its inspection page. It shows the status, the inspector, and the history of every change
with who made it and when.

Check in
    Enter the robot weight, bumper weight and frame perimeter, then check the team in. Measurements can be
    corrected later with **Save measurements**; the change is recorded in the history.

Change status
    Choose one of the offered statuses and add an optional note. Only valid changes are offered.

Ask the LRI for help
    If a Robot Inspector needs help, choose **Request**, then **Ask the LRI for help**, pick the team and give a reason.
    This raises an issue for the LRI and sends every LRI an **Issue raised** notification naming the team, which
    opens the issue. It is also posted to the Inspector Slack channel if one is set up. The LRI and Inspection
    Manager work these issues themselves, so they are not offered **Ask the LRI for help**.
    They work it from the **Issues** page: **Start** (which assigns the issue to them), **Complete**, or **Dismiss**,
    each with an optional note, and **Reopen** for a completed issue.

Request reinspection
    When a team has modified its robot and needs it inspected again, choose **Request**, then **Reinspection (robot
    modified)**, or use **Request reinspection** on the team's page. The Request button asks for a reason; the form
    on the team's page does not. The team must already
    have finished its first inspection, and only one such request can be open for a team at a time. The Pit
    Administration role can ask too. The FTA and FTAA do not ask for reinspections; they raise a robot inspector
    issue. The request appears in **Reinspections**, and anyone in the inspection roles approves it with **Approve
    reinspection** on the team's page when it is done. The team must be checked in.

    A request sends a **Reinspection requested** notification to the LRI and the Robot Inspectors, which opens the
    team's page. The Inspection Manager does not receive it. **Request pre-playoff reinspection for all teams** does
    not send notifications.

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

On a team that is waiting or paused, the checklist button reads **Start inspection** (or **Continue inspection** once
work has begun). Pressing it assigns the inspection to you and moves the team to In progress, with your name, on the
dashboard and the team's page. Opening the checklist of a team that is already in progress does not take it from its
inspector.

**Open checklist** shows the inspection items in sections. Each item is one of:

* Unchecked
* Waiting for fix
* Checked
* Not applicable

.. image:: images/checklist.png
   :width: 280
   :align: center
   :alt: A team's inspection checklist with remaining items only

Each item has an optional note and a log of changes. Choose **Remaining items only** to hide finished ones. A robot
without pneumatics can be marked as such, which removes those items. When an item needs the LRI's attention, **Flag
for LRI** requires a note saying what to look at.

When an item needs a CSA, **Ask a CSA** raises a CSA issue linked to that item, with an optional reason. The item
then shows a chip such as *CSA: Active* that opens the issue. A CSA does not need access to the checklist, because
the issue shows the item and its rule.

When every item is done, the team page offers **Certify and complete inspection**. The Team Captain and Team
Mentor each enter their initials, and the inspection moves to Inspected.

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

The Inspection Manager does not receive **Reinspection requested** or the notifications meant only for the LRI. New
reinspections and LRI issues still show on the Reinspections and Issues pages. See
:ref:`What each role receives <greenlight-notification-roles>`.

Inspection Manager and LRI
--------------------------

These two roles also have:

Pre-playoff inspection
    Lists teams as *Ready to reinspect*, *Final match not played yet* or *Completed*, based on each team's final
    qualification match. **Request pre-playoff reinspection for all teams** asks for all of them at once and
    reports how many were newly requested, already requested, skipped because the team has not finished its
    first inspection, or skipped because the team declined. Each team's inspector notes can be saved, and the
    team marked **Completed** or reopened.

    A team may decline its pre-playoff inspection. Any inspection role records it on the team's behalf with
    **Decline** on the team's card, giving a reason if there is one. The team moves to its own *Declined* list,
    which shows who recorded the decline, when, and why. A declined team counts as done: it is no longer waiting
    on the Reinspections page, the dashboard or the inspection status board, and the request for all teams skips
    it. A team can decline until its reinspection is completed. If a request for the team is waiting, the decline
    cancels it; a reinspection the team asked for because it modified its robot is not affected. A reinspection is
    approved in one step, so it is never partly done: if it is approved just before the decline is recorded, the
    decline is refused and the list reloads.

    Only the Inspection Manager and LRI can take a decline back with **Undo decline**. The team returns to the
    state it would otherwise be in: a request the decline cancelled is waiting again, and a team that had not yet
    been asked is requested the next time the request for all teams is used. The decline and the undo are both
    in the inspection log with who, when and why.

Reinspections
    Lists every reinspection waiting, in the order asked. The kind of each is named: *Pre-playoff* for those from
    the request above, and *Team request* for those asked because a team modified its robot. Use the filter to
    show **All**, **Pre-playoff** or **Team request**; each shows how many are waiting. A team can have one of each
    waiting at the same time. Waiting reinspections also show on the inspection status board, with a mark on the
    team's pit, whether or not every team has been inspected. The board shows the team, the pit and the kind, but
    never the reason.

Inspection log
    Every certification, reinspection and status change, filterable by team. It includes the history of issues
    raised to the robot inspectors and the LRI.

Flagged for LRI
    Checklist items that inspectors have flagged.

Inspection status board
-----------------------

The inspection status board is a page for a wall display or monitor in the inspection area. It does not require
signing in. Open ``/inspection-status`` on the Greenlight address, and add ``?map=`` followed by a pit map's id to
choose which pit map it shows.

The board shows:

* The number of teams inspected out of the total, with a progress bar.
* The pit map, cropped to the pits, with each pit coloured and badged by its team's inspection status. A key below the
  map lists only the statuses that are in use. A team with a reinspection waiting is marked on its pit.
* The **Waiting** and **Paused** lists beside the map, each with the team number, name, pit and how long the team has
  waited. Waiting teams are in the order set on the dashboard, including any reordering by the LRI. Long lists show
  the first teams and a count of the rest.

Once every team is inspected, the lists are replaced by the reinspections that are waiting, each tagged *Pre-playoff* or
*Team request*. The board shows only team numbers, names, pits and statuses, never reasons or notes. If the server
cannot be reached, it shows **Disconnected** and keeps the last information it received.

Inspection Manager and LRI: New user
------------------------------------

The **New user** entry in the menu shows a QR code that signs a new volunteer in as a Robot Inspector. Have the
volunteer scan it with their phone camera and enter a display name; they land on the Inspection page.

The Inspection Manager and the LRI see the same code, and it works for everyone and as many times as needed. It is
created the first time either of them opens the page. Under the code are the link as text, with a **Copy** button, and
the time the code stops working, in the device's local time. That time is when access to the event ends.

If the Event Admin revokes the code, or it has run out while access is still open, the next visit to the page creates
a new one. Once access has closed the page says so and shows no code.

.. warning::
    Anyone who sees the code can join as a Robot Inspector until access ends. Show it only to the people who should
    join, and ask the Event Admin to revoke it if it ends up somewhere it should not be.

Inspection Manager only
-----------------------

The Inspection Manager has **Settings** in the menu, to set the unit system. The Event Admin can too.

Inspection Manager and LRI: Slack channels
------------------------------------------

The **Inspection settings** page has two Slack channel settings. Enter a channel and save, or empty the field to stop
posting. Changes take effect after the next data sync.

Inspector Slack channel
    Receives requests for robot inspectors and the LRI: issues, calls to the field, and reinspection requests. It
    is how the LRI hears when Greenlight is not open.

CSA Slack channel
    Receives CSA issues and calls to the CSA.

Posting is a courtesy on top of the notice in Greenlight. If the venue has no internet the request is still made and
the notice still appears; only the Slack post is missed.

LRI only
--------

Export all notes (CSV)
    Downloads every inspection note.

Clearing a flag
    The LRI can clear a flag on a checklist item once it has been looked at.

.. _greenlight-inspection-reorder:

Reordering the Needs inspection list
    The LRI decides which waiting team an inspector should take next. On the dashboard, each team under **Needs
    inspection** has three buttons: **Move to the top**, **Move up** and **Move down**. They are ordinary buttons, so
    they work by keyboard and by touch, and each one names its team for a screen reader. Greenlight announces each
    change, for example "Team 254 moved to position 1 of 6."

    The Robot Inspectors and the Inspection Manager see the LRI's order, and see it change as soon as the LRI moves a
    team. They cannot change it. The inspection status board's waiting list shows the same order.

    Teams the LRI has not moved stay in the order they became ready. A team that becomes ready after the LRI has
    reordered the list goes to the end. A team that starts inspection leaves the list, and the others keep their order.
    A team returned to **Needs inspection** goes to the end, wherever it stood before.

    If another LRI changes the list while you are reordering it, Greenlight shows the latest order and asks you to try
    again.
