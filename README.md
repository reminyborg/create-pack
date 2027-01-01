# Create Pack

A Minecraft 1.21.1 modpack built around the Create mod, running on NeoForge
21.1.269. The mod list lives in this repo, and your game updates itself from it
every time you launch.

- [Play: set up your client](#play-set-up-your-client)
- [Host: run your own server](#host-run-your-own-server)

## Play: set up your client

You need:

- A Microsoft account that owns **Minecraft: Java Edition**.
- [Prism Launcher](https://prismlauncher.org/download/) (Windows, macOS or
  Linux). The normal Minecraft launcher and Lunar Client won't work with these
  steps.
- Ideally 16 GB of RAM.

### Install

1. Download
   [create-pack-prism.zip](https://github.com/reminyborg/create-pack/releases/latest/download/create-pack-prism.zip).
   Don't unzip it.
2. Open Prism Launcher, finish its setup and sign in with your Microsoft
   account.
3. Click **Add Instance**, choose **Import**, select the zip and confirm.
4. Select **Create Pack** and click **Launch**. The first launch downloads
   Minecraft and the mods, so it takes longer than later ones.

If Prism asks about Java, use **Java 21**.

### Play alone or join a server

- **Alone:** choose Singleplayer and create a world. You don't need a server.
- **With others:** choose Multiplayer, then Add Server, and enter the address
  the host gave you. The host must add your Minecraft username to the whitelist
  first, and may need to give you network access, for example through Tailscale.

### Updates

Close the game and launch it again. Mods sync before the game starts, so don't
add or remove pack mods by hand.

### If something goes wrong

| Problem | Try this |
| --- | --- |
| Wrong Java version | Edit the instance, open Settings, then Java, and select Java 21. |
| Out of memory, or the computer slows down | The pack may use up to 6 GB. With 8 GB of RAM, lower the maximum to 4096 MB in the instance's Java settings. |
| Mod mismatch when joining | Relaunch to sync. If it persists, the server may need a restart. |
| "You are not whitelisted" | Send the host your exact Minecraft username. |
| The game crashes | Edit the instance, open Minecraft Log, and send the log to whoever maintains the pack. |

## Host: run your own server

You need Git and Docker with Compose, on Linux or in WSL2 on Windows, and about
8 GB of free RAM. In WSL2, clone into the Linux filesystem, not `/mnt/c`.

1. Get the files:

   ```sh
   git clone https://github.com/reminyborg/create-pack.git
   cd create-pack/server
   cp .env.example .env
   ```

2. Edit `.env`:

   | Setting | Value |
   | --- | --- |
   | `EULA` | `TRUE`, once you have read and accepted the [Minecraft EULA](https://aka.ms/MinecraftEULA) |
   | `WHITELIST` | Usernames allowed to join, separated by commas |
   | `OPS` | Usernames that get admin rights |
   | `RCON_PASSWORD` | A long random password, such as the output of `openssl rand -hex 24` |
   | `BACKUP_DIR` | A folder for daily backups, ideally on another disk |

   Leave `PACKWIZ_URL` alone unless you use your own copy of the pack.

3. Start it, and watch the log until it says `Done`:

   ```sh
   docker compose up -d
   docker compose logs -f mc
   ```

4. Join at `localhost` from the same computer. For others, share the computer
   over a private network such as Tailscale and allow TCP port 25565.

To update the mods, run `docker compose restart mc`, then have everyone relaunch
the game. To stop the server, run `docker compose down`. The world stays in
`server/data`.

## Change the pack

See [AGENTS.md](AGENTS.md).
