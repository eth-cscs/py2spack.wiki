Welcome to the py2spack wiki!

py2spack is a tool for automatically generating Spark package recipes based on existing Python packages, with the ability to handle direct and transitive dependencies and flexible versions.
Its main goal is to support users and developers in writing custom `package.py` recipes for existing packages (that could be installed via pip) and automate as much of this process as possible. Conversion for pure python packages should generally work out-of-the-box, meaning that the generated Spack package can be installed without further changes, **but it's always recommended to double-check the `package.py` files for errors or open FIXMEs.**

Conversion of python extensions, python bindings for compiled libraries, or any sort of python package that also includes compiled code like C++ is more complicated and in general not completely automatable. The objective there is to support the user as much as possible by providing hints and suggestions for external non-python dependencies, version constraints etc., but manual review of the generated `package.py` is **always required** (normal python dependencies should still be converted automatically and correctly).

In addition to managing the dependencies, py2spack also tries to detect and include metadata like maintainers, licenses, existing package versions and their checksums, extras/variants, etc.

See [[Core functionality]] on more details on how py2spack and its package conversion works.

## Supported python build-backends

Any build-backend specifying its metadata and dependency using the standard pyproject.toml tables/keys, such as:

- hatchling
- flit/flit-core
- setuptools >= 61.0.0, with only a `pyproject.toml` file and no `setup.py` or `setup.cfg`

### Complex/compiled builds:

- scikit-build-core: py2spack parses potential dependencies and version constraints for non-python dependencies from `CMakeLists.txt` and adds the converted dependencies to the generated package as comments. They are an approximation of the actual dependencies and serve as suggestions for the user to make conversion easier, but manual review is always required. For simple packages, the uncommenting the generated suggestions can already be enough for successful conversion.

# Installation

The package is still in development and not yet published to PyPI. It can however be installed manually.

1. If you don't have it yet, [install Spack](https://spack.readthedocs.io/en/latest/getting_started.html) on your system.
2. py2spack imports various modules from Spack and thus needs to find those through `$PYTHONPATH`

   1. Make sure that the environment variable `SPACK_ROOT` is set, e.g. `export SPACK_ROOT=/home/<user>/spack`.
   2. Either execute the following in your active shell or place it in your shell rc file (e.g. `.bashrc`, `.zshrc`). If you place it in the `.rc` file, make sure `$SPACK_ROOT` is set or replace it with the explicit path.

   ```bash
   export PYTHONPATH=$SPACK_ROOT/lib/spack/external/_vendoring:$SPACK_ROOT/lib/spack/external:$SPACK_ROOT/lib/spack:$PYTHONPATH
   ```

3. Install py2spack
   1. Directly from GitHub:
   ```bash
   pip install git+https://github.com/davhofer/py2spack
   ```
   2. Or clone and install manually:
   ```bash
   git clone git@github.com:davhofer/py2spack.git
   cd py2spack
   pip install .
   ```

# Usage

```
py2spack [-h] [--max-conversions MAX_CONVERSIONS] [--versions-per-package VERSIONS_PER_PACKAGE] [--repo-path REPO_PATH] [--ignore pkg1 pkg2 ...] [--testing] package
```

Positional arguments:

- `package`: Name of the package

Options:

- `-h`, `--help`: show this help message and exit
- `--max-conversions <n>`: Maximum number of packages/dependencies that are converted. Default: `10`
- `--versions-per-package <n>`: Versions per package to be downloaded and converted. Default: `10`
- `--repo-path <path>`: Path to local spack repository, converted packages will be stored here. If none is provided, py2spack will look for the default repo at `$SPACK_ROOT/var/spack/repos/builtin/` Default: `None`
- `--ignore [pkg1 pkg2 ...]`: List of packages to ignore for conversion
- `--testing`: Optional flag for testing purposes; adds the prefix 'test-' to the package name when saving it

### Conversion from PyPI

```bash
py2spack package-name
```

### Conversion from GitHub

```bash
py2spack https://github.com/user/package-name
```

or

```bash
py2spack user/package-name
```

> NOTE: dependencies will always be resolved through PyPI, even when converting a package from GitHub

# Running tests

After installing the package, the tests can be run from the project root directory as follows:

```
python -m pytest
```

Installation tests for converted packages are run through GitHub Actions in a Docker container, see `.github/workflows/run-installation-tests.yaml`.
