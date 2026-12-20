.. _greenlight-using:

*FIRST* Green Light Basics
==========================

These features are common to every role. To put *FIRST* Green Light on a phone or tablet, see
:ref:`Install FIRST Green Light <greenlight-install>`. For the bell and phone notifications, see
:ref:`Notifications <greenlight-notifications>`.

The Header
----------

Select your name and role at the top to open **Your Access**, where **Log out** signs you out.

.. note::
   At a multi-division event, a volunteer who signs in on the aggregator has a different header, showing their
   scope and each division in it. See :ref:`What Pooled Volunteers See <greenlight-multi-division-pooled>`.

Below the bar, a row of readouts shows:

* The match the field is on, such as Q12, and its state.
* Whether the device is **Connected** to the field server, or **Disconnected**. Select it to see what that means.

Select the match to see who is in it. The FTA and FTAA go to **Current Match**. Everyone else goes to that match on
the Schedule page. A test match has no link.

When changes are waiting to be sent, a button with a count appears next to the bell. See
:ref:`When the Connection Drops <greenlight-offline>`.

The menu lists the pages for your role, then the **Event** group of pages everyone shares. Use **Report a bug**, the
last item, to report a problem. See :ref:`Report a Bug <greenlight-report-bug>`. Use **Language**, at the bottom,
to change the language.

.. image:: images/menu.png
   :width: 600
   :align: center
   :alt: The FIRST Green Light header and menu as seen by a Lead Queuer, with the Event group open on the Schedule page

Shared Pages
------------

The **Event** menu contains the pages below. At an event that uses *FIRST* Green Light for the FTA and FTAA only, it
has only **Schedule**, **Export** and **Green Light update**, for the roles that have them.

Schedule
    The match schedule, with the estimated start time and teams. Enter a team number or name to show only that team's
    matches. **Robots can load** marks breaks during which robots can be loaded into the field.

    .. image:: images/schedule.png
       :width: 600
       :align: center
       :alt: The Schedule page for the Qualification level

Teams
    A searchable list of every team. Select a team for its pit, last and next match, and inspection status. Use
    **Add team issue** on a team's page to file an issue or note about it. See
    :ref:`Issues and Notes <greenlight-issue-management>`.

    .. image:: images/teams.png
       :width: 600
       :align: center
       :alt: The Teams page, listing each team with its pit and an Inspected mark

Pit map
    A map of the pit area, when one has been created for the event. Search by team number, team name or pit to
    highlight it. Use **Print** for a one-page copy, or **Download SVG** to save the map as an image file.

    Everyone except the inspection roles sees which teams are queuing or in a test area. The inspection roles see each
    pit colored by inspection status, as on the :ref:`inspection status board <greenlight-inspection-status-board>`.

    .. image:: images/pit-map.png
       :width: 600
       :align: center
       :alt: The pit map as a Queuer sees it, with the pits of teams that are queuing marked

Test Areas
    The queue and current occupants of each test area, with the estimated wait. Test areas are run by the
    :ref:`Test Area Manager <greenlight-test-area-manager>`.

    .. image:: images/test-areas.png
       :width: 600
       :align: center
       :alt: The Test Areas page, with the team in the area and the teams waiting

.. _greenlight-export:

Export
    For the FTA, FTAA and LRI only. Downloads a zip file of the event's records, for a report or a review after the
    event. Under **Include**, choose one or more parts, then select **Download**:

    * **Issues and notes**: the issues and notes you can read on the Issues and Notes page, in three CSV files.
    * **Match schedule**: every match and replay, with its teams, status, and estimated and actual times.
    * **Event schedule**: each day and break, with its planned, estimated and actual times, and the cycle time.

    The **Export** button on the Issues and Notes page opens this page.

Green Light update
    For the FTA and Event Admin only. See :ref:`Green Light Updates <greenlight-update>`.

Posted Announcements
    Announcements that have been sent to teams, to volunteers and to everyone. Pit Administration, the FTA and the
    Volunteer Coordinator use their own :ref:`announcements pages <greenlight-announcements>` instead.

    .. image:: images/posted-announcements.png
       :width: 600
       :align: center
       :alt: Posted Announcements, with a priority announcement first, then one to everyone and one to volunteers

New user
    For the Lead Queuer, Inspection Manager and LRI only: a QR code that brings in Queuers or Robot Inspectors.
    See :ref:`New User <greenlight-new-user>`.

Wherever a page shows a pit number, such as the Teams page, select it to open the pit map with that team's pit
picked out.

.. _greenlight-offline:

When the Connection Drops
-------------------------

*FIRST* Green Light needs your device to reach the FMS server. When it cannot, the header shows **Disconnected**.
A page that is loading shows *Can't reach the field server. Check your connection.* and a **Retry** button. Check
that you are on the right Wi-Fi network, then try again.

Some changes are kept on your device and sent when the connection returns:

* A note, from any page, and changes to notes: edits, **Resolve**, delete and replies.
* An issue, from **Add team issue**, **Add event issue** or **Add match issue**, whether you send it or record it.
* A field call.
* An inspection checklist result, and an LRI flag.

Each one shows *Not yet sent* until it is sent. Select the button with a count next to the bell to open **Waiting to
send**, which lists each change.

.. image:: images/offline-pending.png
   :width: 600
   :align: center
   :alt: The header while the device cannot reach FMS: Disconnected, and a warning triangle with one change waiting

Changes are kept even if you close *FIRST* Green Light or reload the page, and are sent when the connection returns.

If FMS turns a change down, for example because someone else changed the same note first, it is not sent over
theirs. It stays in the list as *Refused by FMS*. Copy anything you still need, then select **Discard**. A refused
issue or field call also has **Try again**.

A field call is about what is happening now. While it waits, the page says *Not sent yet, so nobody has been called.
If someone is needed now, use the radio.* A call that waits more than 5 minutes is not sent on its own. It is held
as *Held: waited too long*, with **Send now** and **Discard**.

Everything else needs the connection at the moment you do it: working an issue, check-in, queuing, announcements,
settings, test areas, the pit map editor, and the inspection pages other than the checklist. While FMS cannot be
reached, those buttons are disabled and the page says *Can't reach FMS. These actions need a connection and will
come back when it does.*

.. _greenlight-report-bug:

Report a Bug
------------

Use **Report a bug** in the menu to report a problem or ask for a feature.

1. Under **This is a**, choose **Bug** or **Feature request**.
2. Describe the problem or the feature.
3. Optionally, enter your email, so that someone can ask you about it.
4. Optionally, select **Attach a screenshot of the page I was on**. The screenshot shows what was on the screen,
   so attach it only if that is acceptable.
5. Select **Send**.

The menu shows **Report a bug** only when the server is set up to send reports.

.. image:: images/report-bug.png
   :width: 600
   :align: center
   :alt: The Report a bug or request a feature form
