Here you'll find every known command paired with its permission node and usage.

_v2.0.8 not yet released. Only base command permissions for v2.0.7 and below is clans.use_
## Base commands
---

- **`/clan create <Tag> <password?>`** - Create a clan optionally with a password.
  - _aliases: `/c`_
  - _permission:_ `clans.use.create`

- **`/clan request <playerName>`** - Ping an online player to join your clan.
  - _aliases: `/c`_
  - _permission:_ `clans.use.request`

- **`/clan block <playerName>`** - Block an online player from pinging you with invites.
  - _aliases: `/c`_
  - _permission:_ `clans.use.block`

- **`/clan join <clanName>`** - Join an open clan.
  - _aliases: `/c`_
  - _permission:_ `clans.use.join`

- **`/clan join <clanName> <passWord?>`** - Join a clan using a password.
  - _aliases: `/c`_
  - _permission:_ `clans.use.join`

- **`/clan tag <newTag>`** - Change your clans name.
  - _aliases: `/c`_
  - _permission:_ `clans.use.tag`

- **`/clan color <Colors...>`** - Change your clans tag color by color name.
  - _aliases: `/c`_
  - _permission:_ `clans.use.color`

- **`/clan color reset`** - Reset your clans tag color.
  - _aliases: `/c`_
  - _permission:_ `clans.use.color`

- **`/clan nickname <nickname>`** - Give yourself a nickname for clan chat.
  - _aliases: `/c`_
  - _permission:_ `clans.use.nick`

- **`/clan nickname empty`** - Reset your clan nickname.
  - _aliases: `/c`_
  - _permission:_ `clans.use.nick`

- **`/clan passowner <Player>`** - Pass ownership of the clan to another online player.
  - _aliases: `/c`_
  - _permission:_ `clans.use.passowner`

- **`/clan promote <Player>`** - Promote an online player to a higher clan status.
  - _aliases: `/c`_
  - _permission:_ `clans.use.promote`

- **`/clan password <newPassword>`** - Change your clans password.
  - _aliases: `/c`_
  - _permission:_ `clans.use.password`

- **`/clan password empty`** - Change your clans status to OPEN
  - _aliases: `/c`_
  - _permission:_ `clans.use.password`

- **`/clan claim`** - Claim the chunk you stand in.
  - _aliases: `/c`_
  - _permission:_ `clans.use.claim`
  - _permission:_ `clans.claim.#`
  - _permission:_ `clans.claim.infinite`

- **`/clan unclaim`** - Unclaim the chunk you stand in.
  - _aliases: `/c`_
  - _permission:_ `clans.use.claim.remove`

- **`/clan unclaim all`** - Unclaim all clan claimed land.
  - _aliases: `/c`_
  - _permission:_ `clans.use.claim.removeall`

- **`/clan info`** - View your clan information.
  - _aliases: `/c`_
  - _permission:_ `clans.use.info`

- **`/clan info <Tag, Player>`** - View another clan or players clan information.
  - _aliases: `/c`_
  - _permission:_ `clans.use.info`

- **`/clan list`** - View the list of all currently made clans.
  - _aliases: `/c`_
  - _permission:_ `clans.use.roster`

- **`/clan chat`** - Toggle between clan/ally/global chat channels.
  - _aliases: `/c`_
  - _permission:_ `clans.use.chat`

- **`/clan base`** - Teleport to your clans Base.
  - _aliases: `/c`_
  - _permission:_ `clans.use.base`

- **`/clan setbase`** - Set your clans Base location.
  - _aliases: `/c`_
  - _permission:_ `clans.use.setbase`

- **`/clan demote <Player>`** - Demote a high ranking member.
  - _aliases: `/c`_
  - _permission:_ `clans.use.demote`

- **`/clan ally <add,remove> <clanName>`** - Accept or make a request to ally another clan.
  - _aliases: `/c`_
  - _permission:_ `clans.use.ally`

- **`/clan enemy <add,remove> <clanName>`** - Remove or deny an alliance with another clan.
  - _aliases: `/c`_
  - _permission:_ `clans.use.enemy`

- **`/clan kick <Player>`** - Kick an online player from your clan.
  - _aliases: `/c`_
  - _permission:_ `clans.use.kick`

- **`/clan leave`** - Leave your current clan.
  - _aliases: `/c`_
  - _permission:_ `clans.use.leave`

## Staff commands
---

- **`/clansadmin reload <configName>`** - Reload a configuration file.
  - _aliases: `/cla`_
  - _permission:_ `clans.admin.use`

- **`/clansadmin update`** - Updates configuration to the latest plugin version.
  - _aliases: `/cla`_
  - _permission:_ `clans.admin.use`

- **`/clansadmin getid <clanTag>`** - Gets the id of a specified clan.
  - _aliases: `/cla`_
  - _permission:_ `clans.admin.use`

- **`/clansadmin idmode`** - See the ID of every clan when using /clan info.
  - _aliases: `/cla`_
  - _permission:_ `clans.admin.use`

## Extra permissions
- _permission:_ `clans.claim.bypass` : Interaction with unallied claims becomes allowed.
- _permission:_ `clans.use.chat.CHANNEL_NAME` : Grant permission to a custom chat channel.
- _permission:_ `clans.create.bypass` : Grant permission to clan creation even if the max clan amount has been reached.
