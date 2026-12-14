.. _greenlight-multi-division:

Multi-Division Events
=====================

At a District Championship or FIRST Championship, several divisions run under one roof. Each division has its own
truck, FMS server, event and *FIRST* Green Light, as at a single-field event. Some volunteers work across divisions, so a
separate machine, the **aggregator**, gives the venue a single front door to *FIRST* Green Light.

* Volunteers who work across divisions sign in once on the aggregator and see a combined view. These are the
  **pooled** roles.
* Every other volunteer, except field staff, still belongs to one division. Their link points at the aggregator,
  which passes them through to their division's own *FIRST* Green Light unchanged.
* The FTA and FTAA join their own field's network and use their division's *FIRST* Green Light directly, as at a
  single-field event.

Each division keeps its own data: inspections, issues and notes, check-in, queuing and announcements. The one
exception is test areas, which the divisions share and the aggregator runs.

How each role works
-------------------

.. list-table::
   :header-rows: 1
   :widths: 28 22 50

   * - Role
     - Reaches *FIRST* Green Light
     - Covers
   * - CSA
     - Pooled
     - Every division, narrowed by a location the CSA picks
   * - Pit Administration
     - Pooled
     - One location, or every division, set by the aggregator's Event Admin
   * - Test Area Manager
     - Pooled
     - The shared test areas for one location, or for every division
   * - Volunteer Coordinator
     - Pooled
     - Every division
   * - Entrance queuer
     - Pooled
     - The fields the queuer picks on the device
   * - Lead Queuer, Queuer
     - Through to one division
     - That division's field
   * - Inspection Manager, LRI, Robot Inspector
     - Through to one division
     - That division
   * - Event Admin
     - Through to one division, or on the aggregator
     - A division's Event Admin manages that division; the aggregator's Event Admin runs the aggregator
   * - FTA, FTAA
     - Field network
     - Their own field

Each role guide ends with a **Multi-division events** section that describes what changes for that role:

* :ref:`Issuing access <greenlight-access-multi-division>`
* :ref:`Event Admin <greenlight-event-admin-multi-division>`
* :ref:`FTA, FTAA and CSA <greenlight-fta-ftaa-csa-multi-division>`
* :ref:`Inspection <greenlight-inspection-multi-division>`
* :ref:`Pit Administration <greenlight-pit-administration-multi-division>`
* :ref:`Queuer <greenlight-queuer-multi-division>`
* :ref:`Volunteer Coordinator <greenlight-volunteer-coordinator-multi-division>`

Test areas are described :ref:`below <greenlight-multi-division-test-areas>`.

Locations
---------

A **location** is a pit area: a named group of divisions, such as *Hall A* with four divisions in it. The
aggregator's Event Admin defines locations. They decide which divisions a CSA, Pit Administration desk or Test
Area Manager works with. A queuing entrance is not a location; an entrance queuer picks fields instead.

.. _greenlight-multi-division-pooled:

What pooled volunteers see
--------------------------

A pooled volunteer's header shows their scope (a location, or **All divisions**) and whether the device is
connected. Under it, a strip lists each division in the scope. A division that is working shows its name alone.
One that is not shows why:

* **stale since** a time: the division did not answer just now, and the page is showing what it last sent
* **offline**: the division cannot be reached
* **different version**: the division runs a different FMS build from the aggregator
* **unpaired**: the division is no longer paired with the aggregator

The menu holds **Home**, the role's own pages, and **Your Access**. Opening a team or an issue shows that
division's own page, with the division named at the top. Changes made there go to that division.

Notifications from a division are labelled with its name, and a pooled volunteer receives only those for the
divisions in their scope. An announcement posted to several divisions arrives as one notification, not one per
division.

.. _greenlight-multi-division-test-areas:

Test areas
----------

At a multi-division event, the divisions in a pit area share one set of test
areas, so the test areas live on the aggregator rather than on any division. A division has no test areas of its
own.

* The Test Area Manager signs in on the aggregator with a link from the aggregator's Event Admin, and opens on
  **Manage Test Areas**. **Test Areas** in the menu shows the board.
* Each session has a **scope**, one pit area or **All divisions**, set by the Event Admin. You see and run only the
  areas for your scope.
* Each area has a **Serves** setting: the location whose divisions share it, or **Every location** for an event
  with one set of test areas. Only those divisions' teams see the area.
* Running the queue works as at a single-field event. Teams from every division in the area's location wait in one
  line.
* Teams still join from the cloud test-area page.

There are no test areas at finals.

Finals
------

The division winners play in a finals event, which is a separate FMS event. Pooled roles do not apply there: CSAs work directly
with teams, the test areas are closed and the Volunteer Coordinator needs no access. Queuers, Pit Administration
and inspection get new links from the finals Scorekeeper, which pass them through to the finals event. The FTA and
FTAA do not use *FIRST* Green Light during finals.

.. toctree::
   :maxdepth: 1

   deployment
