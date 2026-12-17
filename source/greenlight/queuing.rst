.. _greenlight-queuing:

Queuing
=======

This page is for the Lead Queuer and Queuers. It covers the **Queue** page, where queuers record which teams are in
the queue for each match, and changing or adding practice matches.

The Queue Page
--------------

The Queue page is the primary page used by queuers.

.. image:: images/queue.png
   :width: 600
   :align: center
   :alt: The Queue page during qualification matches

Each match is a card, labelled with its level letter and number: *Pr3* for practice, *Q12* for qualification, *P4*
for playoffs, and *P4/2* for a replay. Select **Current match**, beside the title, to scroll back to the
match about to be played.

At a match's queue time, *FIRST* Green Light moves it from not queuing to **Queuing soon**. It never moves a match
that has prestarted or a match whose lineup the Scorekeeper has open.

Cards follow the estimated order, so a replay or a schedule change moves them. Scheduled breaks appear between matches
with their start time, length or end time, and a **Robots can load** tag when that applies.

Recording Teams In The Queue
----------------------------

Each card shows the blue alliance teams on the left and the red alliance teams on the right. **Tapping a team**, above
the cards, sets what a tap does: **Check in** or **Remind**. The device remembers your choice.

**Check in** mode is for queuers who are at entrances to the field.  The optional **Remind** mode is used by queuers
who roam the pits, reminding teams about their upcoming match.

In **Check in** mode, tap a team to cycle it through three states:

1. Not present
2. Present (check mark)
3. **Human player only** (person icon), for a team that has only its human player at the queue

A team that has not checked in at the event shows a flag icon. When you mark such a team present, *FIRST* Green Light asks
*This team has not checked in at the event. Queue it anyway?* Select **Continue anyway** to mark it, or **Cancel**. A team checks in at the
event with Pit Administration.

In **Check in** mode, teams can be marked only while the match is
**Queuing soon** or **Now queuing**. Before that, and after the match has prestarted, the team buttons are
read-only.

In **Remind** mode, a queuer who walks the pits taps a team once it has been reminded. Tap the
team again to clear it. A team can be reminded in any match that is **Queuing soon** or **Now queuing**, until the
match starts or the team is marked present.

Each team box shows one state:

* Empty: not present and not reminded.
* Bell: reminded.
* Check mark: present.
* Person icon: **Human player only**.

Practice Matches
----------------

At the practice level, queuers can change the lineup while a match is queuing. Press and hold a team to open a team
picker. Type or tap a team number, then select the check mark. **Remove
team** leaves the station empty. After a change, a confirmation with **Undo** appears.

The picker marks some teams with the reason on the tile:

* **Already in** a station, such as *Already in Red 2*: a team can hold only one station in a match. The tile is
  greyed out. Remove the team from that station first.
* **Not inspected**: a team that has not passed inspection. If you pick it, *FIRST* Green Light asks you to confirm.
  Select **Continue anyway** to add it, or **Cancel**. It does not ask when the event allows uninspected robots in
  practice matches. A team already in the match keeps its place. Send the team to inspection first.

A team that has not yet been in a practice match is marked *No practice match yet*.

The Lead Queuer also has **Add practice match**, above the board, which adds open-period matches to the practice
schedule. It asks **How many matches** (use **Fewer** and **More**) and lists when each **Would start**. It warns when
any would begin within five minutes of the end of the open period. Select **Add** *n* **matches**, or **Add** *n*
**matches anyway** after a warning.

When the Scorekeeper prestarts the match, the FMS takes control of
that match's lineup. The card then shows **Locked: the Scorekeeper is setting up this match**. *FIRST* Green Light
refuses a lineup change that was already in progress, with the message "The
Scorekeeper has the lineup open; it can only be changed at the field."

Tell the Scorekeeper in person if a team needs to change. You can still mark teams present, including as human player
only, while a lineup is locked; Event Manager reads those marks when it prestarts.

Playoffs
--------

Lineups during playoffs are managed by the Scorekeeper.
