.. _greenlight-inspection-page:

The Inspection Page
===================

The **Inspection** page lists every team's inspection. Select a team to open the team's inspection page, described
in :ref:`Working with a Team <greenlight-inspection-team>`. The page has three tabs, each with a count of the work
waiting in it:

**Inspections**
    Every team's first inspection, grouped by state. The count and bar across the top show how many teams are
    inspected. Select it to open **Details**, a key to the colors.
**Reinspections**
    The open reinspections, whether requested from **Add team issue** or from a team's inspection page.
**Pre-playoff**
    The pre-playoff inspection list. See :ref:`Pre-playoff Inspections <greenlight-pre-playoff>`.

On the **Inspections** tab, teams are listed in groups, in this order:

.. list-table::
   :widths: 25 75

   * - Ready to resume
     - A paused team that has come back and is ready to continue. Listed in the order the teams came back.
   * - Not started
     - Checked in and waiting. Teams are listed in the order they became ready, unless the LRI has reordered the list.
   * - In progress
     - An inspector is working with the team.
   * - Paused
     - Started, then stopped to wait for the team. The team that has been paused longest is listed first.
   * - Inspected
     - Complete. A completed inspection can be reopened if it was marked in error.
   * - Not ready
     - The team has not yet been checked in for inspection.

Each row shows how long the team has been in its state, the inspector, and how many checklist items are left and
waiting for a fix. A banner links to the checklist
items that are **waiting for a fix**. The Inspection Manager and LRI also see an **LRI items** link, to the
checklist items flagged for the LRI.

The LRI can change the order of teams in the **Not started** group.

The LRI and Inspection Manager can also switch the **Not started** list between **Queue order** and **Least
complete first**. The second view sorts by checklist progress, such as *40% complete*, and hides the reorder
controls. It does not change the stored order. Each browser remembers the choice.

A team in the **Not ready** or **Paused** group has an **Asked if ready** button. Select it after you ask the team
whether it is ready, and enter what the team said under **What did the team say?** if you want to. The row then shows
*Asked if ready at* a time and the inspector's name. Until then it shows *Not asked if ready yet*. The inspection log
records each ask.

Once a qualification schedule exists, a team that is in no qualification match does not count as needing inspection.
It leaves the status board, the Not started list and the inspection counts.

.. image:: images/inspection.png
   :width: 600
   :align: center
   :alt: The Inspection page as seen by the Inspection Manager

.. _greenlight-pre-playoff:

Pre-playoff Inspections
-----------------------

Pre-playoff inspections typically occur as teams exit the field after their final match.
The Inspection Manager or LRI selects **Request pre-playoff reinspection for all teams**, which queues a request
for each team. These requests do not send notifications. The list is in match order; **Sort by** changes it to
**Final match** or **Team number**.

A team can decline its pre-playoff inspection. Any inspection role records it on the team's behalf with
**Decline** on the team's card, giving a reason if there is one. Only the Inspection Manager and LRI can take a
decline back with **Undo decline**. The team returns to the state it would otherwise be in. A request the decline
cancelled is waiting again. A team that had not yet been asked is requested the next time the request for all
teams is used. The decline and the undo are both in the inspection log with who, when and why.

The Scorekeeper's **Pre-Playoff Inspection** report in Event Manager lists every team with its pre-playoff status,
who recorded it and when, and the reason for a decline.
