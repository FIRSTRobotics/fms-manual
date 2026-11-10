.. _greenlight-fta-ftaa:



FTA / FTAA / CSA
================

The FTA and FTAA roles use two pages to track problems on the field: **Current Match** and :ref:`Issues <greenlight-issue-management>`. The CSA works the issues that are
raised to the CSA using the issue management workflow.

The FTA and FTAA can also ask for help from other volunteer roles.

Current Match
-------------

FTAs and FTAAs use the Current Match page to log information about the match. 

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
*Link loss*, *Intermittent link* and *Bypassed in last match*. The tags are information for the FTA, FTAA and CSAs, and are not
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

Notifications
~~~~~~~~~~~~~

Each request sends a notification, and each press sends its own, so pressing a button twice sends two.

**Come to the field** reaches everyone signed in as the role asked for: a robot inspector goes to the Robot
Inspectors, Inspection Manager and LRI; the LRI to the LRI; a CSA to the CSA. It reads, for example, "Fran is asking
for a robot inspector: Pit 12", where the reason follows the colon and is left out when none was given. If the request
has no name, it reads "An FTA".

See :ref:`What each role receives <greenlight-notification-roles>` to see which notifications go to which roles.

