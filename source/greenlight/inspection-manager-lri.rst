.. _greenlight-inspection-manager-lri:

Inspection Manager and LRI
==========================

In addition to the access that the Robot Inspectors have, the Inspection Manager and LRI roles also have:

LRI items
    A link on the **Inspection** page. Lists the checklist items flagged for the LRI, with the inspector's note.
    Open an item to read it. Only the LRI can clear a flag, with **Clear LRI flag** on the item in the team's checklist.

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
    Shows which team each Robot Inspector is inspecting now, and how many teams they have finished.

Inspection durations
    Under **Reports**. Shows how long each team's initial inspection took. **Export durations (CSV)** downloads it.
    Reinspections are not timed.

Export all notes (CSV)
    On the **LRI items** page. Downloads every inspection note.

Event export
    The LRI can also use **Export**, under **Event**, to download the issues and notes the LRI can read, and the
    schedules. See :ref:`Export <greenlight-export>`.

.. _greenlight-inspection-status-board:

Inspection Status Board
-----------------------

The inspection status board is a page for a wall display or monitor in the inspection area.
Open ``/inspection-status`` on the *FIRST* Green Light address, or follow the **Inspection Status** link on the
*FIRST* Green Light sign-in pages.

.. image:: images/inspection-status-board.png
   :width: 600
   :align: center
   :alt: The inspection status board on a 1920x1080 display: the pit map colored by inspection state, and two lists

The board colors each team's pit by its inspection state, and lists the teams that are waiting to start, paused or
ready to resume. A small **LRI**, **RI** or **CSA** tag on a pit shows that the LRI, the Robot Inspectors or a CSA has
work waiting on the team. After every team has had its initial inspection, the board shows pre-playoff inspections and
reinspection requests instead.
