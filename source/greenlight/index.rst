.. _greenlight-index:

Greenlight
==========

Greenlight is the web app that event volunteers use on their own phones and tablets. It runs on the FMS server
and is reached over the field network, so it keeps working when the venue internet does not. Each volunteer
signs in with a link from the Scorekeeper and sees only the pages for their role.

.. toctree::
   :maxdepth: 1

   access
   using-greenlight
   event-admin
   queuer
   inspection
   pit-administration
   volunteer-coordinator
   test-area-manager
   fta-ftaa-csa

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
   * - Event Admin
     - Event settings, pit maps, test areas, and "view as" any other role. Link is single-use.
     - Schedule
   * - Lead Queuer
     - Everything a Queuer does, plus adding practice matches, calling alliance representatives, and showing the
       **New user** code that brings in Queuers. Link is single-use.
     - Queue
   * - Queuer
     - Records which teams are present for each match.
     - Queue
   * - Robot Inspector
     - Checks teams in, works through the inspection checklist, and certifies robots.
     - Inspection
   * - Inspection Manager
     - Everything an Inspector does, plus the inspection status board, the inspection log, pre-playoff
       reinspections, issues raised to the LRI, flagged items, event settings, the Inspector and CSA Slack channels,
       and the **New user** code that brings in Inspectors.
     - Inspection
   * - Lead Robot Inspector (LRI)
     - Everything the Inspection Manager does, plus ordering the waiting list, the Inspectors page, the inspection
       durations report, and CSV exports.
     - Inspection
   * - Pit Administration
     - Checks teams in at the event, posts and schedules announcements to teams, and asks for a robot inspector, the
       LRI, a CSA or a reinspection for a team.
     - Schedule
   * - Volunteer Coordinator
     - Posts announcements to volunteers.
     - Schedule
   * - Test Area Manager
     - Runs the queue for each test area.
     - Schedule
   * - FTA, FTAA
     - Records issues and notes on the Current Match page, and asks robot inspectors, the LRI or a CSA for help.
     - Current Match (FTA); Schedule (FTAA)
   * - CSA
     - Records notes, and works the issues raised to the CSA.
     - Issues

A person who holds several roles opens to the first page in this order: FTA, inspection, queue, CSA.

The guides are organized by role:

* :ref:`Event Admin <greenlight-event-admin>`
* :ref:`Queuer <greenlight-queuer>`, covering the Lead Queuer and Queuer
* :ref:`Inspection <greenlight-inspection>`, covering the Robot Inspector, Inspection Manager and LRI
* :ref:`Pit Administration <greenlight-pit-administration>`
* :ref:`Volunteer Coordinator <greenlight-volunteer-coordinator>`
* :ref:`Test Area Manager <greenlight-test-area-manager>`
* :ref:`FTA, FTAA and CSA <greenlight-fta-ftaa-csa>`

Who can reach it
----------------

Greenlight is served from the field server. A device needs to be on the field network and have a link from the
Scorekeeper; there is no username or password. Access ends one hour after the final playoff match, or when the
event's data has been archived. Until the playoff schedule exists, links stay valid through the end of the
event's last day.

.. note::
    Greenlight is separate from the Team Pit Display and the team setup pages on the FRC Events web site. Those are
    served from the cloud and are not covered here.
