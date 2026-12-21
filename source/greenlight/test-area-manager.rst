.. _greenlight-test-area-manager:

Test Area Manager
=================

A test area is a place where teams wait their turn to verify robot operation with test elements. It is sometimes
an open layout and sometimes a real field set up for practice. The Test Area Manager
runs the queue for each area from **Manage Test Areas** in the menu. The FTA and Event Admin can also manage test
areas on that page. Every volunteer can see test area status on **Test Areas** under the Event menu.

Setting Up an Area
------------------

* **Add area** creates an area with a name, the number of slots, minutes per turn, and an admission mode. The mode is
  either each team on its own clock, or teams admitted as a group. **Edit** changes an area and **Delete** removes it.
* **Hours** sets when the area is open on each event day, with **Opens** and **Closes** times. **Add day** adds
  another day. A new area opens its hours editor with a first day filled in.
* **Add window** adds a second opening window on the same day, such as the afternoon after a lunch break. The
  area admits teams only inside a window, but teams can keep joining the queue through the gaps until the day's
  last window closes.
* **Reservations open (optional)** lets teams join the queue before the area opens, for example from 8:00 for an
  area that opens at 9:00. Only the day's first window uses it. While reservations are open, and during a gap
  between windows, the area reads *Reservations open, area opens at 9:00*. Wait estimates start from the opening
  time.
* **Open queue** and **Close queue** switch the area on and off by hand.

An area with no hours admits no teams. Its card shows the notice *No hours set. Teams can't join this area until you
add its hours.* Select **Set hours** on the notice to open the hours editor.

Outside its hours an area shows as *Not open yet*, *Closed for the day* or *No hours today*.

The system makes no effort to prevent teams from joining the queue when it is unlikely there will be time
for them to test.

Running the Queue
-----------------

* **Add team** puts a team in the queue.
* **Admit** moves a team into the area. **Leave early** frees a slot.
* **Move to front** and **Remove from queue** reorder the line.
* **Return to queue** undoes an admission.

.. image:: images/test-areas-manage.png
   :width: 600
   :align: center
   :alt: Manage Test Areas with one team in the area and one waiting

Each area shows who is in it with time remaining, and who is waiting with an estimated wait. On a phone the buttons
on each row wrap onto more lines rather than running off the screen.

Teams that have signed up for test area notifications get a notification when their estimated turn is within 20
minutes.

Status Page
-----------

You can show the **Test Area Status** page, which needs no sign-in, on a screen near the area. It lists
who is up next and shows when the server cannot be reached. The *FIRST* Green Light sign-in pages link to it. It needs a
full-screen 1920x1080 window and says so when the window is smaller.

.. image:: images/test-area-status.png
   :width: 600
   :align: center
   :alt: The Test Area Status page on a 1920x1080 display, with the team in the area, its time left and the team up next

Multi-Division Events
---------------------

.. note::
   At a multi-division event the test areas are shared by the divisions and run on the aggregator, and there are no
   test areas at finals. See :ref:`Test Areas <greenlight-multi-division-test-areas>` in Multi-Division Events.
