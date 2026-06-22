# AZAD1 Hexen Server Docker Image

Dockerized Zandronum 3.2.1 server for Hexen multiplayer.

## Requirements

* Docker
* A valid `HEXEN.WAD` file (not included)

## Pull Image

```bash
docker pull ghcr.io/maldor0r/azad1-hexen:latest
```

## Prepare WAD Directory

Create a directory for your game data:

```bash
mkdir -p ~/hexen-data
```

Copy your own `HEXEN.WAD` file into that directory:

```bash
~/hexen-data/HEXEN.WAD
```

## Run Server

```bash
docker run -d \
  --restart unless-stopped \
  -p 10666:10666/udp \
  -v ~/hexen-data:/data:ro \
  --name hexen \
  ghcr.io/maldor0r/azad1-hexen:latest \
  ./zandronum-server \
  -iwad /data/HEXEN.WAD \
  +sv_updatemaster false \
  +sv_hostname "my Hexen server" \
  +sv_rconpassword password
```

### Parameter Explanation

| Parameter                        | Description                                                                                                                                                      |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-iwad /data/HEXEN.WAD`          | Loads the Hexen game data file from the mounted data directory.                                                                                                  |
| `+sv_updatemaster false`         | Disables registration with the Zandronum master server. The server will not appear in the public server browser and can only be joined via direct IP connection. |
| `+sv_hostname "my Hexen server"` | Sets the server name displayed to connected players.                                                                                                             |
| `+sv_rconpassword password`      | Enables remote administration (RCON) and sets the administrator password. Replace `password` with your own secure password.                                      |


## Check Status

```bash
docker ps
```

## View Logs

```bash
docker logs -f hexen
```

## Stop Server

```bash
docker stop hexen
```

## Start Server Again

```bash
docker start hexen
```

## Notes

* `HEXEN.WAD` is NOT included in the image.
* Users must provide their own legally obtained copy of `HEXEN.WAD`.
* The server is configured to run without master server registration (`sv_updatemaster=false`).
