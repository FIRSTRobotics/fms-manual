.. _greenlight-multi-division-deployment:

Deployment Guide
================

This guide is for the person who sets up and runs the aggregator, who is the aggregator's Event Admin. Each
division's Scorekeeper has one step to do, :ref:`pairing <greenlight-md-pair>`.

What You Need
-------------

* **An aggregator machine.** It must not be one of the divisions' FMS servers. It runs SQL Express and the
  *FIRST* Green Light web host from an FMS build compatible with the divisions' (see :ref:`Upgrading
  <greenlight-md-upgrading>`).
* **A backbone.** A switch that links the aggregator to every division's FMS server, cabled separately from the
  venue network and the field networks.
* **A way for volunteers to reach the aggregator.** Either a volunteer WLAN that the event provides, on which the
  aggregator is the only host, or the *FIRST* Green Light remote-access gateway over the venue internet. An event uses one or
  the other.
* **A front-door hostname** for the event, such as ``gl.example.org``, with a certificate for it. Every volunteer
  link and QR code is built from it, so it must not change during the event.

Addressing
----------

Every truck uses the same field addresses, so the backbone gives each server a second, unique one:

* The aggregator is ``172.31.0.1``.
* Each member's FMS server gets a backbone interface at ``172.31.0.N``, where N is the member's backbone index
  (2 and up). Set it at truck setup, the same way the inter-field address is set at a two-field event.
* Do not use an address in ``10.x.x.x``, which collides with team subnets, or ``192.168.100.x``, the inter-field
  network.

On each division's FMS server, set the firewall on the backbone interface to allow inbound traffic only from the
aggregator's address. Allow it only to the *FIRST* Green Light port (5010).

Hostname and Certificate
------------------------

Volunteers' browsers need HTTPS: *FIRST* Green Light's session cookie and its offline support do not work over plain HTTP.
A public certificate authority will not issue a certificate for a private address, so the front door needs a name.
Use one name for the whole event, under a domain *FIRST* controls.

Where the certificate goes depends on how volunteers reach the aggregator.

Remote-access gateway
    Public DNS points the name at the gateway, and the gateway holds the certificate. The aggregator needs none.

Volunteer WLAN
    The aggregator holds the certificate.

    1. During event prep, while the aggregator has internet, get a certificate for the name from a public
       authority. With Let's Encrypt, use DNS-01 validation, which needs no inbound connection. The certificate
       must be valid until the event ends.
    2. Import it, with its private key, into the aggregator's **Local Computer > Personal** certificate store. The
       account the *FIRST* Green Light service runs as needs read access to the private key.
    3. In the web host's ``appsettings.json``, have it serve HTTPS with that certificate:

       .. code-block:: json

          {
            "Kestrel": {
              "Endpoints": {
                "Https": {
                  "Url": "https://*:443",
                  "Certificate": {
                    "Subject": "gl.example.org",
                    "Store": "My",
                    "Location": "LocalMachine"
                  }
                }
              }
            }
          }

       This replaces the web host's default listener.
    4. Have the WLAN's DNS answer the name with the aggregator's WLAN address. Also publish the same record in
       public DNS: phones that use encrypted DNS skip the WLAN's resolver.
    5. Restart the *FIRST* Green Light service. Browse to the front door from a phone on the WLAN. The browser shows
       the page as secure, with no certificate warning.

Set Up the Aggregator
---------------------

1. Install SQL Express and the *FIRST* Green Light web host on the aggregator, from a build compatible with the
   divisions'.
2. In the web host's ``appsettings.json``, select the aggregator host, turn on aggregator mode and set the front
   door and the connection strings:

   .. code-block:: json

      {
        "ConnectionStrings": {
          "FRCDbEventContext": "<event database connection string, with {0} for the event code>",
          "GreenLightSystemContext": "<system database connection string>"
        },
        "GreenLightHost": {
          "Adapter": "Aggregator"
        },
        "GreenLight": {
          "Aggregator": {
            "Enabled": true,
            "FrontDoorUrl": "https://gl.example.org/",
            "BackboneAddress": "172.31.0.1",
            "MemberPort": 5010
          }
        }
      }

   ``GreenLightHost:Adapter`` must be ``Aggregator``: without it the web host looks for an FMS on the same machine.
   ``FrontDoorUrl`` is a scheme and hostname only, with no path. ``BackboneAddress`` and ``MemberPort`` can be left
   out when they are the defaults shown. Both connection strings point at the aggregator's own SQL Express.
3. Give **Green Light Aggregator Setup** (``FMS.GreenLight.AggregatorSetup``) the same two connection strings,
   ``GreenLightHost:Adapter`` and ``GreenLight:Aggregator:FrontDoorUrl`` in its own ``appsettings.json``. It refuses
   to start until they are set.
4. Run **Green Light Aggregator Setup**. If no event is active, enter the parent event: the District Championship
   or Championship the divisions belong to. Enter its event code, name, city, state or province, country, and start
   and end dates. Select **Create parent event**.
5. Select **Create Event Admin link** and scan the QR code. That device is now the aggregator's Event Admin.
   Do everything else from *FIRST* Green Light on that device.

The aggregator's Event Admin finds the pages below under **Settings**: **Members**,
**Locations**, **Pooled access** and **Pooled sessions**.

.. _greenlight-md-pair:

Pair the Divisions
------------------

Each division, and the finals event, is a **member**. Pair each member with the aggregator.

On the aggregator's **Members** page:

1. Under **Add a member**, enter a name and choose **Division** or **Finals**. Select **Add member**. Leave
   **Backbone index** blank to take the next free address.
2. Select **Show pairing code** on the new member. Give the code to that truck's Scorekeeper: show the QR code, or
   copy the code.

On that division's Event Manager:

1. Activate the division's event.
2. Open **Settings**, then the **Green Light** tab. Under **Multi-division aggregator**, scan or paste the pairing
   code (it starts with ``glpair1.``). Select **Pair with aggregator**.

Event Manager refuses to pair in these cases:

* The event has test areas of its own. Delete them on the division's **Manage Test Areas** page, then pair again.
* This server does not have the code's backbone address on any network interface. Check the cabling and the
  address set at truck setup, and that the code is for this truck's slot.

The member appears as **Reachable** on the aggregator's **Members** page within a minute.

Member Status
~~~~~~~~~~~~~

The **Members** page shows a reason under a member that needs attention. The reasons are:

* Waiting for the Scorekeeper to enter the pairing code.
* No answer at the backbone address: check the cabling and that the division's server is running.
* Another event answered at this address: the backbone is cabled to the wrong truck.
* The member rejected the key: show a new pairing code and pair again.
* The member is paired as a different kind, or another slot is already paired with this event.
* The member belongs to a different parent event (see below).
* Team conflict: some of its teams are already in another division. A team can belong to only one division.
* The member runs an incompatible build, with the aggregator's pooled contract shown. Its own volunteers keep
  working, but it is left out of every pooled view and the shared test areas until its build is compatible.

**New pairing code** replaces a member's code, and the member loses pooled access until it is paired again.
**Unpair**, on either side, stops the aggregator routing volunteers to that member. Both ask for confirmation.

The Same Championship
~~~~~~~~~~~~~~~~~~~~~

Each championship division reports which championship it belongs to. The first one to report sets the
championship for the aggregator, and the aggregator refuses a member from a different championship. This catches a
pairing code scanned at a neighboring event or reused from an earlier one. **Reset championship** forgets it, and the
next division to answer sets it again.

Define the Locations
--------------------

On the **Locations** page, add a location for each pit area and tick the divisions in it, then **Save divisions**.
An event with one pit area for every division needs no locations: **All divisions** is always available.

Issue Access
------------

Pooled Roles
~~~~~~~~~~~~

The aggregator's Event Admin issues pooled links on the **Pooled access** page. Choose the role, and for Pit
Administration and Test Area Manager the starting scope. Then select **Issue link**. The page shows the link once.
Scan it, or copy it and send it. Like a division's links, pooled links can be reused by a whole crew. Use **Revoke** in
the list below the form to turn a link off.

The roles are CSA, Pit Administration, Test Area Manager, Volunteer Coordinator and **Entrance queuer**.

The **Pooled sessions** page lists everyone signed in through a pooled link. For Pit Administration and Test Area
Manager, you can change the **Scope** to move the session to another location at once, with no rescan. **Revoke** signs a
device out.

Division Roles
~~~~~~~~~~~~~~

Each division's Scorekeeper issues the per-division links on the Green Light tab as usual (see :ref:`Turning On FIRST
Green Light and Access <greenlight-access>`). On a paired division those links point at the front door, except the FTA
and FTAA links, which still use the field address.

Shared Test Areas
-----------------

Test areas are created on the aggregator, on its **Manage Test Areas** page. Set **Serves** on each area to the
location whose divisions share it, or to **Every location**. Until it is set, only the Event Admin sees the area.
Teams join from the cloud test-area page as they do at a single-field event.

Finals
------

Add the finals as a member of kind **Finals**. Pair it on its field's FMS server, or on the Primary if finals
uses two fields. When the finals run on a truck that already hosted a division, enter that truck's existing
backbone index under **Backbone index**. Do not take a new one.

.. _greenlight-md-upgrading:

Upgrading
---------

Members do not need the aggregator's exact build. A member is compatible when its build has the same pooled contract
and the same build configuration as the aggregator's. A hotfix does not change the pooled contract, so one truck can
take a hotfix on its own.

An upgrade that changes the pooled contract needs the aggregator and every truck upgraded in the same window,
between event days. The order does not matter, and members rejoin on their own once their builds are compatible.

When Something Fails
--------------------

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Failure
     - What happens
   * - One division unreachable
     - Pooled pages show that division as stale or offline. Its other volunteers lose access until it is back. Its
       field staff and the shared test areas carry on. Its teams cannot join a test area from the cloud page
       until it is back, but a Test Area Manager can still add them.
   * - Aggregator down
     - Every volunteer except field staff loses access. Matches are not affected. Swap in the spare.
   * - Venue internet down (remote-access gateway only)
     - Every remote volunteer loses access. Field staff, divisions and the aggregator keep running.
   * - A member on an incompatible build
     - Left out of pooled views and the shared test areas until its build is compatible.

Spare Aggregator
~~~~~~~~~~~~~~~~

Keep a second machine with the same build, addressing and front-door configuration, powered off so that two
aggregators never answer at once. Back up the aggregator's database at the end of each day and after any pairing
or location change.

To swap:

1. Disconnect the failed aggregator.
2. Restore the latest backup onto the spare and connect it.
3. On the **Members** page, select **Rebuild queues** under **Test-area queues**. This replaces the shared test-area
   lines with the divisions' copies, which are newer than any backup.
4. Check that every member shows as **Reachable**.

Sessions issued through a division survive the swap. Pooled sessions from before the backup survive; pooled
volunteers who signed in after it scan again.

If a division's copy of the shared test areas differs from the aggregator's, the **Test-area queues** card lists
it and waits for a decision. Either rebuild from the divisions, or select **Confirm the aggregator's areas** to
replace that division's copy.
