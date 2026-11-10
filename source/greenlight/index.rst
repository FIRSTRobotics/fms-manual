.. _greenlight-index:

Overview
========

Greenlight is the web app that event volunteers use to share information at an event. It runs on the FMS server
and is accessed via the volunteer network, so it keeps working when the venue internet does not. Each volunteer
signs in with a link from the Scorekeeper and sees only the pages for their role.  Lead Queuers and Lead Robot Inspectors can also 
access a page that shows QR codes for their respective crews.

Roles
-----

Each access link grants one role. The role decides which pages appear in the menu and which page opens after
sign-in.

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
     - Event settings, pit maps, test areas, and "view as" any other role. Link is single-use.
     - Schedule
   * - FTA, FTAA
     - Records issues and notes on the Current Match page, and asks robot inspectors, the LRI or a CSA for help.
     - Current Match (FTA); Schedule (FTAA)
   * - Inspection Manager
     - Everything an Inspector does, plus the inspection status board, the inspection log, pre-playoff
       reinspections, issues raised to the LRI, flagged items, event settings, the Inspector and CSA Slack channels,
       and the **New user** code that brings in Inspectors.
     - Inspection
   * - Lead Queuer
     - Everything a Queuer does, plus adding practice matches, calling alliance representatives, and showing the
       **New user** code that brings in Queuers. Link is single-use.
     - Queue
   * - Lead Robot Inspector (LRI)
     - Everything the Inspection Manager does, plus ordering the waiting list, the Inspectors page, the inspection
       durations report, and CSV exports.
     - Inspection
   * - Pit Administration
     - Checks teams in at the event, posts and schedules announcements to teams, and asks for a robot inspector, the
       LRI, a CSA or a reinspection for a team.
     - Schedule
   * - Queuer
     - Records which teams are present for each match.
     - Queue
   * - Robot Inspector
     - Checks teams in, works through the inspection checklist, and certifies robots.
     - Inspection
   * - Test Area Manager
     - Runs the queue for each test area.
     - Schedule
   * - Volunteer Coordinator
     - Posts announcements to volunteers.
     - Schedule

A person who holds several roles opens to the first page in this order: FTA, inspection, queue, CSA.

The guides are organized by role:

* :ref:`Event Admin <greenlight-event-admin>`
* :ref:`FTA, FTAA and CSA <greenlight-fta-ftaa>`
* :ref:`Inspection <greenlight-inspection>`, covering the Inspection Manager, LRI and Robot Inspector
* :ref:`Pit Administration <greenlight-pit-administration>`
* :ref:`Queuer <greenlight-queuer>`, covering the Lead Queuer and Queuer
* :ref:`Test Area Manager <greenlight-test-area-manager>`
* :ref:`Volunteer Coordinator <greenlight-volunteer-coordinator>`

* :ref:`Issue management workflow <greenlight-issue-management>`
