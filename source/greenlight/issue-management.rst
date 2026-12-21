.. _greenlight-issue-management:

Issues and Notes
================

The FTA, FTAA, Scorekeeper, CSA and inspection roles use the **Issues** page to manage issues and notes. Pit
Administration can file issues.

Issue or Note?
--------------

Issues and notes are both about a team, a match or the event, and both are listed on the Issues page and on
Current Match. The difference is whether something still has to be done.

* An **issue** is a problem to follow up. It has a type, such as **Radio** or **Power**, and a status, and it stays
  outstanding until it is closed. An issue sent to a group (the CSA, the robot inspectors or the LRI) notifies that
  group. It then moves through its workflow: **New**, **Active**, **Completed** or **Dismissed**. An issue sent to nobody
  is **Open** or **Resolved**, and whoever is tracking it resolves it. Outstanding issues are what Current Match shows
  for each team.
* A **note** is information only: something worth knowing later, such as
  something the field crew saw. It has no status, notifies nobody, and never counts as an open issue. A note about a team can be marked
  **No robot**, and an FTA can make a note **Private note (FTA only)**.

File an issue when someone needs to act. Also file an issue when it was dealt with on the spot (**Record and close**). File a note for context
that needs no follow-up.

Filing an Issue
---------------

.. image:: images/file-issue.png
   :width: 600
   :align: center
   :alt: The Add team issue form for team 2352, with the Type of issue choices

**Add team issue** is in the **+** menu on the Issues page, and in the heading of a team's page. On Current Match, a
station's sheet has **Add issue**, which opens the same form for that team and match. In the form:

* **Record as** chooses **Issue** or **Note**.
* **Match**, when you file from a team's page: choose **No match**, the team's last match, marked *(last)*, or
  **Earlier match**.
* **Type of issue** is one of: **DS**, **Radio**, **Robot controller**, **Bypassed**, **Power**, **Mechanical**,
  **Reinspection (robot modified)**, **Ask the LRI for help** or **Other**. The form offers only the types your
  role can file.
* **Send it to** chooses the group that gets the issue: **Robot inspectors**, **LRI** or **CSA**. The form chooses
  the type's usual group. Choose another group to replace it. **Other** has no usual group, so you must choose one.
  **Reinspection (robot modified)** and **Ask the LRI for help** always go to their own group, so the form shows a
  **Goes to:** line instead.
* **Comment** offers pre-made comments for the type, such as *Radio power cycled* or *Battery dead*. Tap one
  to fill in the reason, which can then be edited. A few comments name a different group than the type does, for
  example *Lost power* on a **Power** issue names the CSA. The form chooses that group, unless you already chose one.

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - Type
     - Usual group
   * - **DS**, **Radio**, **Robot controller**, **Bypassed**
     - The CSA
   * - **Power**, **Mechanical**
     - The robot inspectors
   * - **Reinspection (robot modified)**
     - The robot inspectors, always
   * - **Ask the LRI for help**
     - The LRI, always
   * - **Other**
     - None: you choose under **Send it to**

Select **Send to** and the group, such as **Send to CSA**, to file it. The FTA, FTAA, CSA, Robot Inspectors,
Inspection Manager and LRI also have **Record and close**, for an issue they have already dealt with, such as a radio
the CSA fixed in the pit. It files the issue as closed and notifies nobody. It is not offered for **Reinspection
(robot modified)** or **Ask the LRI for help**.

Who can file which types:

* Robot Inspectors, the Inspection Manager, the LRI and Pit Administration can file every type.
* The FTA and FTAA, CSA and the Scorekeeper can file every type except **Reinspection (robot modified)**.

Every role that can file can send an issue to any group, so a CSA can send an issue to the robot inspectors. At an
event that uses *FIRST* Green Light for the FTA and FTAA only, issues can go only to the CSA.

Who reads each group's issues:

