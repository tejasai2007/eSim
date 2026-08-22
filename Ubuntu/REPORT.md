# eSim – Ubuntu 25.04 Support Report

This report documents the issues faced while installing **eSim** and its dependency **nghdl** on Ubuntu 25.04, along with the fixes implemented.

---

## 🔧 nghdl

### Issue 1: Unsupported LLVM Version

* **Component / Context:** `nghdl` / LLVM dependency
* **Impact:** Prevents GHDL from being configured and built successfully on Ubuntu 25.04.
* **Description:** Ubuntu 25.04 provides LLVM 20.1 as the newer LLVM version. However, the GHDL version used by eSim does not support LLVM 20.1, resulting in compatibility issues during the GHDL installation process.
* **Root Cause Analysis:** The existing `nghdl` installer assumes compatibility with the LLVM version available in the supported Ubuntu releases. Ubuntu 25.04 introduces LLVM 20.1, which is not supported by the GHDL version used by eSim.
* **Applied Fix / Workaround:** Modified the installer to install and use LLVM 18.1 instead of LLVM 20.1.

---

### Issue 2: Incorrect LLVM Configuration Path in InstallGHDL

* **Component / Context:** `nghdl` / GHDL build configuration
* **Impact:** Prevents GHDL from being configured correctly when building from source.
* **Description:** The GHDL configuration step uses `/usr/bin/llvm-config`, assuming that it points to the required LLVM version. On Ubuntu 25.04, the required LLVM 18 configuration executable is available as `/usr/bin/llvm-config-18`.
* **Root Cause Analysis:** The existing configuration command assumes a generic `llvm-config` executable and does not explicitly select the supported LLVM version.
* **Applied Fix / Workaround:** Updated the GHDL configuration command from:

```bash
./configure --with-llvm-config=/usr/bin/llvm-config
```

to:

```bash
./configure --with-llvm-config=/usr/bin/llvm-config-18
```

This explicitly directs GHDL to use LLVM 18.1.

---

### Issue 3: Deprecated GTK Canberra Package

* **Component / Context:** `nghdl` / System GUI dependencies
* **Impact:** Causes dependency installation to fail on Ubuntu 25.04.
* **Description:** The installer attempts to install `libcanberra-gtk-module`, which is no longer available in Ubuntu 25.04. This causes APT to report that the package has no installation candidate.
* **Root Cause Analysis:** Ubuntu 25.04 no longer provides the legacy GTK2-based `libcanberra-gtk-module` package in the expected repositories, while the GTK3 variant remains available.
* **Applied Fix / Workaround:** Modified the installer dependency list to remove:

```text
libcanberra-gtk-module
```

and retain:

```text
libcanberra-gtk3-module
```

---

## 🔧 eSim

### Issue 4: Unsupported Ubuntu 25.04 Version in Main Installer

* **Component / Context:** `install-eSim.sh`
* **Impact:** Prevents eSim from being installed on Ubuntu 25.04.
* **Description:** The main eSim installer does not recognize Ubuntu 25.04 as a supported operating system version. As a result, the installation process cannot select the appropriate configuration for the new Ubuntu release.
* **Root Cause Analysis:** Ubuntu 25.04 was not included in the existing Ubuntu version handling logic, which supported earlier Ubuntu releases such as Ubuntu 24.04.
* **Applied Fix / Workaround:** Added Ubuntu 25.04 support to `install-eSim.sh` and introduced a dedicated Ubuntu 25.04 installation script.

---

### Issue 5: Dedicated Ubuntu 25.04 Installation Script

* **Component / Context:** `install-eSim-scripts/install-eSim-25.04.sh`
* **Impact:** Provides a dedicated installation path for eSim on Ubuntu 25.04 and avoids dependency conflicts associated with the existing Ubuntu 24.04 installer.
* **Description:** A new installer script was created specifically for Ubuntu 25.04 based on the existing `install-eSim-24.04.sh` implementation.
* **Root Cause Analysis:** Ubuntu 25.04 introduces package and dependency changes that require version-specific handling rather than relying entirely on the Ubuntu 24.04 installation logic.
* **Applied Fix / Workaround:** Created:

```text
install-eSim-scripts/install-eSim-25.04.sh
```

The script retains the common installation flow from the Ubuntu 24.04 version while applying Ubuntu 25.04-specific package and repository handling.

---

