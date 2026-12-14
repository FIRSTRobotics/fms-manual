.. _greenlight-pit-administration:

Pit Administration
==================

The Pit Administration role checks teams in at the event from **Team check-in**, and posts announcements to teams
from the **Announcements** page. Everyone else reads sent announcements on **Posted Announcements**, under the Event
menu. Announcements for volunteers are posted by the :ref:`Volunteer Coordinator <greenlight-volunteer-coordinator>`.

Pit admin can also file issues for a team that needs technical help.

Team check-in
-------------

The **Team check-in** page lists every team with its pit and a button showing **Checked in** or **Not checked in**.
Select the button as each team arrives. Select it again to undo. The heading counts how many teams are checked in,
and **Check in all** checks in every team at once.

A team that is not checked in cannot complete its inspection, and by default cannot be marked present in the queue.
The Event Admin can turn off the queue requirement in :ref:`Event settings <greenlight-event-admin>`.

When teams join or leave the event, Pit Administration gets a notification with the teams' numbers, and any new team left
without a free pit. The notification opens the pit map.

Filing an issue for a team
--------------------------

Pit Administration can file an issue for a team that asks for help. Select **Add team issue** (on the **Teams** page,
under the Event menu, or a team's page). Pick the team, and choose the type of issue. The type decides who gets
the issue. The form shows who on the **Goes to:** line:

* **Power**, **Mechanical** or **Other**, when a team asks for a robot inspector to come to its pit. These go to the
  robot inspectors.
* **DS**, **Radio**, **Robot controller** or **Bypassed**, when a team needs help from a Control System Advisor.
  These go to the CSA.
* **Ask the LRI for help**, for a question only the LRI can answer.
* **Reinspection (robot modified)**, when a team has changed its robot after inspection and needs it inspected
  again. It is available only after the team has completed its first inspection.
* **Other issue**, which lets you choose **Send it to** the robot inspectors, the LRI or the CSA.

Every type needs a reason except a reinspection. If the team has not been inspected yet, the form reminds you to send a
team that wants to start its inspection to the inspection table. Pit Administration cannot read the
issues it files. A team that wants to know where its request stands asks at the inspection table. See
:ref:`Issues and Notes <greenlight-issue-management>`.

Posting announcements
---------------------

.. image:: images/announcements.png
   :width: 280
   :align: center
   :alt: The Announcements page with a held announcement ready to announce and two scheduled announcements

1. Select **New announcement** and enter the text.
2. Choose **Post immediately**, or **Schedule for later** and pick a time.
3. Optionally mark it as a priority.
4. To read a scheduled announcement out over the PA, optionally tick **I will read this on the PA;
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
before it goes out. Posted announcements are listed with who posted them and when. After an announcement is sent, you cannot
edit it, but **Withdraw** removes it.

A scheduled announcement is held until its time and then posts by itself. Until then it is listed as **Needs
announcing**, and the next one due is highlighted.

Posted team announcements are shown on the event Pit Display and sent to teams that have signed up for
notifications.

Holding an announcement for manual release
------------------------------------------

Hold an announcement that someone reads over the PA, so it does not reach teams before it is read. If you tick
**hold it for manual release** on a scheduled team announcement, it does not post by itself. Nobody sees it until it is
released, and it then goes out as if it had been posted at that moment. Immediate announcements and volunteer
announcements cannot be held.

A held announcement is tagged **Held for manual release** in the scheduled list, with a **Release now** button to
release it early. When its time arrives:

* It moves to a **Ready to announce** section at the top of the page. The section shows how long ago it was due, with
  **Release**, **Edit** and **Cancel announcement**.
* Pit Administration gets a notice and a **Ready to announce** notification naming the announcement and its
  scheduled time, which opens the Announcements page.
* After five minutes it is marked **Overdue**, and one more notification, *Still waiting to be announced*, follows.

When an announcement is due, you can no longer change the hold option.
Release it, move it to a later time, or cancel it. The posted list shows a late release, for example
*Released 7 min late*.

.. _greenlight-pit-administration-multi-division:

Multi-division events
---------------------

.. note::
   This section covers what changes for Pit Administration at a multi-division event. For how such an event is
   organized, see :ref:`Multi-Division Events <greenlight-multi-division>`. For what pooled volunteers see, see
   :ref:`What pooled volunteers see <greenlight-multi-division-pooled>`.

At a multi-division event, Pit Administration signs in on the aggregator with a
link from the aggregator's Event Admin. Each session has a **scope**: one pit area, such as *Hall A*, or **All
divisions**. The page shows the scope at the top. The Event Admin sets it, not the device.

That supports one desk for every division, or a desk per pit area. It also supports one desk during check-in that
splits into a desk per pit area afterwards. When a desk moves, the Event Admin changes its devices' scope on the **Pooled sessions**
page and they keep working without a rescan.

The menu has **Home**, which is team check-in, and **Announcements**.

Combined check-in
~~~~~~~~~~~~~~~~~

The check-in list combines every division in the scope, with a **Division** column. Each check-in goes to the
team's own division. Select a team number to open the team's page in its division, where **Add team issue** works as at a single-field
event.

Announcements to several divisions
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The **New announcement** form adds **Post to these divisions**: tick each division that should get it. When you post to
several divisions, one copy is saved in each, so each division's teams receive it. The page lists it once, with
*Sent to* and the divisions.

* **Edit**, **Release**, **Cancel announcement** and **Withdraw** apply to every copy.
* If a division could not be reached, the page names it and offers **Retry failed divisions**.
* If copies have drifted apart (for example, one was released and another was not), the announcement shows which
  copies differ. It also shows a button to finish each one, such as **Withdraw in Curie**.

Announcements already posted stay where they were sent when a desk's scope changes.

Finals Pit Administration uses new links from the finals event and works as at a single-field event.
