# OpenModelica / OMC Setup

This page collects short setup notes for configuring OpenModelica Compiler, usually called OMC, for use with Modex.

## Official Installer

The official OpenModelica installer is the recommended starting point for most users.

1. Install OpenModelica for your operating system.
2. Open a new terminal after installation.
3. Run `omc --version` to confirm that OMC is available.
4. Restart VS Code or the Modex app after installing OpenModelica.

If `omc --version` does not work, OMC may not be on your system `PATH`. Configure the full executable path with `modex.simulation.omcPath`.

## Conda

Some users install OpenModelica through conda-based environments.

```bash
conda install -c conda-forge openmodelica
```

After installation, run `omc --version` inside the activated environment. Start VS Code or Modex from the same environment, or configure `modex.simulation.omcPath` to point to that environment's `omc` executable.

Conda environments are isolated. If Modex is launched outside the active conda environment, it may not inherit the same `PATH`.

## WSL

On Windows, OMC may be installed inside WSL.

1. Install OpenModelica inside the WSL distribution.
2. Run `omc --version` inside WSL.
3. Make sure Modex is running in the same environment that can access that OMC installation.

If VS Code is connected to WSL with the Remote - WSL extension, Modex may use tools available inside WSL. If VS Code is running on Windows outside WSL, a Linux-only `omc` path inside WSL may not be directly usable by the Windows extension host.

## Configuring `modex.simulation.omcPath`

`modex.simulation.omcPath` can be used when OMC is not available on the default `PATH` or when you want Modex to use a specific OMC installation.

Set it to the full path of the `omc` executable.

```json
{
  "modex.simulation.omcPath": "/usr/bin/omc"
}
```

```json
{
  "modex.simulation.omcPath": "C:\\Program Files\\OpenModelica\\bin\\omc.exe"
}
```

After changing this setting, restart the relevant Modex surface or VS Code window if OMC detection does not update immediately.

## Troubleshooting OMC Detection

- Run `omc --version` in a terminal.
- Restart VS Code after installing OpenModelica.
- Check whether VS Code was launched from the same conda environment.
- Check whether Modex is running inside WSL or on Windows.
- Configure `modex.simulation.omcPath` to the full executable path.
- If using WSL, make sure the path matches the environment where the extension is running.

When reporting OMC setup issues, include your operating system, OMC version, installation method, and the value of `modex.simulation.omcPath` if configured.
