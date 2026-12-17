# Changelog

Changes to the SURF components. Images are pinned by digest.

## 2026-12-17 — The gpu mode of the plan server is on main
- The branch `planserver-gpu-mode` is merged into `main`, with the volume choice of `main` (`planserver_data_root: auto`). The component *Paradaim plan server* can use the tag `main` again
- The bind address check reads `ansible_facts`, so it also works on Ansible versions that no longer inject facts as variables
- Tested with ansible-core 2.22 in a container without GPU: syntax check, the volume choice and the bind address check. Not run on a workspace

## 2026-12-17 — Components install without a storage volume
- `isaac_data_root`, `ursim_data_root` and `planserver_data_root` on `auto` with no volume under `/data`: the data go to `/data/isaac-data` on the boot disk, with a warning, instead of stopping. A given name that does not exist is also used on the boot disk when no volume is mounted
- With volumes mounted, a name that fits none of them still stops with the list
- The plan server without blocks serves the fixture from the repository, so it also works without a volume
- The warning in the log gives the commands to move the data to a volume attached later (also in the README under "Without a storage volume")

## 2026-12-17 — Storage volume with another name, driver without a reboot
- `isaac_data_root`, `ursim_data_root` and `planserver_data_root` default to `auto`: the only volume mounted under `/data`
- A name that is not mounted (e.g. `isaac-data` while the volume is `isaac-data-ross`) falls back to the only mounted volume; with several volumes the playbook stops and lists them
- `nvidia-isaac-sim-lab-arena`: after the switch to R580 the playbook swaps the kernel module, so `nvidia-smi` works without a reboot when no module is busy. Otherwise the "Driver/library version mismatch" stays until the reboot, as before
- Volume choice tested with ansible-core 2.16 and 2.22 in a container with a tmpfs as volume; the module swap is not run on a workspace

## 2026-12-11 — Isaac: a failure is reported instead of hidden
- `nvidia-isaac-sim-lab-arena`: new parameter `isaac_keep_workspace_on_failure` (default `true`)
- The result of a `no_log` task (NGC login) is never printed, and the NGC key is masked anywhere in the report
- Tested in a container (ansible-core 2.18, no GPU): a real failure at the driver step and a failing `no_log` task both give the report …

## 2026-11-17 — Plan server: gpu mode with cuRobo, and planserver_mode auto
- `paradaim-planserver`: `planserver_mode=gpu` builds a cuRobo environment in `/opt/planserver/curobo` (cuRobo `78fd485f`) or uses an existing one (`planserver_curobo_python`), and starts the server with it. A warm-up after every start asks cuRobo for one plan
- New default `planserver_mode=auto`: `gpu` when the workspace has an NVIDIA GPU, otherwise `cpu`
- A failure is kept on the workspace and shown at SSH login instead of failing the workspace
- and 2 smaller changes

## 2026-11-12 — Plan server moves to port 8780
- `planserver_port` defaults to `8780` (was `8770`)
- A workspace built before this change keeps `8770` until the component runs again
- Not run on a workspace

