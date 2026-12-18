# surf-isaac-components

SURF Research Cloud **components** (Ansible playbooks) for Isaac Sim / Lab / Arena, and for the services around a robot cell: a WireGuard tunnel, the Universal Robots simulator and the Paradaim plan server.

## Requirements and versions

| Part | Version |
|---|---|
| Platform | SURF Research Cloud workspace on Ubuntu, components run by SURF's Ansible runner |
| NVIDIA driver | branch R580 with open kernel modules (CUDA 13) |
| Isaac Sim / Lab / Arena | `isaac-sim:6.1.0`, `isaac-lab:3.0.0-rc1`, Arena at commit `8737b4c` (or the newest at provisioning) |
| URSim | `universalrobots/ursim_e-series:5.21` (PolyScope 5.21, same as the real UR5e), External Control URCap 1.0.6 |
| Plan server | the `planner` repository (versions in its README) |
| Browser extension | Node.js 22 for the tests, runs in any Chromium browser |

## Repository layout

```
wireguard/                   tunnel server, every other component listens on its IP
nvidia-isaac-sim-lab-arena/  driver, Docker and Isaac Sim / Lab / Arena as a systemd container
  files/ngc_latest_tag.py    picks the newest image tag on NGC
universal-robots-ursim/      URSim as a container, with a ready script and an RTDE smoke test
paradaim-planserver/         the plan server of planner as a systemd service
browser-extension/           SURF Workspace extension: workspace status, start and stop
.github/workflows/           builds the browser extension as a release zip
```

Each component is one playbook (`install-*.yml`) with its `templates/`. They depend on each other only
through the order in the catalog item: `wireguard` first.

## Components

| Component | Path | Purpose |
|---|---|---|
| `wireguard` | `wireguard/install-wireguard.yml` | WireGuard server on the workspace. The other components listen on its tunnel IP, so only one UDP port is public |
| `nvidia-isaac-sim-lab-arena` | `nvidia-isaac-sim-lab-arena/install-isaac.yml` | Headless GPU workstation running Isaac Sim / Lab / Arena as a container, pinned by digest |
| `universal-robots-ursim` | `universal-robots-ursim/install-ursim.yml` | **Optional.** Universal Robots URSim (e-Series simulator) as a container, to test ur_rtde / the ROS driver / cuRobo before the real arm |
| `paradaim-planserver` | `paradaim-planserver/install-planserver.yml` | **Optional.** Plan server of the Paradaim planner: answers a laptop next to the robot with a joint trajectory (stored expert trajectories and the model on the CPU, on a GPU flavour also cuRobo) |

### Catalog items

A catalog item runs its components in order. `wireguard` goes first: the components after it look for the tunnel and listen on its IP.

| Catalog item in the SURF portal | Components, in order | Flavour |
|---|---|---|
| Nvidia Isaac Sim / Lab / Arena | SURF's CUDA component → `wireguard` → `nvidia-isaac-sim-lab-arena` → `universal-robots-ursim` (optional) | GPU |
| Robot planserver | SURF's CUDA component → `wireguard` → `universal-robots-ursim` → `paradaim-planserver` | GPU (cuRobo) or CPU |

In the portal the components are called *WireGuard*, *NVIDIA Isaac Sim / Lab / Arena*, *Universal Robots
URSim* and *Paradaim plan server*. After a move to another GitHub organisation, change the repository
URL, documentation URL and support contact of every item and component. The steps are in `OVERDRACHT.md` of
`planner`.

In the access rules of every item open only the WireGuard port (`51820/UDP`) and SSH.

---

## WireGuard

