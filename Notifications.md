Currencyinfo can be optionally configured to send notifications for different platforms, find details on them within this section.

- [ADAMANT](#adamant)
- [Slack](#slack)
- [Discord](#discord)

<h2>ADAMANT</h2>

<h3>Create an account</h3>

To send notifications to your ADAMANT address, you first need to create a new account for the bot. Simply generate a new passphrase at [adm.im](https://adm.im) or use the [adamant-console](https://github.com/adamant-im/adamant-console) through the terminal for advanced users.

<p align="center">
  <img width="600" src="https://github.com/Adamant-im/currencyinfo/assets/30230027/cdbce5e8-f9fc-41d1-aea2-217e927bac9b">
</p>

Make sure you have enough ADM to send messages on the new account. You can get a little bit for free [here](https://adamant.im/free-adm-tokens/).

<h3>Configure</h3>

Copy the passphrase from the account that will send notifications and paste it into the `adamantPassphrase` field. Then, list the addresses of the accounts that will receive notifications, separated by commas, and put them in the `adamant` field.

Example:

```json
  "notify": {
    "adamantPassphrase": "ramp weather glance salute regret knife seven major grace sudden shop change",
    "adamant": [
      "U12345678901234567890"
    ]
  }
``` 

<h2>Slack</h2>

<h3>Create an app</h3>

First, create a new [Slack app](https://api.slack.com/apps?new_app=1).

- Navigate to **Features** ➔ **Incoming Webhooks** in the sidebar.
- Activate Incoming Webhooks.
- Click "Add New Webhook to Workspace" and choose a channel to post your notifications.

<p align="center">
  <img width="700" src="https://github.com/Adamant-im/currencyinfo/assets/30230027/820bc3a5-2204-4b03-99f9-eea6d3504ab7">
</p>

<h3>Configure</h3>

Paste the Webhook URL you just created into `slack` field inside `notify` object:

```json
  "notify": {
    "slack": [
      "https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX"
    ]
  }
```

<h2>Discord</h2>

<h3>Create webhook</h3>

First, open your Discord server.

- Navigate to the **Server Settings** ➔ **Integrations** tab.
- Click on **Webhooks** and then click on **New Webhook**.
- Press on the created hook and choose channel to post your notifications.
- Click **Copy Webhook URL**

<p align="center">
  <img width="600" src="https://github.com/Adamant-im/currencyinfo/assets/30230027/8a19d89a-0dab-4f44-a4bc-8a1cf74529a7">
</p>

<h3>Configure</h3>

Add the Webhook URL you copied into `discord` field inside `notify` object:

```json
  "notify": {
    "discord": [
      "https://discord.com/api/webhooks/123456789012345678/aBCdeFg9h0iJKl1-_mNoPqRST2uvwXYZ3ab4cDefgH5ijklmnOPQrsTuvWxYZaBC-de_"
    ]
  }
```
