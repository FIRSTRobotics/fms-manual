.. _greenlight-access:

Issuing Access (Scorekeeper)
============================

The Scorekeeper controls who can use Greenlight. Access is managed on the **Greenlight** tab of the Event Manager
Settings page. An event must be active before links can be issued.

Server address
--------------

The **Server address** box holds the address that volunteer devices browse to. It is filled in with the FMS
server's IP address and is used to build every access link and QR code. If volunteers cannot reach the page,
check this address first. Click **Save** after changing it; links issued earlier keep the old address.

Create an access link
---------------------

1. Choose the role from the drop-down list. Roles are listed by name, such as *Lead Robot Inspector (LRI)*.
2. Click **Create Link**.
3. Have the volunteer scan the QR code with their device. **Copy URL** copies the link instead, for sending it by
   message.

Event Admin and Lead Queuer links work once. The first person to open one claims it, so issue these only when
the person is in front of you. Links for all other roles can be reused, so one QR code can be shown to a whole
crew of Queuers or Inspectors.

The Scorekeeper does not have to bring in every Queuer and Robot Inspector. Once the Lead Queuer and the LRI are
signed in, each can open **New user** in their Greenlight menu, which shows a QR code and link that sign a new
volunteer in as a Queuer or a Robot Inspector. The Inspection Manager has the same page. See
:ref:`Queuer <greenlight-queuer>` and :ref:`Inspection <greenlight-inspection>`.

Printed access sheets
---------------------

The **Greenlight Reports** group on the Event Manager :ref:`Reports <reports-reports>` screen prints QR sheets to
hand to the lead volunteers:

LRI Greenlight Access
    A code for the LRI, and the event's shared Robot Inspector code for the LRI to show inspectors as they arrive.
    Each run creates a new LRI access link.

Lead Queuer Greenlight Access
    A single-use code for the Lead Queuer (the first device to open it becomes the Lead Queuer), and the event's
    shared Queuer code for the Lead Queuer to show Queuers as they arrive. Each run creates a new Lead Queuer link.

The shared Robot Inspector and Queuer codes are the same ones the leads see on their **New user** page. Each sheet
says when its codes stop working, which is when Greenlight access for the event closes. Treat a sheet like a key:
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
* No event is running yet, in which case the link works once the event starts
* The event has finished, in which case no new link is needed

A device without a valid session sees **Not authorized** and is directed to the Scorekeeper. The **Join the event**
and **Not authorized** pages also link to the Test Area Status and
:ref:`Inspection Status <greenlight-inspection-status-board>` boards, which need no sign-in.

Active links and sessions
-------------------------

The Greenlight tab lists **Active access links** (role, whether single-use, and expiry) and **Active sessions**
(display name, role, and when the device was last seen). Select a row and click **Revoke** to turn off a link or
to sign a device out. Click **Refresh** to update the lists.

Revoke a session if a device is lost or a volunteer leaves. Revoke a link if the QR code was shared more widely
than intended.
