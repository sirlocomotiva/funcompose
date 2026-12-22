# Create and Colony — Minecraft server

A Minecraft 1.21.1 (NeoForge) server for the modpack
[Create and colony - Create Aeronautics version!](https://www.curseforge.com/minecraft/modpacks/create-and-colony-create-aeronautics-version),
built on [`itzg/minecraft-server`](https://github.com/itzg/docker-minecraft-server).
Create, Create Aeronautics (airships) and MineColonies.

## Run it

```bash
docker compose -f images/create-and-colony/docker-compose.yml up -d
docker compose -f images/create-and-colony/docker-compose.yml logs -f create-and-colony
```

The server is ready when the log shows `Done`. Apply a change to `server.env`
with `up -d` again. Send a console command with
`docker exec create-and-colony rcon-cli "say hello"`.

It uses up to about 11 GB of memory, so stop other game servers first on a
16 GB machine.

## Join it

1. Install the modpack, version **2.0**, in the [CurseForge app](https://www.curseforge.com/download/app) or Prism Launcher. The author recommends 10 GB of memory for the game.
2. Start it, then Multiplayer > Add Server > `<host>` (port 25565).

For internet play, open:

- TCP 25565: the game
- UDP 25565: smoother airships; without it they use TCP
- UDP 24454: voice chat; without it the game works, but nobody hears each other

The server has no whitelist and does not check Minecraft accounts, so anyone
with the address can join under any name. `server.env` says how to limit it.

## Start over with a new world

```bash
docker compose -f images/create-and-colony/docker-compose.yml stop
mv servers/create-and-colony/world servers/create-and-colony/world-old
docker compose -f images/create-and-colony/docker-compose.yml up -d
```

## The modpack on a server

The author publishes no server pack. The server takes the mod settings from the
modpack file, and `configs/create-and-colony/mods.txt` lists the mods to install,
in the modpack's own versions. Mods that only work in the game client (graphics,
menus, sounds) are listed at its end, and are not installed.

To move to a newer modpack version, change `GENERIC_PACK` and `NEOFORGE_VERSION`
in `docker-compose.yml`, update the links in `mods.txt`, and have players update too.
