.. _greenlight-inspection-team:

Inspecting a Team
=================

Select a team on the **Inspection** page to open the team's inspection page. Use it to check the team in, work the
checklist and certify the inspection. The history of every change is below the checklist.

.. image:: images/inspection-detail.png
   :width: 600
   :align: center
   :alt: The inspection page for team 2352, Not started, with Start inspection and Undo check-in

Check in
    Enter the robot weight, bumper weight and frame perimeter, then select **Check in**. **Total inspected
    weight** is the weight of the robot with any extra mechanisms it can use. You can check a team in without
    measurements, but you must enter all three before you can check those items or certify the inspection.

Undo check-in
    A team checked in by mistake can be returned to **Not ready** with **Undo check-in**, in the **Measurements** card,
    while it is **Not started**.

Upcoming match
    If a team's inspection is not finished, a warning appears on the team's page if they are due to play a match soon.

Starting and pausing
    Check the team in before you start. Then tap **Start inspection** to assign the inspection to you, move the
    team to In progress, and open the checklist. While the team is in progress, **Pause** stops the inspection.
    **Hold for** sets how long the team has to get ready.

Ready to resume
    A paused team moves to **Ready to resume** in either of two ways:

    * Someone selects **Mark ready to resume**. The inspector who was working the team gets a notice and a
      notification reading "Team 254 is ready to resume inspection."
    * Its hold timer runs out.

Ask the LRI for help
    If an inspector needs help, choose **Add team issue**, then **Ask the LRI for help**. The LRI sees these issues on
    the **Issues** page.

Reinspection
    Use the **Reinspection** section to request a reinspection when the team modifies its robot, and to approve a
    waiting reinspection. See :ref:`Reinspections <greenlight-reinspection>`. The section appears after the team's
    initial inspection.

Pre-playoff reinspections
    Pre-playoff inspections are requested, worked and declined from the **Pre-playoff** tab of the **Inspection**
    page. See :ref:`Pre-playoff Inspections <greenlight-pre-playoff>`.

Issue management
    Issues for the robot inspectors appear on the **Issues** page, with the notes. Field calls from the FTA or FTAA
    appear as notices such as "Fran is asking for a robot inspector". See
    :ref:`Issues and Notes <greenlight-issue-management>`.

Notes
    Robot Inspectors, the Inspection Manager and the LRI can read and write notes about a team, on the **Issues** page
    and on the team's page. Their notes are shared with the technical roles.

The Robot Inspection Checklist
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The checklist shows the inspection items in sections.
Each item can be:

* Unchecked
* Waiting for fix
* Checked
* Not applicable

Select **Checked** or **Waiting for fix** on an item. **Waiting for fix**
takes an optional note. It means that the robot failed that checklist item. **Unchecked** puts a finished item back.

For some inspection items, **Waiting for fix** also flags the item for the LRI, and its note is
required. The item says so: *Waiting for fix on this item also flags it for the LRI.*

An item tagged **New** or **Changed** has a rule that is new or different this season.

.. image:: images/checklist.png
   :width: 600
   :align: center
   :alt: A team's inspection checklist with remaining items only

Choose **Remaining items only** to hide finished items. The LRI can also choose **Only items flagged for the LRI**.
A robot without pneumatics can be marked as such, which removes those items.

**Request help** on an item offers:

* **Flag for LRI**, when the item needs the LRI's attention.
* **Ask a CSA**, which raises a CSA issue linked to that item. The item then shows a chip
  such as *CSA: Active* that opens the issue.

When every item is done, the checklist offers **Certify and complete inspection**. The Team Captain and Team
Mentor each enter their initials, and the inspection moves to Inspected.

If FMS cannot be reached, an item's result and an LRI flag show *Not yet sent* and are sent when the connection
returns. Measurements, pneumatics and **Certify** need the connection. See
:ref:`When the Connection Drops <greenlight-offline>`.
