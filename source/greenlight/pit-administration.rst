.. _greenlight-pit-administration:

Pit Administration
==================

Pit Administration staffs the pit administration desk. In *FIRST* Green Light, Pit Administration:

* Checks teams in as they arrive at the event. See :ref:`Team Check-In <greenlight-team-checkin>`.
* Posts announcements to teams, or to everyone. See :ref:`Announcements <greenlight-announcements>`.
* Files an issue for a team that needs technical help. See :ref:`Filing an Issue for a Team
  <greenlight-pit-administration-file-issue>`.

.. toctree::
   :hidden:

   team-checkin
   announcements

.. _greenlight-pit-administration-file-issue:

Filing an Issue for a Team
--------------------------

Pit Administration can file an issue for a team that asks for help. Select **Add team issue** on the team's page, which
you reach from the **Teams** page under the Event menu. Choose the type of issue. Each type has a usual group, and the
form chooses it under **Send it to**. Choose another group to replace it. The form shows the group on the
**Goes to:** line when the type has no choice:

* **Power** or **Mechanical**, when a team asks for a robot inspector to come to its pit. These go to the robot
  inspectors.
* **DS**, **Radio**, **Robot controller** or **Bypassed**, when a team needs help from a Control System Advisor.
  These go to the CSA.
* **Ask the LRI for help**, for a question only the LRI can answer. It always goes to the LRI.
* **Reinspection (robot modified)**, when a team has changed its robot after inspection and needs it inspected
  again. It always goes to the robot inspectors. It is available only after the team has completed its first
  inspection.
* **Other**, which has no usual group. You must choose **Send it to** the robot inspectors, the LRI or the CSA.

Every type needs a reason except a reinspection. Pit Administration cannot read the
issues it files. A team that wants to know where its request stands, or cancel a request, asks at the inspection table. See
:ref:`Issues and Notes <greenlight-issue-management>`.

.. _greenlight-pit-administration-multi-division:

Multi-Division Events
---------------------

.. note::
   This section covers what changes for Pit Administration at a multi-division event. For how such an event is
   organized, see :ref:`Multi-Division Events <greenlight-multi-division>`. For what pooled volunteers see, see
   :ref:`What Pooled Volunteers See <greenlight-multi-division-pooled>`.

At a multi-division event, Pit Administration signs in on the aggregator with a
link from the aggregator's Event Admin. Each session has a **scope**: one pit area, such as *Hall A*, or **All
divisions**. The page shows the scope at the top. The Event Admin sets it, not the device.

That supports one desk for every division, or a desk per pit area. It also supports one desk during check-in that
splits into a desk per pit area afterwards. When a desk moves, the Event Admin changes its devices' scope on the **Pooled sessions**
page and they keep working without a rescan.

The menu has **Home**, which is team check-in, and **Announcements**. Check-in combines every division in the
scope. See :ref:`Team Check-In at Multi-Division Events <greenlight-team-checkin-multi-division>`.
Announcements can be posted to several divisions at once. See :ref:`Announcements at Multi-Division Events <greenlight-announcements-multi-division>`.