* Issues sent to the robot inspectors: the Robot Inspectors, Inspection Manager, LRI, FTA, FTAA and Scorekeeper.
* Issues sent to the LRI: the Robot Inspectors, Inspection Manager, LRI and FTA.
* Issues sent to the CSA: the CSA, FTA, FTAA, Scorekeeper and the inspection roles.

A note or an issue filed while the
connection is down shows *Not yet sent* and is sent when the connection returns. See
:ref:`When the Connection Drops <greenlight-offline>`.

Each issue sent to a group makes a notification for that group. See
:ref:`What Creates a Notification <greenlight-notification-events>`.

The Issues Page
---------------

.. image:: images/issues.png
   :width: 600
   :align: center
   :alt: The Issues page as seen by the CSA, with the Show, Group and State filters

The Issues page lists issues and notes. Issues and notes with no match are under **Other notes**. Use the filters at
the top to narrow the list, and **Group by** to list by match or by team. A note belongs to no group, so choosing a
group leaves the notes out.

Working an Issue
----------------

.. image:: images/issue-detail.png
   :width: 600
   :align: center
   :alt: A New issue for the CSA, with Start, Dismiss and Add note, and its history

Select a card to open the issue. The people who work that group's issues can add an optional note and then:

* **Start**, which assigns the issue to them
* **Complete**, or **Dismiss** a new issue
* **Reopen** a completed issue, which makes it active again and assigns it to whoever reopened it
* **Restore to New** a dismissed issue
* **Take over** an active issue someone else started, or **Release** it, which puts it back to **New**
* **Add note**, which adds the note to the issue's history without changing its state

Robot Inspectors, the Inspection Manager and the LRI work the robot inspector group. The LRI and Inspection Manager
work the LRI group. The CSA works the CSA group.

On Current Match, the FTA and FTAA also see **Close** on an outstanding issue sent to the robot inspectors or the CSA.
**Close** completes the issue without anyone working it,
for a problem they fixed or saw fixed. A just-resolved
issue can be undone from the bar at the foot of the screen.

Notes
-----

A note records something worth knowing later that needs no follow-up, such as something the field crew saw. To file one,
choose **Note** under **Record as** in any of the issue forms. For a note about a whole match or the event, use
**Add match issue** or **Add event issue** on the Issues page.

Who can see and file a note depends on what it is about, its type, and whether it is private:

.. list-table::
   :header-rows: 1
   :widths: 40 12 18 10 20

   * - Note
     - FTA
     - FTAA, Scorekeeper
     - CSA
     - Robot Inspector, Inspection Manager, LRI
   * - About a team or a match
     - Yes
     - Yes
     - Yes
     - Yes
   * - About the event itself
     - Yes
     - Yes
     - No
     - Yes
   * - Type **Venue issue**
     - Yes
     - Yes
     - No
     - No
   * - Type **Volunteer issue**
     - Yes
     - No
     - No
     - No
   * - **Private note (FTA only)**
     - Yes
     - No
     - No
     - No

A **Volunteer issue** note is always private to the FTA. An Event Admin who uses **View as** sees and files what that
role can.

The types of a note depend on what it is about:

* An event note is **Venue issue**, **Volunteer issue** or **Other**.
* A match note is **Field electrical**, **Field mechanical**, **Venue issue**, **Volunteer issue** or **Other**.
* A team note uses the robot types above. A team note that is information only can also be marked **No robot**.

FTAs can record private notes with the **Private note (FTA only)**. The Scorekeeper can also file one, for example to
note what the FTA radios in, but cannot read it back.

Replies
~~~~~~~

Anyone who can add notes can answer a note with a reply, so the original stays as written.

Multi-Division Events
---------------------

.. note::
   At a multi-division event, issues and notes belong to each division, and the Issues page shows only that
   division's. The CSA covers every division from the aggregator. See :ref:`Multi-division events
   <greenlight-fta-ftaa-csa-multi-division>` for the FTA, FTAA and CSA, and :ref:`What pooled volunteers see
   <greenlight-multi-division-pooled>`.
