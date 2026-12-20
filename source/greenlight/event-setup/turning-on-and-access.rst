.. _greenlight-access:

Turning On *FIRST* Green Light and Access
=========================================

After the FMS and volunteer network are set up, and the event is activated, *FIRST* Green Light is set up for an event.

1. **The Scorekeeper turns it on.** In Event Manager, the Scorekeeper chooses how the event uses *FIRST* Green Light.
   See :ref:`How This Event Uses FIRST Green Light <greenlight-access-mode>`.
2. **The Scorekeeper gives the Event Admin access.** The Scorekeeper creates the first Event Admin link, and the
   Event Admin opens it on their phone. See :ref:`The First Link <greenlight-access-first-link>`.
3. **The Event Admin completes the setup.** The first time the Event Admin signs in, *FIRST* Green Light opens
   **Event setup**. Until it is finished, other volunteers who sign in wait on a page that says so. See
   :ref:`Event Setup <greenlight-event-admin-setup>`.

After that, the Event Admin brings in the other volunteers from *FIRST* Green Light itself. At an event that uses
*FIRST* Green Light for the FTA and FTAA only, the Event Admin brings in the FTA and FTAA.

The **FIRST* Green Light** tab, under **Settings**, has two parts. **This event** applies to the active event and is set again for each event. **This server**
applies to every event run on the server.

.. _greenlight-access-mode:

How This Event Uses *FIRST* Green Light
---------------------------------------

With the event active, the Scorekeeper sets the mode in Event Manager:

1. Select the **Settings** tab along the top of the window. See :ref:`Settings Menu <settings-menu>`.
2. Select the *FIRST* Green Light tab in the left bar.
3. Under **How this event uses Green Light**, choose one of the options below, and select **Save mode**.

**All volunteer roles**
    Queuing, inspection, pit administration, test areas, announcements, the FTA notepad and the team notifications.
    This is the default.

**FTA and FTAA only**
    Besides the Event Admin, only the FTA, FTAA and Scorekeeper sign in. CSAs hear about their requests through a chat webhook, which the FTA sets up in
    *FIRST* Green Light. See :ref:`Chat Notifications (Webhooks) <greenlight-webhooks>`. Teams still get
    match notifications, telling them how long until their match starts.

**Not used at this event**
    Nobody signs in to *FIRST* Green Light, and the Event Manager hides its features and reports. Teams still get
    match notifications, telling them how long until their match starts.

If the change takes access away from a role, those volunteers lose access at once, and their links work again if you
change the mode back. Scheduled announcements that fall due when the event is not on **All volunteer roles** are
discarded. The event wizard offers open practice only on **All volunteer roles**.

Server Address
--------------

The **Server address** box, under **This server**, holds the host name or IP address that volunteer devices browse
to, such as *10.0.100.5* or *fms.local*. The **Port** box next to it holds the port. If volunteers cannot reach the
page, check this address first.

Select **Save**. Links issued earlier keep the old address, so reissue the access links after you change it.

.. _greenlight-access-first-link:

The First Link
--------------

Under **First Event Admin**, select **Create Event Admin link**. Have the volunteer scan the QR code with their
device. **Copy URL** copies the link instead, to send it by message. An Event Admin link works once.

Issue Other Links
-----------------

The Event Admin, FTA and FTAA can issue access links for any role except Event Admin. The Lead Queuer can issue links
for Queuers, and the Inspection Manager and LRI can issue links for Robot Inspectors.

Event Admin, FTA and FTAA
~~~~~~~~~~~~~~~~~~~~~~~~~

The Event Admin, FTA and FTAA issue links from *FIRST* Green Light, under **Settings**, **Volunteer access**.

1. Choose the **Role**.
2. For a wired device, such as the FTA table or the Scorekeeper's station, tick **For a wired device on the field
   network**.
3. Select **Issue link**.
4. Have the volunteer scan the QR code with their device. **Copy** copies the link instead. The link is shown only
   once.

.. image:: ../images/volunteer-access.png
   :width: 600
   :align: center
   :alt: The Volunteer access page, with Queuer chosen under Role and the Issue link button

A wired device on the field network cannot reach the Volunteer network. The checkbox builds the link with the server's
field-network address instead. Leave it off for phones and tablets.

On **FTA and FTAA only**, the FTA and FTAA can issue the FTA, FTAA and Scorekeeper roles, and the FTA can also issue
Event Admin.

Event Admin and Lead Queuer links work once: issue a new link for each of these roles. Links for all other roles can
be reused, so one QR code can be shown to a whole crew of Queuers or Inspectors.

At a multi-division event, the aggregator's Event Admin issues links for the pooled roles instead. See
:ref:`Multi-Division Events <greenlight-access-multi-division>`.

Lead Queuer, Inspection Manager, and LRI
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

After they sign in, the Lead Queuer, Inspection Manager and LRI use **New user** in their *FIRST* Green Light menu to
bring in their own crews. See :ref:`New User <greenlight-new-user>`.

Printed Access Sheets
---------------------

Use the **Green Light Reports** group on the Event Manager :ref:`Reports <reports-reports>` screen to print QR pages
for the lead volunteers. The sheets are:

LRI Green Light Access
    An access code for the LRI, and the event's shared Robot Inspector code for the LRI to show inspectors as they arrive.
    Each run creates a new LRI access link.

Lead Queuer Green Light Access
    A single-use code for the Lead Queuer and the event's
    shared Queuer code for the Lead Queuer to show Queuers as they arrive. Each run creates a new Lead Queuer link.

The shared Robot Inspector and Queuer codes are the same ones the leads see on their **New user** page. Treat a sheet
like a key. Anyone who scans it can sign in in that role. Keep it with the person named on it. Do not post or
photograph it.

These sheets appear only when the event uses **All volunteer roles**.

What the Volunteer Sees
-----------------------

The link opens a **Join the event** page. The volunteer enters a display name and taps **Continue**. The name appears in
the activity history of anything they change, such as an inspection or a queue update.

.. image:: ../images/redeem.png
   :width: 600
   :align: center
   :alt: The Join the event page, showing the role granted and a display name field

.. note::
   Each device holds one role at a time. If a volunteer opens a new link on a device that is already signed in,
   the new role replaces the old one.

Active Links and Sessions
-------------------------

Use the **Volunteer access** page in *FIRST* Green Light to turn off a link under **Links not yet used**, or to sign a
device out under **Signed-in volunteers**. Select **Revoke** on its row. The FTA and FTAA can revoke every role except
Event Admin, and the FTA can also revoke an Event Admin at an **FTA and FTAA only** event.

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
