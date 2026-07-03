# BPM Commands Reference

Complete reference for all BPM (Build and Package Manager) commands.

---

## Table of Contents

- [Commands](#commands)
- [Command Details](#command-details)
- [Environment Variables](#environment-variables)
- [Return Codes](#return-codes)
- [See Also](#see-also)

---

## Commands

BPM (Build and Package Manager) provides the following commands:

| Command | Description |
|---------|-------------|
| `bpm new` | Initialize a new Orix package in the current directory |
| `bpm build` | Build the project (compile and create binaries) |
| `bpm doc` / `bpm d` | Build project documentation |
| `bpm run` | Run the project in Oricutron emulator |
| `bpm list` | List all installed packages and dependencies |
| `bpm add <package>@<version>` | Add a dependency to the project's manifest file |
| `bpm remove <package>` | Remove a dependency from the project's manifest file |
| `bpm install` | Install all dependencies listed in the manifest file |
| `bpm search <package>` | Search for a package in the repository |
| `bpm publish` | Publish the current package to the repository |
| `bpm unpublish` | Remove a published package from the repository |
| `bpm plugins` | Manage plugins |
| `bpm config` | Manage configuration parameters |
| `bpm package` | Create a package (.tgz) from the built project |
| `bpm addsrc <folder>` | Add a source folder to the build manifest |
| `bpm update` | Update all dependencies and plugins to their latest versions |

---

## Command Details

### `bpm new`

Initialize a new Orix package in the current directory. This command creates a new project structure with the necessary configuration files.

**Usage:**
```bash
bpm new
```

---

### `bpm build`

Build the project. Compiles all source files and creates the output binaries in the build folder.

**Usage:**
```bash
bpm build
```

**Options:**
- The build process respects the `enable_build` setting in `bpm.tml`

---

### `bpm doc` or `bpm d`

Build project documentation. Uses mkdocs by default or the tool specified in the `web_doc_command` parameter of your `bpm.tml` file.

**Usage:**
```bash
bpm doc
# or
bpm d
```

**Note:** The documentation command is defined in your project's `bpm.tml` file with the `web_doc_command` parameter.

---

### `bpm run`

Run the project in Oricutron emulator. Uses the configuration from `oricutron_path` and `oricutron_replace_autoboot_run` parameters.

**Usage:**
```bash
bpm run
```

**Options:**
- `--bin <binary>`: Specify which binary to run
- `--verbose`: Enable verbose output

**Example:**
```bash
bpm run --bin myapp
bpm run --verbose
```

**Note:** Requires Oricutron to be installed and configured (see `oricutron_path` in configuration files).

---

### `bpm list`

List all installed packages and dependencies for the current project.

**Usage:**
```bash
bpm list
```

---

### `bpm add <package>@<version>`

Add a dependency to the project's manifest file (`bpm.tml`). The dependency will be listed in the `[dependencies]` section.

**Usage:**
```bash
bpm add <package>@<version>
```

**Example:**
```bash
bpm add orixsdk@2023.3.0
bpm add curl@2024.1
```

**Note:** After adding a dependency, run `bpm install` to download and install it.

---

### `bpm remove <package>`

Remove a dependency from the project's manifest file.

**Usage:**
```bash
bpm remove <package>
```

**Example:**
```bash
bpm remove orixsdk
```

---

### `bpm install`

Install all dependencies listed in the manifest file (`[dependencies]` section of `bpm.tml`). This will download the specified versions of each dependency and install them in the `~/.bpm/plugins/` directory.

**Usage:**
```bash
bpm install
```

---

### `bpm search <package>`

Search for a package in the Orix repository.

**Usage:**
```bash
bpm search <package>
```

**Example:**
```bash
bpm search orixsdk
```

---

### `bpm publish`

Publish the current package to the Orix repository (repo.orix.oric.org).

**Usage:**
```bash
bpm publish
```

**Options:**
- `pathtgz <filename>`: Specify the .tgz file to publish
- `--alpha`: Publish to alpha repository instead of stable

**Example:**
```bash
bpm publish
bpm publish pathtgz mypackage-1.0.0.tgz
bpm publish --alpha
```

**Note:** Requires `BPM_PUBLISH_KEY` environment variable to be set. To get a publish key, send an email to jede[at]oric[dot]org.

---

### `bpm unpublish`

Remove a published package from the repository.

**Usage:**
```bash
bpm unpublish
```

**Options:**
- `--alpha`: Unpublish from alpha repository instead of stable

**Example:**
```bash
bpm unpublish
bpm unpublish --alpha
```

---

### `bpm plugins`

Manage BPM plugins. Plugins extend BPM functionality with additional features.

**Available plugins:**
- `md2hlp`: Build markdown into hlp file (text mode)
- `orixsdk`: Useful ca65 macro for Orix and reloc binary (Mandatory for Orix projects)
- `asm_bin_tpl`: Assembly binary template for Orix
- `asm_rom_tpl`: Assembly ROM template for Orix
- `github_action`: Template for github action
- `generatedoc`: Tool to comment source code and generate markdown

**Subcommands:**
- `bpm plugins list`: List all available plugins and their installation status
- `bpm plugins install <plugin>`: Install a specific plugin
- `bpm plugins update`: Update all plugins to their latest versions

**Usage:**
```bash
bpm plugins list
bpm plugins install orixsdk
bpm plugins update
```

---

### `bpm config`

Manage configuration parameters for both main and project settings.

**Subcommands:**
- `bpm config set main <parameter> <value>`: Set a main configuration parameter
- `bpm config set project <parameter> <value>`: Set a project configuration parameter
- `bpm config add project <type>`: Add a project configuration section

**Usage:**
```bash
bpm config set main oricutron_path /usr/local/bin/oricutron
bpm config set project name myproject
bpm config set project version 1.0.0
bpm config add project binary
```

**Main configuration parameters:**
- `oricutron_path`: Path to Oricutron emulator binary
- `oricutron_replace_autoboot_run`: Enable/disable autoboot replacement
- `default_rom_oricutron_for_code`: Default ROM slot for code projects
- `default_orixsdk_version`: Default orixsdk plugin version
- `default_asm_bin_tpl_version`: Default asm_bin_tpl plugin version
- `default_asm_rom_tpl_version`: Default asm_rom_tpl plugin version
- `default_github_action_version`: Default github_action plugin version
- `default_kernel_version`: Default kernel version
- `default_generatedoc_version`: Default generatedoc plugin version

**Project configuration parameters:** See [bpm_tml.md](bpm_tml.md) for complete list.

---

### `bpm package`

Create a package (.tgz) from the built project. This package can then be published or distributed.

**Usage:**
```bash
bpm package
```

**Note:** The package type is defined in `bpm.tml` with the `packagetype` parameter (default: tgz).

---

### `bpm addsrc <folder>`

Add a source folder to the build manifest. This allows you to include additional directories in the build process.

**Usage:**
```bash
bpm addsrc <folder>
```

**Example:**
```bash
bpm addsrc tests
bpm addsrc lib
```

**Note:** Added folders will appear in the `[srcfolders]` section of `bpm.tml`.

---

### `bpm update`

Update all dependencies and plugins to their latest versions.

**Usage:**
```bash
bpm update
```

**Options:**
- `--force-update`: Force the update even if already up to date
- `--replace-for-new-project`: When used with `--force-update`, install plugin versions for new projects

**Example:**
```bash
bpm update
bpm update --force-update
bpm update --force-update --replace-for-new-project
```

---

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `BPM_PUBLISH_KEY` | Required for publishing packages to repo.orix.oric.org | Yes (for publish) |

**To get a publish key:** Send an email to jede[at]oric[dot]org

---

## Return Codes

| Code | Description |
|------|-------------|
| `0` | Success |
| `1` | Error (build failed, command not found, configuration error, etc.) |

---

## See Also

- [bpm_tml.md](bpm_tml.md) - Project configuration file (`bpm.tml`) reference
- [bpm_tml_main.md](bpm_tml_main.md) - Main configuration file (`~/.bpm/bpm`) reference
- [Installation Guide](installation.md)
- [Getting Started](getting_started.md)
