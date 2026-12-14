.. _greenlight-test-area-manager:

Test Area Manager
=================

A test area is a place where teams wait their turn to verify robot operation with test elements, sometimes in an open layout and sometimes
on a real field set up for practice.. The Test Area Manager
runs the queue for each area from **Manage Test Areas** in the menu.  Every volunteer can see test area status on **Test Areas** under the Event menu.

Setting up an area
------------------

* **Add area** creates an area with a name, the number of slots, minutes per turn, and an admission mode: each team
  on its own clock, or teams admitted as a group. **Edit** changes an area and **Delete** removes it.
* **Hours** sets when the area is open on each event day, with **Opens** and **Closes** times. **Add day** adds
  another day.
* **Add window** adds a second opening window on the same day, such as the afternoon after a lunch break. The
  area admits teams only inside a window, but teams can keep joining the queue through the gaps until the day's
  last window closes.
* **Reservations open (optional)** lets teams join the queue before the area opens, for example from 8:00 for an
  area that opens at 9:00. Only the day's first window uses it. While reservations are open, and during a gap
  between windows, the area reads *Reservations open, area opens at 9:00*. Wait estimates start from the opening
  time.
* **Open queue** and **Close queue** switch the area on and off by hand.

Outside its hours an area shows as *Not open yet*, *Closed for the day* or *No hours today*.

The system makes no effort to prevent teams from joining the queue when it's unlikely there will be time
for them to test.

Running the queue
-----------------

* **Add team** puts a team in the queue.
* **Admit** moves a team into the area. **Leave early** frees a slot.
* **Move to front** and **Remove from queue** reorder the line.
* **Return to queue** undoes an admission.

Each area shows who is in it with time remaining, and who is waiting with an estimated wait. On a phone the buttons
on each row wrap onto more lines rather than running off the screen.

Teams that have signed up for test area notifications are notified once their estimated turn is within 20 minutes.

Status page
-----------

A **Test Area Status** page, which does not require signing in, can be shown on a screen near the area. It lists
who is up next and shows when the server cannot be reached. It is linked from the *FIRST* Green Light sign-in pages. It needs a
full-screen 1920x1080 window and says so when the window is smaller.

Multi-division events
---------------------

At a :ref:`multi-division event <greenlight-multi-division>`, the divisions in a pit area share one set of test
areas, so the test areas live on the aggregator rather than on any division. A division has no test areas of its
own.

* The Test Area Manager signs in on the aggregator with a link from the aggregator's Event Admin, and opens on
  **Manage Test Areas**. **Test Areas** in the menu shows the board.
* Each session has a **scope**, one pit area or **All divisions**, set by the Event Admin. You see and run only the
  areas for your scope.
* Each area has a **Serves** setting: the location whose divisions share it, or **Every location** for an event
  with one set of test areas. Only those divisions' teams see the area.
* Running the queue works as at a single-field event. Teams from every division in the area's location wait in one
  line.
* Teams still join from the cloud test-area page. 

There are no test areas at finals.
