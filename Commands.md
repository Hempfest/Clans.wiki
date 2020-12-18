Here you'll find every known command paired with its permission node and usage.

## Base commands
---

- **`/clan create <Tag> <password?>`** - Create a clan optionally with a password.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan join <clanName>`** - Join an open clan.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan join <clanName> <passWord?>`** - Join a clan using a password.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan tag <newTag>`** - Change your clans name.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan color <newColor>`** - Change your clans tag color.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan color reset`** - Reset your clans tag color.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan nickname <nickname>`** - Give yourself a nickname for clan chat.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan nickname empty`** - Reset your clan nickname.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan passowner <Player>`** - Pass ownership of the clan to another online player.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan promote <Player>`** - Promote an online player to a higher clan status.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan password <newPassword>`** - Change your clans password.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan password empty`** - Change your clans status to OPEN
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan claim`** - Claim the chunk you stand in.
  - _aliases: `/c`_
  - _permission:_ `clans.claim.#`
  - _permission:_ `clans.claim.infinite`

- **`/clan unclaim`** - Unclaim the chunk you stand in.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan unclaim all`** - Unclaim all clan claimed land.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan info`** - View your clan information.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan info <Tag, Player>`** - View another clan or players clan information.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan list`** - View the list of all currently made clans.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan chat`** - Toggle between clan/ally/global chat channels.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan base`** - Teleport to your clans Base.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan setbase`** - Set your clans Base location.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan demote <Player>`** - Demote a high ranking member.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan ally <add,remove> <clanName>`** - Accept or make a request to ally another clan.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan enemy <add,remove> <clanName>`** - Remove or deny an alliance with another clan.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan kick <Player>`** - Kick an online player from your clan.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

- **`/clan leave`** - Leave your current clan.
  - _aliases: `/c`_
  - _permission:_ `clans.use`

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