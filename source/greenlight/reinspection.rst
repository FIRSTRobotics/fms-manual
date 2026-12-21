.. _greenlight-reinspection:

Reinspections
=============

A team that changes its robot after its first inspection needs the robot inspected again. *FIRST* Green Light
tracks each of these reinspections from the request to the approval.

This page covers the reinspection a team asks for. The pre-playoff reinspection of every team is separate. See
:ref:`Pre-playoff Inspections <greenlight-pre-playoff>`.

Requesting a Reinspection
-------------------------

Robot Inspectors, the Inspection Manager, the LRI and Pit Administration can record a team's reinspection request.
To request one:

1. Select **Add team issue**.
2. Choose the type **Reinspection (robot modified)**.
3. Choose the team.
4. Optionally, say what the team needs reinspected under **Reason (optional)**.
5. Select **Send to Robot inspectors**.

You can also request one from the **Reinspection** section of the team's inspection page. Fill in **What does the team
need reinspected?**, then select **Request reinspection**.

The request always goes to the robot inspectors. *FIRST* Green Light refuses it in these cases:

* The team has not completed its first inspection. The form says *Reinspection is available only after the team
  has completed its full inspection.*
* The team already has a reinspection waiting. Only one can be open for a team at a time.

Approving a Reinspection
------------------------

Any inspection role can approve a reinspection. After you reinspect the robot, approve it from the **Reinspections**
tab:

1. Find the team's card. It shows the reason, who asked and when.
2. Optionally, enter **Notes on the reinspection (optional)**.
3. If you re-weighed the robot, enter the **New robot weight**. The label shows the event's unit, such as
   **New robot weight (lb)**.
4. Select **Approve reinspection**.

The **Reinspection** section of the team's inspection page has the same notes and weight fields. There, the button
names the kind, such as **Approve reinspection (Team-requested reinspection)**.

The new robot weight replaces the recorded robot weight. Leave it blank if you did not re-weigh the robot. The log
then notes that no new weight was collected.

From the Issues Page
~~~~~~~~~~~~~~~~~~~~

A reinspection is also an issue, so you can work it from the **Issues** page with **Start**, **Complete** and
**Dismiss**. **Complete** approves the reinspection, but it does not let you enter a new robot weight. Use the
**Reinspections** tab or the team's inspection page when the robot was re-weighed.

**Dismiss** withdraws a request that is no longer needed. **Reopen** puts it back, unless the team already has another
reinspection waiting.

Reinspection History
--------------------

* The team's page under **Teams**, in the Event menu, has a **Reinspections** section for the inspection roles. It
  lists every reinspection the team has had, open or completed, with who asked, who approved it, when, and the notes.
  It opens by itself when a reinspection is waiting.
* The team's inspection page lists each weight under **Robot weight history**, including weights taken at a
  reinspection.
* The **Inspection log** records each request and approval. See
  :ref:`Inspection Manager and LRI <greenlight-inspection-manager-lri>`.

Reinspection Notifications
--------------------------

When a reinspection is requested:

* The LRI and the Robot Inspectors get a **Reinspection requested** notification, and an on-screen notice such as
  *Team 254 requested a reinspection.* Neither goes to the person who asked or to the Inspection Manager.
* The request appears on the **Reinspections** tab of the **Inspection** page, oldest first.
* It also appears on the **Issues** page as an issue for the robot inspectors.
* The inspection status board lists it under **Reinspection requests** and marks the team's pit.
* If the Event Admin has set an Inspector notifications webhook with **Reinspection requests from teams** turned on,
  the request is posted there. See :ref:`Chat Notifications (Webhooks) <greenlight-webhooks>`.

