.. _field-monitor-connectivity-guide:

Connectivity Guide
==================

Introduction
------------

When using the Field Monitor to diagnose connectivity issues, always work from driver station, to radio, to robot controller.
On the field monitor, this means work from left to right. All connection statuses are reported
to the FMS by the Driver Station (DS). This means that regardless of true connection status, a robot radio won't fully connect
until the driver station is fully connected. Similarly, the robot controller won't fully connect until the robot radio is fully connected.

:ref:`Status Indicators <field-monitor-status-indicators>` describes all of the potential status indicators in detail.

.. image:: images/connectivity-guide-1.png

In this example, each team has a different connectivity state.

* Team 1: Fully connected and match-ready.
* Team 2: Same as 1.
* Team 3: No robot controller connection.
* Team 4: The team's driver station laptop is connected to the wrong driver station.
* Team 5: An ethernet cable is plugged in, but the driver station software is not running or is unable to communicate with the FMS.
* Team 6: No Radio connection. A Radio connection is required in order to have a robot controller connection.

.. note::
   When troubleshooting connectivity, always start with the driver station and work your way from left to right on the Field Monitor.

.. _ds-troubleshooting:

Driver Station Troubleshooting
------------------------------

You are verifying that the driver station has Ethernet connectivity and properly configured software.

Driver Station Ethernet
^^^^^^^^^^^^^^^^^^^^^^^

.. image:: images/ds-x.png

This status indicates no ethernet connectivity.

#. Verify ethernet cable is securely plugged into the laptop, making sure to check for worn out ethernet ports.
#. Verify the laptop is turned on and logged in.
#. Verify the ethernet adapter is enabled and functioning. Quickly access network adapters by typing "ncpa.cpl" into the start menu and pressing the return key.
#. If the adapter is found in the previous step:

   * Disable/Re-enable the adapter.
   * Restart the laptop.
   * Verify the ethernet cable by connecting to a different device.
   * Use a USB to ethernet adapter.
   * Offer a loaner laptop.

#. If no adapter is found:

   * Restart the laptop.
   * Use a USB to ethernet adapter.
   * Offer a loaner laptop.

Driver Station Software
^^^^^^^^^^^^^^^^^^^^^^^

.. image:: images/ds-bang.png

This status indicates a device is connected at the driver station, but FMS cannot communicate with the Driver Station software.

#. Confirm the driver station software is running.
#. Confirm the team is using the FIRST Driver Station on Windows. Systemcore does not support the NI Driver Station used in previous seasons, and the macOS and Linux versions of the FIRST Driver Station cannot connect to FMS.
#. Confirm the robot is disabled in the Driver Station. The Driver Station does not connect to FMS while the robot is enabled or Match Mode is running.
#. Disable all additional network adapters. Quickly access network adapters by typing "ncpa.cpl" into the start menu and pressing the return key.
#. Verify the ethernet adapter is enabled and functioning. If not, move back to `Driver Station Ethernet`_.
#. If the adapter is found:

   * Verify the adapter is set to 'Obtain an IP address automatically' (DHCP).
   * Disable/Re-enable the adapter.
   * Restart the laptop.
   * Verify the ethernet cable by connecting to a different device.
   * Use a USB to ethernet adapter.
   * Offer a loaner laptop.

#. If no adapter is found:

   * Restart the laptop.
   * Use a USB to ethernet adapter.
   * Offer a loaner laptop.

