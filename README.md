# pal-releases

Release channel for ActionAI field devices.

Everything published here is **encrypted** and its manifests are **signed**:
devices download from this public repository without credentials, verify the
manifest signature against keys installed at provisioning time, and decrypt
bundles with a key only they hold. The application source is not here.

Releases:

* `<product>-v<version>`: an encrypted bundle (`*.bundle.age`). Immutable.
* `<product>-<channel>` (e.g. `pal_cam-stable`): the channel's current
  `manifest.json` and `manifest.json.sig`, replaced on each release and
  re-signed weekly to keep them from expiring.

Nothing here is meant to be used by hand.