### Issue 6: KiCad Dependency Conflict on Ubuntu 25.04

* **Component / Context:** `install-eSim-25.04.sh` / KiCad installation
* **Impact:** Installing the latest available KiCad package can result in dependency resolution failures on Ubuntu 25.04.
* **Description:** The latest KiCad package available through the configured repository introduces dependency requirements that are not satisfied correctly on Ubuntu 25.04, including a dependency on `libgit2-1.8`.
* **Root Cause Analysis:** The latest KiCad package is not compatible with the dependency versions available in the Ubuntu 25.04 environment used for the eSim installation.
* **Applied Fix / Workaround:** Modified the `installKicad` function in the Ubuntu 25.04 installer to install a known compatible KiCad version instead of selecting the latest package.

The installer explicitly installs:

```bash
kicad=8.0.8+dfsg-1
```

instead of installing the latest available KiCad version.

---

### Issue 7: KiCad PPA Configuration for Ubuntu 25.04

* **Component / Context:** `install-eSim-25.04.sh` / KiCad repository configuration
* **Impact:** Ensures that the required KiCad 8 packages can be retrieved during eSim installation.
* **Description:** The Ubuntu 25.04 installer requires a KiCad repository from which the compatible KiCad 8 package can be installed.
* **Root Cause Analysis:** The Ubuntu 25.04 installation path was not previously configured with the KiCad PPA required by the eSim installation process.
* **Applied Fix / Workaround:** Configured the Ubuntu 25.04 installer to use:

```text
ppa:kicad/kicad-8.0-releases
```

This is the same KiCad PPA used by the Ubuntu 24.04 installation path, while the Ubuntu 25.04 script additionally pins KiCad to the compatible version:

```text
8.0.8+dfsg-1
```

---

## 🔧 Installer Improvements

### Issue 8: KiCad Installation Control Flow

* **Component / Context:** `installer.sh` / `installKicad` function
* **Impact:** An existing KiCad installation can prematurely terminate the complete eSim installation process.
* **Description:** When KiCad is already installed, the `installKicad` function can terminate the parent installer instead of simply returning from the function. This prevents subsequent components such as Ngspice and the eSim GUI from being installed.
* **Root Cause Analysis:** Using `exit 0` inside a Bash function terminates the entire shell process rather than only terminating the function.
* **Applied Fix / Workaround:** Replaced the relevant:

```bash
exit 0
```

statements with:

```bash
return 0
```

This allows the installer to continue executing the remaining installation steps after detecting an existing KiCad installation.

---

## 🔧 Repository Configuration

### Issue 9: Launchpad API Connection Timeout

* **Component / Context:** `installer.sh` / `add-apt-repository`
* **Impact:** Can cause the installer to terminate when Launchpad is unreachable or network requests time out.
* **Description:** `add-apt-repository` uses Launchpad API requests during PPA configuration. Network restrictions or temporary unavailability of `api.launchpad.net` can cause the request to hang or fail, triggering the installer's error handling.
* **Root Cause Analysis:** The existing PPA setup does not impose a sufficiently short timeout or provide a fallback repository configuration when Launchpad API requests fail.
* **Applied Fix / Workaround:** Wrapped the `add-apt-repository` command with a timeout and added fallback handling. If the PPA cannot be added normally, the installer can configure the KiCad repository manually and continue with the installation.

---

### Issue 10: Incorrect KiCad PPA OpenPGP Signing Key

* **Component / Context:** APT Package Manager / KiCad repository setup
* **Impact:** Causes `apt update` to fail repository signature verification and prevents KiCad packages from being retrieved.
* **Description:** APT reported that the KiCad repository required the public key:

```text
NO_PUBKEY 245D5502FAD7A805
```

However, the installer attempted to retrieve a different hard-coded key:

```text
FDA8D928A0C84D4616F6989D327B83B927EE8948
```

As a result, the repository could not be authenticated correctly.

* **Root Cause Analysis:** The fallback KiCad repository configuration used an incorrect or outdated OpenPGP key instead of the key required by the repository.
* **Applied Fix / Workaround:** Updated the fallback repository configuration to retrieve the correct KiCad signing key and store it in:

```text
/etc/apt/keyrings/kicad.gpg
```

The repository is then configured using:

```text
signed-by=/etc/apt/keyrings/kicad.gpg
```

This associates the KiCad repository with its dedicated signing key and allows APT to verify the repository metadata correctly.
