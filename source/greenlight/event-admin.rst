.. _greenlight-event-admin:

Event Admin
===========

Event setup
-----------

When the Event Admin signs in to an event that still needs setup, *FIRST* Green Light opens **Event setup**. It keeps
them there until every step is answered. The page shows *Step 1 of 3* and so on. Select **Save and continue** to save
each step. The last step's button is **Save and finish**, which takes you to your usual first page. If you leave part
way through, setup starts again at the first step that is still unanswered.

At an event that uses :ref:`all volunteer roles <greenlight-mode>`, there are three steps:

1. **Unit system**: **Imperial (feet and inches)** or **Metric (meters and centimeters)**. The suggested choice comes
   from the event's country.
2. **Queueing**: **Yes, queuers use Green Light** or **No, queueing is handled without Green Light**. This decides
   which match notifications teams get. With *FIRST* Green Light queueing, teams are told when queueing for their match is
   near and when to report. Without it, teams are told how many minutes until their match starts.
3. **Check-in and inspection**: clear **This event checks teams in through Green Light** or **This event inspects
   robots in *FIRST* Green Light** if the event does that without *FIRST* Green Light. Both are on to begin with. See
   :ref:`Event settings <greenlight-event-settings>`.

At an event that uses *FIRST* Green Light for the FTA and FTAA only, there is one step: the **CSA notifications** webhook,
where issues for the CSA and calls for a CSA are posted. It is optional. Select **Skip** if the event has no channel
yet; you or the CSA can set it later.

Until setup is finished, every other volunteer who signs in sees *Green Light opens for volunteers once the Event
Admin finishes setting up the event*. That page carries on by itself when setup is done. The test area status
board shows *Event setup in progress*. During setup the Event Admin's menu offers only **Report a bug** and
**Language**.

.. _greenlight-event-settings:

Event settings
--------------

**Event settings**, under **Settings**, holds the choices made in Event setup, and can be changed at any time. The
FTA, Inspection Manager and LRI can change them too. After you change a setting, select **Save**.

**Unit system** sets the units for robot weights, dimensions and pit maps. It must be chosen before inspections can
begin. It cannot be changed after a weight or dimension has been recorded.

**Check-in and inspection** has two settings. Turn one off if the event handles it without *FIRST* Green Light. Its pages
still work, but *FIRST* Green Light stops keeping teams out of matches over it.

* **This event checks teams in through Green Light**: a team must check in before it can be queued for a match or
  finish its inspection.
* **This event inspects robots in Green Light**: a team that has not passed inspection cannot be added to a practice
  match as a substitute, and the Event Manager flags it in the lineup.

**Queueing** has **Queuers use Green Light to call teams to matches**, as in Event setup, and **Max time from pit to
field (minutes)**, from 0 to 30, 3 to begin with. Teams are called this long plus two match cycles before their match.

At an event that uses *FIRST* Green Light for the FTA and FTAA only, the page has only the pit to field time, and says that
*FIRST* Green Light does not check teams in or inspect robots there.

Volunteer access
----------------

**Volunteer access**, under **Settings**, issues the links that bring volunteers in, and revokes links and sessions.
It is also available to the FTA and FTAA. See :ref:`Issuing Access <greenlight-access>`. The Scorekeeper issues the
first Event Admin link in FMS, and the Event Admin issues everything else here.

Pit maps
--------

The Event Admin makes the event's pit map with **New map** on the Pit map page, and changes it with **Edit**. An
event has one pit map, so **New map** is offered only until one exists. The toolbar has **Undo**, **Redo**, zoom,
**Add**, **Remove**, **Map** and **Save**.

* **Floor**, under **Map**, sets the size of the floor and the units. The map's name is fixed once created.
  **Print** and **Delete map** are under **Map** too.
* **Add** places a pit, a label, an area (pit administration, first aid, inspection, practice field, test area),
  an obstruction, a line or a marker (door, load-in, power). Select the floor to place it. Drag the empty floor to
  pan. Press and hold a shape, or right-click it, for its menu. The side panel sets address, size, color and
  rotation, and a shape's name turns with it. The grid is always shown.
* **Generate pits** lays out rows of pits along aisles from a pit size, aisle width and street lettering. It can
  add the pit administration, inspection, test and first aid areas too. A preview beside the settings (above them
  on a narrow screen) shows the block over a copy of the map as you change the settings. The preview gives the pit
  count, rows, first and last address, and how much floor the block covers. It also lists problems: settings that cannot be used, fewer pits
  than registered teams, and overlaps with what is already on the map, outlined in red. **Add to map** adds the
  block that was previewed, and is unavailable while there are errors. **Cancel** or Escape discards it.
* **Assign teams to pits**, under **Add** on a saved map, places the teams into pits in order. Choose the **Order**,
  **Lowest and highest alternating** or **Random**, then **Assign teams**. The teams appear on the map, marked as not
  saved. **Save** makes it final, replacing the pit address of every team on the map. **Cancel** drops it. Save the
  map before you assign teams. A change to the map drops the assignment.
* A team you add to or remove from a pit is saved immediately. **Save** is for changes to the map itself.
* The **Problems** list under the map shows errors and warnings found in the map. Select one to find it on the map. A
  pit with no team is a warning, not an error. The list gives how many and the first twelve addresses, and the
  map can still be saved. The editor also warns when a team has no pit on the map. It names the pits when the
  inspection status board would draw a team number too small to read.

Pit assignments follow the team list. A team that leaves the event frees its pit, and a team that joins takes a free
one. When the team list changes, the Event Admin and Pit Administration get one notification naming the teams, and any
new team left without a free pit. It opens the pit map.

If two people edit the same map, the second to save is told that someone else saved first and has to **Reload**.
They lose their unsaved changes.


View as another role
--------------------

An Event Admin can test what another volunteer sees. Choose a role under **View as** at the bottom of the menu, then
select **Start**. The bar turns dark and states **Viewing as** that role. While it is on, the session acts as that
role, so changes are made as that role. Select the name in the bar to open **Your Access**, where **Return to Event
Admin** ends it.

.. _greenlight-event-admin-multi-division:

Multi-division events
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
