# surf-isaac-components

SURF Research Cloud **components** (Ansible playbooks) for Isaac Sim / Lab / Arena, and for the services around a robot cell: a WireGuard tunnel, the Universal Robots simulator and the Paradaim plan server.

## Requirements and versions

| Part | Version |
|---|---|
| Platform | SURF Research Cloud workspace on Ubuntu, components run by SURF's Ansible runner |
| NVIDIA driver | branch R580 with open kernel modules (CUDA 13) |
| Isaac Sim / Lab / Arena | `isaac-sim:6.1.0`, `isaac-lab:3.0.0-rc1`, Arena at commit `8737b4c` (or `latest` at provisioning, see *Pinning images*) |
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

### Options

| Option | Contains | Image | How |
|---|---|---|---|
| `full-isaac` | Full Isaac Sim editor + Lab + Arena | source build (Arena Dockerfile) | **built on the workstation at provisioning** (build-on-deploy, ~15 min), or set `image_full` to pull a pre-built image (see `image_full` / `arena_ref` under [Parameters](#parameters)) |
| `lab` | Isaac Sim (minimal) + Lab | `isaac-lab` (NGC) | pre-built → pull (digest-pinned). Headless training + lean livestream, **no full editor** |
| `sim` | Full Isaac Sim editor | `isaac-sim` (NGC) | pre-built → pull (digest-pinned) |
| `arena` | — | — | deferred until NVIDIA ships a pre-built Arena image (Arena is already in `full-isaac`) |

**Which option?** `full-isaac` for interactive work: editor, training and Arena on one workstation and one volume. `lab` for lightweight headless training jobs. `sim` for just the Isaac Sim editor. `arena` is a reserved placeholder.

### Parameters

| Parameter | Default | Description |
|---|---|---|
| `isaac_option` | `lab` | Which variant to deploy: `full-isaac` / `lab` / `sim` / `arena` (`full_isaac` and capitals are accepted too) |
| `isaac_sim_version` / `isaac_lab_version` | `latest` / `latest` | Which version to pull. `latest` = the newest version tag of `nvcr.io/nvidia/isaac-sim` / `isaac-lab` on NGC at provisioning (the playbook lists the registry tags and takes the highest version). Or a tag, e.g. `6.1.0` or `3.0.0-rc1`, to stay on that version |
| `isaac_sim_prerelease` / `isaac_lab_prerelease` | `false` / `true` | Whether `latest` may pick a pre-release (`-rc`, `-beta`, `-dev`). On for Isaac Lab while 3.0 is a release candidate, because the newest Lab *release* is still the 2.x line on Isaac Sim 5. Turn it off once Lab 3.0 is GA |
| `image_sim` / `image_lab` | `""` | Optional full image reference, wins over the version (`""` and `latest` both mean: use the version): e.g. `nvcr.io/nvidia/isaac-sim@sha256:<digest>` to pin exactly. The tag and digest actually pulled are printed by the playbook and stored in `/etc/isaac/image-digest` (see [Pinning images](#pinning-images)). **Leave it empty to get the newest version**: a catalog item that still sets it stays on that image |
| `image_full` | `""` | Empty (default) = build full-isaac from source at provisioning. Set to a registry digest to pull a pre-built image instead |
| `arena_ref` | `8737b4ce…` | full-isaac build-on-deploy: Arena git commit/tag/branch to build. Default = `release/0.3.0` tip (2026-09-15, Arena 0.3 Alpha, builds on `isaac-sim:6.0.1` + Isaac Lab 3.0). Change it to roll forward |
| `isaac_data_root` | `auto` | The **persistent data volume** (survives a rebuild). `auto` = the only volume SURF mounted under `/data` (SURF mounts a volume at `/data/<volume-name>`). Or give its **name** (`isaac-data`) or mount path (`/data/isaac-data`); a name gets `/data/` in front. A name that is not mounted falls back to the only mounted volume, so a catalog item that says `isaac-data` also works with a volume named `isaac-data-ross`. Without any volume the data go to `/data/isaac-data` on the boot disk, with a warning: Isaac works, but the data are lost with the workspace. With several volumes, name the one to use. The playbook prints which directory it took and stops (with the list of mounted volumes) when a given name does not fit |
| `scratch_root` | `/mnt/scratch` | Mount point of the **ephemeral scratch disk** (fast local NVMe, auto-added on GPU flavours, **wiped on reboot**). Holds the regenerable Omniverse/Kit caches. The unit recreates the dirs at each start |
| `isaacsim_host` | `127.0.0.1` | Address the streaming client connects to. `127.0.0.1` only works locally. For remote streaming set it to a reachable address. The easiest way is SURF's **Resource** source type with value `workspace_fqdn` (auto-fills the workspace DNS name). With a WireGuard tunnel on the workspace (the `wireguard` component) it is ignored: the stream is advertised on the tunnel IP |
| `isaac_autostart` | `false` | Start the container at boot. `false` = installed but stopped, so the GPU stays free for training. Start it when needed with `sudo systemctl start isaac` (stop: `sudo systemctl stop isaac`). `true` = enabled and started |
| `isaac_signal_port` | `49100` | WebRTC **signaling** (TCP), sets up the connection between client and workstation |
| `isaac_stream_port` | `47998` | WebRTC **media** (UDP), carries the video stream |
| `manage_nvidia_driver` | `true` | Installs and pins the NVIDIA driver to the version recommended by NVIDIA. `false` = leave the CUDA component's driver as-is |
| `nvidia_driver_branch` | `580` | Driver branch to install. **R580** runs the A10 (Ampere) and the RTX PRO 6000 (Blackwell) with Isaac Sim 6.x and CUDA 13 |
| `nvidia_kernel_modules` | `open` | `open` installs `nvidia-open-<branch>` (NVIDIA's open kernel modules): **required for Blackwell** (RTX PRO 6000) and supported on the A10. `proprietary` = the old `cuda-drivers-<branch>` (A10 only). A driver with the other flavour is purged and replaced |
| `nvidia_driver_pin_glob` | `580.*` | Keeps the driver on this branch (any 580.x) and blocks a jump to a newer branch (590+) |
| `nvidia_driver_apt_version` | `""` | Optionally pin an **exact** driver version (e.g. NVIDIA's tested `580.95.05`). Empty = latest 580.x |
| `isaac_stream_over_wireguard` | `true` | When the `wireguard` component ran before this one, advertise the stream on the tunnel IP (no public WebRTC ports). `false` = always use `isaacsim_host`. Without a tunnel the value does not matter. See [Option B](#streaming-and-network-access) |
| `isaac_keep_workspace_on_failure` | `true` | On a failure, print the failed task and a few diagnostics in the SURF log and in `/etc/isaac/INSTALL-FAILED`, and keep the workspace (SURF hides the output of a component with a secret and deletes the workspace on failure). `false` = fail as before |

**Secret:** the NGC API key is provided as the var `ngc_api_key` from a **SURF collaboration secret (Vault)**.

### Pinning images
By default the playbook pulls the newest version on NGC, so two workstations made a month apart can run different versions. To stay on a version, set `isaac_sim_version` / `isaac_lab_version` to its tag. To freeze a deploy exactly, take the digest the playbook reports (also in `/etc/isaac/image-digest` on the workstation) and set the parameter to `nvcr.io/nvidia/isaac-sim@sha256:<digest>`. To resolve a digest without a workstation, from any machine logged in to NGC:

```bash
docker buildx imagetools inspect nvcr.io/nvidia/isaac-sim:6.1.0 | grep Digest
docker buildx imagetools inspect nvcr.io/nvidia/isaac-lab:3.0.0-rc1 | grep Digest
```

### GPUs
Runs on SURF's `A10` and `RTX 6000` (RTX PRO 6000 Blackwell) flavours with the R580 driver and open kernel modules. With several GPUs the container sees all of them (`--gpus all`). Pick the training GPU per run with `--device cuda:N`.

**Catalog item order:** `… → CUDA component → this component`

**First boot:** SURF's CUDA component installs a newer driver, which this component replaces by R580. The playbook then tries to load R580 right away. If a kernel module stays busy, the old one keeps running and `nvidia-smi` reports a "Driver/library version mismatch" (also in the failure report). That is expected and does not break the install: run `sudo systemctl reboot -i` once.

### Without a storage volume
The components also install without a volume: the data then go to `/data/isaac-data` on the boot disk, and the log shows a warning. To move them to a volume later, pause the workspace, attach the volume and resume. SURF mounts it at `/data/<volume>`. Then:

```bash
sudo systemctl stop isaac ursim planserver
sudo cp -a /data/isaac-data/. /data/<volume>/
sudo mv /data/isaac-data /data/isaac-data.boot
sudo ln -s /data/<volume> /data/isaac-data
```

The services keep their paths through the link. Delete `/data/isaac-data.boot` once everything works.

### Storage layout (lab)
Following the [Isaac Lab Docker volumes](https://isaac-sim.github.io/IsaacLab/main/source/deployment/docker.html#understanding-the-mounted-volumes), storage is split by what is worth keeping. The container runs as a non-root uid (`isaac_uid`) that owns these dirs, because the image runs as root but SURF's external volume squashes root.

| Where | Container path | Why |
|---|---|---|
| `isaac_data_root` (**persistent**) | `/workspace/isaaclab/logs` | training output / checkpoints |
| `isaac_data_root` (**persistent**) | `/workspace/isaaclab/data_storage` | user data to preserve between runs |
| `scratch_root` (ephemeral) | `/isaac-sim/kit/cache` | Kit shader/extension cache |
| `scratch_root` (ephemeral) | `/root/.cache` | OV + pip + GLCache |
| `scratch_root` (ephemeral) | `/root/.nv` | CUDA ComputeCache |
| `scratch_root` (ephemeral) | `/root/.local/share/ov` | Omniverse asset/Nucleus cache (until the asset-cache component lands) |
| `scratch_root` (ephemeral) | `/root/.nvidia-omniverse` | Omniverse logs + config |

Caches on scratch cost only a slower first run after a reboot, not data loss (SURF: caches → scratch, persistent data → external volume).

### Streaming and network access
The GUI is streamed over WebRTC (`49100/TCP` signaling, `47998/UDP` media) to NVIDIA's [Isaac Sim WebRTC Streaming Client](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/download.html#isaac-sim-latest-release). Two ways to reach it:

**Option A: public ports (simplest, for testing).** Leave the `wireguard` component out of the catalog item (or set `isaac_stream_over_wireguard=false`), open `49100/TCP` and `47998/UDP` to your client IP (`/32`) in the catalog item's access rules. Set `isaacsim_host` via the **Resource** source type with value `workspace_fqdn`, so the stream advertises the workspace's public DNS name.

**Option B: WireGuard (no public WebRTC ports, recommended).** Put the [`wireguard`](#wireguard) component before this one and open only the WireGuard port (`51820/UDP`) in the access rules. This component finds the tunnel and advertises its IP (default `10.8.0.1`) instead of `isaacsim_host`, so leave `isaacsim_host` at its default. Bring the tunnel up on your client and point the Isaac Sim WebRTC client at `10.8.0.1`.

---

## Universal Robots URSim (optional)

URSim is the official Universal Robots simulator: the real controller and PolyScope in a container. Robot code talks to it exactly like to the real arm (dashboard 29999, RTDE 30004, ROS driver), so a planner or controller can be tested before it moves the real robot.

**Catalog item order:** `wireguard → (nvidia-isaac-sim-lab-arena →) universal-robots-ursim`. The tunnel comes from the `wireguard` component. Docker comes from the Isaac component, or this component installs it when it is missing.

### Parameters

| Parameter | Default | Description |
|---|---|---|
| `ursim_version` | `5.21` | URSim image tag. **Match the PolyScope version of the real robot** (tablet: menu → About) |
| `ursim_robot_model` | `UR5E` | Robot model (`UR3E`, `UR5E`, `UR7E`, `UR10E`, `UR12E`, `UR16E`, `UR15`, `UR20`, `UR30`) |
| `ursim_data_root` | `auto` | Volume name or mount path, same rules as `isaac_data_root`. Data go to `<volume>/ursim` |
| `ursim_bind_address` | `10.8.0.1` | Host address the ports listen on. Default = WireGuard tunnel IP, so nothing is public. Use `127.0.0.1` without WireGuard (SSH tunnel) |
| `ursim_subnet` / `ursim_ip` | `172.30.56.0/24` / `.101` | Private Docker network. Not `192.168.56.0/24` from the ROS-driver docs: that overlaps SURF's `192.168.0.0/16` |
| `ursim_autostart` | `false` | `false` = installed but **not started at boot** (the workstation is mainly for training). Start it with `sudo systemctl start ursim`. `true` = starts at every boot |
| `ursim_auto_remote` | `true` | After every start, confirm a pending safety configuration and switch PolyScope to **Remote Control** |
| `ursim_start_joints` | `1.5708,-1.5708,2.1817,-2.1817,-1.5708,0` | Joint angles (rad) the simulated arm is moved to after every start, once Remote Control is on. Default = home of the Paradaim planner (90, -90, 125, -125, -90, 0 degrees). `""` = stay in the boot pose. Needs `ursim_auto_remote` |
| `externalcontrol_urcap_version` | `1.0.6` | External Control URCap for the ROS driver |

### Access

| From | Robot address | Ports |
|---|---|---|
| the workstation | `172.30.56.101` (`ursim_ip`) | all |
| a WireGuard client | `10.8.0.1` (`ursim_bind_address`) | 6080 (PolyScope in the browser), 5900 (VNC), 29999, 30001–30004 |

PolyScope in the browser: `http://10.8.0.1:6080/vnc.html?autoconnect=1&resize=scale`. For the ROS driver / External Control URCap the reverse IP is the host side of the Docker network, `172.30.56.1`, port 50002. A program that runs on a WireGuard client (the UR Client Library on a laptop) gives its own tunnel IP as reverse IP (`10.8.0.2`): the controller then connects back through the tunnel to ports 50001–50004 on the client, which the client's firewall has to allow on the WireGuard interface. This path relies on Docker's default NAT from the URSim network to the tunnel and has not been tested over a real tunnel yet.

Start on demand: `sudo systemctl start ursim` (about a minute until PolyScope is up and switched to Remote), stop with `sudo systemctl stop ursim`. Smoke test (power on, brakes released, two `moveJ`s): `/opt/ursim/venv/bin/python /opt/ursim/test_rtde.py`. Logs: `docker logs -f ursim`.

### Start script

After every start `ursim-ready.sh` confirms the safety configuration, switches PolyScope to Remote Control (PolyScope always boots in Local) and moves the arm to `ursim_start_joints`, because the boot pose lies inside the Paradaim cell model and the planner would refuse every move. URSim uses UR's default safety limits, not those of the real cell.

### Storage

| Where | Container path | Why |
|---|---|---|
| `<volume>/ursim/programs` | `/ursim/programs` | programs + installation (incl. the confirmed safety configuration) |
| `<volume>/ursim/polyscope` | `/ursim/.polyscope` | PolyScope settings (Remote Control enabled, welcome screen off) |
| `<volume>/ursim/urcaps` | `/urcaps` | External Control URCap, installed at start |
| `/opt/ursim` (boot disk) | — | compose file, helper scripts, venv with ur_rtde + vncdotool, recreated by the component |

---

## Paradaim plan server (optional)

The plan server of the Paradaim planner (`scripts/planserver.py` in the `planner` repository) as a systemd service. A laptop next to the robot sends a world, a start configuration and a goal over HTTP and gets a joint trajectory back. The laptop validates it (start, limits, collision, world hash) and executes it. The server never moves anything itself, and it answers one plan at a time.

**Catalog item order:** `(CUDA component →) wireguard → (universal-robots-ursim →) paradaim-planserver`.

| `planserver_mode` | Planners | Needs |
|---|---|---|
| `auto` (default) | `gpu` when the workspace has an NVIDIA GPU (seen on the PCI bus, also before the driver is loaded), otherwise `cpu`. One catalog item then serves CPU and GPU flavours | |
| `cpu` | `stored` (the expert trajectories of the dataset) and, with a checkpoint, `model` | no GPU |
| `gpu` | adds `curobo` and `model_curobo` (the model's samples as seeds for cuRobo) | an NVIDIA GPU with a driver for CUDA 13 (580 or newer, from SURF's CUDA component before this one), and a `planner_ref` with the cuRobo backend of the plan server |

With `auto` on a GPU flavour and a `planner_ref` without the cuRobo backend (no `--curobo-python` yet), the server comes up in the cpu mode and the playbook output says so. An explicit `gpu` stops instead.

A laptop that runs the model itself still uses the server for the worlds, the stored trajectories and, later, cuRobo: for `model_curobo` it sends its own samples as seeds in the request.

### Parameters

| Parameter | Default | Description |
|---|---|---|
| `planserver_mode` | `auto` | `auto`, `cpu` or `gpu` (see above). Set it per workspace with an interactive parameter, or leave `auto` |
| `planner_repo` / `planner_ref` | `https://github.com/MarkHeeling/planner.git` / `master` | Repository and branch, tag or commit to serve |
| `planner_git_token` | `""` | For a private repository: a read-only GitHub token as a **collaboration secret**. Used for the clone only and not left in `.git/config` |
| `planner_checkout` | `""` | Serve from a checkout that is already on the workspace (e.g. the one used for training) instead of cloning. The component never runs git in it |
| `planserver_dir` | `/opt/planserver` | Clone, Python environment and uv (boot disk, about 6 GB: the planner's lockfile installs PyTorch with its CUDA libraries, also in `cpu` mode) |
| `planserver_data_root` | `auto` | Volume name or mount path, same rules as `isaac_data_root`. The paths below are relative to it |
| `planserver_blocks` | `""` | Block directories of the dataset (`problems/`, `pointclouds/`, `trajectories_s*.zarr`), comma/space separated, e.g. `v5/block_00`. Empty = the eight environments of the test fixture in the repository |
| `planserver_checkpoint` | `""` | Model checkpoint, e.g. `planner/outputs/<run>/checkpoint.pt`. Empty = no `model`, only `stored` |
| `planserver_esdf_cache` | `/var/cache/planserver/esdf` | Distance fields the model computes once per environment |
| `planserver_bind_address` | `10.8.0.1` | Address the server listens on. Default = WireGuard tunnel IP. Use `127.0.0.1` without WireGuard (SSH tunnel). The playbook stops when the address is not on the workspace |
| `planserver_port` | `8780` | HTTP port. Not `8770`/`8771`: the planner's dataset server (`scripts/dataset_foxglove.py`) listens there on the Isaac workstation |
| `planserver_autostart` | `true` | Start at boot (the `cpu` mode is light). `false` = installed but stopped: `sudo systemctl start planserver` |
| `planserver_user` | `planserver` | System user the service runs as. It needs read access to the block directories and the checkpoint |
| `planserver_extra_args` | `""` | Extra arguments for `planserver.py serve`, as one string (both modes) |

**gpu mode (cuRobo)**

| Parameter | Default | Description |
|---|---|---|
| `planserver_curobo_python` | `""` | Python of an existing cuRobo environment to use instead of building one, e.g. `/data/isaac-data/curobo/venv/bin/python`. The service user must be able to run it, with every directory above it and the Python it links to. A uv venv under `/home` usually fails that (`/home/*` is `0750`). The playbook checks it as the service user. Empty = build one |
| `planserver_curobo_python_flag` | `--curobo-python` | The option of `planserver.py serve` that takes that Python (the cuRobo backend of the planner). The playbook stops when the planner checkout does not have it |
| `planserver_curobo_dir` | `/opt/planserver/curobo` | Where the built environment goes: cuRobo source in `src/`, environment in `venv/` (boot disk, several GB: torch with its CUDA libraries) |
| `curobo_repo` / `curobo_ref` | NVlabs/curobo / `78fd485f…` (full SHA) | cuRobo to build. `78fd485f` (2026-09-10) is `0.8.0.post1.dev43`, 43 commits after v0.8.0, the version in the provenance of the v5 expert data. The playbook prints the version it got. A full clone, because cuRobo takes its version from the git history |
| `curobo_python_version` | `3.11` | Python of the environment (uv downloads it) |
| `curobo_torch` / `curobo_torch_index` | `torch>=2.13` / `https://download.pytorch.org/whl/cu130` | PyTorch and the index it comes from |
| `curobo_cuda_extra` | `cu13` | cuRobo's extra: `cu13` (driver 580+) or `cu12` (then also a cu12x torch index) |
| `planserver_cuda_visible_devices` | `""` | GPU(s) the server sees, e.g. `0`. Empty = all |
| `planserver_warmup_timeout` | `600` | Seconds the warm-up plan after a start may take |

The cuRobo environment follows the planner's own recipe (`docs/bijlagen/reproduceren.qmd`): its own Python environment, never mixed with the planner's. Torch comes from the PyTorch index, cuRobo editable with `--no-build-isolation`, plus numpy, scipy, zarr and pyyaml for `planner.data.curobo`. cuRobo compiles its kernels at run time, so no CUDA toolkit (`nvcc`) is needed. The environment is rebuilt only when `curobo_ref` (the commit it resolves to), the Python, the torch spec, the index or the extra changes. The unit puts the planner's `src` first on `PYTHONPATH` (like `scripts/gpu.sh`), so the worker runs the code of the checkout that is served, also with a reused environment that has `planner` installed from somewhere else.

After every start, `planserver.service` asks cuRobo for one plan in the first world (`/opt/planserver/warmup.py`, best effort, and `systemctl start` waits for it), so the first request of a laptop does not pay for the kernel compilation. The playbook's health check then also requires `curobo` among the planners.

**First boot of a GPU flavour:** when the driver of the CUDA component is not loaded yet (`nvidia-smi` fails), the playbook builds everything and enables the service, but does not start it. Reboot once (`sudo systemctl reboot -i`). The service starts at boot. Rerun the component (or `sudo systemctl restart planserver`) afterwards to see the health check.

### Access

The server has **no login and no TLS**: it is meant for the tunnel only. Never bind it to a public address.

| From | URL |
|---|---|
| the workspace | `planserver health`, `planserver worlds`, `planserver plan --world <id> --goal <n>` (a wrapper around `scripts/planserver.py` with the right URL) |
| a WireGuard client | `http://10.8.0.1:8780`: `GET /health`, `/worlds`, `/worlds/<id>`, `POST /plan`, `GET /worlds/<id>/ik_request`, `/worlds/<id>/pointcloud` and `/model/checkpoint` to run the model on the client |

On the laptop, in the planner repository: `uv run python scripts/planserver.py health --url http://10.8.0.1:8780`, and `scripts/ursim_foxglove.py --planserver http://10.8.0.1:8780` for the Foxglove controls. Logs: `journalctl -u planserver -f` (one line per request with its duration and outcome).

To serve a newer planner, rerun the component: it updates the clone to `planner_ref`, syncs the Python environment with the lockfile and restarts the service. On a GPU workspace: `planserver plan --planner curobo --world <id> --goal <n> --start home` asks cuRobo from the workspace itself.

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