#. Restart the DS Software
#. Look at the FMS indicator in the Driver Station. A white dot on it means the Driver Station is receiving data from FMS. If the Driver Station says FMS is connected but there is no white dot, something is blocking UDP traffic from FMS.
#. Check whether a firewall is blocking the Driver Station. The FIRST Driver Station should not require the firewall to be disabled, so this is unlikely to be the issue. To rule it out, disable all three Windows Defender Firewall profiles (Domain, Public, Private) as well as any third-party firewall applications if present.

   * If the firewall cannot be disabled (often due to lack of admin access) consider using the loaner laptop.
   * If the firewall can't be disabled but allows for specified ports to be opened, create port exceptions for:

   .. list-table::
    :widths: 40 60
    :header-rows: 1

    * - Ports
      - Service
    * - TCP 1750
      - DS-to-FMS Connection
    * - UDP 1160
      - DS and FMS Match Control and Status Data (bidirectional)
    * - UDP 1115
      - DS-to-Robot Control Data and Robot-to-DS Status Data (bidirectional)
    * - TCP 1740
      - DS and Robot Data Stream (bidirectional)
    * - UDP/TCP 1180-1190
      - Camera Data
    * - UDP 1130
      - Dashboard-to-Robot Control Data
    * - UDP 1140
      - Robot-to-Dashboard Status Data
    * - HTTP 80
      - Camera/Web Interface
    * - HTTP 443
      - Camera/Web Interface Secure
    * - UDP/TCP 554
      - RTSP for h.264 Camera Streaming
    * - UDP/TCP 1250
      - CTRE Diagnostics Server
    * - UDP/TCP 4800-4820
      - Systemcore Services
    * - UDP/TCP 5800-5860
      - Systemcore/WPILib Utilities (e.g. vision streaming, and NetworkTables for dashboards on TCP 5810)
    * - UDP/TCP 5860-5890
      - Systemcore Hosted IPKs (e.g. dashboards and other match tools)
    * - UDP/TCP 5890-5899
      - Team Use

#. Release/Renew the IP address. The button to do this (an arrow curled into a circle) is in the Driver Station Reporting tab (bug icon).
#. Ensure the laptop is plugged into AC power and not running in Energy Saver (battery saver) mode. Energy Saver throttles CPU to the point where the Driver Station cannot maintain the FMS communication watchdog, causing intermittent disconnects or failure to connect. Turn Energy Saver off and set the Windows Power Mode to 'Best Performance'.
#. Check whether a VPN is active on the laptop. VPN software can intercept network traffic and prevent FMS communication. Disable any active VPN.
#. Check for a "shadow" static IP address. If a team has previously used the Vivid Network Assistant tool to configure their radio at home, it may have added a static ``192.168.69.x`` address to their ethernet adapter. The adapter may show two IP addresses (a ``10.x.x.x`` field address and a ``192.168.69.x`` address). Having both addresses is generally harmless, but losing the ``10.x.x.x`` address while retaining the ``192.168.69.x`` address will prevent field communication. Disabling/re-enabling the adapter will not remove this shadow IP. To clear it: set the adapter to a static IP address, save, then switch it back to DHCP.
#. If the driver station still has not connected, look for other possible solutions. For example, check ethernet cable, check for odd DS configurations such as MacOS running a Windows virtual machine. flaky computer, weak battery, very high CPU usage, etc.
#. If the team still has not connected:

   * Get an FTA involved.
   * Offer a loaner laptop.
   * Follow up by working with the team to troubleshoot when time allows.

.. image:: images/ds-bang-only.png

This status can indicate:

* Driver station has multiple IP addresses

  * Vivid imager
  * Wifi on
  * Extra static IP

* High CPU on driver station is preventing the FMS from communicating with the driver station software

.. note::
   If the Driver Station shows the robot as fully connected (all green) but FMS still shows "Start DS", check that WiFi is fully disabled on the laptop (it can take a moment to disconnect). With WiFi on, some packets may be routed out the WiFi interface instead of ethernet, which can prevent the DS from connecting to FMS. Once FMS is connected, the DS attempts to prevent connections over the laptop's WiFi and Systemcore disables its own WiFi. Also close any third-party tools that communicate with the robot (e.g., RioLog, Phoenix Tuner) as these can interfere with the DS-to-robot link. Restarting the DS software usually resolves this.

Driver Station Joystick Issues
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If a team loses joystick control during a match but the driver station is otherwise connected:

