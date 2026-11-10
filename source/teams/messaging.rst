.. _teams-messaging:

Event Notifications
===================

A team can have its event notifications posted to the Slack channels, Discord servers or Microsoft Teams channels it
already uses, so everyone sees them without watching a screen. Each one is called an integration. A team can set up
as many as three integrations for each service, for example one Slack channel for the drive team and another for
mentors, and choose which kinds of notification each receives.

Setup is done from the **Event notifications** section of the :ref:`Team Portal <teams-index>`, and takes three
steps: paste a webhook link, send a test message, and confirm that it arrived. Nothing is sent to a channel until
the team has confirmed the test.

What is sent
------------

Each integration chooses from these kinds of notification:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Notification
     - What it covers
   * - Queueing
     - The team's matches as they become *Queuing soon* and *Now queuing*.
   * - Inspection
     - The team's robot passing inspection, and each reinspection the team is asked for.
   * - Test area
     - A warning when the team's turn in a test area queue is about 20 minutes away.
   * - Event messages
     - Announcements to every team at the event, and the team being picked for an alliance or called in as a
       backup. These are always sent and cannot be turned off.

Messages are sent in English, Spanish, French, Portuguese, Turkish, Simplified or Traditional Chinese, or Hebrew,
chosen for each integration.

Before you start
----------------

Each service gives you the link to paste as an *incoming webhook*. Anyone who has the link can post to that
channel, so keep it private. The portal shows only the end of it once it is saved.

Slack
    Create a Slack app with an incoming webhook for the channel. The wizard includes a ready-made app manifest
    under **Create the Slack app from a manifest**, so the app needs no other setup. Your workspace may require an
    administrator to approve new apps.

Discord
    In the server's channel settings, under **Integrations**, create a webhook and copy its URL.

Microsoft Teams
    In the channel, choose **More options** (the three dots), then **Workflows**, and use the template **Post to a
    channel when a webhook request is received**. Copy the **Webhook link** it shows. The workflow belongs to the
    person who creates it, so have a mentor who will stay with the team do it. A school's Microsoft 365
    administrator may need to allow Workflows.

Each step in the wizard also links to the service's own instructions.

Setting up Slack
----------------

The steps are the same for Discord and Microsoft Teams; only the link differs.

1. Sign in to the Team Portal. Under **Event notifications**, select **Set up Slack** (or **Add another** if the team
   already has a Slack integration).

2. **Paste your Slack link.** Optionally give the integration a name, such as *Slack for mentors*, to tell it apart
   from the team's others. Choose which notifications it receives, paste the webhook link, choose the message
   language, and select **Continue**. If you have not made the webhook yet, open **Create the Slack app from a
   manifest** and follow the steps there.

   .. image:: images/slack-step1.png
      :width: 600
      :align: center
      :alt: Step 1 of the Slack wizard, with the name, notification choices, webhook link and message language

3. **Send a test message.** The link is saved and shown with only its end visible. Select **Send test message** to
   post a short test to the channel. If you pasted the wrong link, choose **use a different link**.

   .. image:: images/slack-step2.png
      :width: 600
      :align: center
      :alt: Step 2 of the Slack wizard, with the Send test message button

4. **Confirm it arrived.** Check the Slack channel. If the test message is there, select **Yes, it arrived**. If it is
   not, select **No - send it again**, or **Use a different link**. If the test could not be delivered at all, the
   wizard says why, for example that the webhook was deleted or the channel was archived.

   .. image:: images/slack-step3.png
      :width: 600
      :align: center
      :alt: Step 3 of the Slack wizard, asking whether the test message arrived

The integration is now **Active** and notifications go to the channel. A team can leave the wizard part way through;
the integration is listed as **Setup not finished** with **Continue setup** and **Cancel setup**.

Managing integrations
---------------------

Each integration is listed on the Team Portal with its name, the notifications it receives, the end of its link,
and when a message was last delivered.

.. image:: images/portal-notifications.png
   :width: 600
   :align: center
   :alt: The Team Portal, with an active Slack integration under Event notifications

* **Pause** stops notifications to the channel until you select **Resume**.
* **Name and notifications** changes the name and which notifications it receives.
* **Change link** points it at a new webhook. The new link goes through the test and confirm steps before it is used,
  and the old link keeps working until then.
* **Remove** deletes the integration and forgets its link.

Each integration also shows its health:

Active
    Notifications are being delivered.

Having trouble
    Recent messages did not go through, for a reason that may clear up by itself, such as the service being
    unavailable or limiting messages. Delivery keeps being tried.

Not working
    Delivery has stopped, either because the service said the webhook or channel no longer exists, or because
    three notifications in a row failed. The reason is shown. Fix the problem, then select **Retry now** to send a
    test to the same link, or **Set up a new link**.

.. note::
    Microsoft Teams accepts a message before it posts it, so the portal cannot tell whether a message to Teams was
    actually posted. Check the channel.
