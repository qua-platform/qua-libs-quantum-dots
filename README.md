![Banner](GITHUB-BANNER.jpg)

[![discord](https://img.shields.io/discord/806244683403100171?label=QUA&logo=Discord&style=plastic)](https://discord.gg/7FfhhpswbP)
[![License](https://img.shields.io/badge/license-Proprietary-blue.svg)](./LICENSE)

<!-- Netlify (docs deploy) and Zenodo (citable DOI) badges are placeholders;
     fill in the IDs once this repo has its own Netlify site and Zenodo record. -->
[![Netlify Status](https://api.netlify.com/api/v1/badges/REPLACE_WITH_NETLIFY_SITE_ID/deploy-status)](https://app.netlify.com/sites/qua-libs-quantum-dots/deploys)
[![DOI](https://zenodo.org/badge/REPLACE_WITH_ZENODO_ID.svg)](https://zenodo.org/badge/latestdoi/REPLACE_WITH_ZENODO_ID)

# QUA Libraries – Quantum Dots

Hey! Glad to see you there!

Welcome to the QUA libraries for quantum dots. This repo shares useful tools, examples, and protocols that can jump-start many common tasks for quantum-dot experiments with the OPX.

It includes:
* The ["Quantum Control Applications"](./Quantum-Control-Applications)
  folder contains scripts and examples for quantum dots (EDSR, singlet-triplet qubits, DC calibrations, 2D scans, and more), all the way from basic to advanced protocols.
  It also includes various examples and results from labs.
  Note that several codes there make use of the [py-qua-tools](https://github.com/qua-platform/py-qua-tools) that make QUA programs more efficient and easy to write.
  It is thus advised to download the last version.
  QCA scripts and QUAlibrate nodes record their runs through `qua_libs_core.telemetry` when telemetry is enabled; see the [qua-libs-core telemetry docs](https://github.com/qua-platform/qua-libs-core/tree/main/docs/telemetry).
* The ["QUAlibration Graphs"](./qualibration_graphs/quantum_dots)
  folder contains calibration nodes and graphs for quantum-dot (Loss-DiVincenzo) experiments using the [QUAM](https://qua-platform.github.io/quam/) framework and [QUAlibrate](https://qua-platform.github.io/qualibrate/) platform.
  The qubit-specific QUAM structure is built with components from [quam-builder](https://github.com/qua-platform/quam-builder); [qualibration-libs](https://github.com/qua-platform/qualibration-libs) supplies shared calibration utilities.
* The ["Tutorials"](./Tutorials) folder contains an OPX + QDAC2 integration tutorial.

## Support and Contribution
This is a beta version of the repo, and thus, if you see quirks and inaccuracies please tell us!
Love to see some example that's not yet included? tell us! Have a request for a general purpose procedure? tell us!
Already have something cool that others could use? Open a pull request! You can follow [this guide](./CONTRIBUTING.md) and feel free to contact us if you need any help.
Issue reporting and requests should be done via the [GitHub issues system](https://github.com/qua-platform/qua-libs-quantum-dots/issues), that should give a transparent experience where all users can see what's coming and which issues are already known.
We hope this repo becomes a useful resource, giving real contribution to the community, and we'd love to see your ideas and contributions too!