#. Press the left Ctrl key to refresh the controller list. While the robot is enabled, the Driver Station does not detect newly connected controllers unless the Gamepads tab is open.
#. Ensure the laptop is plugged into power. Running on battery can cause USB power fluctuations and static discharge, both of which can disconnect USB devices.
#. Check USB power management settings — Windows may be putting USB ports to sleep. Disable USB selective suspend in Power Options.
#. Try moving joysticks to different USB ports. Sometimes moving to a different port resolves detection issues without restarting the DS. Afterwards, check on the Gamepads tab that each controller is in the correct slot.
#. Restart the DS software if joystick reconnection does not restore function.

.. _radio-troubleshooting:

Radio Troubleshooting
---------------------

.. image:: images/radio-x.png

This status indicates the radio is not connected to the Field Access Point.

Note: When troubleshooting a robot, a team member should perform any actions which require contacting the robot. You should only contact a robot if the team directly asks for your assistance.

VH-109 Robot Radio
^^^^^^^^^^^^^^^^^^

#. Verify the robot is powered on.
#. Locate the radio and check that it is receiving power. (~45 second boot time)
#. Check how the radio is powered. Both the V1 and V2 radios must be powered directly from the main power distribution device, through the 12V input, PoE, or both. If both are used, they must come from the same source. Powering the radio from a VRM is a common team error. It can cause the radio to reboot continuously and never link, have poor signal strength, or reboot during a match.
#. Verify the radio is in client (bridge) mode and programmed for the event.

   * Blue 6GHz LED indicates the radio is in Client Mode and Linked. On the V2 radio, the same LED is used for a 5GHz link. If the Field Monitor still does not show a Radio connected, check whether a firewall is blocking the DS, although this is unlikely to be the issue.
   * SYS LED will blink in a Blink/Blink/Pause .._.._ pattern to indicate the radio has been programmed and is attempting to connect to the field AP. At the discretion of the FTA, the radio may be (re)programmed on the field.

#. If a radio is powered on and booted in client mode but does not link to the field:

   * Verify the radio has been programmed for the current event in progress. (Radios must be reprogrammed for each new event)
   * Check with the team to ensure they have no backup radios powered on in the venue.
   * Check the physical placement of the radio. Proximity to high-EMI components such as Falcon motors can cause interference. Moving the radio away from motors may resolve connectivity issues.
   * If a heat sink is mounted flush against the radio's antenna face, it can block RF transmission. Ensure the heat sink is positioned to allow the antenna to radiate freely.

#. If the radio reboots continuously immediately after booting:

   * Check the radio power path. Confirm the radio is not powered from a VRM and verify all connections are solid.
   * If using PoE and the radio still reboots continuously, this indicates a hardware failure. Replace the radio with a spare.

#. If the SYS LED stays in the Blink/Blink/Pause pattern and the radio never links to the field, even after it has been reflashed and reprogrammed for the event, replace the radio with a spare.
#. If the SYS LED strobes rapidly and continuously (distinct from the normal programmed blink pattern), the radio is flashing firmware or running its first boot afterwards. Do not remove power, as this can damage the radio. If the pattern continues for more than about 3 minutes, power cycle the radio; if it returns, replace the radio.
#. If the radio appears fully powered and the blue 6GHz LED shows it is connected, but all Ethernet connectivity drops mid-match and cannot be recovered without a physical power cycle:

   * Check for mismatched power sources. If the radio is powered through both its 12V input and PoE, both must come from the same source. Powering it from both a VRM and the main power distribution device can cause voltage instability that halts the radio OS.
   * If wiring is correct and the problem recurs, replace the radio.

#. If all Ethernet activity lights on the radio are stuck solid (not flashing) after boot, and the robot controller never appears on the field:

   * Try replacing the Ethernet cable between the radio and robot controller.
   * If the problem persists, this indicates a bootloader issue. Replace the radio with a spare.

.. _computer-troubleshooting:

Robot Controller Troubleshooting
--------------------------------

.. image:: images/rio-x.png

This status indicates that the driver station software cannot communicate with the robot controller.

