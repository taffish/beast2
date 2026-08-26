taf-beast2 2.7.8-r1

Purpose:
  Run BEAST 2 Bayesian phylogenetic analyses, utilities, and desktop GUIs.

Core use:
  taf-beast2 -- -help
  taf-beast2 -- -version
  taf-beast2 -- -validate -java analysis.xml
  taf-beast2 -- -overwrite -threads 4 analysis.xml
  taf-beast2 -- -resume -statefile analysis.xml.state analysis.xml

Important BEAST options:
  -validate          Parse XML without running an analysis
  -strictversions    Require package versions recorded by the XML
  -threads N         Set computational threads
  -java              Use pure Java instead of native likelihood code
  -beagle_info       List available BEAGLE resources
  -overwrite         Replace existing logs
  -resume            Append and continue from saved state

Companion commands:
  taf-beast2 treeannotator -help
  taf-beast2 logcombiner -help
  taf-beast2 loganalyser -help
  taf-beast2 applauncher -list

Browser GUI, step by step (no test data required):
  1. Start BEAUti with a host/container port mapping:
     TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:8765:5801" \
     taf-beast2 beast2-gui --host-port 8765 --app beauti
  2. Wait for "BEAST 2 beauti GUI is ready."
  3. Open:
     http://127.0.0.1:8765/vnc.html?autoconnect=1&resize=scale
  4. Press Ctrl-C in the starting terminal to stop the whole session.

GUI layout and applications:
  The main window is fitted to a 1440x900 virtual desktop by default. Use
  --geometry WxH to change it, --window-top-offset PX to reserve client chrome,
  or --no-fit-window to retain upstream's native window size. resize=scale
  scales the remote desktop; a narrow aspect-ratio letterbox can be normal.
  Supported --app values are beauti, beast, densitree, treeannotator,
  logcombiner, packagemanager, and applauncher.

Functional BEAUti check with an alignment:
  taf-beast2 beast2-gui --host-port 8765 --app beauti -- \
    -nex '"my alignment.nex"'
  The inner quotes keep a spaced path as one application argument. Save into
  the mounted current directory or home directory so files persist.

Remote GUI:
  Keep the host port on 127.0.0.1 and tunnel it when needed:
  ssh -N -L 8765:127.0.0.1:8765 user@server
  Never expose passwordless noVNC directly on a public interface.

Inputs and outputs:
  Inputs are BEAST XML/JSON, referenced alignments/calibrations, .log traces,
  and .trees/NEXUS samples. Keep referenced paths visible to the container.
  Output names come from the analysis or utility. -overwrite replaces logs;
  -resume appends and continues, so choose intentionally.

Optional packages:
  Personal root: ~/.local/share/taffish/packages/beast2/2.7
  Site root: /usr/local/share/taffish/packages/beast2/2.7
  Create a root, then install an explicit version:
  TAFFISH_BEAST2_PACKAGE_INSTALL_ROOT=/path/to/root \
  taf-beast2 beast2-package-manager -add PACKAGE -version VERSION
  Populated standard roots are reused read-only. Override discovery with
  TAFFISH_BEAST2_PACKAGES_PATH or set TAFFISH_BEAST2_AUTO_MOUNT=0 to disable it.
  Installation needs network access; normal analyses do not.

Platform and boundaries:
  Native linux/amd64 and linux/arm64 are supported. CPU BEAGLE is included;
  GPU drivers/devices are not. MCMC can require substantial CPU, RAM, and time.
  Smoke success does not establish model suitability or convergence. Optional
  packages retain separate versions, licenses, citations, and trust terms.
  Tracer and FigTree are separate apps. Open GUI web links in the host browser.
  Bare taf-beast2 requests the upstream GUI; use beast2-gui --app beast or
  request terminal help with taf-beast2 -- -help.

Wrapper controls:
  taf-beast2 --help       Show this help
  taf-beast2 --version    Show the wrapper version
  taf-beast2 --compile    Print generated wrapper code
  taf-beast2 -- -help     Pass option-leading help to BEAST

Documentation:
  https://github.com/taffish/beast2
  https://www.beast2.org/tutorials/
