Below you find a high level workflow or description of what happens when you convert a package with Spack, e.g. after running `py2spack my-package`:

1. Try to find a local Spack repository (if not specified via CLI). This will be used to store converted packages and check for existing ones.
2. Check if `my-package` exists on PyPI.
3. Discover available versions and source distributions on PyPI.
4. For each version (or at most `--versions-per-package` many):
   1. Download the source distribution
   2. Parse the pyproject.toml file
   3. Convert metadata and dependencies from the python packaging format to their Spack equivalent, where possible.
   4. Depending on the build-backend, if supported, check for non-python dependencies and build steps and try to convert those **\[UNDER DEVELOPMENT\]**.
5. Combine the dependencies of all downloaded versions and simplify the specs/constraints.
6. Check for conflicts/unsatisfiable dependency requirements.
7. If successful, save the converted package to the local Spack repository (by creating a directory `packages/py-my-package/` and writing a `package.py` file inside of it).
8. Check for dependencies of `my-package` that are not in Spack/converted/in the queue yet. Add those to the conversion queue.
9. Repeat from 2. with the next package from the queue.

## Modules Overview

### core.py

Main module, contains the main "program loop" `convert_package` which executes the workflow shown above and conversion of individual packages, as well as the classes `PyProject` and `SpackPyPkg` representing a `pyproject.toml` and `package.py` respectively, with additional data.

### package_providers.py

Contains the PyProjectProvider protocol/interface responsible for querying external APIs in order to get available versions, metadata, and the actual source distributions/pyproject.toml files for a specific package. Currently there are 2 instantiations of this protocol:

- PyPIProvider for converting packages from PyPI
- GitHubProvider for converting packages from GitHub

### conversion_tools.py