.. image:: images/radio-laptop.png
   :scale: 50%

This status indicates that the radio cannot communicate with the robot controller.

#. Verify Systemcore is receiving power. The Power LED should be solid green. If it is off, Systemcore has no power or the polarity is reversed. Systemcore must be powered directly from battery voltage, not through a regulator such as a VRM.
#. Check the status text in the Driver Station. If it shows "UDP Error", the second line gives the cause:

   * "Disable WiFi" means Systemcore rejected match control data because it arrived over Systemcore's own WiFi instead of through the field. Turn off WiFi on the laptop.
   * "Multiple DS's" means another computer running the Driver Station is already communicating with the robot. Find it and close its Driver Station software.

#. Check for activity on the amber traffic light on Systemcore's ethernet port. If there is no activity (not flashing, or flashing very slow), or if the ethernet IP address on the Systemcore display is not ``10.TE.AM.2``:

   * Confirm the ethernet cable is fully seated on both ends. Inspect the cable along its length for pinching or damage — a cable pinched by robot structure is a common cause of intermittent disconnects that can be difficult to diagnose.
   * If the robot has a switched ethernet network, verify the switch is powered up.
   * Confirm the green link light on Systemcore's ethernet port is illuminated. If it is not, the cable should be replaced.
   * Have the team move the cable to a different port on the radio, or directly into the radio if Systemcore was connected through a switch.
   * Power cycle the robot.

#. Check the Mode LED on Systemcore. It is solid yellow when the robot is disabled and blinks when the robot is enabled. If it stays off, Systemcore has not finished booting. Power cycle the robot. If it still does not boot, have a CSA help the team reflash it.
#. Check the Status LED on Systemcore. It is off when there are no faults.

   * Blinking red indicates a brownout. Have the team change the battery and check the battery connections.
   * Solid red indicates a hardware fault. Check the faults listed at the top of the Systemcore web dashboard (``http://robot.local``) and have a CSA help the team resolve them.

#. Power cycle the robot.
#. Confirm Systemcore is running the correct OS version. It is shown on the Configure & Update page of the web dashboard, and in the Driver Station Reporting tab (bug icon) when the Driver Station is connected to the robot. The year and major version (for example, 2027.1) should match the Driver Station and WPILib versions.
#. Verify the team number is set correctly on the Configure & Update page of the web dashboard, especially if Systemcore was recently reflashed. If the dashboard does not load, connect a laptop to Systemcore over USB.
#. Check for static IP conflicts on the robot network. Devices (coprocessors, cameras, etc.) must not use ``10.TE.AM.1`` (radio), ``10.TE.AM.2`` (Systemcore), or ``10.TE.AM.4`` (field gateway). A conflict can prevent FMS connection even when the DS and radio appear connected. Ensure all other devices on the robot use DHCP or a static IP from ``10.TE.AM.6`` to ``10.TE.AM.19``.
#. Check whether a firewall is blocking the DS. This is unlikely to be the issue, since the FIRST Driver Station should not require the firewall to be disabled.

.. note::
   While the Driver Station is not communicating with the robot, it writes a "Ping Result" message to its Logs tab each time a device starts or stops responding. The message lists the robot radio (.1), robot (.2), field AP (.4), and FMS, which helps show where the connection broke. It does not identify the root cause. Common causes include physical ethernet cable issues (pinched or intermittent cables on the robot), radio EMI interference, and high robot controller CPU usage.

Code Troubleshooting
--------------------

.. image:: images/roboRIO-bang.png
   :scale: 50%

This status indicates that the robot controller is present, but no code is detected.

#. Ask the team if code was changed between matches. (If yes, the team likely did not build/deploy correctly)
#. Check the Driver Station Logs tab for messages from the robot.
#. Restart the robot code via the Restart Robot Code button in the Driver Station Settings tab (gear icon).
#. Reboot Systemcore via the Reboot Systemcore button in the Driver Station Settings tab, or power cycle the robot.
