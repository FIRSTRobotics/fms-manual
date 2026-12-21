.. _greenlight-index:

Overview
========

*FIRST* Green Light is the web app that event volunteers use to share information at an event. It runs on the FMS server.
Volunteers reach it through the volunteer network, so it keeps working when the venue internet does not. Each volunteer
signs in with a link and sees only the pages for their role. The Scorekeeper issues the first link, and the Event
Admin or FTA issues the rest. Lead Queuers, Inspection Managers and Lead Robot Inspectors can also show a QR code for
their crews. See :ref:`New User <greenlight-new-user>`.

*FIRST* Green Light is updated separately from FMS. The FTA and Event Admin see when an update is waiting. See
:ref:`Green Light Updates <greenlight-update>`.

.. _greenlight-mode:

How the Event Uses *FIRST* Green Light
--------------------------------------

The Scorekeeper chooses how much of *FIRST* Green Light each event uses, in :ref:`Settings, Green Light <greenlight-access>`:

* **All volunteer roles**: everything in this section.
* **FTA and FTAA only**: besides the Event Admin, who sets the event up and issues links, only the FTA, FTAA and
  Scorekeeper sign in. They have the **Current Match**, **Issues**, **Schedule** and **Export** pages, and the FTA
  and FTAA have **Volunteer access**. The FTA also has **Event settings** and **Green Light update**. They can call a
  CSA to the field or send an issue to the CSA. CSAs are told through a chat webhook, which the FTA sets up. See
  :ref:`Chat Notifications <greenlight-webhooks>`. Teams get one notification for each match, saying how many minutes
  until it starts.
* **Not used at this event**: nobody signs in. Teams still get the same match notifications.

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
     - Records issues and notes, and works the issues raised to the CSA.
     - Issues
   * - Event Admin
     - Event setup and settings, the pit map, volunteer access links, chat webhooks, test areas, *FIRST* Green Light
       updates, and "view as" any other role.
     - Schedule
   * - Event Manager
     - Watches how the event is going on the **Event status** page: the next match, schedule pace, replays, team
       check-in, test areas and inspection. Read only.
     - Event status
   * - FTA
     - Records issues and notes on the Current Match page, files issues for robot inspectors, the LRI or a CSA, and
       calls people to the field. Issues volunteer access links (except Event Admin). Installs *FIRST* Green Light
       updates. Changes event settings. Posts announcements to teams, runs test areas, and downloads the export.
     - Current Match
   * - FTAA
     - Records issues and notes on the Current Match page, files issues for robot inspectors, the LRI or a CSA, and
       calls people to the field. Issues volunteer access links (except Event Admin), and downloads the export.
     - Schedule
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
     - Everything the Inspection Manager does, plus ordering the inspection waiting list, the Inspectors page, the
       inspection durations report, CSV exports and the event export.
     - Status
   * - Pit Administration
     - Checks teams in at the event, posts and schedules announcements to teams, and files issues for a team: a robot
       inspector, the LRI, a CSA or a reinspection.
     - Schedule
   * - Queuer
     - Records which teams are notified or present for each match. Sets lineups during practice matches.
     - Queue
   * - Scorekeeper
     - Records notes and issues on the Current Match and Issues pages, such as what the FTA radios in. Can file a
       private note for the FTA, but cannot read it back.
     - Current Match
   * - Robot Inspector
     - Checks teams in, works through the inspection checklist, and certifies robots. Performs reinspections.
     - Inspection
   * - Test Area Manager
     - Runs the queue for each test area.
     - Schedule
   * - Volunteer Coordinator
     - Posts announcements to volunteers. Also has the **Event status** page.
     - Schedule

The guides are organized by role:

* :ref:`Event Admin <greenlight-event-admin>`
* :ref:`FTA / FTAA / CSA <greenlight-fta-ftaa>`
* :ref:`Inspection <greenlight-inspection>`, covering the Inspection Manager, LRI and Robot Inspector
* :ref:`Pit Administration <greenlight-pit-administration>`
* :ref:`Queuer <greenlight-queuer>`, covering the Lead Queuer and Queuer
* :ref:`Test Area Manager <greenlight-test-area-manager>`
* :ref:`Volunteer Coordinator <greenlight-volunteer-coordinator>`

Pages shared across roles:

* :ref:`Install FIRST Green Light <greenlight-install>`
* :ref:`FIRST Green Light Basics <greenlight-using>`
* :ref:`Notifications <greenlight-notifications>`
* :ref:`Issues and Notes <greenlight-issue-management>`
