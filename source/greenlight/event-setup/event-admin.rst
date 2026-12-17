.. _greenlight-event-admin:

Event Admin
===========

.. _greenlight-event-admin-setup:

Event Setup
-----------

When the Event Admin signs in to an event that still needs setup, *FIRST* Green Light opens **Event setup**.

At an event that uses :ref:`all volunteer roles <greenlight-mode>`, there are three steps:

1. **Unit system**: **Imperial (feet and inches)** or **Metric (meters and centimeters)**. The suggested choice comes
   from the event's country.
2. **Queuing**: **Yes, queuers use Green Light** or **No, queuing is handled without Green Light**. Choose whether
   the event's queuers use *FIRST* Green Light to call teams to matches. See :ref:`Match Notifications for Teams
   <greenlight-event-admin-match-notifications>`.
3. **Check-in and inspection**: clear **This event checks teams in through Green Light** or **This event inspects
   robots in *FIRST* Green Light** if the event does that without *FIRST* Green Light. Both are on to begin with. See
   :ref:`Event Settings <greenlight-event-settings>`.

.. image:: ../images/event-setup.png
   :width: 600
   :align: center
   :alt: Event setup, step 1 of 3: Unit system, with Imperial chosen

At an event that uses *FIRST* Green Light for the FTA and FTAA only, there is one step: **CSA and FTAA notifications**.
It sets the webhook that posts issues for the CSA, and calls for a CSA or the FTAA, to a chat channel. It is optional.
Select **Skip** if the event has no channel yet. **Skip** asks you to confirm, because CSAs do not sign in at such an
event and the webhook is the only way they hear about issues and calls. Until a webhook is set, Current Match shows a
reminder with **Set the webhook**, and the field call and issue forms say that the CSA will not be notified.

The webhook is optional in every mode. At an event that uses all volunteer roles, Event setup does not ask for it. The
Event Admin, FTA, FTAA or CSA can set or change it at any time. Without it, CSAs still get their issues and calls in
*FIRST* Green Light at an event that uses all volunteer roles. At an event that uses *FIRST* Green Light for the FTA
and FTAA only, CSAs do not sign in, so the webhook is the only way they hear about issues and calls. See
:ref:`Chat Notifications (Webhooks) <greenlight-webhooks>`.

Until setup is finished, other volunteers are asked to wait.

.. image:: ../images/setup-pending.png
   :width: 600
   :align: center
   :alt: The Event setup in progress page that other volunteers see until setup is finished

.. _greenlight-event-settings:

Event Settings
--------------

**Event settings**, under **Settings**, holds the choices made in Event setup. The Event Admin, FTA, Inspection Manager
and LRI can change them.

.. image:: ../images/event-settings.png
   :width: 600
   :align: center
   :alt: The Event settings page with the Unit system, Check-in and inspection, and Queuing sections

**Unit system** sets the units for robot weights, dimensions and pit maps. It must be chosen before inspections can
begin. It cannot be changed after a weight or dimension has been recorded.

**Check-in and inspection** has two settings. Turn one off if the event handles it without *FIRST* Green Light. Its pages
still work, but *FIRST* Green Light stops asking volunteers to confirm over it.

* **This event checks teams in through Green Light**: *FIRST* Green Light asks a volunteer to confirm before it marks
  a team that has not checked in as present in the queue, or completes its inspection. The volunteer selects
  **Continue anyway** or **Cancel**.
* **This event inspects robots in Green Light**: *FIRST* Green Light asks a volunteer to confirm before it adds a team
  that has not passed inspection to a practice match as a substitute. The Event Manager flags the team in the
  lineup.

**Queuing** has **Queuers use Green Light to call teams to matches**, as in Event setup, and **Max time from pit to
field (minutes)**, from 0 to 30, 3 to begin with. Teams are called this long plus two match cycles before their match.

At an event that uses *FIRST* Green Light for the FTA and FTAA only, the page has only the pit to field time, and says that
*FIRST* Green Light does not check teams in or inspect robots there.

.. _greenlight-event-admin-match-notifications:

Match Notifications for Teams
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Teams that sign up for notifications are told about each of their matches at every event, whether or not the
event uses *FIRST* Green Light. The notifications are sent from the *FIRST* cloud, at each match's queue time, so
they do not depend on what the queuers do.

**Max time from pit to field (minutes)** sets how early teams are told. A match's queue time is this many minutes plus
two match cycles before its estimated start. It moves as the schedule runs early or late. The first two matches after
a break when robots cannot be loaded, such as opening ceremonies, queue together before the break. That way, the
first match can be loaded before it starts. Set a longer time when the pits are far from the field. The same queue time
drives the queue board and the pit display.

What teams are told depends on **Queuers use Green Light to call teams to matches**:

* **On**: teams are told when queuing for their match is near, and when to report, with the queue time.
* **Off**, or an event that does not use *FIRST* Green Light for all volunteer roles: teams get one notification that
  says how many minutes until their match starts.

Volunteer Access
----------------

**Volunteer access**, under **Settings**, issues the links that bring volunteers in, and revokes links and sessions.
 See :ref:`Turning On FIRST Green Light and Access <greenlight-access>`. The Scorekeeper issues the
 first Event Admin link in Event Manager.

.. _greenlight-webhooks:

Chat Notifications (Webhooks)
-----------------------------

*FIRST* Green Light can post some notices to a Slack, Discord or Teams channel through a webhook. These posts are
separate from the :ref:`notifications on a phone <greenlight-phone-notifications>`, which go to a person's device.

Set the webhooks on the **Notifications** page, under **Settings**. The page has up to two cards. Each role sees only
the cards it can set.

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

To start posting, enter the webhook URL under **Slack, Discord or Teams webhook URL** and select **Save**. The card
then shows **Posting to** and the URL with part of it hidden. Select **Remove** to stop posting.

The FTA and CSA can share one channel. Point the **CSA and FTAA notifications** webhook at it. A call for the FTAA
from **Field call** posts to this webhook.

Each card has a **Post to this webhook** list with one checkbox for each kind of notice. All are on to begin with. A
change takes effect right away. Turning one off stops only the post. People still get the notice in *FIRST* Green
Light.

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - **CSA and FTAA notifications** checkbox
     - Posts when
   * - **Issues for the CSA**
     - Someone sends an issue to the CSA.
   * - **Calls for a CSA at the field**
     - The FTA or FTAA uses **Field call** and chooses **CSA**.
   * - **Calls for the FTAA at the field**
     - The FTA or FTAA uses **Field call** and chooses **FTAA**.

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - **Inspector notifications** checkbox
     - Posts when
   * - **Issues for the robot inspectors**
     - Someone sends an issue to the robot inspectors.
   * - **Issues for the LRI**
     - Someone sends an issue to the LRI.
   * - **Reinspection requests from teams**
     - Someone requests a reinspection because a team modified its robot.
   * - **Pre-playoff reinspection requests**
     - Someone requests a pre-playoff reinspection.
   * - **Checklist items flagged for the LRI**
     - An inspector flags a checklist item for the LRI.
   * - **Calls for the LRI at the field**
     - The FTA or FTAA uses **Field call** and chooses **LRI**.
   * - **Calls for a robot inspector at the field**
     - The FTA or FTAA uses **Field call** and chooses **Robot inspector**.

Pit Maps
--------

The Event Admin makes the event's pit map with **New map** on the Pit map page, and changes it with **Edit**. An
event has one pit map, so **New map** is offered only until one exists. A pit map can also be prepared before the event,
so it is ready when *FIRST* Green Light opens.

The toolbar has **Undo**, **Redo**, zoom, **Add**, **Remove**, **Map** and **Save**.

.. image:: ../images/pit-map-editor.png
   :width: 600
   :align: center
   :alt: The pit map editor with the demo pit map, its toolbar and the Selected panel

* **Floor**, under **Map**, sets the size of the floor and the units. **Rename**, **Print** and **Delete map** are
  under **Map** too. A new name is saved with the map, when you select **Save**.
* **Add** places a pit, a label, an area (pit administration, first aid, inspection, practice field, test area),
  an obstruction (such as bleachers), a line or a marker (door, load-in, power). Select the floor to place it. Drag the empty floor to
  pan. Press and hold a shape, or right-click it, for its menu. The side panel sets address and size, and the color of an area, obstruction or label. The grid
  is always shown.
* Only areas, obstructions and labels can turn. Pits and markers always stay square to the floor, and a line goes
  wherever you drag its ends. A shape turns in 15° steps, by its turn handle, the **Rotation** list, or **Turn left
  45°** and **Turn right 45°**.
* A pit's address is a street letter and a number, such as C07. Along a street, one row of pits usually has odd
  numbers and the row facing it has even numbers. When you add a pit, or drag one next to a row its address does not
  fit, the editor offers a new address, for example *Renumber C07 as C12 to match the row beside it?* **Renumber**
  gives the pit the next odd or even number in that street, to match its row. **Keep as is** leaves the address alone.
  Renumbering is its own **Undo** step, so you can undo it and keep the move. To move a pit to another street, choose
  it under **Street** in the side panel. When the pit stands beside a different street from the one in its address,
  **Use street C, beside it** does this in one step. You can also type any address.
* **Generate pits** lays out rows of pits along aisles from a pit size, aisle width and street lettering. It also lists problems: settings
  that cannot be used, fewer pits
  than registered teams, and overlaps with what is already on the map, outlined in red. **Add to map** adds the
  block that was previewed, and is unavailable while there are errors. **Cancel** or Escape discards it.
* **Assign teams to pits**, under **Add** on a saved map, places the teams into pits in order. Choose the **Order**,
  **Lowest and highest alternating** or **Random**, then **Assign teams**. The teams appear on the map, marked as not
  saved. **Save** makes it final, replacing the pit address of every team on the map. **Cancel** drops it. Save the
  map before you assign teams. A change to the map drops the assignment.
* A team you add to or remove from a pit is saved immediately. **Save** is for changes to the map itself.
* The **Problems** list under the map shows errors and warnings found in the map. Select one to find it on the map. A
  pit with no team, or a team with no pit, is a warning, not an error. It names the pits when the
  inspection status board would draw a team number too small to read.

Pit assignments follow the team list. A team that leaves the event frees its pit. If it returns, it gets the same pit back, unless another team has taken
it. A team that joins takes a free
one. When the team list changes, the Event Admin and Pit Administration get one notification naming the teams, and any
new team left without a free pit. It opens the pit map.

If two people edit the same map, the second to save is told that someone else saved first and has to **Reload**.
They lose their unsaved changes.


.. _greenlight-update:

Green Light Updates
-------------------

**Green Light update**, under **Event**, is for the FTA and Event Admin only. It shows whether a new version of
*FIRST* Green Light is waiting, and when it installs: as soon as no match is running, at the next break, or overnight.
**Install now** installs it as soon as no match is running. **Defer to tonight** holds it until overnight.

Everyone gets a **Reload** prompt after *FIRST* Green Light has updated. The FTA and Event Admin are also notified
when an update is ready, installed, rolled back or blocked.

View as Another Role
--------------------

An Event Admin can test what another volunteer sees. Choose a role under **View as** at the bottom of the menu, then
select **Start**. The bar turns dark and states **Viewing as** that role. While it is on, the session acts as that
role, so changes are made as that role. Select the name in the bar to open **Your Access**, where **Return to Event
Admin** ends it.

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

**A division's Event Admin** works as at a single-field event, for that division only, with two differences:

* The division has no test areas of its own. The shared test areas are run on the aggregator.
* Pooled volunteers (CSA, Pit Administration, Test Area Manager, Volunteer Coordinator and entrance queuers) sign
  in on the aggregator. Their links do not come from the division.

**The aggregator's Event Admin** sets up and runs the aggregator. The aggregator's Event Admin pairs the divisions,
defines locations, issues pooled links and moves pooled sessions between locations. That link comes from the Green Light Aggregator
Setup app on the aggregator. Their pages are under **Settings**: **Members**, **Locations**, **Pooled access** and
**Pooled sessions**. See the :ref:`Deployment Guide <greenlight-multi-division-deployment>`.

**View as** does not apply on the aggregator: its Event Admin always sees the aggregator's pages. To check what a
division's volunteers see, use **View as** as that division's Event Admin.
