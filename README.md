# funcompose

Game servers in Docker, with every setting and your mods kept in git:

- **7 Days to Die**: below, and `images/7dtd/README.md`
- **Valheim**: server settings and world modifiers, see [Valheim](#valheim)
- **Create and Colony** (Minecraft modpack): see [Create and Colony](#create-and-colony)

## Quick start

```bash
# optional: refresh the copies of the game's config files in configs/7dtd
docker compose -f images/7dtd/docker-compose.yml run --rm pull

# edit configs/7dtd, commit, then create and start the server
docker compose -f images/7dtd/docker-compose.yml up -d --build
docker compose -f images/7dtd/docker-compose.yml logs -f 7dtd
```

The first start downloads the game (about 14 GB, 18 GB on disk) into
`servers/7dtd/`. Later starts only download updates.

## How it works

- `configs/7dtd/` holds a copy of **every file you can configure**: `serverconfig.xml`, `serveradmin.xml`, `platform.cfg` and all 59 files in `Data/Config` (zombies, hordes, loot, items, blocks, traders, progression, ...). Edit them before you create the server. `configs/7dtd/README.md` says what each one controls.
- `configs/7dtd/sandbox.xml` sets the game's sandbox options by name (loot abundance, XP, day length, quests per day, trader settings, ...). The container turns it into the `SandboxCode` setting on every start.
- On every start, a file you changed replaces the game's own copy. Files you did not change are left alone, and undoing a change or deleting the file brings the game's copy back. For `serverconfig.xml` only the settings you changed are applied; the result is written to `servers/7dtd/data/serverconfig.xml`.
- `pull` downloads just those files (a few MB) with the same Steam branch as the server, so it also works on Apple Silicon. After a game update, run it again: it updates the files you did not change and keeps the ones you did.
- Each folder in `configs/7dtd/Mods/` is copied into the game. A folder you delete from the repo is removed from the server. Mods bundled with the game are not touched.
- Apply your changes with `docker compose -f images/7dtd/docker-compose.yml restart 7dtd`. Send one console command with `... exec 7dtd sdtd cmd "say hello"`.
- On stop the container asks the server to save the world over telnet before shutting down.

For internet play, forward port 26900 (TCP and UDP) and 26901–26903 (UDP) on
your router.

This image needs an **x86_64** host. The game's Mono runtime aborts under
Rosetta and under QEMU, so the container stops before the ~14 GB download on
Apple Silicon or other ARM hosts. Set `SDTD_ALLOW_EMULATION=true` to skip that
check.

See `images/7dtd/README.md` for all options, what happens after a game update,
and how to tune zombie spawns and horde size.

## Valheim

```bash
cp images/valheim/.env.example images/valheim/.env   # set VALHEIM_PASSWORD
docker compose -f images/valheim/docker-compose.yml up -d
docker compose -f images/valheim/docker-compose.yml logs -f valheim
```

- `configs/valheim/server.env` holds the shared settings: name, public listing, crossplay, admins, updates, backups, mods.
- `configs/valheim/world.env` sets the save name and the world modifiers. The seed is fixed when the world is created; see `configs/valheim/README.md`.
- `configs/valheim/README.md` lists every modifier and value; `images/valheim/README.md` has the rest. Forward UDP 2456–2458. x86_64 hosts only.

## Create and Colony

```bash
docker compose -f images/create-and-colony/docker-compose.yml up -d
docker compose -f images/create-and-colony/docker-compose.yml logs -f create-and-colony
```

- `configs/create-and-colony/server.env` holds the settings: who can join, admins, difficulty, memory. `mods.txt` next to it lists the mods.
- `images/create-and-colony/README.md` says how to join and how to start a new world. Forward TCP and UDP 25565, and UDP 24454 for voice chat.
- It uses up to about 11 GB of memory, so stop other game servers first on a 16 GB machine.

## Layout

```
configs/<game>/   your settings and mods (in git)
images/<game>/    the server image and its compose file
servers/<game>/   game files, saves and worlds (not in git)
```
