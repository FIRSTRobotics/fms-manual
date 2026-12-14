.. _greenlight-access:

Issuing Access (Scorekeeper)
============================

The Scorekeeper controls how each event uses *FIRST* Green Light and issues the first access link, on the **Green Light** tab of
the Event Manager **Settings** page. The Event Admin and FTA issue all other links from *FIRST* Green Light itself. An event
must be active before links can be issued.

The tab has two parts. **This event** applies to the active event and is set again for each event. **This server**
applies to every event run on the server.

How this event uses *FIRST* Green Light
---------------------------------------

Choose one under **How this event uses Green Light** and select **Save mode**:

**All volunteer roles**
    Queuing, inspection, pit administration, test areas, the FTA notepad and the team notifications. This is the
    default.

**FTA and FTAA only**
    Only the FTA and FTAA sign in. CSAs hear about their requests in the event's CSA Slack channel, which the FTA
    sets up in *FIRST* Green Light. There are no team notifications.

**Not used at this event**
    Nobody signs in to *FIRST* Green Light, and the Event Manager hides its *FIRST* Green Light features, including the *FIRST* Green Light
    reports.

If the change takes access away from a role, Event Manager asks you to confirm. Those volunteers lose access
at once, and their links work again if you change the mode back. *FIRST* Green Light follows the change within a few seconds.
Scheduled announcements that fall due when the event is not on **All volunteer roles** are discarded. Open practice
is run by *FIRST* Green Light's Queuers, so the event wizard offers it only on **All volunteer roles**.

Server address
--------------

The **Server address** box, under **This server**, holds the address that volunteer devices browse to. It is used to
build every access link and QR code. Leave it blank to use the FMS server's field-network address. If volunteers
cannot reach the page, check this address first. Click **Save** after changing it; links issued earlier keep the old
address.

If you change the server address, access links must be reissued.

The first link
--------------

Under **First Event Admin** (or **First FTA**, when the event is on **FTA and FTAA only**), click **Create Event Admin
link** (or **Create FTA link**). Have the volunteer scan the QR code with their device. **Copy URL** copies the link
instead, for sending it by message.

An Event Admin link works once. The first person to open one claims it. That person issues every other link. The FTA
brings in the other FTAs and FTAAs the same way, and sets up the CSA Slack channel.

Access closes at midnight after the event's last day, and no link can be issued after that.

Issue other links
-----------------

The Event Admin, FTA and FTAA issue the other links from *FIRST* Green Light, under **Settings**, **Volunteer access**. At a
multi-division event the aggregator's Event Admin issues links for the pooled roles instead.

1. Choose the **Role**.
2. Select **Issue link**.
3. Have the volunteer scan the QR code with their device. **Copy** copies the link instead. The link is shown once;
   **Hide link** removes it.

The FTA and FTAA can issue every role except Event Admin. On **FTA and FTAA only**, they can issue only the FTA and
FTAA roles. Lead Queuer links work once. Links for all other roles can be reused, so one QR code can be shown to a
whole crew of Queuers or Inspectors.

Once the Lead Queuer, Inspection Manager, and LRI are
signed in, each can open **New user** in their *FIRST* Green Light menu, which shows a QR code and link that sign a new
volunteer in as a Queuer or a Robot Inspector. See
:ref:`Queuer <greenlight-queuer>` and :ref:`Inspection <greenlight-inspection>`.

Printed access sheets
---------------------

The **Green Light Reports** group on the Event Manager :ref:`Reports <reports-reports>` screen prints QR pages to
hand to the lead volunteers. It appears only when the event uses **All volunteer roles**:

LRI Green Light Access
    A single-use code for the LRI, and the event's shared Robot Inspector code for the LRI to show inspectors as they arrive.
    Each run creates a new LRI access link.

Lead Queuer Green Light Access
    A single-use code for the Lead Queuer and the event's
    shared Queuer code for the Lead Queuer to show Queuers as they arrive. Each run creates a new Lead Queuer link.

The shared Robot Inspector and Queuer codes are the same ones the leads see on their **New user** page. Treat a sheet like a key:
anyone who scans it can sign in in that role, so keep it with the person named on it and do not post or photograph
it.

.. note::
    Each device holds one role at a time. If a volunteer opens a new link on a device that is already signed in,
    the new role replaces the old one.

What the volunteer sees
-----------------------

The link opens a **Join the event** page that names the role the link grants, so a volunteer handed the wrong
QR code notices before continuing. They enter a display name and tap **Continue**. The name appears in the
activity history of anything they change, such as an inspection or a queue update.

.. image:: images/redeem.png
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

Active links and sessions
-------------------------

The **Volunteer access** page in *FIRST* Green Light lists **Links not yet used** (role, status and expiry) and **Signed-in
volunteers** (display name, role, and when the device was last seen). Select **Revoke** on a row, then confirm, to
turn off a link or to sign a device out. The FTA and FTAA cannot revoke an Event Admin.

Revoke a session if a device is lost or a volunteer leaves. Revoke a link if the QR code was shared more widely
than intended.

.. _greenlight-access-multi-division:

Multi-division events
---------------------

.. note::
   This section covers what changes for issuing access at a multi-division event. For how such an event is
   organized, see :ref:`Multi-Division Events <greenlight-multi-division>`.

At a multi-division event, each division's Scorekeeper pairs the division's event
with the aggregator once, before issuing links. The aggregator's Event Admin supplies the pairing code. Under
**Multi-division aggregator** on the Green Light tab, scan or paste the code and select **Pair with aggregator**.
See :ref:`Pair the divisions <greenlight-md-pair>` for what is checked.

Once the event is paired:

* Links for every role except the FTA and FTAA point at the aggregator's front door instead of the server address.
  So do the **New user** codes and the printed access sheets. FTA and FTAA links still use the server address,
  because field staff are on the field network.
* Links for CSA, Pit Administration, Test Area Manager, Volunteer Coordinator and entrance queuers come from the
  aggregator's Event Admin, not from the division. The division still issues its own Lead Queuer, Queuer,
  inspection, FTA, FTAA and Event Admin links.
* A volunteer who moves to another division needs a link from that division.

**Unpair** cuts off every volunteer who reaches the division through the aggregator. Field staff are not affected.

For the finals event, issue new links for queuing, Pit Administration and inspection from the finals event, after
the aggregator's Event Admin has added it as a member and you have paired it.