A WireGuard server on the workspace. Everything else (Isaac's WebRTC stream, URSim, the plan server, a Foxglove WebSocket) listens on the tunnel IP `10.8.0.1`, so none of it is on the public interface.

### Parameters

| Parameter | Default | Description |
|---|---|---|
| `wireguard_port` | `51820` | WireGuard listen port (UDP). Open only this port in the catalog access rules |
| `wireguard_address` | `10.8.0.1/24` | Server tunnel IP + subnet. Clients get `.2`, `.3`, … in order of `wireguard_peers` |
| `wireguard_peers` | `""` | Client **public** keys, comma/space/newline separated. `PUBKEY` or `PUBKEY@10.8.0.7` (explicit tunnel IP). Empty = tunnel up without peers |
| `wireguard_endpoint` | `{{ ansible_fqdn }}` | Host the client connects to (written into the client example config). Set via the **Resource** source type `workspace_fqdn` |
| `wireguard_private_key` | `""` | Optional server private key as a **collaboration secret** so the server key survives a rebuild. Empty = generated on the workspace |

The component installs WireGuard, creates the server key (or uses the `wireguard_private_key` secret), writes `/etc/wireguard/wg0.conf` with one `[Peer]` per key in `wireguard_peers` and starts `wg-quick@wg0`. The playbook output and the SSH login banner show the **server public key**. A ready-to-fill client config is in `/etc/wireguard-client-example.conf`.

### Client

```bash
wg genkey | tee client.key | wg pubkey      # put the public key in wireguard_peers
```

```ini
# /etc/wireguard/wg0.conf on the client (first key in wireguard_peers -> 10.8.0.2)
[Interface]
PrivateKey = <contents of client.key>
Address = 10.8.0.2/32

[Peer]
PublicKey = <server public key from the login banner>
Endpoint = <workspace FQDN>:51820
AllowedIPs = 10.8.0.1/32
PersistentKeepalive = 25
```

Then `wg-quick up wg0`. To add a peer later, add its key to `wireguard_peers` and rerun the component, or ad hoc on the workspace: `sudo wg set wg0 peer <PUBKEY> allowed-ips 10.8.0.9/32` (not persisted). Without the `wireguard_private_key` secret a rebuild generates a new server key, so update `[Peer] PublicKey` on the clients afterwards.

---

## NVIDIA Isaac Sim / Lab / Arena

A headless GPU workstation with Isaac Sim, Lab or Arena as a container under `isaac.service`. The component
installs the NVIDIA driver R580, Docker and the NVIDIA Container Toolkit, logs in to NGC and pulls the image.

**Catalog item order:** `… → CUDA component → wireguard → nvidia-isaac-sim-lab-arena`.

| `isaac_option` | Contains |
|---|---|
| `lab` (default) | Isaac Sim (minimal) + Lab, pulled from NGC. Headless training, no full editor |
| `sim` | the full Isaac Sim editor, pulled from NGC |
| `full-isaac` | editor + Lab + Arena, built on the workstation (about 15 minutes extra) |

### Parameters

| Parameter | Default | Description |
|---|---|---|
| `isaac_option` | `lab` | `lab`, `sim` or `full-isaac` |
| `isaac_sim_version` / `isaac_lab_version` | `latest` | `latest` = the newest version on NGC at provisioning, or a tag such as `6.1.0` |
| `image_sim` / `image_lab` / `image_full` | `""` | A full image reference to pin exactly, e.g. `nvcr.io/nvidia/isaac-sim@sha256:<digest>` |
| `isaac_data_root` | `auto` | The storage volume: `auto` (the only volume under `/data`), its name or its mount path. Without a volume the data go to `/data/isaac-data` on the boot disk, with a warning |
| `isaac_autostart` | `false` | Start at boot. Otherwise `sudo systemctl start isaac` |
| `manage_nvidia_driver` | `true` | Install the R580 driver. `false` = keep the driver of the CUDA component |
| `isaac_keep_workspace_on_failure` | `true` | On a failure, keep the workspace and write the reason to the log and `/etc/isaac/INSTALL-FAILED` |

**Secret:** the NGC API key as `ngc_api_key`, a collaboration secret.

The other parameters (ports, driver pin, scratch disk) are explained at the top of `install-isaac.yml`. The
playbook prints the tag and digest it pulled, and stores them in `/etc/isaac/image-digest`.

**First boot:** if `nvidia-smi` says "Driver/library version mismatch", reboot once (`sudo systemctl reboot -i`).

### Without a storage volume

To move the data to a volume later, pause the workspace, attach the volume and resume. SURF mounts it at
`/data/<volume>`. Then:

```bash
sudo systemctl stop isaac ursim planserver
sudo cp -a /data/isaac-data/. /data/<volume>/
sudo mv /data/isaac-data /data/isaac-data.boot
sudo ln -s /data/<volume> /data/isaac-data
```

Delete `/data/isaac-data.boot` once everything works.

### Storage and streaming

Training output and user data go to the volume. Caches go to the scratch disk (`/mnt/scratch`), which is
wiped on a reboot.

The GUI is streamed over WebRTC to NVIDIA's [Isaac Sim WebRTC Streaming Client](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/download.html#isaac-sim-latest-release).
With the `wireguard` component the stream is on the tunnel IP: point the client at `10.8.0.1`. Without
WireGuard, open `49100/TCP` and `47998/UDP` to your own IP and set `isaacsim_host` to the workspace FQDN.

---

## Universal Robots URSim (optional)

The Universal Robots simulator: the real controller and PolyScope in a container. Robot code talks to it like
to the real arm, so the robot software can be tested without the arm.

**Catalog item order:** `wireguard → (nvidia-isaac-sim-lab-arena →) universal-robots-ursim`.

### Parameters

| Parameter | Default | Description |
|---|---|---|
| `ursim_version` | `5.21` | URSim image tag. Use the PolyScope version of the real robot |
| `ursim_robot_model` | `UR5E` | Robot model |
| `ursim_data_root` | `auto` | Volume, same rules as `isaac_data_root`. Data go to `<volume>/ursim` |
| `ursim_bind_address` | `10.8.0.1` | Address the ports listen on (the WireGuard tunnel IP) |
| `ursim_autostart` | `false` | Start at boot. Otherwise `sudo systemctl start ursim` |
| `ursim_start_joints` | home of the planner | Joint angles (rad) the arm moves to after every start. `""` = stay in the boot pose |

The other parameters are explained at the top of `install-ursim.yml`.

After every start the component confirms the safety configuration, switches PolyScope to Remote Control and
moves the arm to `ursim_start_joints`. URSim uses UR's default safety limits, not those of the real cell.

### Access

| From | Robot address | Ports |
|---|---|---|
| the workstation | `172.30.56.101` | all |
| a WireGuard client | `10.8.0.1` | 6080 (PolyScope in the browser), 5900 (VNC), 29999, 30001–30004 |

PolyScope in the browser: `http://10.8.0.1:6080/vnc.html?autoconnect=1&resize=scale`. Smoke test:
`/opt/ursim/venv/bin/python /opt/ursim/test_rtde.py`. Logs: `docker logs -f ursim`.

---

## Paradaim plan server (optional)

The plan server of the `planner` repository as a systemd service. A laptop next to the robot sends a world, a start and a goal, and gets a joint trajectory back. The laptop checks and executes it. The server never moves the robot.

**Catalog item order:** `(CUDA component →) wireguard → (universal-robots-ursim →) paradaim-planserver`.

| `planserver_mode` | Planners |
|---|---|
| `auto` (default) | `gpu` when the workspace has an NVIDIA GPU, otherwise `cpu` |
| `cpu` | `stored` (expert trajectories) and, with a checkpoint, `model` |
| `gpu` | also `curobo` and `model_curobo`. Needs SURF's CUDA component before this one |

### Parameters

| Parameter | Default | Description |
|---|---|---|
| `planserver_mode` | `auto` | `auto`, `cpu` or `gpu` |
| `planner_repo` / `planner_ref` | `https://github.com/MarkHeeling/planner.git` / `master` | Repository and branch, tag or commit to serve |
| `planner_git_token` | `""` | For a private repository: a read-only GitHub token as a **collaboration secret** |
| `planserver_data_root` | `auto` | Volume name or mount path, same rules as `isaac_data_root` |
| `planserver_blocks` | `""` | Block directories of the dataset, relative to the volume, e.g. `v6/block_00`. Empty = the test fixture of the repository |
| `planserver_checkpoint` | `""` | Model checkpoint, relative to the volume. Empty = no `model` |
| `planserver_bind_address` | `10.8.0.1` | Address the server listens on (the WireGuard tunnel IP) |
| `planserver_port` | `8780` | HTTP port |
| `planserver_autostart` | `true` | Start at boot |

The other parameters (cuRobo version, paths, GPU choice) are explained at the top of
`paradaim-planserver/install-planserver.yml`.

In gpu mode the component builds cuRobo in `/opt/planserver/curobo`. On the first boot of a GPU flavour the driver is often not loaded yet. Then the service starts only after one reboot (`sudo systemctl reboot -i`).

### Access

The server has **no login and no TLS**. Never bind it to a public address.

| From | How |
|---|---|
| the workspace | `planserver health`, `planserver worlds`, `planserver plan --world <id> --goal <n>` |
| a WireGuard client | `http://10.8.0.1:8780/health`, or `uv run python scripts/planserver.py health --url http://10.8.0.1:8780` in `planner` |

Logs: `journalctl -u planserver -f`. To serve a newer planner, rerun the component.

---

## Browser extension: workspace status

[`browser-extension/surf-workspace`](browser-extension/surf-workspace/README.md) is an extension for Helium (or any Chromium browser) that shows whether your workspace runs and whether its GPUs are available, and starts and stops it. It notifies you when the GPUs come free or a start fails, instead of waiting for the portal's timeout.

## Code comments

Every playbook and script starts with a comment on what it does. Tasks have a `name` that says what they
do, and a function has a line of explanation where its name does not say enough.

## References

| What | Where | Source | License | Date |
|---|---|---|---|---|
| Isaac Sim and Isaac Lab images | `nvidia-isaac-sim-lab-arena/` | NVIDIA NGC, <https://catalog.ngc.nvidia.com> | NVIDIA | 19-06-2026 |
| Isaac Lab Arena (Dockerfile) | `nvidia-isaac-sim-lab-arena/install-isaac.yml` | <https://github.com/isaac-sim/IsaacLab-Arena> | Apache 2.0 | 22-09-2026 |
| URSim image | `universal-robots-ursim/` | <https://hub.docker.com/r/universalrobots/ursim_e-series> | Universal Robots | 02-11-2026 |
| External Control URCap | `universal-robots-ursim/install-ursim.yml` | <https://github.com/UniversalRobots/Universal_Robots_ExternalControl_URCap> | Apache 2.0 | 02-11-2026 |
| Source Sans Pro | `browser-extension/surf-workspace/fonts/` | <https://github.com/adobe-fonts/source-sans> | SIL OFL 1.1 | 07-10-2026 |
