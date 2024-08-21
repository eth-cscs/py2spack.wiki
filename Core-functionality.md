# 2. Core functionality

Below you find a high level workflow or description of what happens when you convert a package with Spack, e.g. after running `py2spack my-package`:

1. Try to find a local Spack repository (if not specified via cli). This will be used to store converted packages and check for existing ones.
2. Check if `my-package` exists on PyPI.
3. Discover available versions and source distributions on PyPI.
4. For each version (or at most `--versions-per-package` many):
   1. Download the source distribution
   2. Parse the pyproject.toml file
   3. Convert metadata and dependencies from the python packaging format to their Spack equivalent, where possible.
   4. Depending on the build-backend, if supported, check for non-python dependencies and build steps and try to convert those \[UNDER DEVELOPMENT\].
5. Combine the dependencies of all downloaded versions and simplify the specs/constraints.
6. Check for conflicts/unsatisfiable dependency requirements.
7. If successfull, write the converted package to the local Spack repository.
8. Check for new dependencies of `my-package` that are not in Spack/converted/in the queue yet. Add those to the conversion queue.
9. Repeat from 2. with the next package from the queue.

## Modules Overview

### core

Main module, contains the main "program loop" `convert_package` which executes the workflow shown above and conversion of individual packages, as well as the classes `PyProject` and `SpackPyPkg` representing a `pyproject.toml` and `package.py` respectively, with additional data.

### package_providers

Contains the PyProjectProvider protocol/interface responsible for querying external APIs in order to get available versions, metadata, and the actual source distributions/pyproject.toml files for a specific package. Currently there are 2 instantiations of this protocol:

- PyPIProvider for converting packages from PyPI
- GitHubProvider for converting packages from GitHub

### conversion_tools

Utilities for converting python packaging requirements, dependencies, versions, constraints, markers etc. to their Spack equivalents and simplifying them. Large portions of this code are adapted from [pypi-to-spack-package](https://github.com/spack/pypi-to-spack-package) on GitHub.

### pyproject_parsing

Utilities for parsing pyproject.toml files. The code is partially adapted from [pyproject-metadata](https://github.com/pypa/pyproject-metadata) on GitHub, with customized error handling.

### cli

Makes the main `core.convert_package` usable and configurable from the command line.

### utils

Various general utilities for file handling and downloading.

## Main program loop

> TODO: conversion queue, checking for existing dependencies, saving converted packages (=> interfacing with spack repositories), display summary, display if dependencies require fixing. core.convert_package method

## Package providers interface

> TODO: discovering versions, checksums, downloading source distributions, github & pypi: package_providers module
> NOTE: even if a package is hosted on and converted from GitHub, its dependencies will still be resolved through PyPI!

## Package conversion

> TODO

Conversion of a (single) full package: core.\_convert_single method

- getting data/preparation?
- Conversion of a single pyproject.toml
  - converting metdata
  - converting (python) dependencies
  - non-python dependencies, python extensions etc.
- combining multiple versions
  - combining dependencies
- check for dependency errors

## Python extensions

> TODO

## Package naming conventions

> TODO
