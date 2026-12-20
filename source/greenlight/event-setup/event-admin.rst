.. _greenlight-event-admin:

Event Admin
===========

.. _greenlight-event-admin-setup:

Event Setup
-----------

When the Event Admin signs in to an event that still needs setup, *FIRST* Green Light opens **Event setup**.

At an event that uses :ref:`all volunteer roles <greenlight-mode>`, there are up to three steps:

1. **Unit system**: **Imperial (feet and inches)** or **Metric (meters and centimeters)**.
2. **Queuing**: **Yes, queuers use Green Light** or **No, queuing is handled without Green Light**. Choose whether
   the event's queuers use *FIRST* Green Light to call teams to matches. See :ref:`Match Notifications for Teams
   <greenlight-event-admin-match-notifications>`.
3. **Check-in and inspection**: clear **This event checks teams in through Green Light** or **This event inspects
   robots in *FIRST* Green Light** if the event does that without *FIRST* Green Light. See
   :ref:`Event Settings <greenlight-event-settings>`.

.. image:: ../images/event-setup.png
   :width: 600
   :align: center
   :alt: Event setup, step 1 of 3: Unit system, with Imperial chosen

At an event that uses *FIRST* Green Light for the FTA and FTAA only, there is one step: **CSA and FTAA notifications**.
It sets the chat webhook that posts issues for the CSA, and calls for a CSA or the FTAA, to a channel. Select **Skip**
if the event has no channel yet.

The webhook is optional in every mode, and the Event Admin, FTA, FTAA or CSA can set or change it at any time. At an
event that uses all volunteer roles, CSAs get their issues and calls in *FIRST* Green Light, and Event setup does not
ask for a webhook. At an event for the FTA and FTAA only, CSAs do not sign in, so the webhook is the only way they hear
about issues and calls. See :ref:`Chat Notifications <greenlight-webhooks>`.

Until setup is finished, other volunteers are asked to wait.

.. image:: ../images/setup-pending.png
   :width: 600
   :align: center
   :alt: The Event setup in progress page that other volunteers see until setup is finished

.. _greenlight-event-settings:

Event Settings
--------------

Use **Event settings**, under **Settings**, to change the choices made in Event setup. The Event Admin and FTA can
change any setting. The Inspection Manager and LRI can change the inspection settings.

.. image:: ../images/event-settings.png
   :width: 600
   :align: center
   :alt: The Event settings page with the Unit system, Check-in and inspection, and Queuing sections

**Unit system** sets the units for robot weights, dimensions and pit maps. It must be chosen before inspections can
begin. It cannot be changed after a weight or dimension has been recorded.

Turn off a **Check-in and inspection** setting if the event handles that without *FIRST* Green Light. The pages still
work, but volunteers are no longer asked to confirm:

* **This event checks teams in through Green Light**: marking a team present in the queue, or completing its
  inspection, before it has checked in.
* **This event inspects robots in Green Light**: adding a team that has not passed inspection to a practice match.

**Queuing** has **Queuers use Green Light to call teams to matches**, as in Event setup, and **Max time from pit to
field (minutes)**, from 0 to 30, 3 to begin with.

.. _greenlight-event-admin-match-notifications:

Match Notifications for Teams
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Teams that sign up for notifications through the FRC Events team portal are told about each of their matches at every event,
whether or not the event uses *FIRST* Green Light.

**Max time from pit to field (minutes)** sets how early teams are told. Set a longer time when the pits are far from
the field. The queue board and the pit display use the same time.

What teams are told depends on **Queuers use Green Light to call teams to matches**:

* **On**: teams are told when queuing for their match is near, and when to report, with the queue time.
* **Off**, or an event that does not use *FIRST* Green Light for all volunteer roles: teams get one notification that
  says how many minutes until their match starts.

Volunteer Access
----------------

Use **Volunteer access**, under **Settings**, to issue the links that bring volunteers in, and to revoke links and
sessions. See :ref:`Turning On FIRST Green Light and Access <greenlight-access>`. The Scorekeeper issues the first
Event Admin link in Event Manager.

.. _greenlight-webhooks:

Chat Notifications
------------------

*FIRST* Green Light can post some volunteer notices to a Slack, Discord or Teams channel. These posts are
separate from the :ref:`notifications on a phone <greenlight-phone-notifications>`, which go to a person's device.

Set the webhooks on the **Notifications** page, under **Settings**.

.. image:: ../images/webhooks.png
   :width: 600
   :align: center
   :alt: The Notifications page as seen by the Event Admin, with the CSA and FTAA and the Inspector webhook cards

.. list-table::
   :header-rows: 1
   :widths: 30 45 25

   * - Card
     - Posts
     - Set by
   * - **CSA and FTAA notifications**
     - Issues for the CSA, and calls for a CSA or the FTAA
     - CSA, FTA, FTAA, Event Admin
   * - **Inspector notifications**
     - Issues for the robot inspectors and the LRI, reinspection requests, flagged checklist items, and calls for the
       LRI or a robot inspector
     - Inspection Manager, LRI, Event Admin

To start posting, enter the webhook URL under **Slack, Discord or Teams webhook URL** and select **Save**. Select
**Remove** to stop posting. A new, changed or removed URL takes effect after the next sync with the *FIRST* cloud, not
at once.

Use the **Post to this webhook** checkboxes on each card to choose which notices it posts. A call is posted when the FTA
or FTAA uses **Field call** and chooses that role.

Pit Maps
--------

The pit map shows teams where their pits are. The Event Admin makes it with **New map** on the Pit map page, and
changes it with **Edit**. A pit map can also be prepared before the event, so it is ready when *FIRST* Green Light
opens.

A map drawn on the FRC internal site has a locked layout: change its pits, areas and other shapes on the internal
site. You can still put teams in its pits in *FIRST* Green Light.

.. image:: ../images/pit-map-editor.png
   :width: 600
   :align: center
   :alt: The pit map editor with the demo pit map, its toolbar and the Selected panel

* Use **Floor**, under **Map**, to set the size of the floor, the units and the **Grid** spacing. **Rename**, **Print**
  and **Delete map** are under **Map** too.
* Use **Add** to place a pit, a label, an area (pit administration, first aid, inspection, practice field, test
  area), an obstruction (such as bleachers), a line or a marker (door, load-in, power). Select the floor to place it.
  Drag the empty floor to pan. Press and hold a shape, or right-click it, for its menu. The side panel sets address and
  size, and the color of an area, obstruction or label.
* Only areas, obstructions and labels can turn. Pits and markers always stay square to the floor, and a line goes
  wherever you drag its ends. A shape turns in 15° steps, by its turn handle, the **Rotation** list, or **Turn left
  45°** and **Turn right 45°**.
* A pit's address is a street letter and a number, such as C07. Along a street, one row of pits usually has odd
  numbers and the row facing it has even numbers. When you add a pit, or drag one next to a row its address does not
  fit, the editor offers a new address. **Renumber** gives the pit the next odd or even number in that street, to match
  its row. **Keep as is** leaves the address alone. To move a pit to another street, choose it under **Street** in the
  side panel. You can also type any address.
* Use **Generate pits** to lay out rows of pits along aisles from a pit size, aisle width and street lettering.
  **Add to map** adds the block that was previewed.
* Use **Assign teams to pits**, under **Add** on a saved map, to place the teams into pits in order. Choose the
  **Order**, **Lowest and highest alternating** or **Random**, then **Assign teams**. **Save** makes it final, replacing
  the pit address of every team on the map. **Cancel** drops it. Save the map before you assign teams. A change to the
  map drops the assignment.
* A team you add to or remove from a pit is saved immediately. **Save** is for changes to the map itself.
* The **Problems** list under the map names what to fix. Select one to find it on the map.

Pit assignments follow the team list. A team that leaves the event frees its pit, and a team that joins takes a free
one. When the team list changes, the Event Admin and Pit Administration get one notification naming the teams, and any
new team left without a free pit.

.. _greenlight-update:

Green Light Updates
-------------------

Use **Green Light update**, under **Event**, to control when a waiting update of *FIRST* Green Light installs.
**Install now** installs it as soon as no match is running. **Defer to tonight** holds it until overnight. The FTA and
Event Admin are notified when an update is ready, installed, rolled back or blocked.

View as Another Role
--------------------

Use **View as**, at the bottom of the menu, to test what another volunteer sees. Choose a role, then select **Start**.
While it is on, the session acts as that role, so changes are made as that role. Select the name in the bar to open
**Your Access**, where **Return to Event Admin** ends it.

.. image:: ../images/view-as-role.png
   :width: 600
   :align: center
   :alt: The header while an Event Admin views as a Queuer: the bar is dark and reads Viewing as Queuer

.. _greenlight-event-admin-multi-division:

Multi-Division Events
---------------------

.. note::
   This section covers what changes for the Event Admin at a multi-division event. For how such an event is
   organized, see :ref:`Multi-Division Events <greenlight-multi-division>`.

A multi-division event has two kinds of Event Admin.

**A division's Event Admin** works as at a single-field event, for that division only.

**The aggregator's Event Admin** sets up and runs the aggregator. The aggregator's Event Admin pairs the divisions,
defines locations, issues pooled links and moves pooled sessions between locations. See the :ref:`Deployment Guide <greenlight-multi-division-deployment>`.

**View as** does not apply on the aggregator: its Event Admin always sees the aggregator's pages. To check what a
division's volunteers see, use **View as** as that division's Event Admin.
