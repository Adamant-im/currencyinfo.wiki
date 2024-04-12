Currencyinfo can be optionally configured to send notifications for different platforms, find details on them within this section.

<h2>ADAMANT</h2>

To send notifications to your ADAMANT address, you first need to create a new account for the bot. Simply generate a new passphrase at [adm.im](https://adm.im) or use the [adamant-console](https://github.com/adamant-im/adamant-console) through the terminal for advanced users.

<p align="center">
  <img width="600" src="https://github.com/Adamant-im/currencyinfo/assets/30230027/cdbce5e8-f9fc-41d1-aea2-217e927bac9b">
</p>

Make sure you have enough ADM to send messages on the new account. You can get a little bit for free [here](https://adamant.im/free-adm-tokens/).

Copy the passphrase from the account that will send notifications and paste it into the `adamantPassphrase` field. Then, list the addresses of the accounts that will receive notifications, separated by commas, and put them in the `adamant` field.

Example:

```json
{
  "notify": {
    "adamantPassphrase": "ramp weather glance salute regret knife seven major grace sudden shop change",
    "adamant": [
      "U12345678901234567890"
    ]
  },
}
``` 

<h2>Slack</h2>

<h2>Discord</h2>
