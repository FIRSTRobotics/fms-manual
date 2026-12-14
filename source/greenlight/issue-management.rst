.. _greenlight-issue-management:

Issues and Notes
================

The FTA, FTAA, CSA, and inspection roles use the **Issues** page to manage issues and notes. All of them
can add and change notes. Pit Administration can file issues but cannot read them.

Issue or Note?
--------------

Issues and notes are both records about a team, a match or the event, and both are listed on the Issues page and on
Current Match. The difference is whether something still has to be done.

* An **issue** is a problem to follow up. It has a type, such as **Radio** or **Power**, and a status, and it stays
  outstanding until it is closed. An issue sent to a group (the CSA, the robot inspectors or the LRI) notifies that
  group. It then moves through its workflow: **New**, **Active**, **Completed** or **Dismissed**. An issue sent to nobody
  is **Open** or **Resolved**, and whoever is tracking it resolves it. Outstanding issues are what Current Match shows
  for each team, so whoever is at the field next sees what is still wrong.
* A **note** is information only: something worth knowing later, such as a change a team made to its robot or
  something the field crew saw. It has no status, notifies nobody, and never counts as an open issue. It needs some
  text. A note about a team can be marked **No robot**, and an FTA can make a note **Private note (FTA only)**.

File an issue when someone needs to act. Also file an issue when the problem belongs on the team's record even
though it was dealt with on the spot (**Record and close**). File a note for context that needs no follow-up. Whether a record is an
issue or a note, and an issue's type, cannot be changed after it is filed.

Filing an Issue
---------------

**Add team issue** is on the Issues, Teams and team pages and on Current Match. It opens a form:

* **Record as** chooses **Issue** or **Note**. A note is information only: it has no status and never counts as an
  open issue. A role that can file only one of them is not asked.
* **Team** is chosen from a list, or is already set when the form is opened from a team's page.
* If the team is in the match on the field, from prestart on, a box reads **About** and the match, checked. It ties
  the issue to that match. Clear it to file against the team alone.
* **Type of issue** is one of: **DS**, **Radio**, **Robot controller**, **Bypassed**, **Power**, **Mechanical**,
  **Other**, **Reinspection (robot modified)**, **Ask the LRI for help**, **No robot** or **Other issue**. The type
  decides who gets it, and the form says so on the **Goes to:** line.
* **Comment** offers pre-made comments for the type, such as *Radio power cycled* or *Battery dead*. Tap one
  to fill in the reason, which can then be edited. A few comments send the issue to a different group than the type
  does, for example *Lost power* on a **Power** issue goes to the CSA. The **Goes to:** line changes to match.
* **Reason** is required for an **Other issue**, and for an issue sent to a group. A reinspection, or an issue
  about a checklist item, does not need one. The label says *(required)* or *(optional)*.

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - Type
     - Goes to
   * - **DS**, **Radio**, **Robot controller**, **Bypassed**
     - The CSA
   * - **Power**, **Mechanical**, **Other**, **Reinspection (robot modified)**
     - The robot inspectors
   * - **Ask the LRI for help**
     - The LRI
   * - **No robot**
     - Nobody: you track it
   * - **Other issue**
     - You choose under **Send it to**: the robot inspectors, the LRI, the CSA, or nobody

Select **Add issue**, or **Send to** and the group, to file it. The FTA and FTAA also have **Record and close**, for
what they already dealt with at the field. It keeps the issue on the team's record and sends it to nobody. It is not
offered for a reinspection or **Ask the LRI for help**.

Who can file which types:

* The FTA and FTAA can file every type except **Reinspection (robot modified)**.
* Robot Inspectors, the Inspection Manager and the LRI can file every type.
* Pit Administration can file every type except **No robot**, and cannot send an **Other issue** to nobody.
* The CSA can file only the types that go to nobody.
* The Event Admin cannot file issues.

Each issue sent to a group makes a notification for that group. See
:ref:`What Creates a Notification <greenlight-notification-events>`. The FTA and FTAA can also
:ref:`call someone to the field <greenlight-field-call>`, which is a notice and not an issue.

The Issues Page
---------------

The Issues page is one list of cards. Issues move through a workflow (**New**, **Active**, **Completed** or
**Dismissed**). Notes (see below) do not have a workflow. An issue filed against a match is listed under that match,
and elsewhere carries a chip naming the match. Issues and notes with no match are under **Not in a match**. Use the
filters at the top to narrow the list:

Show
    **Issues**, **Notes**, or **All**.

Group
    Robot inspectors, LRI or CSA. A note belongs to no group, so choosing a group leaves the notes out.

State
    **Outstanding**, **All**, **New**, **Active**, **Completed** or **Dismissed**.

Search
    A team number, team name or text.

**Group by** switches between tournament level and team. A worker of one group, such as the CSA, opens on that group's
outstanding requests. **Export** downloads the list (FTA and FTAA only).

Working an Issue
----------------

Select a card to open the issue. It shows the type, reason, who raised it, who it is assigned to, and its history.
The people who work that group's issues can add an optional note and then:

* **Start**, which assigns the issue to them
* **Complete**, or **Dismiss** a new issue
* **Reopen** a completed issue
* **Take over** an active issue someone else started, or **Release** it, which puts it back to **New**

Robot Inspectors, the Inspection Manager and the LRI work the robot inspector group. The LRI and Inspection Manager
work the LRI group. The CSA works the CSA group. The history records each hand-off.

On Current Match, the FTA and FTAA also see **Close** on an outstanding issue sent to the robot inspectors or the CSA.
It completes the issue without anyone working it, for a problem they fixed or saw fixed. A just-resolved
issue can be undone from the bar at the foot of the screen.

Notes
-----

**Add event issue** and **Add match issue** on the Issues page record an issue or a note that is not about a single
team. To record a note, choose **Note** under **Record as**. A note filed while the connection is down shows
*Not yet sent* and is sent when the connection returns.

A note is visible to the FTA, FTAA, CSA, Robot Inspectors, Inspection Manager and LRI by default. Any of them can
add, change, resolve and delete it. Use the pencil on a note to change it where it sits. The exception is an event
note, one about the event itself rather than a team or match, which the CSA does not see.

FTAs can record private notes with the **Private note (FTA only)**.

Multi-Division Events
---------------------

.. note::
   At a multi-division event, issues and notes belong to each division, and the Issues page shows only that
   division's. The CSA covers every division from the aggregator. See :ref:`Multi-division events
   <greenlight-fta-ftaa-csa-multi-division>` for the FTA, FTAA and CSA, and :ref:`What pooled volunteers see
   <greenlight-multi-division-pooled>`.
