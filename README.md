# BEAST 2

BEAST 2 uses Bayesian inference to estimate rooted phylogenetic trees with branches measured in time.

BEAST 2 is developed by the [BEAST 2 project](https://www.beast2.org/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `beast2` · `2.7.8-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/beast2/2.7.8-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/beast2) and [GHCR](https://github.com/taffish/beast2/pkgs/container/beast2).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Graphical Interface](#graphical-interface) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**BEAST 2.7.8** includes CPU BEAGLE support. Select a program after the TAFFISH launcher.

- **Analysis and setup** use `beast` and `beauti`. Calling the launcher alone requests the BEAST desktop.
- **Trees and traces** can be processed with `treeannotator`, `logcombiner` and `loganalyser`. `densitree` displays tree samples.
- **Extensions** use `applauncher` and `packagemanager`. The `beast2-package-manager` helper downloads optional packages into persistent storage. Listing packages with `-list` also uses the network. Adding or removing packages requires writable `/package-install` storage. The `-del` option deletes persistent packages.
- **Browser access** is available through `beast2-gui`. Select an application with `--app` and keep the session on localhost.

Tracer and FigTree are separate tools. The `-overwrite` option replaces existing logs.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install beast2 2.7.8-r1
```

## Quick Start

Make `analysis.xml`, any files it references and any required BEAST packages visible to the container.

```sh
taf-beast2-v2.7.8-r1 -- -validate -java analysis.xml
```

Check the validation messages and exit status in the terminal. This example validates the analysis without sampling a chain.

## Usage

Show upstream help and identity:

```sh
taf-beast2 -- -help
taf-beast2 -- -version
```

Run or validate an analysis:

```sh
taf-beast2 -- -validate -java analysis.xml
taf-beast2 -- -overwrite -threads 4 analysis.xml
taf-beast2 -- -resume -statefile analysis.xml.state analysis.xml
```

For a package-pinned XML, use strict resolution:

```sh
taf-beast2 -- -strictversions analysis.xml
```

Run a packaged companion command:

```sh
taf-beast2 treeannotator -help
taf-beast2 logcombiner -help
taf-beast2 loganalyser -help
taf-beast2 applauncher -list
```

#### Browser-accessible desktop

BEAUti can start without an input file, so a dataset is not required for a
basic connectivity check:

```sh
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:8765:5801" \
  taf-beast2 beast2-gui --host-port 8765 --app beauti
```

Wait for `BEAST 2 beauti GUI is ready.`, then open:

```text
http://127.0.0.1:8765/vnc.html?autoconnect=1&resize=scale
```

The helper defaults to a `1440x900` virtual desktop and fits the main window
inside it while reserving 48 pixels at the top for noVNC/browser controls. The
ready card reports the observed window size and position. Use `--geometry WxH`
to choose another desktop, `--window-top-offset PX` when a surrounding client
needs a different safe area, or `--no-fit-window` to retain upstream's native
window size. `resize=scale` scales the fixed remote desktop to the browser; a
narrow letterbox caused by aspect-ratio differences is normal, but a large
unused area inside the remote desktop is not.

Other supported values for `--app` are `beast`, `densitree`, `treeannotator`,
`logcombiner`, `packagemanager` and `applauncher`. Pass application arguments
after `--`. To perform a functional BEAUti test, preload an alignment and then
save the generated XML to a mounted host path:

```sh
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:8765:5801" \
  taf-beast2 beast2-gui --host-port 8765 --app beauti -- \
  -nex '"my alignment.nex"'
```

`-nex`, `-fasta_nucleotide` and `-fasta_aminoacid` import alignments. `-xml`
loads a BEAUti-generated specification; an arbitrary hand-written BEAST XML
may not contain the metadata BEAUti needs to reconstruct editable partitions.
For DensiTree, for example:

```sh
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:8765:5801" \
  taf-beast2 beast2-gui --host-port 8765 --app densitree -- \
  '"posterior trees.trees"'
```

The literal inner double quotes in these examples are required by the current
generated wrapper when one application argument contains spaces. Paths without
spaces need no extra quoting. The generated wrapper exposes the current working
directory and home directory to the container; choose input and save-dialog
paths there so outputs persist on the host. Files saved only under container
temporary directories disappear when the session stops.

Upstream `beast` with no arguments opens its graphical file chooser rather
than CLI help. Start that interface explicitly with `--app beast`; for terminal
help use `taf-beast2 -- -help`.

The helper prints the host URL, an SSH tunnel example, Ctrl-C instructions,
desktop layout and the internal log directory before it starts a blocking
child process. It prints a separate ready line only after noVNC responds, a
stable application window exists, and Xvfb, `twm`, x11vnc, the application and
noVNC are all alive. Those critical services remain supervised after readiness;
their failure makes the session fail and clean up instead of leaving a
misleading partly usable page. Ctrl-C and TERM stop the complete session.

Bind the host port to `127.0.0.1`. If remote access is required, tunnel it:

```sh
ssh -N -L 8765:127.0.0.1:8765 user@server
```

Use `--password` only as an additional VNC control; a command-line password can
remain in shell history or process metadata. Do not expose passwordless noVNC
on a public interface.

Some BEAUti help or package screens contain web links. No graphical browser is
bundled inside this image; open those URLs in the host browser that already
displays noVNC.

The installed `taf-beast2` command is the supported GUI lifecycle entrypoint.
For a source checkout, the current `taf run` path buffers long-running output
and its Ctrl-C can return before the container is removed. Build and invoke the
generated wrapper instead when validating this GUI locally:

```sh
taf build
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:8765:5801" \
  target/taf-beast2-v2.7.8-r1 beast2-gui --host-port 8765 --app beauti
```

### Command Mode

Automatic command mode is enabled. A non-option-leading first argument such
as `treeannotator` is treated as an executable in the container. The default
command is `beast`, so use the wrapper separator for its option-leading
arguments: `taf-beast2 -- -help`, not `taf-beast2 -help`.

For upstream subcommands and their own option-leading arguments, the explicit
forms above are preferred. Paths containing spaces must remain one shell
argument.

### Optional Packages and Shared Reuse

Optional BEAST packages are executable plugins with separate versions,
dependencies, repositories and licenses. They are not a single fixed database,
and the upstream manager does not publish a universal checksum/atomic bundle.
For this reason they are deliberately external rather than baked as “latest”.
Core `BEAST.base` and `BEAST.app` v2.7.8 remain pinned in the image.

Recommended roots:

- personal: `~/.local/share/taffish/packages/beast2/2.7`
- site-wide: `/usr/local/share/taffish/packages/beast2/2.7`
- managed site alternative: `/opt/taffish/packages/beast2/2.7`

Create a personal root and install a pinned package version:

```sh
mkdir -p "$HOME/.local/share/taffish/packages/beast2/2.7"
TAFFISH_BEAST2_PACKAGE_INSTALL_ROOT="$HOME/.local/share/taffish/packages/beast2/2.7" \
  taf-beast2 beast2-package-manager -add PACKAGE -version VERSION
```

For a site root, an administrator performs the same command with the site path,
then removes group/other write permission while retaining read/execute access.
Ordinary users automatically discover a populated standard path and receive a
read-only mount. No per-user download is required.

Controls:

- `TAFFISH_BEAST2_PACKAGE_INSTALL_ROOT`: existing writable host directory
  mounted only at `/package-install` for explicit package changes.
- `TAFFISH_BEAST2_PACKAGES_PATH`: explicit populated root for read-only reuse;
  it takes precedence over automatic discovery.
- `TAFFISH_BEAST2_AUTO_MOUNT=0`: disable automatic and explicit read-only
  package mounting for a core-only run.

The wrapper recognises a populated root by package subdirectories containing
`version.xml`. Installation needs network access to upstream-configured
repositories; ordinary analysis, version, help and bundled smoke paths do not.
For reproducible work, install explicit versions, preserve a file inventory or
directory checksum outside this app, archive the curated root, use
`-strictversions`, and keep the analysis-time root read-only. The upstream
manager performs dependency and namespace checks but is not a cryptographic or
transactional package installer; interrupted changes should be repaired in a
staging root before that root is promoted for shared use.

### TAFFISH help

```sh
taf-beast2-v2.7.8-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/beast2/2.7.8-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Graphical Interface

For the browser desktop, see **Browser-accessible desktop** under [Usage](#usage). The bundled `beast2-gui` helper is separate from command-line execution.

## Inputs and Outputs

### Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| BEAST XML or JSON | Analysis definition | XML is the standard input; `-strictversions` currently applies to XML. |
| alignment/calibration files | External files referenced by an analysis | Keep referenced paths visible to the selected container backend. |
| `.log` files | Trace samples | Used by LogAnalyser and LogCombiner. |
| `.trees`/NEXUS files | Posterior tree samples | Used by TreeAnnotator and DensiTree. |
| optional package root | Installed package directories containing `version.xml` | Mounted read-only during analysis. |

### Output Notes

BEAST writes logs, tree samples and state files according to the names in the
analysis document and command options. `-overwrite` replaces existing log
targets; `-resume` appends and continues from state, so choose intentionally.
TreeAnnotator, LogCombiner and GUI save dialogs likewise write to user-selected
paths. The app does not create a TAFFISH-specific output directory.

## Technical Details

Release: [v2.7.8-r1](https://github.com/taffish/beast2/tree/v2.7.8-r1) · [Package manifest](https://github.com/taffish/beast2/blob/e794da7eaea2f901cbf4840c831be2381f7c7c4d/taffish.toml) · Image: `ghcr.io/taffish/beast2:2.7.8-r1`

<details>
<summary>Package overview</summary>

`beast2` packages BEAST 2 for TAFFISH.

Package identity:

- name: `beast2`
- command: `taf-beast2`
- kind: `tool`
- version: `2.7.8-r1`
- TAFFISH app license: Apache-2.0
- upstream: <https://github.com/CompEvol/beast2>

</details>

<details>
<summary>What This App Packages</summary>

BEAST 2 performs Bayesian evolutionary inference with MCMC over rooted,
time-measured phylogenies. This app follows upstream's unusual v2.7.8 release
model exactly: v2.7.8 is a package-only release, so the official v2.7.7 Linux
bundle supplies the launcher, architecture-specific JRE, JavaFX, DensiTree and
desktop assets, while the official `BEAST.base` and `BEAST.app` v2.7.8 packages
replace the core and application jars, source jars, version metadata, examples
and BEAUti templates.

The upstream launcher therefore prints `BEAST v2.7.7` before reporting
`BEAST.app v2.7.8` and `BEAST.base v2.7.8`. The two package-version lines are
the authoritative runtime identity for this release; this is not a partial or
mixed accidental installation.

</details>

<details>
<summary>Scope</summary>

This app supports:

- BEAST XML/JSON validation and MCMC execution, including strict package
  versions, thread controls, state resume and pure-Java or BEAGLE CPU modes;
- BEAUti, TreeAnnotator, LogCombiner, LogAnalyser, DensiTree, AppLauncher and
  PackageManager command surfaces;
- the official BEAST runner/file chooser and Java desktop interfaces through
  the `beast2-gui` noVNC helper;
- optional upstream package discovery plus persistent personal or site-wide
  installation and read-only reuse;
- native `linux/amd64` and `linux/arm64` execution.

This app does not:

- install an arbitrary changing selection of optional BEAST packages in the
  immutable image;
- bundle GPU drivers or a GPU BEAGLE implementation;
- make a scientific model, prior, calibration, convergence or sampling choice
  for the user.

</details>

<details>
<summary>Container Contents</summary>

- `beast`: default BEAST analysis and validation command.
- `beauti`: official BEAUti analysis-configuration application.
- `treeannotator`: summarise posterior tree samples.
- `logcombiner`: combine trace or tree log files.
- `loganalyser`: calculate posterior trace statistics.
- `densitree`: visualise tree distributions.
- `applauncher`: list and run applications contributed by installed packages.
- `packagemanager`: unmodified upstream package-manager CLI.
- `beast2-package-manager`: persistent package-root guard around the upstream
  manager.
- `beast2-gui`: Xvfb, fixed-font `twm`, x11vnc and noVNC desktop-session
  helper with critical-process supervision and deterministic window fitting.
- BEAGLE 3.1.2 CPU native runtime extracted from Debian's architecture-matched
  package; the unnecessary Mesa/OpenCL compiler stack is not included.
- the official Java 17/JavaFX runtime from each architecture-specific BEAST bundle
  (Azul 17.0.3 on amd64 and BellSoft 17.0.5 on arm64).

</details>

<details>
<summary>Platform and Resources</summary>

Both declared platforms use official architecture-specific BEAST bundles and
native BEAGLE CPU libraries. GPU BEAGLE needs host-specific drivers, devices and
a compatible plugin and is outside this portable image. `-java` forces the
pure-Java likelihood path; `-beagle_info` reports available BEAGLE resources.

MCMC workloads may need substantial CPU, memory and time. Container resource
limits directly affect the run. The Java heap can be adjusted through the
standard `JAVA_TOOL_OPTIONS` environment when advanced runtime tuning is
required; BEAST command-line `-Xmx` arguments do not change launcher memory.

Apptainer shares the host network namespace, so it has no Docker-style `-p`
mapping. Keep the noVNC bind address local and set `--host-port` equal to the
listening `--port` unless a separate proxy changes it.

</details>

<details>
<summary>Boundaries</summary>

- BEAUti prepares analyses; it does not establish that priors, calibrations or
  sampling are scientifically appropriate.
- Convergence, effective sample size, replicate consistency and model fit need
  project-specific review beyond smoke testing.
- Optional packages can extend XML classes and applications; their own license,
  citation, compatibility and trust boundaries remain the user's responsibility.
- DensiTree and package GUIs are interactive desktop programs, not headless
  substitutes for all visual or package-management decisions.
- Tracer and FigTree are separate upstream companion applications rather than
  BEAST 2 bundle programs, so they are not included in this app.
- Web links are a host-browser boundary; ordinary analysis, import, save and
  export do not depend on an in-container browser.
- Default GUI package-update checks are disabled to keep ordinary launches
  offline-stable. Use the explicit package-manager command when network access
  is intended.

</details>

<details>
<summary>Testing</summary>

The independent smoke tests cover command presence, v2.7.8 base/app identity,
the official asset provenance, Java and native BEAGLE linkage, CLI help,
offline XML validation, a short real MCMC, LogCombiner, LogAnalyser,
AppLauncher, external-package discovery, persistent-manager boundaries,
BEAUti/noVNC loading of a real tiny NEXUS file with a spaced path,
the BEAST runner/file chooser, fixed-font window-manager startup, exact fitted
window geometry, a transient Save dialog, visible-window readiness, early
Ctrl-C, ready-state TERM, invalid helper inputs, injected window-manager
failure before readiness and injected window-manager failure after readiness.
The release audit additionally uses a real browser pointer to open the File
menu and saves a nonempty generated MCMC XML through the public GUI file dialog.

Dockerfile build-time validation is intentionally lighter than the full smoke:
it checks pinned files, Java and helper structure without launching JavaFX under
arm64 QEMU. Full runtime and GUI smoke supply the stronger evidence. Smoke does
not replace production-scale scientific validation or human review of every
desktop workflow.

</details>

## Troubleshooting

- `No such spec ...`: install the package named by the XML, mount the correct
  curated package root, and consider `-strictversions` for exact resolution.
- Existing log error: choose `-overwrite`, `-resume`, or new output names based
  on the intended provenance.
- noVNC page unavailable: confirm the host/container port mapping and use the
  URL printed by `beast2-gui` after its ready line.
- GUI exits before readiness: inspect the printed session log directory,
  especially `application.log`, `window-manager.log`, `window-layout.log` and
  `novnc.log`.
- Menus do not open or the desktop has a large unused black margin: confirm the
  ready card reports a fitted main window and inspect `window-manager.log` for
  an infrastructure failure. A narrow outer letterbox can simply reflect a
  browser/desktop aspect-ratio difference; adjust `--geometry` if desired.
- `HeadlessException` from bare `taf-beast2`: upstream interpreted the empty
  argument list as its runner GUI; use `taf-beast2 beast2-gui --app beast` or
  request terminal help explicitly with `taf-beast2 -- -help`.
- `taf run` shows no live startup card or leaves a local test container after
  Ctrl-C: use the generated wrapper command above; installed users already run
  that wrapper path.
- `-beagle_GPU` finds no device: this image guarantees CPU BEAGLE only; use
  `-beagle_CPU` or `-java` unless a separately validated GPU setup is supplied.

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: LGPL-2.1-or-later.

TAFFISH app packaging is Apache-2.0. BEAST 2 is LGPL-2.1-or-later; its complete
bundle license and matching launcher/base/app source jars are retained. The
bundled DensiTree, JRE/JavaFX, BEAGLE, noVNC, websockify and Debian runtime
components keep their own terms and notices.

Upstream's recommended citation is Bouckaert R, Vaughan TG, Barido-Sottani J,
et al. (2019), *BEAST 2.5: An advanced software platform for Bayesian
evolutionary analysis*, PLoS Computational Biology 15(4):e1006650,
DOI `10.1371/journal.pcbi.1006650`. Cite additional models and optional packages
used by an analysis according to their own guidance:
<https://www.beast2.org/citation/>.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
