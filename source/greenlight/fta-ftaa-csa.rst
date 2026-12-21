.. _greenlight-fta-ftaa:

FTA / FTAA / CSA
================

The FTA and FTAA roles use two pages to track problems on the field: **Current Match** and
:ref:`Issues <greenlight-issue-management>`. The CSA works the issues that are raised to the CSA with the issue
management workflow.

The FTA and FTAA can also call other volunteer roles to the field, and file issues for them.

The FTAA has nearly the same issue and note rights as the FTA. An FTAA can:

* File issues and notes.
* Send an issue to the CSA, LRI or robot inspectors.
* **Record and close** an issue that is already dealt with.
* Close an outstanding issue sent to the robot inspectors or the CSA, or add a note to it.
* Resolve or reopen notes, and edit or delete the notes the FTAA wrote.

The FTAA differs from the FTA in three ways:

* The FTAA can neither see nor write a **Private note (FTA only)**.
* The FTAA cannot read, close or add a note to LRI issues. The FTA can.
* The FTAA cannot edit or delete notes and replies written by others. The FTA can.

The FTA and FTAA record what happens in each match on :ref:`Current Match <greenlight-current-match>`, which
also has the :ref:`field monitor <greenlight-field-monitor>` and :ref:`field calls <greenlight-field-call>`.

Other FTA and FTAA Pages
------------------------

* **Volunteer access**, under **Settings**, issues access links for every role except Event Admin, and revokes links
  and sessions. See :ref:`Turning On FIRST Green Light and Access <greenlight-access>`.
* **Notifications**, under **Settings**, sets the webhook that posts CSA issues and calls for the CSA and FTAA to a
  chat channel. See :ref:`Chat Notifications (Webhooks) <greenlight-webhooks>`.
* **Announcements**, for the FTA only, posts and manages announcements to teams. See
  :ref:`Announcements <greenlight-announcements>`.
* **Manage Test Areas** and **Event settings** (FTA only), work as described in
  :ref:`Test Area Manager <greenlight-test-area-manager>` and :ref:`Event Settings <greenlight-event-settings>`.
* **Export**, under **Event**, downloads the issues, notes and schedules. See
  :ref:`Export <greenlight-export>`.
* **Green Light update**, under **Event**, for the FTA, shows whether an update is waiting. See
  :ref:`Green Light Updates <greenlight-update>`.

.. _greenlight-fta-ftaa-csa-multi-division:

Multi-Division Events
---------------------

.. note::
   This section covers what changes for the FTA, FTAA and CSA at a multi-division event. For how such an event is
   organized, see :ref:`Multi-Division Events <greenlight-multi-division>`. For what pooled volunteers see, see
   :ref:`What Pooled Volunteers See <greenlight-multi-division-pooled>`.

At a multi-division event, the FTA and FTAA and the CSA work differently.

FTA and FTAA
~~~~~~~~~~~~

Each FTA and FTAA is assigned to one field, joins that field's network, and uses that division's
*FIRST* Green Light directly. A **CSA** request or a **Come to the field** call for a CSA reaches every CSA whose location
includes the division, labeled with the division. FTAs and FTAAs do not use *FIRST* Green Light during finals.

CSA
~~~

A CSA signs in on the aggregator with a link from the aggregator's Event Admin, and covers every division. Their
home page, **Field calls and issues**, combines all the divisions:

* **Field calls** lists each FTA or FTAA waiting for a CSA, with the division it came from, and who is on the way.
  **I'm coming** answers a call, as in the bell. **Mark seen** clears a
  call from your list only; other CSAs still see it until they mark it too. A call that nobody marks leaves the list
  after 30 minutes, and an FTA still waiting then calls again.
* **CSA issues** lists the outstanding issues raised to the CSA in every division. Opening one shows it in its own
  division, and changes go to that division.

**Location**, at the top of the page, narrows both lists to one pit area, such as the hall you are working in. It
starts at **All divisions**. Change it when you move to another hall. Notifications follow it: a field call from a
division outside your location does not alert you.

CSAs work directly with teams in the finals, so there is no issue management workflow for them.
