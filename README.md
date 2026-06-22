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
