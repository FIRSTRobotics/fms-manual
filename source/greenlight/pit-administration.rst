.. _greenlight-pit-administration:

Pit Administration
==================

The Pit Administration role checks teams in at the event from **Team check-in**, and posts announcements to teams
from the **Announcements** page. Everyone else reads sent announcements on **Posted Announcements**, under the Event
menu. Announcements for volunteers are posted by the :ref:`Volunteer Coordinator <greenlight-volunteer-coordinator>`.

Team check-in
-------------

The **Team check-in** page lists every team with its pit and a button showing **Checked in** or **Not checked in**.
Select the button as each team arrives; select it again to undo. The heading counts how many teams are checked in,
and **Check in all** checks in every team at once.

A team that is not checked in cannot be marked present in the queue or complete its inspection. The Scorekeeper can
print the teams still to check in with the **Teams Not Checked In Report** in Event Manager.

Asking for help for a team
--------------------------

Pit Administration can ask on a team's behalf. Choose **Request** (on the **Teams** page, under the Event menu,
or a team's page), pick the team, and choose what the team needs:

* **Robot inspector**, when a team asks for an inspector to come to its pit. An **Issue raised** notification
  goes to the Robot Inspectors, Inspection Manager and LRI, who work it from the Issues page.
* **CSA**, when a team needs help from a Control System Advisor. An **Issue raised** notification goes to the CSA.
* **Ask the LRI for help**, for a question only the LRI can answer. An **Issue raised** notification goes to the
  LRI.
* **Reinspection (robot modified)**, when a team has changed its robot after inspection and needs it inspected
  again. It is available only once the team has completed its first inspection; until then the menu says so. A
  **Reinspection requested** notification goes to the LRI and the Robot Inspectors.

The first three need a reason; for a reinspection it is optional. If the team has not been inspected yet, the
request reminds you that a team that wants to start its inspection should go to the inspection table. The page
confirms that the request was sent and stays where it is. Pit Administration can ask but cannot look at the
requests afterwards: it does not see the Issues page or the reinspection list. A team that wants to know where its
request stands asks at the inspection table.

Posting announcements
---------------------

.. image:: images/announcements.png
   :width: 280
   :align: center
   :alt: The Announcements page with a held announcement ready to announce and two scheduled announcements

1. Select **New announcement** and enter the text.
2. Choose **Post immediately**, or **Schedule for later** and pick a time.
3. Optionally mark it as a priority.
4. For a scheduled announcement that will be read out over the PA, optionally tick **I will read this on the PA;
   hold it for manual release** (see below).
5. Select **Post** (or **Save** for a scheduled one).

Scheduled announcements must be in the future, on an event day, between 6:00 AM and 10:00 PM.

.. note::
    Posting creates an **Announcement** notification for every volunteer, whatever their role. A scheduled
    announcement creates it when it is released, not when it is saved. Editing, cancelling and withdrawing do not
    create a notification, and withdrawing does not remove one already sent. See
    :ref:`What creates a notification <greenlight-notification-events>`.

Managing
--------

Scheduled announcements are listed with their time. Edit one, or select **Cancel announcement** to remove it
before it goes out. Posted announcements are listed with who posted them and when. An announcement cannot be
edited once sent, but **Withdraw** removes it.

A scheduled announcement is held until its time and then posts by itself. Until then it is listed as **Needs
announcing**, and the next one due is highlighted.

Posted team announcements are shown on the event Pit Display and sent to teams that have opted in to
notifications.

Holding an announcement for manual release
------------------------------------------

An announcement that someone reads over the PA should not reach teams before it is read. Ticking **hold it for
manual release** on a scheduled team announcement stops it from posting by itself. Nobody sees it until it is
released, and it then goes out as if it had been posted at that moment. Immediate announcements and volunteer
announcements cannot be held.

A held announcement is tagged **Held for manual release** in the scheduled list, with a **Release now** button for
releasing it early. When its time arrives:

* It moves to a **Ready to announce** section at the top of the page, showing how long ago it was due, with
  **Release**, **Edit** and **Cancel announcement**.
* Pit Administration gets a notice and a **Ready to announce** notification naming the announcement and its
  scheduled time, which opens the Announcements page.
* After five minutes it is marked **Overdue**, and one more notification, *Still waiting to be announced*, follows.

Nothing is ever released automatically. Once an announcement is due, the hold option can no longer be changed:
release it, move it to a later time, or cancel it. A late release is shown in the posted list, for example
*Released 7 min late*.
