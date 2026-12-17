.. _greenlight-inspection-team:

Inspecting a Team
=================

Select a team on the **Inspection** page to open the team's inspection page. The card at the top shows the state, the pit, the inspector, when the
inspection was started, and how many items are left. A **Waiting on CSA** chip shows while a CSA issue for the team
is open or active. Below it is the history of every change, with who made it and when.

.. image:: images/inspection-detail.png
   :width: 600
   :align: center
   :alt: The inspection page for team 2352, Not started, with Start inspection and Undo check-in

Check in
    Enter the robot weight, bumper weight and frame perimeter, then select **Check in**. **Total inspected
    weight** is optional: the weight of the robot with any extra mechanisms it can use.

Undo check-in
    A team checked in by mistake can be returned to **Not ready** with **Undo check-in**, in the **Measurements** card,
    while it is **Not started**. A reason is required. After all three measurements are in, the card folds up and shows
    them in a line.

Upcoming match
    If a team's inspection is not finished, a warning appears on the team's page if they are due to play a match soon.

Starting and pausing
    Check the team in before you start. Then tap **Start inspection** to assign the inspection to you, move the
    team to In progress, and open the checklist. While the team is in progress, **Pause** stops the inspection.

Ready to resume
    When someone marks a team **Ready to resume**, the inspector who was working it gets a notice and a notification
    reading "Team 254 is ready to resume inspection."

Ask the LRI for help
    If an inspector needs help, choose **Add team issue**. Then choose the type **Ask the LRI for help**, pick the
    team and give a reason. This raises an issue for the LRI and sends every LRI an **Issue raised** notification naming the
    team.

    The Inspection Manager and LRI work these issues from the **Issues** page. They use **Start** (which assigns the issue to
    them), **Complete** or **Dismiss**, each with an optional note, and **Reopen** for a completed issue.

Request reinspection
    When a team has modified its robot and needs it inspected again, a reinspection recorded in either of two ways.
    Choose **Add team issue**, then the type **Reinspection (robot modified)**. Or use **Request reinspection** in the
    **Reinspection** section of the team's inspection page.

    Reinspection is offered only after the team has completed its first inspection. Until then, the form explains why
    it is unavailable. Only one such request can be open for a team at a time. A reinspection also appears on the
    **Issues** page as an issue for the robot inspectors.

    After the reinspection is done, anyone in the inspection roles completes it with **Approve reinspection** on the
    team's inspection page. If the team has not checked in at the event, *FIRST* Green Light asks you to confirm first.
    The form has an optional **New robot weight**. A weight replaces the recorded robot weight. If you leave it blank,
    the log notes that no new weight was collected. A weight above the recorded total inspected weight is refused,
    and the reinspection stays open. The team's page lists each weight under **Robot weight history**.

    A request sends a **Reinspection requested** notification to the LRI and the Robot Inspectors.

    The team's page under **Teams** (in the Event menu) lists every reinspection for that team, open or completed,
    with who asked, who approved it and when. Open reinspections are also on the **Reinspections** tab of the
    **Inspection** page.

Pre-playoff reinspections
    Pre-playoff inspections are requested, worked and declined from the **Pre-playoff** tab of the **Inspection**
    page. See :ref:`Pre-playoff Inspections <greenlight-pre-playoff>`.

Issue management
    Issues for the robot inspectors appear on the **Issues** page, which lists them with the notes. The FTA, FTAA,
    CSA, Scorekeeper, Pit Administration and the inspection roles can raise them. Any robot inspector can
    work any of them. Field calls from the FTA or FTAA appear as notices such
    as "Fran is asking for a robot inspector", followed by the reason when one was given. A webhook can also post
    them to a chat channel. See :ref:`Chat Notifications (Webhooks) <greenlight-webhooks>`.

Notes
    Robot Inspectors, the Inspection Manager and the LRI can read and write notes about a team, on the **Issues** page
    and on the team's page. Their notes are shared with the technical roles.

The Robot Inspection Checklist
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The checklist shows the inspection items in sections, with how many items are left in total and in each section.
Each item can be in a state of:

* Unchecked
* Waiting for fix
* Checked
* Not applicable

Select **Checked** or **Waiting for fix** on an item. **Waiting for fix**
takes an optional note. It means that the robot failed that checklist item. **Unchecked** puts a finished item back.

For some inspection items, **Waiting for fix** also flags the item for the LRI, and its note is
required. The item says so: *Waiting for fix on this item also flags it for the LRI.*

The checklist, including the statement the team initials, is shown in the language chosen under **Language** in the
menu. Anything not translated shows in English.

An item tagged **New** or **Changed** has a rule that is new or different this season. The **Inspection Process** item
reminds you to tell teams that they can ask for a different inspector, or ask the LRI to take part in their
inspection. The header shows **Waiting on CSA** while a CSA issue for the team is open or active. Notes on an item,
and on the inspection, hold up to 4000 characters.

.. image:: images/checklist.png
   :width: 600
   :align: center
   :alt: A team's inspection checklist with remaining items only

Each item has a log of changes. Choose **Remaining items only** to hide finished ones, or **Only items flagged for
the LRI** to see only those. A robot without pneumatics can be marked as such, which removes those items.

The weight and frame perimeter items show the value recorded at check-in and take the measurement on the item
itself. A correction made here has the same effect as one made on the team's page, and is recorded
in the history.

**Request help** on an item offers:

* **Flag for LRI**, when the item needs the LRI's attention. A note saying what to look at is required.
* **Ask a CSA**, which raises a CSA issue linked to that item, with an optional reason. The item then shows a chip
  such as *CSA: Active* that opens the issue. A CSA does not need access to the checklist, because the issue shows
  the item and its rule.

When every item is done, the checklist offers **Certify and complete inspection**. The Team Captain and Team
Mentor each enter their initials, and the inspection moves to Inspected. If the team has not checked in at the event
with Pit Administration, *FIRST* Green Light first asks you to confirm. Select **Continue anyway** or **Cancel**.

If FMS cannot be reached, an item's result and an LRI flag show *Not yet sent* and are sent when the connection
returns. Measurements, pneumatics and **Certify** need the connection. See
:ref:`When the Connection Drops <greenlight-offline>`.
