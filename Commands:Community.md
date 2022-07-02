Community modules are utilities for managing a groupchat.

> - ✔️: Yes.
> - ❌: No.
> - 🚫: Cannot disable.

## Exp
Level up, baby!

| Command | Aliases | Description | Enabled by default? | Admin only? |
|---|---|---|---|---|
| `/levelup` | `/levelupdate` | Placeholder function to send a level update (basically used to disable firing the levelup pic). | ✔️ | ❌ |
| `/level` | `/mylevel` | Get users levels. | ✔️ | ❌ |
| `/levels` | `/leaderboard` | Get users leaderboard. | ✔️ | ❌ |
| `/reset_levels` |  | Reset based on a groupchat export. | 🚫 | ✔️ |

## Karma
Karma module is used to handle karma in groupchats.

| Command | Aliases | Description | Enabled by default? | Admin only? |
|---|---|---|---|---|
| `/angryplus`<br/>`/plus`<br/>`/moins`<br/>`/meh` | `/angryplus`:<br/>- `/angrypos`<br/>- `/angrybravo`<br/>- `/angry`<br/>`/plus`:<br/>- `/pos`<br/>- `/bravo`<br/>`/moins`:<br/>- `/minus`<br/>- `/min`<br/>- `/neg`<br/>- `/non` | Add karma to user by replying to a message.<br/>Depending on the keyword, it can add or remove karma - or don't do anything at all.<br/>Sometimes, a react is send along the modification. | ✔️ | ❌ |
| `/karma` | `/getkarma` | Give the karma score for a user by replying, or karma scores from a chat. | ✔️ | ❌ |
| `/setkarma` |  | Set karma of someone. | ✔️ | ✔️ |

## RemindMe
Reminders and alarms within a groupchat.

| Command | Aliases | Description | Enabled by default? | Admin only? |
|---|---|---|---|---|
| `/remindme` | `/remind_me`<br/>`/set`<br/>`/alarm` | Create a remindme with a deadline in argument, in reply to a message. | ✔️ | ❌ |
| `/listremindme` | `/listjobs`<br/>`/listalarms` | Lists all remindme from a specific chat. | ✔️ | ❌ |

## Services
Services are external things that can help to organize, for instance.

| Command | Aliases | Description | Enabled by default? | Admin only? |
|---|---|---|---|---|
| `/w2m` | `/when2meet` | For important meetings. | ✔️ | ❌ |
