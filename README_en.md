# CANN Community Spack Package Repository

English | [简体中文](./README.md)

## 📦 Overview

This repository manages the collection of Spack packages maintained by the CANN community (such as cann-toolkit, cann-ops, and so on). The core files are Spack package definition files (`package.py`), which need to be used with the [Spack package manager](https://gitcode.com/GitHub_Trending/sp/spack).
The package.py files describe the versions, dependencies, and build and packaging instructions of each CANN open-source component, making it easy to install the CANN environment uniformly through the Spack package manager.

> Compatibility note: The package.py files in this repository use the `spack_repo` package namespace introduced by Spack v1.0, and require **Spack v1.0.0 or later** (the latest stable version is recommended).

## Scenarios

* Spack is a flexible package manager designed specifically for high-performance computing (HPC) and scientific computing. It supports automatic dependency resolution, download, compilation, and installation, enables you to build complex software stacks locally, and supports multiple versions coexisting without interfering with each other.
* After binding this repository, spack allows you to use the spack install command to quickly install CANN components, automatically resolve and download the dependency software required by the components at runtime, and build an operator development and running environment with one click. For detailed steps, refer to [Quick Start](#quick-start).

## 🏗️ Repository Structure

```text
*Repository root*/
├── packages/               # *All package.py files*
│   ├── cann-project1/           # *Package definition of project 1*
│   │   └── package.py
│   ├── cann-project2/           # *Package definition of project 2*
│   │   └── package.py
│   └── ...
├── repo.yaml            # *Spack repository configuration*
├── spack-repo-index.yaml
└── README.md
```

## 🚀Quick Start

### 1. Add this repository to the Spack package manager

```bash
# Clone the repository
git clone --depth=1 https://gitcode.com/cann/cann-spack-package.git
spack repo add {*repository_local_absolute_path*}
```

You can also manually edit `~/.spack/repos.yaml`, add the following entry to the existing `repos` mapping (keep the existing repository entries), and replace the example path with the local absolute path of the repository:

```yaml
repos:
  cann-spack-package: "/absolute/path/to/cann-spack-package"
```

### 2. View available software packages

```bash
spack list |grep cann-
```

### 3. Install a software package (taking cann-toolkit@8.5.0 as an example)

```bash

# Create and activate an environment
spack env create cann-env
spack env activate cann-env

# Install the latest version
spack add cann-toolkit
spack install

# Install a specific version
spack add cann-toolkit@8.5.0
spack install cann-toolkit

# View package information
spack info cann-toolkit
```

## 📝 Adding a New Package

### 1. Create a package definition

```bash
# Create the project directory
mkdir -p packages/{*project_name*}
touch packages/{*project_name*}/package.py
```

### 2. Write a package.py template

```python
from spack.package import *

class {*project_name_in_upper_camel_case*}(Package):
    """{*brief_project_description*}"""

    homepage = "{*project_homepage_url*}"
    url = "{*source_code_download_url*}"
    git = "{*git_repository_url*}"

    # Version definitions
    version("main", branch="main")
    version("{*version_number*}", tag="{*tag_name*}", sha256="{*sha256_value*}")

    # Dependencies
    depends_on("{*dependency_package_name*}")
    depends_on("{*dependency_package_name*}@{*version_range*}")
    depends_on("{*dependency_package_name*}+{*variant*}")

    # Variant options
    variant("{*variant_name*}", default=True, description="{*variant_description*}")

    # Build phases
    def setup_build_environment(self, env):
        pass

    def configure_args(self):
        args = []
        if "+{*variant*}" in self.spec:
            args.append("--enable-{*feature*}")
        return args

    def install(self, spec, prefix):
        # Installation logic
        configure("--prefix=" + prefix, *self.configure_args())
        make()
        make("install")
```

## ❓ FAQ

### What if installation fails?

- View detailed logs: `spack install -v {*package_name*}`
- View existing build logs: `spack logs {*package_name*}`. For packages whose installation failed and that are not yet installed, you need to keep the build staging directory and the log files in it, or directly open the log path output when the installation fails.
  For installed packages, the build logs saved in the installation directory are read.
  This command outputs the complete logs to standard output; if the logs are long, use `spack logs {*package_name*} | less` to view them page by page.
- Troubleshoot in the same build environment: `spack build-env {*package_name*} bash`
- Verify that the dependencies are satisfied: `spack spec {*package_name*}`

### How to update an existing package?

Directly edit the corresponding `package.py` file and submit a PR.

### Commonly used spack commands

```bash
# View the current environment list:
spack env list

# Create an environment: environments managed by spack are isolated from each other and are associated with software packages in the form of links
spack env create <env-name>

# Activate an environment: the currently active environment is shown in green, and spack commands apply to the currently active environment regardless of your location
spack env activate <env-name>

# View the software packages introduced into the current environment: if not run in a specific environment, it lists all installed packages
spack find                              # List all packages
spack find -L                           # Display the full hash
spack find <package-name>               # Filter by package name; list all packages if not specified
spack find --deps <package-name>        # Display the dependency tree of the package
spack find --explicit <package-name>    # Display manually (explicitly) installed top-level packages; abbreviation: -e
spack find -p <package-name>            # Display the full installation path
spack find -lv <package-name>           # Display the full hash and variant information

# Add a software package to the current environment:
spack add <package-name>                # Also supports spec syntax to specify the version, variant, compiler, and so on

# Remove a software package from the current environment: spack does not delete the package; it only removes the dependency between the current environment and the package
spack remove <package-name>

# Uninstall a software package: spack can uninstall a package only when no spack environment depends on it; this uninstalls the locally installed package. Use with caution
spack uninstall <package-name>

# Delete a spack environment: physically deletes files. Use with caution
spack env remove <env-name>

# Deactivate the current environment:
spack env deactivate

# Search for software packages supported by spack
spack list <package-name>
spack list 'py-*'        # List all Python packages
spack list -d 'mpi'      # Search for mpi in descriptions

# View available version numbers
spack versions <package-name>

# Clear the spack build cache:
spack clean
spack clean --all   # Clear all old source code, old build records, and caches. Use with caution

# View the information of the current software package: view all supported versions of the package; spack tends to prefer the latest version by default
spack info <package-name>

# Install a software package; spack automatically selects the latest version
spack install                                                   # Install all uninstalled packages in the current environment
spack install <package-name>                                    # Specify a specific package name
spack install <package-name>@1.12.0%gcc@11.4.0                  # Specify the version and compiler version with spec syntax
spack install <package-name>+mpi+fortran ^openmpi@4.1           # Specify variants with spec syntax
spack install <package-name1> <package-name2> <package-name3>   # Install multiple packages at the same time
spack -k install                                                # Skip security authentication during installation. Use with caution
spack install --verbose                                         # Output detailed build logs; abbreviation: -v
spack install --no-checksum                                     # Skip the SHA256 checksum verification during installation. Use with caution

# Concretize the current environment: spack by default prefers to reuse packages installed locally, even if a newer version is available and meets the dependency requirements, unless the local package no longer meets the dependency requirements
spack concretize

# Download the package source code from the remote end to the local environment and register it as a development package: otherwise, the remote files referenced by spack are treated as temporary cache files and cleared by spack clean
spack develop <package-name>

# Register local source code in the activated Spack environment
git clone <git-path> /path/to/source
# Use an absolute path to prevent Spack from resolving the source location to a subdirectory of the environment directory
spack develop --no-clone --path /path/to/source <package-name>

# Resolve the dependency information of the software package:
spack spec <package-name>

# If the git repository has updates, this command synchronizes them based on the remote repository address and branch configured in repos.yaml
spack repo update <repo name>

# Locate the installation location of the software package:
spack location -i <package-name>

# View the compiler configuration:
spack compilers                                                 # View all supported compilers; same as spack compiler list
spack compiler add /path/to/compiler/bin                        # Add a compiler manually

# Scan and register locally installed software as external packages
spack external find

# View the spack version to verify the installation:
spack --version

# Edit spack configuration: vim opens automatically
spack config edit config
spack config edit packages
```

## 🔗 Related Links

- [Security Statement](SECURITY_en.md)
- [Spack official documentation](https://spack.readthedocs.io/)
- [Spack tutorial](https://spack-tutorial.readthedocs.io/)
- [Community website](https://gitcode.com/cann)

---
