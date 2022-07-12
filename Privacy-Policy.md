> This is a work in progress.

Note importante : cette Privacy Policy ne concerne que l'instance de Vroumbot associée au nom d'utilisateur [@vroumbot](https://t.me/vroumbot) sur Telegram. Toute autre instance doit gérer ses trucs dans son coin.

Note : ci-après, quand on parle de "groupchat", ça veut dire un Supergroup[^group], Gigagroup[^group], Basic group[^group], ou Discussion group[^discussion] au sens de Telegram, ainsi que la conversation en 1-1 entre un utilisateur et [@vroumbot](https://t.me/vroumbot).

## Généralités
* Les données sont récupérées depuis Telegram, passent par les serveurs Telegram, puis arrivent sur le serveur de Vroumbot (https://telegram.org/privacy).
* Le chiffrage des données lors du transfert est du ressort de Telegram.
* Les données collectées sont stockées sur un serveur en France chez OVH (https://www.ovhcloud.com/fr/terms-and-conditions/).
* Les données stockées ne sont pas chiffrées.
* Les données sont utilisées uniquement dans le cadre de Vroumbot, pour les fonctionnalités de Vroumbot, par Vroumbot, et nulle part ailleurs.
* Vroumbot ne collecte pas volontairement des données d'enfants. Si c'est le cas, ce n'est pas volontaire, et il faut le signaler pour suppression.
* Les données sont associées à une double clé `userid` et `chatid`. Ça veut dire que les informations sont liées par utilisateur et par groupchat, donc qu'un utilisateur peut avoir plusieurs jeux d'informations associés - un par groupchat.

## Par module
### Exp
Module that earns levels according to the number of messages posted in a groupchat.

* What is collected: `userid`, `userfirstname`, `chatid`.
* When is it collected: When a user in a groupchat posts a message, and quand une des commandes du module[^exp] est utilisée.
* How is it used: Pour augmenter les valeurs `num_messages` et `level`.
* When is it used: Quand une des commandes du module[^exp] est utilisée.

### Karma
Karma module is used to handle karma in groupchats.

* What is collected: `userid`, `userfirstname`, `chatid`.
* When is it collected: Quand une des commandes du module[^karma] est utilisée.
* How is it used: 
* When is it used: Quand une des commandes du module[^karma] est utilisée.

### RemindMe
Reminders and alarms within a groupchat.

  * What is collected: `chatid`, `messageid`.
  * When is it collected: Quand une des commandes du module[^remindme] est utilisée.
  * How is it used: Pour savoir à quel message et dans quel groupe envoyer un rappel.
  * When is it used: Quand une des commandes du module[^remindme] est utilisée.

## Par table de données
### User
* `userid`: `id`[^tlguser] of a Telegram user.
* `userfirstname`: `first_name`[^tlguser] of a Telegram user.
* `chatid`: `id`[^tlgchat] of the Telegram chat linked to that user.
* `karma`: Number of karma ("good points") that were given to that specific user in that specific chat.
* `num_messages`: Number of messages posted by that specific user in that specific chat.
* `level`: A combination of `karma` and `num_messages`.

### ChatCommand
* `chatid`: `id`[^tlgchat] of the Telegram chat linked to that command.
* `commandname`: What command 
* `enabled`: 
* `lastusage`: 

### ChatJob
* `chatid`: `id`[^tlgchat] of the Telegram chat linked to that job.
* `messageid`: `id`[^tlgmessage] of the Telegram message linked to that job.
* `fun`: What function should fire with that job. Usually, a reminder.
* `deadline`: When should that specific function fire.

## How to opt-out
> TODO, pas encore implémenté

* /optout dans le groupchat
  * Supprimer toutes ses informations liées au groupchat.
  * Ne plus avoir d'informations liées qui sont collectées dans le groupchat.
* /optout directement dans le bot
  * Supprimer toutes ses informations sur tous les groupchats.
  * Ne plus avoir d'informations liées qui sont collectées tout court.

[^group]: https://core.telegram.org/api/channel
[^discussion]: https://core.telegram.org/api/discussion
[^exp]: https://github.com/Amustache/vroumbot/wiki/Commands:Community#exp
[^karma]: https://github.com/Amustache/vroumbot/wiki/Commands:Community#karma
[^remindme]: https://github.com/Amustache/vroumbot/wiki/Commands:Community#remindme
[^tlguser]: https://core.telegram.org/constructor/user
[^tlgchat]: https://core.telegram.org/constructor/chat
[^tlgmessage]: https://core.telegram.org/constructor/message
