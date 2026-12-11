# prajna-plugins

Downloads for **Prajna** plugins: optional parts the Prajna Mac app does not ship inside itself. This repo holds only
the plugin catalog, licence notices and the packages (as release assets). Prajna's own source is not here.

## Plugins

| Plugin | Version | Targets | Licence | Upstream |
| --- | --- | --- | --- | --- |
| Code graphs (Graphify) | see [`plugins.json`](plugins.json) | aarch64-apple-darwin | Apache-2.0 | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) |

[`plugins.json`](plugins.json) lists every active plugin with, per target, the package file, its size, its SHA-256
and its tree hash (SHA-256 over `path<TAB>sha256` lines of every unpacked file, in path order), and its download URL.
The packages are the assets of this repo's [releases](https://github.com/AyyappaSwamy-Sam/prajna-plugins/releases),
tagged `plugin-<name>-<version>`.

## Install

Install plugins from the Prajna app, not by hand: **Integrations → Plugins → Download**. Nothing is downloaded until
you press it. The app installs a package only if its SHA-256 and tree hash match the values compiled into the signed
app, so a changed or swapped file here is refused; `plugins.json` mirrors those values for reference. Plugins run
offline in a sandbox.

To check a download yourself:

```bash
curl -fLO https://github.com/AyyappaSwamy-Sam/prajna-plugins/releases/download/plugin-<name>-<version>/<file>
shasum -a 256 <file>      # compare with plugins.json
```

## Credits and licences

- **Graphify** (Apache-2.0, https://github.com/Graphify-Labs/graphify), copyright Safi Shamsi and the Graphify
  contributors, runs unmodified inside the Code graphs plugin. Some of its code was contributed under the MIT License
  before it moved to Apache-2.0. Its [LICENSE](graphify/LICENSE), [LICENSE-MIT](graphify/LICENSE-MIT) and
  [NOTICE](graphify/NOTICE) are in [`graphify/`](graphify/).
- The package bundles **CPython 3.12** (PSF License) as built by
  [python-build-standalone](https://github.com/astral-sh/python-build-standalone), and the libraries it links in
  (OpenSSL, SQLite, libffi, xz, bzip2, zlib, mpdecimal, expat and others), plus Graphify's Python dependencies. Their
  licence texts: [`graphify/THIRD_PARTY_NOTICES`](graphify/THIRD_PARTY_NOTICES), and inside each package in `licenses/`
  (the Python wheels' own licence files, where a wheel ships one, are in its `.dist-info` folder; the licence each
  declares is in its `METADATA`).
