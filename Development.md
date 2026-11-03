# Development

## Libraries
- `geolib`: for distance and bearing calculations.

## Linking the plugin into a local server

```text
npm install
npm link
cd ~/.signalk
npm link signalk-racer
```

This replaces `~/.signalk/node_modules/signalk-racer` with a symlink to your checkout, so
edits take effect on the next server restart with no reinstall. Verify the link with:

```text
readlink -f ~/.signalk/node_modules/signalk-racer
```

> ⚠️ **The link is fragile.** `~/.signalk/package.json` still lists `signalk-racer` as a
> normal dependency, so running `npm install` (or installing/updating *any* plugin from the
> server's Appstore) will overwrite the symlink with the published release from npm, silently
> reverting you to the registry version. Re-run `npm link signalk-racer` in `~/.signalk`
> whenever that happens.

## Checking which build is actually running

The plugin stamps its version in three places, so a stale link is easy to spot:

- the **Plugin Config** page in the admin UI, as the plugin status `signalk-racer <version> started`
- the bottom of the **racer webapp**
- the server log, via `app.debug`, including the directory it was loaded from

During development the version carries a `-dev.N` suffix (e.g. `1.2.0-dev.0`), so it is
immediately distinguishable from a released version installed from npm.

A restart is required for any change to plugin code — the server does not hot-reload plugins.
Changes to files under `public/` are served statically, so those only need a browser reload
(with cache bypass: `Ctrl+Shift+R`).

## Running the server on this machine

The server is installed **globally** (`npm root -g` → `/usr/lib/node_modules`) and runs as a
system service, using `~/.signalk` as its config directory:

```text
sudo systemctl status signalk       # is it running?
sudo systemctl restart signalk      # pick up plugin changes
journalctl -u signalk -f            # follow the log
```

## Updating signalk-server

Because it is installed into a system directory, updating needs `sudo`, and the service must be
restarted afterwards:

```text
npm view signalk-server version                 # latest published
npm ls -g --depth=0 signalk-server              # currently installed
sudo npm install -g signalk-server              # update to latest
sudo systemctl restart signalk
```

To pin a specific version instead, use `sudo npm install -g signalk-server@2.31.1`.

Note that `~/.signalk/package.json` also lists `signalk-server` as a dependency; that entry is
only bookkeeping for the Appstore and is **not** what the service runs — the globally installed
copy in `/usr/lib/node_modules/signalk-server` is. Updating the global copy is what counts.

_Moved from the README by Claude Code on behalf of @gregw._
