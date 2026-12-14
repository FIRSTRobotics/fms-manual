.. _greenlight-fta-ftaa:



FTA / FTAA / CSA
================

The FTA and FTAA roles use two pages to track problems on the field: **Current Match** and
:ref:`Issues <greenlight-issue-management>`. The CSA works the issues that are raised to the CSA with the issue
management workflow.

The FTA and FTAA can also call other volunteer roles to the field, and file issues for them.

The FTAA has the same issue and note rights as the FTA. An FTAA can:

* File issues and notes.
* Send an issue to the CSA, LRI or robot inspectors.
* **Record and close** an issue that is already dealt with.
* Close an outstanding issue, or add a note to it.
* Resolve, reopen, edit or delete notes.

The only difference is that the FTAA can neither
see nor write a **Private note (FTA only)**.

Current Match
-------------

FTAs and FTAAs use the Current Match page to log information about the match.

The page opens on the match that is on the field, with the red and blue alliances. Each station shows its team, a
count of that team's issues, and the first thing noted against it. A robot that was e-stopped in the match is
marked. Use the arrows to step to the previous or next match, or **Current match** to return. A match that was aborted is
marked.

The page follows the field to the next match only after 30 seconds without a tap and with nothing open. Until then it
shows a button reading *{match} is on the field* to jump to it. Notes filed on the page that could not be sent
show a count of notes waiting to send.

Select a station to open its team over the board. The sheet lists the team's issues and notes, with **Resolve** or
**Reopen** for one you track yourself, **Details** for one sent to a group, and **Close** where it applies. The
sheet also has two buttons:

* **Add match issue** files an issue or note for the team against this match.
* **Add team issue** files one for the team alone.

Both open the form described in :ref:`Issues and Notes <greenlight-issue-management>`. Notes not about a single team,
such as an event note, are added on the Issues page. The CSA does not have **Add event note** and does not see event
notes.

The page also shows badges that the match classifier raised from each team's previous match, such as *Power fault*,
*Radio fault*, *Intermittent link*, *Bypassed in last match* and *E-stopped in last match*. A *First match* mark
shows a team's first time on the field. The badges are information for the FTA, FTAA and CSAs,
and are not issues until someone records one. See :ref:`Match Classifier Tags <greenlight-match-classifier>` for what
each one means.

.. _greenlight-field-call:

Calling Someone to the Field
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The FTA and FTAA use **Field call**, on Current Match, the Issues page, the Teams page and a team's page, to ask a
person to come to the field.

1. Under **Come to the field**, choose **LRI**, **CSA**, **Robot inspector**, or more than one.
2. Optionally enter a reason.
3. Select **Send request**.

Everyone signed in as a role asked for sees a notice such as "Fran is asking for a CSA", with the name of the person
asking. If one of several fails, only that one stays selected to try again. A field call is a notice, not an issue: it
has no status and does not appear on the Issues page. To ask a group to look at a team, file an issue instead, with
**Add team issue**.

Notifications
~~~~~~~~~~~~~

Each field call sends a notification, and each press sends its own, so if you press a button twice, it sends two.

A call reaches everyone signed in as the role asked for: a robot inspector goes to the Robot
Inspectors, Inspection Manager and LRI; the LRI to the LRI; a CSA to the CSA. It reads, for example, "Fran is asking
for a robot inspector: Pit 12", where the reason follows the colon and is left out when none was given. If the request
has no name, it reads "An FTA".

To see which notifications go to which roles, see :ref:`What Each Role Receives <greenlight-notification-roles>`.

Other FTA and FTAA Pages
~~~~~~~~~~~~~~~~~~~~~~~~

* **Volunteer access**, under **Settings**, issues access links for every role except Event Admin, and revokes links
  and sessions. See :ref:`Issuing Access <greenlight-access>`.
* **CSA Slack channel**, under **Settings**, sets the Slack channel that receives CSA issues and calls to the CSA.
  Enter a channel and save, or empty the field to stop posting. Changes take effect after the next data sync.
* **Green Light update**, under **Event**, for the FTA, shows whether an update is waiting. See
  :ref:`Using *FIRST* Green Light <greenlight-using>`.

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

* **Field calls** lists each FTA or FTAA waiting for a CSA, with the division it came from. **Mark seen** clears a
  call from your list only; other CSAs still see it until they mark it too. A call that nobody marks leaves the list
  after 30 minutes, and an FTA still waiting then calls again.
* **CSA issues** lists the outstanding issues raised to the CSA in every division. Opening one shows it in its own
  division, and changes go to that division.

**Location**, at the top of the page, narrows both lists to one pit area, such as the hall you are working in. It
starts at **All divisions**. Change it when you move to another hall. Notifications follow it: a field call from a
division outside your location does not alert you.

There are no CSAs at finals.

