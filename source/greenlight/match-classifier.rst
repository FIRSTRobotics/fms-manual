.. _greenlight-match-classifier:

Match Classifier Tags
=====================

After each match, when the driver station logs are saved, FMS runs the match classifier over each station's log. The
classifier tags what it sees, such as a link loss and its likely cause, and stores the tags with the match. The
**Current Match** page shows a subset of those tags as badges. This lets the FTA, FTAA and CSA know what happened to a team
before it plays again.

Tags are information. They are not issues until someone records one with **Add issue**.

Where Tags Appear
-----------------

**Team badges.** Each station row on Current Match can carry badges under the team number. The badges come from that
team's own last match at the event, which is not always the last match on the field. Hover over a badge to see which
match it came from, for example *From Qualification 12*.

* A badge with a warning triangle points at the robot or driver station.
* A subdued badge with an info icon (*Field moment*) means the field, not the robot, was the likely cause.
* A **First match** badge with a star marks a team that has not yet played a match without being bypassed.
  It is not a classifier tag.

Robot badges are listed first, most serious first. *Field moment* is always last.

**Field-wide notice.** When the classifier tagged the match before this one as a whole, a notice above the alliances
reads *Field-wide, previous match:* followed by the tags. These point at the field, not at any team.

Team Tags
---------

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Badge
     - What it means
   * - **Power fault**
     - The robot lost its link for 10 seconds or more. In the 15 seconds before that, the robot browned out or its
       battery fell below 8 V. Look at the battery, the main breaker and power wiring.
   * - **Radio fault**
     - The robot lost its link for 10 seconds or more with healthy battery voltage (11 V or more) and then came back.
       Look at the radio, its power and its ethernet connection.
   * - **Abrupt total loss**
     - The robot lost its link with healthy battery voltage and did not come back for the rest of the match.
   * - **Link loss**
     - The robot lost its link for 10 seconds or more, but the log does not say enough to name a cause.
   * - **Controller-only loss**
     - The radio stayed linked, but the robot controller stopped responding for 10 seconds or more. This often points
       at a robot controller reboot, a loose ethernet cable between the radio and robot controller, or robot code.
   * - **Intermittent link**
     - The robot had one or more brief dropouts (under 3 seconds) that the rest of the field did not share. This is
       often an early sign of a radio fault.
   * - **Repeat power risk**
     - The team has had at least one *Power fault* earlier at this event. More earlier faults rank it higher. Faults
       from a match where the field was the cause do not count.
   * - **Repeat radio risk**
     - As *Repeat power risk*, for *Radio fault*.
   * - **Old driver station software**
     - The driver station is running an older version than the newest one FMS knows about.
   * - **Bypassed in last match**
     - The team was bypassed in its last match.
   * - **E-stopped in last match**
     - The robot was emergency stopped during its last match. A stop from the team's own E-Stop button and one from
       the field look the same in the log, so the badge does not say which.
   * - **Field moment**
     - The station was caught up in a field-wide event (see below). Treat the team's other badges from the same match
       with that in mind.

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
     - The driver station stopped reporting to FMS for 5 seconds or more. This tag is not raised when most of the
       field stopped reporting at the same time (*FMS link gap*).
   * - **Brownout observed**
     - The robot browned out for more than 1% of the match without losing its link.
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
     - Four or more driver stations stopped reporting to FMS at the same moment, which points at the field network
       between the driver stations and FMS.
   * - **Shared degradation**
     - Five or more stations had worse trip times than their usual at this event, without dropping out.
   * - **Mass no-show**
     - Two or more teams that were assigned and not bypassed never connected at match start.

When There Are No Tags
----------------------

A team gets no tags from a match when it was bypassed in that match. It gets *Bypassed in last match* instead.

Most tags also need enough of the match to judge. When the log is too short, for example in a match aborted early,
only *Old driver station software* and *E-stopped in last match* can apply. When the robot never connected, the
driver station tags can also apply.

Other Tags
----------

The classifier also records match context, such as several stations having brief dropouts at different times, or a
physically intense match with many brownouts. These are stored with the match but are not shown on Current Match.
