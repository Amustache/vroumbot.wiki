These commands are considered global and directly available within the bot.

> - ✔️: Yes.
> - ❌: No.
> - 🚫: Cannot disable.

## Admin
Module that contains admin commands.

| Command | Aliases | Description | Enabled by default? | Admin only? |
|---|---|---|---|---|
| `/enablecommand` | `/disablecommand`<br/>`/enable`<br/>`/disable`<br/>`/activate`<br/>`/deactivate` | Enable or disable a command. | 🚫 | ✔️ |
| `/enablemodule` |  | Enable or disable a module. | 🚫 | ✔️ |
| `/amiadmin` |  | Check if one is admin. This is mainly for testing purposes. | 🚫 | ✔️ |
| `/listenabled` | `/listenabled`<br/>`/listdisabled` | Show explicitly enabled/disabled commands. | 🚫 | ❌ |
| `/reboot` |  | Trigger a bot reboot on the server. | 🚫 | ✔️ |

## Bot
Functionalities directly related to the bot.

| Command | Aliases | Description | Enabled by default? | Admin only? |
|---|---|---|---|---|
| `/start` | `/hello`<br/>`/hi` | Says hello to the user and auto-enable the reply mode. | 🚫 | ❌ |
| `/help` | `/commands`<br/>`/all_commands` | List a subset of selected commands. | 🚫 | ❌ |
| `/contribute` | `/github`<br/>`/source`<br/>`/git`<br/>`/contrib` | How to contribute. To get the Git repo, basically. | 🚫 | ❌ |
| `/feedback` | `/suggestion`<br/>`/suggest` | Get a written feedback, forward it to the admins groupchat or chat, and add it to Trello. | 🚫 | ❌ |
| `/feedbacks` | `/listfeedbacks` | Send the first `MAX_FEEDBACKS` as a list to the user. | 🚫 | ❌ |
| `/optout` |  | If you do /optout in a random chat, it "locks" you out of the chat community stuff, and wipes your data related to that chat.<br/>If you do /optout in @vroumbot, it "locks" you from everywhere, and wipes all your data.<br/>In both cases, the bot doesn't collect anything anymore. | 🚫 | ❌ |
| `/gdpr` |  | Send the link to Vroumbot's [Privacy Policy](https://github.com/Amustache/vroumbot/wiki/Privacy-Policy). | 🚫 | ❌ |

## Special
Basic Telegram information and administration.

| Command | Aliases | Description | Enabled by default? | Admin only? |
|---|---|---|---|---|
| `/userid` | `/id` | Get current userid or replied message's userid. | ✔️ | ❌ |
| `/chatid` | `/here` | Get current chatid. | ✔️ | ❌ |
| `/messageid` | `/this`<br/>`/that` | Get replied message's messageid. | ✔️ | ❌ |
