.. _greenlight-access:

Turning On *FIRST* Green Light and Access
=========================================

*FIRST* Green Light is set up for an event in three steps, in this order:

1. **The Scorekeeper turns it on.** In Event Manager, the Scorekeeper chooses how the event uses *FIRST* Green Light.
   See :ref:`How This Event Uses FIRST Green Light <greenlight-access-mode>`.
2. **The Scorekeeper gives the Event Admin access.** The Scorekeeper creates the first Event Admin link, and the
   Event Admin opens it on their phone. See :ref:`The First Link <greenlight-access-first-link>`.
3. **The Event Admin completes the setup.** The first time the Event Admin signs in, *FIRST* Green Light opens
   **Event setup**. Until it is finished, other volunteers who sign in wait on a page that says so. See
   :ref:`Event Setup <greenlight-event-admin-setup>`.

After that, the Event Admin brings in the other volunteers from *FIRST* Green Light itself. At an event that uses
*FIRST* Green Light for the FTA and FTAA only, the first link is for an FTA instead, and the FTA brings in the others.

The Scorekeeper's part is on the **Green Light** tab of the Event Manager **Settings** page. An event must be active
before links can be issued.

The tab has two parts. **This event** applies to the active event and is set again for each event. **This server**
applies to every event run on the server.

.. _greenlight-access-mode:

How This Event Uses *FIRST* Green Light
---------------------------------------

Under **How this event uses Green Light**, choose one and select **Save mode**:

**All volunteer roles**
    Queuing, inspection, pit administration, test areas, the FTA notepad and the team notifications. This is the
    default.

**FTA and FTAA only**
    Only the FTA and FTAA sign in. CSAs hear about their requests through a chat webhook, which the FTA sets up in
    *FIRST* Green Light. See :ref:`Chat Notifications (Webhooks) <greenlight-webhooks>`. There are no team
    notifications.

**Not used at this event**
    Nobody signs in to *FIRST* Green Light, and the Event Manager hides its features and reports.

If the change takes access away from a role, Event Manager asks you to confirm. Those volunteers lose access
at once, and their links work again if you change the mode back. *FIRST* Green Light follows the change within a few seconds.
Scheduled announcements that fall due when the event is not on **All volunteer roles** are discarded. Open practice
is run by *FIRST* Green Light's Queuers, so the event wizard offers it only on **All volunteer roles**.

Server Address
--------------

The **Server address** box, under **This server**, holds the address that volunteer devices browse to. It is used to
build every access link and QR code. Leave it blank to use the FMS server's field-network address. If volunteers
cannot reach the page, check this address first. After you change it, select **Save**. Links issued earlier keep the
old address.

After you change the server address, reissue the access links.

.. _greenlight-access-first-link:

The First Link
--------------

Under **First Event Admin** (or **First FTA**, when the event is on **FTA and FTAA only**), select **Create Event
Admin link** (or **Create FTA link**). Have the volunteer scan the QR code with their device. **Copy URL** copies the
link instead, to send it by message.

An Event Admin link works once. The first person to open one claims it. That person issues every other link. The FTA
brings in the other FTAs and FTAAs the same way, and sets up the CSA and FTAA chat webhook. See
:ref:`Chat Notifications (Webhooks) <greenlight-webhooks>`.

Access closes at midnight after the event's last day, and no link can be issued after that.

Issue Other Links
-----------------

The Event Admin, FTA and FTAA issue the other links from *FIRST* Green Light, under **Settings**, **Volunteer access**. At a
multi-division event the aggregator's Event Admin issues links for the pooled roles instead.

1. Choose the **Role**.
2. For a wired device, such as the FTA table or the Scorekeeper's station, tick **For a wired device on the field
   network**.
3. Select **Issue link**.
4. Have the volunteer scan the QR code with their device. **Copy** copies the link instead. The link is shown only once.
   **Hide link** removes it.

A wired device on the field network cannot reach the Volunteer network. The checkbox builds the link with the server's
field-network address instead. It is off to begin with, so leave it off for phones and tablets. The checkbox appears
only on the event's own server, not on an aggregator.

The FTA and FTAA can issue every role except Event Admin. On **FTA and FTAA only**, they can issue only the FTA and
FTAA roles.

