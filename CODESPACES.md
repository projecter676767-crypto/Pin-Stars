# Running the server in GitHub Codespaces

This repository contains the ZOVserver backend, not a browser game client. A Codespace can run the backend and expose its TCP endpoints, but it cannot provide a playable browser client by itself.

## Open the prepared environment

Create a Codespace from branch `codex/browser-port-client`. The `.devcontainer` installs the .NET 10 SDK and forwards the configured TCP ports.

## First server smoke check

The FileServer is the smallest HTTP-facing process in the repository. In a Codespace terminal, run:

```bash
ASPNETCORE_URLS=http://0.0.0.0:10000 dotnet run --project src/dist-files/ZOVserver.DistFiles.FileServer/ZOVserver.DistFiles.FileServer/ZOVserver.DistFiles.FileServer.csproj
```

Open the forwarded port 10000. The root endpoint should return a short FileServer status message. The FileServer also exposes gRPC and is not the game UI.

## Full backend

The README's infrastructure stack is defined by `docker/docker-compose.yml`. It includes MongoDB, Consul, NATS, etcd, Redis, OpenSearch, Garnet, ZooKeeper, SeaweedFS, and monitoring services. Start it from the repository root with:

```bash
docker compose -f docker/docker-compose.yml up -d
```

Then start the .NET services in the order in the repository README: FileServer, game services, global services, and finally the TCP bridge. Their checked-in appsettings use loopback addresses and expect the FileServer at port 5102; for a full local cluster, configure the FileServer to listen on 5102 or update the dependent service settings consistently.

## Network limits

The game bridge uses custom TCP ports 9339, 9449, 9559, 9669, and 9779. BattleService uses UDP ports starting at 10005. The Dev Container forwards TCP only. A successful FileServer check therefore does not prove that an external game client can connect, and a playable browser build requires a separate client implementation and a protocol transport that the browser can use.
