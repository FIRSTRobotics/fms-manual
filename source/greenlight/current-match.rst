.. _greenlight-current-match:

Current Match
=============

The FTA, FTAA, Scorekeeper and CSA use the Current Match page to log information about the match. Only the FTA
and FTAA have **Field monitor** and **Field call**.

The page opens on the match the field is on.

.. image:: images/current-match.png
   :width: 600
   :align: center
   :alt: Current Match for Q4 as seen by the FTA, with each station's team and First match badges

Each station shows its team, the types of the team's open issues (up to three), and the first thing noted against it.

Use the arrows to step to the previous or next match. 
Another button, named for the current match, such as **Q15**, returns to the field's match. 

Select a station to open its team. The sheet lists the team's issues and notes, with **Resolve** or
**Reopen** for one you track yourself, **Details** for one sent to a group, and **Close** where it applies. The
sheet also has **Add issue**, which files an issue or note about the team in this match. It opens the form
described in :ref:`Issues and Notes <greenlight-issue-management>`. **Send to CSA**, next to it, opens a short form to
create an issue for the CSA about the team in this match. 

**Add match issue**, at the top of the page, files an issue or note about the whole match rather than one team. These
are listed under **Match issues**. 

.. _greenlight-current-match-badges:

Match Classifier Badges
-----------------------

The match classifier runs after each match and tags what it sees in each driver station log. Tags show on **Current Match**.
Tags are information for the FTA, FTAA and CSAs. They are not issues until someone records one. See
:ref:`Match Classifier Tags <greenlight-match-classifier>` for what each one means.

**Team badges.** Each station row on Current Match can carry badges under the team number. The badges come from that
team's own last match at the event. 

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
-------------

**Field monitor**, on Current Match, shows the six driver stations live.

.. image:: images/field-monitor.png
   :width: 600
   :align: center
   :alt: The Field monitor during teleop

Each station shows:

* The team number, the station, such as B1 or R3, and the station's state, such as *AUTO*, *TELEOP DISABLED*,
  *E-STOP*, *A-STOP*, *BYPASSED*, *NOT READY* or *NO OP MODE*.
* **DS**, **Radio** and **Robot** tiles, each marked good, warning or fault. A warning is yellow and a fault is black.
* The battery voltage with its lowest value in the match, bandwidth used (**BWU**), trip time and lost packets. The
  battery turns yellow when it is low or the robot browns out.

Tap a station to see its radio details instead: signal, noise, SNR, Tx and Rx rates, and idle time. Tap it again to go
back. *TEAM MISMATCH* or *MOVE TO* a station replaces a station's tiles
when a team is in the wrong place.

A station that no longer requires attention, because it is bypassed or e-stopped or the match is over, is faded. If the
readings are more than 3 seconds old, the whole monitor turns grey and the header says how long it has been since
the last update.

.. _greenlight-field-call:

Calling Someone to the Field
----------------------------

The FTA and FTAA use **Field call**, at the top of Current Match or in the **+** menu on the Issues page, to ask a
person to come to the field.

1. Under **Come to the field**, choose **LRI**, **CSA**, **Robot inspector**, **FTAA**, or more than one. At an
   event that uses *FIRST* Green Light for the FTA and FTAA only, the choices are **CSA** and **FTAA**.
2. Optionally enter a reason.
3. Select **Send request**.

.. image:: images/field-call.png
   :width: 600
   :align: center
   :alt: The Call someone to the field form, with the LRI, CSA, Robot inspector and FTAA choices and an optional reason

Everyone signed in as a role sees a notice such as "Fran is asking for a CSA", with the name of the person
asking. If you choose more than one role, each gets its own call. 

If FMS cannot be reached, the call is kept on the device and sent when the connection returns.
See :ref:`When the Connection Drops <greenlight-offline>`.

The notification has **I'm coming**. The first person to select it answers the call. The others who were called see
who is on the way, and the caller gets a notification such as "Sam is coming for your call for a CSA".

A field call is not an issue: it does not appear on the Issues page. To ask a group to look at a team, file an issue
instead, with **Add team issue**.

Notifications
-------------

Each field call sends a notification, and each press sends its own, so if you press a button twice, it sends two.

A call reaches everyone signed in as the role asked for: a robot inspector goes to the Robot
Inspectors and LRI; the LRI to the LRI; a CSA to the CSA; the FTAA to the FTAAs. The caller
does not get their own call.

To see which notifications go to which roles, see :ref:`What Creates a Notification <greenlight-notification-events>`.
