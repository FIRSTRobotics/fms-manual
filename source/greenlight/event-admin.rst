.. _greenlight-event-admin:

Event Admin
===========

Event settings
--------------

The Event Admin and Inspection Manager see **Settings** in the menu.

**Unit system** sets the units for robot weights, dimensions and pit maps: imperial (feet and inches) or metric
(meters and centimeters). The default comes from the event's country. It must be saved before inspections can
begin, and it cannot be changed once a weight or dimension has been recorded.

Pit maps
--------

The Event Admin makes pit maps with **New map** on the Pit map page, and changes one with **Edit**. Everyone else
can view them.

* **Floor** sets the size of the floor and the units. A map's name is fixed once created; use **Copy** to make a
  version with another name.
* **Add** places a pit, a label, an area (pit administration, first aid, inspection, practice field, test area),
  an obstruction, a line or a marker (door, load-in, power). Click the floor to place it. Drag the empty floor to
  pan. Press and hold a shape, or right-click it, for its menu. The side panel sets address, size, color and
  rotation.
* **Generate pits** lays out rows of pits along aisles from a pit size, aisle width and street lettering. It can
  add the pit administration, inspection, test and first aid areas too.
* **Assign teams** places the teams into pits in order, either alternating lowest and highest team numbers or
  randomly. **Preview** shows the result first. Assigning replaces the pit address of every team on the map, and the
  map must be saved first.
* Adding or removing a single team in a pit is saved immediately. **Save** is for changes to the map itself.
* **Problems** lists errors and warnings found in the map, such as teams without a pit.

If two people edit the same map, the second to save is told that someone else saved first and has to **Reload**,
losing their unsaved changes.

Test areas
----------

The Event Admin can run test areas too; see :ref:`Test Area Manager <greenlight-test-area-manager>`.

View as another role
--------------------

An Event Admin can test what another volunteer sees: choose a role under **View as** at the bottom of the menu and
select **Start**. The bar turns dark and states **Viewing as** that role. While it is on, the session acts as that
role, so changes are made as that role. **Return to Event Admin** ends it.
