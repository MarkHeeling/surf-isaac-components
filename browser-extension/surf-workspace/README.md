# SURF Workspace: browser extension

An extension for any Chromium browser (made for [Helium](https://github.com/imputnet/helium)) that shows your
SURF Research Cloud workspace and starts and stops it.

- **Badge:** `aan` (running), `…` (starting or stopping), `vrij` (stopped, GPUs free), `vol` (stopped, GPUs
  taken), `!` (error).
- **Popup:** per workspace the status, flavour, IP and last action, with the buttons **Starten**,
  **Stoppen**, **Melding als vrij** (when the GPUs are taken) and **Vernieuwen**.
- **Notifications** only when something needs you: the GPUs came free, a start failed, or a start takes
  longer than 4 minutes.

The extension only checks SURF when the popup opens or while a workspace starts or stops.

## Install

1. Download **[surf-workspace.zip](https://github.com/MarkHeeling/surf-isaac-components/releases/latest/download/surf-workspace.zip)**
   and unzip it in a folder where it can stay.
2. Open the extensions page, switch on **Developer mode**, click **Load unpacked** and pick that folder.
3. Paste your SURF API token on the settings page and click **Opslaan**.

To update: download the zip again, replace the folder's contents and click reload on the extension's card.
A push to `main` under `browser-extension/surf-workspace/` builds a new zip. Bump `version` in
`manifest.json` for a new release.

## API token

In the portal: Profile → **API tokens** → *Add API token*. The token stays in the browser and only goes to
`gw.live.surfresearchcloud.nl`.

## Settings

| Setting | Meaning |
|---|---|
| API-token | see above |
| Naamfilter | only show workspaces whose name contains this text |
| Hoofdserver | the workspace the badge follows. Empty = the first |
| Waarschuwing als starten langer duurt dan (min) | default `4`, `0` turns it off |
| Catalog item / CO / Producten | where the GPU availability is read. Default: the Isaac catalog item |

## Develop

```bash
cd browser-extension/surf-workspace
npm test
```

`surf.js` has the API calls and rules, `worker.js` the checks, start and stop, `background.js` connects them
to the browser. `panel.*` is the popup and `options.*` the settings page. The API is described in SURF's
[first steps](https://servicedesk.surf.nl/wiki/spaces/WIKI/pages/174981256/Research+Cloud+API+-+First+Steps).
