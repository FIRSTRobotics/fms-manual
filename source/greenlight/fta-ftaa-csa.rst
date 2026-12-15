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

Current Match
-------------

FTAs and FTAAs use the Current Match page to log information about the match.

The page opens on the match the field is on.

Each station shows its team, the types of the team's open issues (up to three), and the first thing noted against it.
Chips show the number of issues, such as **2 issues**, and the number of notes, such as **1 note**. A robot that was
e-stopped in the match is marked.

Use the arrows to step to the previous or next match. 
Another button, named for the current match, such as **Q15**, returns to the field's match. 

Select a station to open its team. The sheet lists the team's issues and notes, with **Resolve** or
**Reopen** for one you track yourself, **Details** for one sent to a group, and **Close** where it applies. The
sheet also has **Add issue**, which files an issue or note for the team against this match. It opens the form
described in :ref:`Issues and Notes <greenlight-issue-management>`. **Send to CSA**, next to it, opens a short form to
create an issue for the CSA about the team in this match. 

**Add match issue**, at the top of the page, files an issue or note about the whole match rather than one team. These
are listed under **Match issues**. An issue or note about the event itself cannot be added on Current Match. Use **Add
event issue** on the Issues page. The CSA does not have **Add event issue** and does not see event notes.

.. _greenlight-current-match-badges:

Match Classifier Badges
~~~~~~~~~~~~~~~~~~~~~~~

The match classifier tags what it sees in each driver station log. Current Match shows some of those tags as badges.
The badges are information for the FTA, FTAA and CSAs. They are not issues until someone records one. See
:ref:`Match Classifier Tags <greenlight-match-classifier>` for what each one means.

**Team badges.** Each station row on Current Match can carry badges under the team number. The badges come from that
team's own last match at the event, which is not always the last match on the field. The row names that match after
the badges, such as *From Q12*.

* A badge with a warning triangle points at the robot or driver station.
* A subdued badge with an info icon (*Field moment*) means the field, not the robot, was the likely cause.
* A **First match** badge with a star marks a team that has not yet played a match without being bypassed.

Robot badges are listed first, most serious first. *Field moment* is always last.

**Recording a badge.** Select a station to see the team's badges under *From* and the match they came from, such as
*From Q12, this team's last match*. Each row names the issue type the badge suggests and has one of these:

* **Send to** and a group, such as **Send to CSA...**, opens the issue form filled in for the match the badge came
  from. Select its **Send to** button to file it.
* **File issue...** does the same when the badge does not point to one group. You choose the type.
* *Sent to CSA*, *CSA working it* or *CSA resolved it* replaces the button after someone files the issue.

When the team's last match also has a *Field moment* badge, the sheet adds the notice *check the field before sending
anyone*. A badge that is information only has no button.

**Field-wide notice.** When the classifier tagged the match before this one as a whole, a notice above the alliances
reads *Field-wide, previous match:* followed by the tags and the match they came from, such as *From Qualification 11*.
These point at the field, not at any team.

.. _greenlight-field-monitor:

Field Monitor
~~~~~~~~~~~~~

**Field monitor**, on Current Match, shows the six driver stations live. It is for the FTA and FTAA only.

The blue alliance is on the left and the red alliance on the right. Each station shows:

* The team number, the station, such as B1 or R3, and the station's state, such as *AUTO*, *TELEOP DISABLED*,
  *E-STOP*, *A-STOP*, *BYPASSED*, *NOT READY* or *NO OP MODE*.
* **DS**, **Radio** and **Robot** tiles, each marked ✓ good, ⚠ warning or ✗ fault. A warning is yellow and a fault
  is black.
* The battery voltage with its lowest value in the match, bandwidth used (**BWU**), trip time and lost packets. The
  battery turns yellow when it is low or the robot browns out.

Tap a station to see its radio details instead: signal, noise, SNR, Tx and Rx rates, and idle time. Tap it again to go
back. Only one station shows its details at a time. *TEAM MISMATCH* or *MOVE TO* a station replaces a station's tiles
when a team is in the wrong place.

A station that no longer matters, because it is bypassed or e-stopped or the match is over, is faded. If the
readings are more than 3 seconds old, the whole monitor turns grey and the header says how long it has been since
the last update.

.. _greenlight-field-call:

Calling Someone to the Field
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The FTA and FTAA use **Field call**, at the top of Current Match or in the **+** menu on the Issues page, to ask a
person to come to the field.

1. Under **Come to the field**, choose **LRI**, **CSA**, **Robot inspector**, **FTAA**, or more than one. At an
   event that uses *FIRST* Green Light for the FTA and FTAA only, the choices are **CSA** and **FTAA**.
2. Optionally enter a reason.
3. Select **Send request**.

Everyone signed in as a role asked for sees a notice such as "Fran is asking for a CSA", with the name of the person
asking. If you choose more than one role, each gets its own call. If some calls fail, the form stays open with only
those roles still chosen, so **Send request** tries them again without calling the others twice.

The notification has **I'm coming**. The first person to select it answers the call. The others who were called see
who is on the way, and the caller gets a notification such as "Sam is coming for your call for a CSA".

A field call is not an issue: it does not appear on the Issues page. To ask a group to look at a team, file an issue
instead, with **Add team issue**.

Notifications
~~~~~~~~~~~~~

Each field call sends a notification, and each press sends its own, so if you press a button twice, it sends two.

A call reaches everyone signed in as the role asked for: a robot inspector goes to the Robot
Inspectors and LRI; the LRI to the LRI; a CSA to the CSA; the FTAA to the FTAAs. The caller
does not get their own call.

To see which notifications go to which roles, see :ref:`What Creates a Notification <greenlight-notification-events>`.

Other FTA and FTAA Pages
~~~~~~~~~~~~~~~~~~~~~~~~

* **Volunteer access**, under **Settings**, issues access links for every role except Event Admin, and revokes links
  and sessions. See :ref:`Turning On FIRST Green Light and Access <greenlight-access>`.
* **Notifications**, under **Settings**, sets the webhook that posts CSA issues and calls for the CSA and FTAA to a
  chat channel. See :ref:`Chat Notifications (Webhooks) <greenlight-webhooks>`.
* **Announcements**, for the FTA only, posts and manages announcements to teams. See
  :ref:`Pit Administration <greenlight-pit-administration>`.
* **Manage Test Areas** and **Event settings**, for the FTA only, work as described in
  :ref:`Test Area Manager <greenlight-test-area-manager>` and :ref:`Event Settings <greenlight-event-settings>`.
* **Export**, under **Event**, downloads the issues, notes and schedules. See
  :ref:`Export <greenlight-export>`.
* **Green Light update**, under **Event**, for the FTA, shows whether an update is waiting. See
  :ref:`Using FIRST Green Light <greenlight-using>`.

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
