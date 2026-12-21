.. _greenlight-inspection:

Inspection
==========

Robot inspectors make sure every robot meets the rules. In *FIRST* Green Light, robot inspectors:

* Complete each team's initial inspection.
* Handle reinspections, after a team modifies its robot.
* Handle issues assigned to the robot inspectors.
* Handle the pre-playoff inspections.

The Robot Inspector, Inspection Manager and LRI (Lead Robot Inspector) roles work together to do this work. For what each role can
do, and how each gets into *FIRST* Green Light, see :ref:`Inspection Roles and Access <greenlight-inspection-roles>`.

The **Inspection** page lists every team's inspection, with tabs for reinspections and pre-playoff inspections.
See :ref:`The Inspection Page <greenlight-inspection-page>`. Selecting a team opens the team's inspection page,
where you check the team in and work the checklist. See :ref:`Inspecting a Team <greenlight-inspection-team>`.
For a robot changed after its first inspection, see :ref:`Reinspections <greenlight-reinspection>`. For the
check of every robot before playoffs, see :ref:`Pre-playoff Inspections <greenlight-pre-playoff>`.

.. toctree::
   :hidden:

   inspection-page
   inspecting-team
   reinspection
   pre-playoff
   inspection-manager-lri
   inspection-roles
   inspection-before-start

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
     - Robot Inspector and LRI when a robot inspector is asked; LRI only when the LRI is asked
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
     - Teams join or leave the event.

The Inspection Manager does not receive **Reinspection requested**, **Issue raised**, a field call for a robot
inspector, or the notifications meant only for the LRI. New reinspections and issues still show on the Reinspections tab and the Issues page. See
:ref:`What Creates a Notification <greenlight-notification-events>`.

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
