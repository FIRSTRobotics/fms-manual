.. _greenlight-index:

Overview
========

*FIRST* Green Light is the web app that event volunteers use to share information at an event. It runs on the FMS server.
Volunteers reach it through the volunteer network, so it keeps working when the venue internet does not. Each volunteer
signs in with a link and sees only the pages for their role. The Scorekeeper issues the first link, and the Event
Admin or FTA issues the rest. Lead Queuers and Lead Robot Inspectors can also open a page that shows QR codes for
their respective crews.

*FIRST* Green Light is updated separately from FMS. The FTA and Event Admin see when an update is waiting on the **Update**
page.

.. _greenlight-mode:

How the Event Uses *FIRST* Green Light
--------------------------------------

The Scorekeeper chooses how much of *FIRST* Green Light each event uses, in :ref:`Settings, Green Light <greenlight-access>`:

* **All volunteer roles**: everything in this section.
* **FTA and FTAA only**: besides the Event Admin, who sets the event up and issues links, only the FTA and FTAA sign
  in. They have the **Current Match**, **Issues**, **Schedule** and
  **Volunteer access** pages. They can call a CSA to the field or send an issue to the CSA. CSAs are told through a
  chat webhook, which the FTA sets up. See :ref:`Chat Notifications (Webhooks) <greenlight-webhooks>`. Queuing,
  inspection, test areas, announcements and team notifications are not used.
* **Not used at this event**: nobody signs in.


Roles
-----

Each user has one role.

.. list-table::
   :header-rows: 1
   :widths: 22 52 26

   * - Role
     - What it does
     - Opens to
   * - CSA
     - Records notes, and works the issues raised to the CSA.
     - Issues
   * - Event Admin
     - Event settings, the pit map, volunteer access links, and "view as" any other role.
     - Schedule
   * - FTA, FTAA
     - Records issues and notes on the Current Match page, and files issues for robot inspectors, the LRI or a CSA.
       Issues volunteer access links (except Event Admin). Installs
       *FIRST* Green Light updates. Changes event settings.
     - Current Match (FTA); Schedule (FTAA)
   * - Inspection Manager
     - Everything an Inspector does, plus the inspection status board, the inspection log, pre-playoff
       reinspections, issues raised to the LRI, flagged items, event settings, the Inspector notifications webhook,
       and granting access to Inspectors.
     - Inspection
   * - Lead Queuer
     - Everything a Queuer does, plus adding practice matches, calling alliance representatives, and granting access
       to queuers.
     - Queue
   * - Lead Robot Inspector (LRI)
     - Everything the Inspection Manager does, plus ordering the inspection waiting list, reporting, and CSV exports.
     - Status
   * - Pit Administration
     - Checks teams in at the event, posts and schedules announcements to teams, and files issues for a team: a robot
       inspector, the LRI, a CSA or a reinspection.
     - Schedule
   * - Queuer
     - Records which teams are notified or present for each match. Sets lineups during practice matches.
     - Queue
   * - Robot Inspector
     - Checks teams in, works through the inspection checklist, and certifies robots. Performs reinspections.
     - Inspection
   * - Test Area Manager
     - Runs the queue for each test area.
     - Schedule
   * - Volunteer Coordinator
     - Posts announcements to volunteers.
     - Schedule

The guides are organized by role:

* :ref:`Event Admin <greenlight-event-admin>`
* :ref:`FTA, FTAA and CSA <greenlight-fta-ftaa>`
* :ref:`Inspection <greenlight-inspection>`, covering the Inspection Manager, LRI and Robot Inspector
* :ref:`Pit Administration <greenlight-pit-administration>`
* :ref:`Queuer <greenlight-queuer>`, covering the Lead Queuer and Queuer
* :ref:`Test Area Manager <greenlight-test-area-manager>`
* :ref:`Volunteer Coordinator <greenlight-volunteer-coordinator>`

* :ref:`Issues and Notes <greenlight-issue-management>`
