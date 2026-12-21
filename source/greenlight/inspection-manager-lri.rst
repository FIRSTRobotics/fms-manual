.. _greenlight-inspection-manager-lri:

Inspection Manager and LRI
==========================

These two roles also have:

LRI items
    A link on the **Inspection** page. Lists the checklist items flagged for the LRI, with the inspector's note.
    Open an item to read it and clear the flag.

    .. image:: images/inspection-flagged.png
       :width: 600
       :align: center
       :alt: The Flagged for LRI page with one flagged checklist item for team 4776

Inspection log
    Under **Reports**. Every certification, reinspection and status change, filterable by team. It includes the
    history of issues raised to the robot inspectors and the LRI, including who took one over or released it.
    The LRI can download it with **Export CSV**.

Status
    The Inspection Manager gets the full-screen
    :ref:`inspection status board <greenlight-inspection-status-board>`, and the LRI gets the mobile board.

New user
    Under **Event**. A QR code that brings in Robot Inspectors. See :ref:`New User <greenlight-new-user>`.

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

.. image:: images/inspection-status-board.png
   :width: 600
   :align: center
   :alt: The inspection status board on a 1920x1080 display: the pit map colored by inspection state, and two lists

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