Event Admin, Lead Queuer and LRI links work once: the first person to open one claims it, and anyone who opens it
after that sees that it has already been used. Issue a new link for each of these roles. Links for all other roles
can be reused, so one QR code can be shown to a whole crew of Queuers or Inspectors.

After the Lead Queuer, Inspection Manager and LRI have signed in, each can open **New user** in their
*FIRST* Green Light menu. It shows a QR code and link that sign a new volunteer in as a Queuer or a Robot Inspector.
See
:ref:`Queuer <greenlight-queuer>` and :ref:`Inspection <greenlight-inspection>`.

Printed Access Sheets
---------------------

The **Green Light Reports** group on the Event Manager :ref:`Reports <reports-reports>` screen prints QR pages to
hand to the lead volunteers. It appears only when the event uses **All volunteer roles**:

LRI Green Light Access
    A single-use code for the LRI, and the event's shared Robot Inspector code for the LRI to show inspectors as they arrive.
    Each run creates a new LRI access link.

Lead Queuer Green Light Access
    A single-use code for the Lead Queuer and the event's
    shared Queuer code for the Lead Queuer to show Queuers as they arrive. Each run creates a new Lead Queuer link.

The shared Robot Inspector and Queuer codes are the same ones the leads see on their **New user** page. Treat a sheet like a key. Anyone who scans it
can sign in in that role. Keep it with the person named on it. Do not post or photograph it.

.. note::
    Each device holds one role at a time. If a volunteer opens a new link on a device that is already signed in,
    the new role replaces the old one.

What the Volunteer Sees
-----------------------

The link opens a **Join the event** page that names the role the link grants, so a volunteer handed the wrong
QR code notices before they continue. They enter a display name and tap **Continue**. The name appears in the
activity history of anything they change, such as an inspection or a queue update.

.. image:: ../images/redeem.png
   :width: 280
   :align: center
   :alt: The Join the event page, showing the role granted and a display name field

If the link cannot be used, the page says why:

* Already used (single-use links)
* Timed out
* Turned off by the Scorekeeper
* Not recognized, usually because it was copied or typed incorrectly
* Not used at this event, because the event's *FIRST* Green Light mode does not include that role
* No event is running yet, in which case the link works once the event starts
* The event has finished, in which case no new link is needed

A device without a valid session sees **Not authorized** and is directed to the Scorekeeper. If the event does not
use *FIRST* Green Light, or only the FTA and FTAA use it, the page says so. The **Join the event**
and **Not authorized** pages also link to the Test Area Status and
:ref:`Inspection Status <greenlight-inspection-status-board>` boards, which need no sign-in.

Active Links and Sessions
-------------------------

The **Volunteer access** page in *FIRST* Green Light lists **Links not yet used** (role, status and expiry). It also lists **Signed-in
volunteers** (display name, role, and when the device was last seen). Select **Revoke** on a row, then confirm, to
turn off a link or to sign a device out. The FTA and FTAA cannot revoke an Event Admin.

Revoke a session if a device is lost or a volunteer leaves. Revoke a link if the QR code was shared more widely
than intended.

.. _greenlight-access-multi-division:

Multi-Division Events
---------------------

.. note::
   This section covers what changes for issuing access at a multi-division event. For how such an event is
   organized, see :ref:`Multi-Division Events <greenlight-multi-division>`.

At a multi-division event, each division's Scorekeeper pairs the division's event
with the aggregator one time, before it issues links. The aggregator's Event Admin supplies the pairing code. Under
**Multi-division aggregator** on the Green Light tab, scan or paste the code and select **Pair with aggregator**.
See :ref:`Pair the Divisions <greenlight-md-pair>` for what is checked.

After the event is paired:

* Links for every role except the FTA and FTAA point at the aggregator's front door instead of the server address.
  So do the **New user** codes and the printed access sheets. FTA and FTAA links still use the server address,
  because field staff are on the field network.
* Links for CSA, Pit Administration, Test Area Manager, Volunteer Coordinator and entrance queuers come from the
  aggregator's Event Admin, not from the division. The division still issues its own Lead Queuer, Queuer,
  inspection, FTA, FTAA and Event Admin links.
* A volunteer who moves to another division needs a link from that division.

**Unpair** cuts off every volunteer who reaches the division through the aggregator. Field staff are not affected.

For the finals event, issue new links for queuing, Pit Administration and inspection from the finals event.
Do this after the aggregator's Event Admin has added it as a member and you have paired it.
