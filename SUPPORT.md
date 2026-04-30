# Support

GitHub Issues is the preferred channel for structured Modex support reports.

Please choose the issue template that best matches your case:

- Bug report
- Installation problem
- Feature request
- Usage question
- Documentation feedback

Discord may be used for informal discussion or quick clarification, but GitHub Issues is the best place for durable reports that need tracking.

## What To Include

Please include as much relevant detail as possible:

- Product area
- Operating system and version
- VS Code version, if relevant
- Modex extension or app version
- OpenModelica / OMC version, if relevant
- How OMC was installed, such as official installer, WSL, conda, package manager, or source build
- Relevant Modex settings, especially `modex.simulation.omcPath`
- Error messages
- Logs
- Screenshots or screen recordings
- Reproduction steps
- Expected behavior
- Actual behavior

## OMC Configuration Reports

For OpenModelica / OMC setup issues, please also include:

- Output of `omc --version`, if `omc` is available in your terminal
- Whether `omc` works from your system terminal outside Modex
- The exact configured value of `modex.simulation.omcPath`, if set
- Whether you are using Windows, macOS, Linux, WSL, conda, or another environment

Avoid sharing secrets, private model source code, license keys, or proprietary project files in public issues.
