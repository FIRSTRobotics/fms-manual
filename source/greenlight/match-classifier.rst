.. _greenlight-match-classifier:

Match Classifier Tags
=====================

After each match, the match classifier tags what it sees in each station's driver station log, such as a link loss and
its likely cause. The **Current Match** page shows a subset of those tags as badges. This lets the FTA, FTAA and CSA
know what happened to a team before it plays again.

Tags are information. They are not issues until someone records one with **Add issue**.

Where Tags Appear
-----------------

Tags appear on Current Match as team badges and a field-wide notice. See :ref:`Match Classifier Badges
<greenlight-current-match-badges>`.

.. image:: images/classifier-badges.png
   :width: 600
   :align: center
   :alt: Two red alliance stations on Current Match, one marked Bypassed in last match and one marked Radio fault

Team Tags
---------

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Badge
     - What it means
   * - **Power fault**
     - The robot lost its link for 10 seconds or more. In the 15 seconds before that, the robot browned out or its
       battery fell below 8 V.
   * - **Radio fault**
     - The robot lost its link for 10 seconds or more with healthy battery voltage (11 V or more) and then came back.
   * - **Abrupt total loss**
     - The robot lost its link with healthy battery voltage and at least 1 minute of the match left. It did not come
       back.
   * - **Link loss**
     - The robot lost its link for 10 seconds or more, but the log does not say enough to name a cause.
   * - **Controller-only loss**
     - The radio stayed linked, but the robot controller stopped responding for 10 seconds or more.
   * - **Intermittent link**
     - The robot lost its link one or more times, for 3 seconds or less each time. These brief dropouts often come
       from the match, not the robot.
   * - **Short link loss**
     - The robot lost its link one or more times, for more than 3 seconds but less than 10 each time. A robot that
       does this is more likely to do it again.
   * - **Repeat power risk**
     - The team has had at least one *Power fault* earlier at this event. More earlier faults rank it higher.
   * - **Repeat radio risk**
     - As *Repeat power risk*, for *Radio fault*.
   * - **Old driver station software**
     - The driver station is running an older version than the newest one FMS knows about.
   * - **Bypassed in last match**
     - The team was bypassed in its last match.
   * - **E-stopped in last match**
     - The robot was emergency stopped during its last match. A stop from the team's own E-Stop button and one from
       the field look the same in the log, so the badge does not say which.
   * - **Did not drive in last match**
     - The robot was linked but barely drew current for most of teleop: in at least 60% of it, the battery voltage
       hardly moved.
   * - **Stopped driving in last match**
     - The robot drew current, then stopped for the last 30 seconds or more of teleop. A robot hanging still after
       an endgame climb is too short a stop to count.
   * - **Field moment**
     - The station was caught up in a field-wide event (see below).

*Intermittent link* and *Short link loss* leave out a loss that three or more stations had at the same moment. Those
stations get *Field moment* instead.

The two driving badges are inferred from how much the battery voltage moves. A robot parked on purpose looks the
same as one whose drivetrain failed, so check with the team before acting on either.

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Tag
     - What it means
   * - **Driver station on battery**
     - The driver station laptop's battery level fell during the match, so it was not plugged in.
   * - **Driver station low battery**
     - The driver station laptop ended the match below 20% battery. Below 10% ranks it higher.
   * - **Driver station high CPU**
     - The driver station laptop's median CPU use was above 75% during the match.
   * - **Driver station link lost**
     - The driver station stopped reporting to FMS for 5 seconds or more.
   * - **Brownout**
     - The robot browned out for more than 1% of the match, with no link loss of 10 seconds or more.
   * - **Low voltage under load**
     - The robot's battery was below 9 V for more than 20% of the match.

Field-Wide Tags
---------------

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Tag
     - What it means
   * - **Field-wide link loss**
     - Four or more stations started a link loss of 10 seconds or more at the same moment.
   * - **Synchronized dropout**
     - Three or more stations lost their radio link at the same moment, however briefly.
   * - **FMS link gap**
     - Three or more driver stations stopped reporting to FMS at the same moment. 
   * - **Shared degradation**
     - Five or more stations had worse trip times than their usual at this event, without dropping out.
   * - **Mass no-show**
     - Two or more teams that were assigned and not bypassed never connected at match start.

When There Are No Tags
----------------------

Most tags also need enough of the match to judge. When the log is too short, for example in a match aborted early,
only *Old driver station software* and *E-stopped in last match* can apply. When the robot never connected, the
driver station tags can also apply.

