.. _greenlight-fta-ftaa-csa:

FTA, FTAA and CSA
=================

The FTA, FTAA and CSA roles use two pages to track problems on the field: **Current Match** and **Issues**. All three
can add and change issues and notes. The FTA and FTAA can also ask for help, and the CSA works the issues that are
raised to the CSA. The Robot Inspectors, Inspection Manager and LRI can also read and write notes, on the Issues page and
on a team's page.

Current Match
-------------

The page opens on the match that has been brought to the field, with the red and blue alliances and each team's
issues. Use **Previous match**, **Next match** and **Current match** to move around, or **Back to the field** to
return. A match that was aborted is marked.

For each team:

* **Add issue** records a problem against the team and the match. Pick an issue type (DS issue, radio issue,
  roboRIO issue, robot power issue, other robot issue, no robot, venue issue, electrical issue, mechanical
  issue, volunteer issue, or other).
* A **comment** is required only for the **Other** issue type, and for a note; the label says *(required)* or
  *(optional)* as the type changes. A pre-made comment, such as *Radio power cycled* or *Late to the field*, fills in
  the comment, which can then be edited.
* **Record as** chooses between an **Issue**, which stays open until resolved, and a **Note**, which is information
  only and never counts as an open issue. The type cannot be changed once filed.

**Add match note** and **Add event note** record items that are not about a single team. The CSA does not have
**Add event note** and does not see event notes. **Add issue not about this
match** records one against a team without a match.

The page also shows tags that the system raised from the previous match, such as *Power fault*, *Radio fault*,
*Link loss*, *Intermittent link* and *Bypassed in last match*. The tags are information for the FTA and are not
issues until someone records one.

Requesting help
~~~~~~~~~~~~~~~

The FTA and FTAA use the **Request** button, on Current Match, on the Issues page and on a team's page, to ask for
help. The choices are in two groups.

**Look at a team** asks someone to look at a team. Choose the team, then give a reason; a request about a team cannot
be sent without one.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Request
     - What happens
   * - **Robot inspector**
     - Raises an issue for a team that the robot inspectors work.
   * - **CSA**
     - Raises an issue for a team that the CSAs work.

**Come to the field** asks one person to come to the field. The reason is optional.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Request
     - What happens
   * - **Robot inspector**, **LRI**, **CSA**
     - Asks for one robot inspector, the LRI or a CSA. Everyone signed in as that role sees a notice such as "Fran is
       asking for a CSA", with the name of the person asking. These are notices only; they do not become issues and
       have no status.

Requests to the robot inspectors and the LRI are also posted to the Inspector Slack channel, and requests to a CSA
to the CSA Slack channel, if the Inspection Manager or LRI has set them up. The CSA and inspector issues are worked
from the **Issues** page, described below.

Notifications
~~~~~~~~~~~~~

Each request sends a notification, and each press sends its own, so pressing a button twice sends two.

**Come to the field** reaches everyone signed in as the role asked for: a robot inspector goes to the Robot
Inspectors, Inspection Manager and LRI; the LRI to the LRI; a CSA to the CSA. It reads, for example, "Fran is asking
for a robot inspector: Pit 12", where the reason follows the colon and is left out when none was given. If the request
has no name, it reads "An FTA".

**Look at a team** sends an **Issue raised** notification to the group the issue is for, such as "Fran raised an issue
for the CSA about team 254." It opens the issue and does not include the reason.

The FTA and FTAA receive only the notifications addressed to everyone. The CSA receives those and the CSA requests
above. See :ref:`What each role receives <greenlight-notification-roles>`.

Issues
------

The Issues page is one list of cards. A card is either a request sent to a working group, whose strip names its state
(**New**, **Active**, **Completed** or **Dismissed**), or a note or issue recorded on Current Match. Use the filters at
the top to narrow the list:

Show
    **Issues** (requests sent to a working group), **Notes** (what was recorded on Current Match) or **All**.

Group
    Robot inspectors, LRI or CSA. A note belongs to no group, so choosing a group leaves the notes out.

State
    **Outstanding**, **All**, **New**, **Active**, **Completed** or **Dismissed**. A note is never Active or
    Dismissed, so those two states list no notes.

Search
    A team number, team name or text.

**Group by** switches between tournament level and team. A worker of one group, such as the CSA, opens on that group's
outstanding requests. The CSA opens to this page. A resolved note can be reopened, and a just-resolved one can be
undone. **Add team issue** records an issue against a team you pick, with no match. **Export** downloads the list (FTA
and FTAA only).

Working a CSA issue
~~~~~~~~~~~~~~~~~~~

Open a card to see who raised it and why, who is working it, and its history. Any CSA can move any CSA issue:

* **Start** assigns the issue to you and makes it Active. Your name stays on the card.
* **Complete** closes it. **Dismiss** closes a new issue that was never started. **Reopen** returns a completed issue
  to Active and assigns it to you.

Each change takes an optional note, which is kept in the history. An assignee does not lock the issue: anyone in the
role can still change it. If two people change an issue at once, the second is asked to refresh and check.

An inspector can raise a CSA issue from a checklist item. The card then shows the item and its rule, so the CSA does
not need to open the checklist.

Who can see a note
------------------

A note is visible to the FTA, FTAA, CSA, Robot Inspectors, Inspection Manager and LRI by default, and any of them can
add, change, resolve and delete it. The exception is an event note, one about the event itself rather than a team or
match, which the CSA does not see. Only the FTA is offered **Private note (FTA only)**, which keeps a note from every
other role. The FTAA, CSA and inspection roles cannot file private notes. Pit Administration does not see notes.

Notes and the connection
------------------------

If the connection to FMS is lost, notes are kept on the device and marked **Not yet sent**, with a count of how
many are waiting. They send when the connection returns. If many are waiting, the page asks you to check the
connection to FMS. If someone else changed an issue first, the page asks you to refresh and shows their change.