Utilities for converting python packaging requirements, dependencies, versions, constraints, markers etc. to their Spack equivalents and simplifying them. Large portions of this code are adapted from [pypi-to-spack-package](https://github.com/spack/pypi-to-spack-package) on GitHub.

### pyproject_parsing.py

Utilities for parsing pyproject.toml files. The code is partially adapted from [pyproject-metadata](https://github.com/pypa/pyproject-metadata) on GitHub, with customized error handling.

### cli.py

Makes the main `core.convert_package` method usable and configurable from the command line.

### utils.py

Various general utilities for file handling and downloading.

## Main program loop

The main program loop is excecuted by the method `core.convert_package`. It performs or at least initiates all of the steps described in the workflow in the initial section of this page. Its arguments are

- `name`: The name of the package to be converted. If `name` is a GitHub repository url or a string of the form "user/repo-name", the package will be converted from GitHub instead of PyPI.
- `max_conversions`: The maximum number of packages that will be converted. If this limit is reached execution will stop, even if there still are uncoverted dependencies. Default: `10`
- `versions_per_package`: How many versions (at most) will be converted per package. Default: `10`
- `repo_path`: Path to the local Spack repository where converted packages will be stored and a lookup for already existing packages will be performed (in the future, all Spack repositories will be used for the existing packages lookup). If None is specified, py2spack will use the builtin Spack repository at `$SPACK_ROOT/var/spack/builtin/`
- `ignore`: A list of packages that will not be converted
- `use_test_prefix`: Flag used for development

The method maintains a queue of packages yet to be converted, which initially just holds the package specified by the user via the CLI. In each iteration, it pops the next package name from the queue, and tries to convert it. If conversion was successful, it tries to create a new directory in the chosen Spack repository and writes the recipe to a new `package.py` file there. It then goes through all of the dependencies of the package, and checks if they are not already in the queue, not in the ignore list, do not exist in the Spack repo already, and have not been attempted to be converted but failed. If all of these are true, it adds the dependency to the queue. To check if a package `my-package` already exists in Spack, it checks if a directory called `py-my-package` exists in `spack_repository/packages/` and if it contains a `package.py` file.

> Note: Currently, only the provided, single Spack repository is checked for existing packages. We plan on changing this to check all repositories in the `repos.yaml` file, in accordance to how Spack looks for packages.

In the end, the method prints a small summary with all converted packages, packages that failed to convert, and unconverted dependencies not found in Spack. For each of the unconverted dependencies, it will also display a flag if there are dependency conflicts, errors or other information in the `package.py` file that require manual review.

## Package providers interface

In order to resolve dependencies, discover existing versions, and obtain source distributions and `pyproject.toml` files, we use the `PyProjectProvider` interface. It is defined as a Python Protocol and contains the methods `package_exists`, `get_versions`, `get_pyproject`, and `get_sdist_hash`. Any implementation must also implement these methods. Currently there are two implementations, `PyPIProvider` and `GitHubProvider`.

### PyPIProvider

The `PyPIProvider` class uses the [PyPI JSON API](https://peps.python.org/pep-0691/) (with endpoint https://pypi.org/simple/). A GET request to this endpoint for an existing package will retrieve JSON data including all known versions and metadata for all available files, such as download url, hashes/checksums, and standard package metadata. While this metadata alone could already be used for package conversion, it does not include any information on the build backend and build dependencies of the package, which is vital for converting more involved and complex python packages and can only be found in the `pyproject.toml` file. We use this metadata directly however for the methods `get_versions` and `get_sdist_hash` (and indirectly also for `package_exists`, by checking if the GET request succeeded or not), as the versions and checksums of source distributions are directly available there.

For `get_pyproject`, we obtain the download URL for a specific package version from this metadata, download the source distribution (which is usually a tarball), extract it, and return the contents of the `pyproject.toml` file as a python dictionary.

In order to minimize the number of requests to the API, we cache the results of the GET requests. We also cache calls to `get_versions` and the helper method `_get_distribution_metadata`, as these are called repeatedly during package conversion and for the resolving and conversion of dependencies.

Since Spack `PythonPackage`s support a special field `pypi` which is used to store a specially formatted string with the PyPI package base address and information, the class also contains a method `get_pypi_package_base` returning that string. This field tells Spack where to find versions and source distributions of the package.

### GitHubProvider

The `GitHubProvider` class is used to download packages from GitHub. In order to be able to find the package, the provider does not need just the package name, but also the name of the user that owns the repository (more specifically, here the "package name" always refers to the GitHub repository name). Thus the `name` argument for the methods of the `GitHubProvider` class needs to either be the full github repository url (e.g. https://github.com/user/package), or a string of the form "user/package".
Currently, the `GitHubProvider` queries the https://api.github.com/repos/ endpoint for _releases_ of a package. GitHub repositories in general do not explicitly provide package versions, but it is standard practice that the tag name of a GitHub release contains the release version, formatted as e.g. `v1.2.3`. This is why we chose to query the releases of a repository. This does however mean that it is currently not possible to convert packages that don't have releases or releases tagged with version numbers from GitHub.

> The class could be extended to just download and convert the single "version" found in the main/master (or any specified) branch of the repository (from https://github.com/user/rep-name/archive/main.tar.gz), and then let the user explicitly provide the version number.

The list of releases obtained from the API endpoint includes the `tag_name` and `tarball_url` for each release, with the `tag_name` being used to get the package version. The `tarball_url` is used to download the source distribution and extract the `pyproject.toml` file.
Unlike PyPI, GitHub **does not provide checksums** for the source distribution archives! Since Spack requires them for each version, we compute the sha256 checksum of the tarball ourselves after downloading it. Similar to the `PyPIProvider` class, GET requests and calls to the helper methods `_get_versions_with_urls` and `_get_pyproject_and_checksum` are cached.

Instead of the `pypi` field, packages from GitHub contain a `git` and a `url` field in Spack which allow Spack to download versions and distributions. The class provides the corresponding metadata through the `get_download_url` and `get_git_repo` methods.

## Package conversion

This section describes how an individual python package is converted to Spack.

Conversion of a package, provided as a string `name`, is handled by the method `core._convert_single`. It first checks whether it is dealing with a GitHub package, by calling the `GitHubProvider.package_exists(name)` method. After deciding on the right provider, it uses it to obtain a list of all availabe package versions. For each version, the `pyproject.toml` contents are loaded and parsed, resulting in a `core.PyProject` object.
This list of `PyProject`s is then passed to `core.SpackPyPkg.build_from_pyprojects`. There, first the newest version of the package/pyprojects is used for converting the general metadata. This metadata includes

- the package name
- description
- homepage
- authors'/maintainers' names and emails, as comments (Spacks `maintainers` field uses GitHub usernames)
- the license (licenses which are only provided as a file/path are ignored, since Spack requires specifiying the SPDX identifier and not a license file)

For each pyproject, its version is converted from the `packaging` format to Spack, and stored together with its source distribution checksum (if one exists).

### Dependency conversion

> Note: this section discusses conversion of python package dependencies. For non-python dependencies, see [Python extensions](#python-extensions).

In the last step, the dependencies are converted to Spack. The challenges here are on the one hand the conversion of individual packaging dependencies and requirements to their semantically equivalent Spack version, e.g. in terms of version ranges, and on the other hand combining all dependencies from many versions of the same package into one.

We first convert the individual dependencies of each pyproject. This includes all dependencies listed under the following pyproject.toml keys:

- `build-system.requires`
- `project.dependencies`
- `project.optional-dependencies`, the extras here are used to define the variants of the spack package
- `project.requires-python` for a dependency on specific python versions

Each individual packaging requirement/dependency is generally converted to a Spack dependency consisting of a main dependency `Spec` and a when-`Spec` (technically it is converted to a list of Spack dependencies, because a single packaging requirement can sometimes require multiple Spack dependencies. E.g. `some_pkg ; platform_system != 'windows'` would be converted to one Spack dependency for each platform that is not `windows`). The main dependency Spec captures the package dependency itself, i.e. package name, versions, and extras/variants. The problem here is that the semantics of python packaging version specifiers are not identical to Spack version specifiers (one example would be: `pkg <= 4.2` is **not** the same as `pkg@:4.2`, the one on the left does not include version `4.2.1`, the one on the right does). Thus in order to map accepted version ranges between the two, we first compute the subset of all available package versions that match/are included in the python packaging specifier. Given the list of all package versions and the subset of matching versions, we then compute the equivalent, condensed Spack specifier (more details on this in the comments in the `conversion_tools.py` module).
The when-Spec captures conditions under which the dependency applies, e.g. only for specific platforms, specific python versions, if a specific extra/variant is built in case of optional dependencies, etc. Thus the when-Spec generally only contains constraints for optional dependencies or requirements that include a [marker](https://packaging.pypa.io/en/latest/markers.html). For each dependency, we also remember whether it is a build dependency (from `bild-system.requires`, will be `type="build"` in Spack) or a runtime dependency (all others, will be `type=("build", "run")` in Spack).

We then store each individual Spack dependency (i.e. pair of main dependency Spec and when-Spec) together with the current version of the original package/version of the `pyproject.toml` from which this dependency originates in a hash table mapping unique Spack dependencies to lists of versions (all versions of the package we're currently converting that have this unique dependency). Next, we condense this list of associated versions of the original package for each unique dependency, and add it to the when-Spec. This means that the Spack dependency now only applies when the package itself has a version matching this version list, which is exactly what we want.

In the last step, we check for dependency conflicts which would make the dependencies of the package unsatisfiable. A dependency conflict is any pair of dependencies `dep-Spec1, when-Spec1` and `dep-Spec2, when-Spec2` such that has intersecting when-Specs but non-intersecting dependency Specs. This would mean that it is possible that both dependencies apply at the same time (the intersection of the when-Specs) but the dependencies themselves are not at the same time satisfiable (the dependency Specs are disjunct). An example would be the following pair: `dep-Spec1, when-Spec1 = (Spec("py-black@:3.2"), Spec("@12.0:15 platform=linux")` and `dep-Spec2, when-Spec2 = (Spec("py-black@4:"), Spec("@14:18 platform=linux")`. If we are installing a version between `14` and `15` on a `linux` system, then both when-Specs match and the dependencies apply. Then we would have one dependency on `py-black` with version less or equal to `3.2`, and one dependency on `py-black` with version greater or equal to `4`, which are not satisfiable both at the same time. If such an error occurs, the user is notified and a corresponding comment is added to the `package.py` file.

When the `package.py` file is written, the Spack dependencies are formatted as `depends_on("<dep-Spec>", when="<when-Spec>")` in the section with the correct dependency type `default_args` (e.g. under `with default_args(type="build"):` for all build dependencies).

### Error handling

Most (recoverable) errors that occur at any point during the conversion process, e.g. parsing errors of individual dependencies or conversion errors from packaging to Spack of individual dependencies, are stored and added to the final `SpackPyPkg` object. The idea is that whenever possible, individual errors should not crash the program or prevent the conversion from completing. These stored errors are then added to the `package.py` file as comments.

## Python extensions

> Work in progress...

We are currently working on supporting python extensions (python packages including/providing bindings for compiled code like C++), starting with the [scikit-build-core](https://scikit-build-core.readthedocs.io/en/latest/) backend and pybind11.

Build processes for such packages can be very involved and complex and are generally not fully automatable. Our goal is thus simply to provide the user with hints and suggestions where possible. But we still require them to review and "fine-tune" the `package.py` file manually. Since scikit-build-core is a wrapper around cmake, we initially just plan to try to extract any sort of version constraints, external dependencies, flags, etc. found in `CMakeLists.txt`, add them to the `package.py` as comments, and let the user implement the details.

## Package naming conventions

In order to find/name the Spack package corresponding to a python package from PyPI or GitHub, we follow the general Spack convention that the python package `my-package` will be called `py-my-package` in Spack.