## 2026-11-12 — URSim: the arm moves to a start pose after every start
- `universal-robots-ursim`: new parameter `ursim_start_joints` (default: home of the Paradaim planner, …
- `test_rtde.py` starts from the pose the arm is in and returns to it, instead of to the boot pose
- Existing workspace: rerun the component, or restart URSim after the update (`sudo systemctl restart ursim`)
- and 1 smaller change

## 2026-11-12 — WireGuard is its own component; new component paradaim-planserver
- `wireguard/install-wireguard.yml`: is the WireGuard server that was part of `nvidia-isaac-sim-lab-arena`: same parameters …
- `nvidia-isaac-sim-lab-arena` no longer installs WireGuard: It looks for the tunnel (`wg0`) and advertises the stream on its IP
- Migration of an existing catalog item: add the `wireguard` component before the Isaac component, move the `wireguard_*` parameters (and …
- and 3 smaller changes

## 2026-11-02 — New optional component: universal-robots-ursim
- `universal-robots-ursim/install-ursim.yml` runs URSim (e-Series, default 5.21 / UR5e) as a container under `ursim.service`, ports only …
- Not started at boot by default (`ursim_autostart: false`): the workstation is mainly for training, so URSim runs on demand with `sudo …
- Data (programs, installation, PolyScope settings, URCap) on the volume in `<volume>/ursim`
- and 2 smaller changes

## 2026-11-02 — Isaac does not start at boot by default
- New parameter `isaac_autostart` (default `false`)

## 2026-11-02 — "latest" picked Isaac Sim 2022.2.1
- Bug: with `isaac_sim_version: latest` the playbook pulled `isaac-sim:2022.2.1`
- Year-numbered tags are now ignored and a fourth (hotfix) number counts: `latest` gives `6.2.0.1` for Isaac Sim and `3.0.0` for Isaac Lab …
- For `sim`, the playbook now checks after the pull that the image has `/isaac-sim/runheadless.sh` and stops with a clear message if it …
- and 1 smaller change

## 2026-10-29 — Stream on the tunnel IP
- With WireGuard on, the stream was still advertised on the catalog value of `isaacsim_host` (for example `127.0.0.1`) instead of the …
- Same fix for `isaac_option`: the normalised value (`full_isaac` → `full-isaac`) goes into `isaac_variant`

## 2026-10-29 — Volume by name
- `isaac_data_root` takes the name of the storage volume (default `isaac-data`) or its mount path
- The playbook stops when the data directory does not exist (volume not attached or a wrong name) and warns when it is not a mount point …

## 2026-10-29 — image_sim "latest", check on isaac_data_root
- `image_sim` / `image_lab` set to `latest` now mean the same as empty (use `isaac_*_version`), instead of trying to pull an image called …
- The chosen image now goes into its own facts instead of overwriting `image_sim` / `image_lab`
- The playbook stops with a clear message when `isaac_data_root` is not an absolute path or still holds a placeholder such as …

## 2026-10-29 — Newest Isaac version by default, WireGuard on by default
- Newest version from NGC: New `isaac_sim_version` / `isaac_lab_version` (default `latest`)
- `image_sim` / `image_lab` are now optional overrides (default empty) and win over the version, e.g. for a digest pin
- The pulled tag and digest still go to `/etc/isaac/image-digest`, so a deploy can be frozen afterwards
- and 2 smaller changes

## 2026-10-29 — RTX 6000 (Blackwell) flavour: open kernel modules
- Driver flavour: open kernel modules by default: New `nvidia_kernel_modules` (`open` | `proprietary`, default `open`)
- Purge on a flavour mismatch: The driver is now also purged and reinstalled when it is on R580 but has the other module flavour (`modinfo …
- Branch unchanged (R580): R580 supports the RTX PRO 6000 and CUDA 13
- and 2 smaller changes

## 2026-09-22 — Roll forward to Isaac Sim 6.1 / Isaac Lab 3.0 RC1 / Arena 0.3, optional WireGuard
- Images bumped to the newest releases: `sim` → `nvcr.io/nvidia/isaac-sim:6.1.0` (6.1.0 GA, 2026-09-10)
- Pin by tag for now, digest recorded at deploy: The NGC registry was not reachable from the environment that made this change, so the new …
- Optional WireGuard server (`wireguard_enabled`, default off): installs `wireguard`, creates the server key (or takes …
- and 4 smaller changes

## 2026-07-01 — full-isaac rolled forward to Arena release/0.2.1
- Bumped `arena_ref` from `baa1b119` (main, 2026-06-23) to the `release/0.2.1` tip (`0a1b8c23`), so build-on-deploy now builds the newest …
- No Sim bump: every 0.2.x branch — including `main` — still builds on `isaac-sim:6.0.0-dev2`
- Not re-validated end-to-end on a workstation after the bump — the 2026-06-23 validation was against `baa1b119`

## 2026-06-23 — full-isaac validated + build-on-deploy
- Validated the source-built full-isaac image (`isaaclab_arena:latest`, ~40 GB) end-to-end on a workstation: Isaac Lab training, the full …
- Switched full-isaac distribution to build-on-deploy: a tarball on personal storage isn't shareable and no free registry can host a …
- full-isaac unit corrected to the Arena run model: the image's custom entrypoint creates a user from `DOCKER_RUN_*` env (no …

## 2026-06-22 — Add `full-isaac` option (editor + training + Arena, one image)
- New `isaac_option=full-isaac`: a single source-built image with the full Isaac Sim editor + Isaac Lab + Isaac Lab Arena, so stage …
- Rationale: the minimal pre-built `lab` image is headless-training-only (no full editor)
- New `image_full` parameter (empty by default)
- and 2 smaller changes

## 2026-06-22 — Storage split + NVIDIA-aligned mounts
- Persistent vs scratch split (lab): Only the data worth keeping stays on the external volume (`isaac_data_root`): …
- Completed the mount set: against the NVIDIA Isaac Lab Docker volume table: added the Kit cache (`/isaac-sim/kit/cache`), the CUDA …
- New parameter `scratch_root` (default `/mnt/scratch`)
- and 4 smaller changes

## 2026-06-20 — SURF registration
- Registered the component in the SURF portal (Development) and built the catalog item
- Exposed parameters (`isaac_option`, image digests, data root, streaming host/ports, driver pin)
- Streaming over WireGuard (no public WebRTC ports)

## 2026-06-19 — Initial component
- Single Ansible component deploying Isaac Sim / Lab as a digest-pinned container: Docker CE + NVIDIA Container Toolkit, NGC login, image …
- Section 0 pins the NVIDIA driver to the R580 branch after the SURF CUDA component (`apt-mark hold` + apt preference blocking 590)
- `arena` reserved as a third option (no pre-built image yet)
