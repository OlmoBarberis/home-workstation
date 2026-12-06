# Niri and Dux desktop configuration

A snapshot of this laptop's Niri and Dux Modular Shell (formerly DankMaterialShell, still invoked as `dms`) configuration, with a manual Git-based sync workflow. The snapshot was taken with Niri 26.04 and DMS 2.1.2. Install compatible Niri, DMS, Quickshell and any applications used by the config on each Ubuntu laptop first; this checkout does not install or update system packages. See the [Dux installation guide](https://duxlabs.dev/docs/dankmaterialshell/installation/) and [service documentation](https://duxlabs.dev/docs/dms/managing/).

## What is shared

`config/niri/config.kdl`, the four DMS-generated Niri fragments it includes, DMS settings, clipboard settings, plugin settings and the plugin lockfile. DMS can rewrite its settings and generated fragments: capture changes after making them in the UI. Plugin source trees are not copied; the lockfile records their repositories and commits.

Display profiles and `monitors.json` stay on each machine. An existing `niri/dms/outputs.kdl` and its profiles are preserved; on a fresh machine the script creates an empty outputs file, then displays can be configured in DMS. Wallpapers, fonts, themes, applications, credentials, other DMS files and system/service configuration are not managed. Check for machine-specific settings, paths, personal information and secrets before publishing your repository. Existing DMS `config.d` overrides on a laptop can take precedence over the shared settings; review them if settings differ.

The captured Niri config starts `waybar` and `nm-applet`. Install them if you want the same startup behavior. DMS startup is configured separately on this laptop; follow the Dux service documentation on the other laptop and avoid starting it twice.

## Start using Git

This directory is a prepared working tree, but it needs a Git repository and a remote that both laptops can access. If it is not already a repository, run the following here in your own terminal:

```sh
git init
git add .
git diff --cached # review configuration and personal data before sharing
git commit -m "Add Niri and DMS configuration"
git remote add origin <your-private-repository-url>
git push -u origin HEAD
```

On the other laptop, clone that repository, then from the checkout:

```sh
./bin/desktop-sync check
./bin/desktop-sync apply
dms plugins restore
```

`apply` validates JSON and Niri configuration first, backs up existing managed files under `${XDG_STATE_HOME:-~/.local/state}/desktop-sync/`, then copies the shared files. It refuses to overwrite managed file symlinks. It does not remove other files or change display profiles. Review the other laptop's existing settings and backups before applying; its managed settings will be replaced. Restore plugins separately only after reviewing `config/dms/plugins.lock.json`, since this downloads and executes third-party plugin code. Restart DMS or log out and back in. Confirm the other laptop's DMS startup service and configure its displays locally.

## Ongoing workflow

After changing settings on either laptop, from its checkout:

```sh
./bin/desktop-sync capture
git diff                     # review changes and private data
git add config
git commit -m "Update desktop settings"
git push
```

On the other laptop, first capture and commit any local changes you want to keep, then:

```sh
git pull --ff-only
./bin/desktop-sync check
./bin/desktop-sync apply
dms plugins restore           # when the lockfile has changed
```

Restart DMS or log out and back in. If both laptops changed the same files, resolve Git conflicts before applying. Sync is deliberately manual: Git does not automatically capture UI changes or push them, and applying a checkout overwrites the managed local files. The script honors `XDG_CONFIG_HOME` and `XDG_STATE_HOME` when set.
