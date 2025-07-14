# Installation options

Most users will install ANTsPy using binaries from PyPI, via `pip install`. It is recommended that you install into a dedicated conda, mamba, or venv that has a recent Python version.

Windows users will need a compatible [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#visual-studio-2015-2017-2019-and-2022) installation.

Users in a shared computing environment, or who want to limit resource use, should set the environment variable `ITK_GLOBAL_DEFAULT_NUMBER_OF_THREADS`. This must be set before importing ants.


## Release binaries

The easiest way to install ANTsPy is via the latest pre-compiled binaries from PyPI.

```
pip install antspyx
```

Or from conda:

```
conda install conda-forge::antspyx
```

Wheels are also available on the Github [Releases](https://github.com/antsx/antspy/releases) page.


## Installing a development version

Wheels are built nightly for the latest Python with [this action](https://github.com/ANTsX/ANTsPy/actions/workflows/wheels_faster.yml). Click the latest run and scroll down to see artifacts.

A more extensive build is run weekly [here](https://github.com/ANTsX/ANTsPy/actions/workflows/wheels.yml). 

Note these wheels are only available for a limited time.

To build from source, clone the code and install with pip

```
pip install ./ANTsPy
```

You must have the appropriate development tools installed for this to work.


## Troubleshooting

### pip not installing the binary

Some Mac OS Python installations have compatibility issues with the pre-compiled binaries. This means pip will not install binaries targeted for the current Mac OS version, and will instead try to compile from source. The compatibility checks can be disabled by setting the environment variable SYSTEM_VERSION_COMPAT=0. More details [here](https://github.com/ANTsX/ANTsPy/wiki/MacOS-wheel-compatibility-issues).


### ABI incompatibility

Because ANTsPy includes C++ libraries, ANTsPy installed via pip may sometimes be incompatible with the system, even if the Python version matches. If this is the case, `import ants` will succeed but attempting to use any library function (like `ants.image_read`) will fail, often with a segmentation fault.

If using a system default python, try installing a newer python from Conda forge or [python.org](https://www.python.org/downloads/).