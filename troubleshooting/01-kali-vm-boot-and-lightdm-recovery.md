# Kali VM Boot Failure and LightDM Recovery

> **Incident log:** 01\
> **Environment:** Kali Linux running in Oracle VirtualBox\
> **Area:** Linux troubleshooting, X11/XKB, display manager, APT and
> `dpkg`\
> **Status:** Desktop recovered; package dependency conflict repaired\
> **Last updated:** 23 December 2026

------------------------------------------------------------------------

## 1. Incident Summary

After the Windows host ran critically low on free disk space, the Kali
virtual machine stopped reaching its graphical desktop. VirtualBox
displayed storage-related errors, including:

-   `VERR_DISK_FULL`
-   `BLKCACHE_IOERR`

After a subsequent boot, Kali displayed its boot logo and then reached a
black screen with a blinking cursor. The text console (TTY) was still
accessible.

The investigation established that the Kali root filesystem was **not
full** and its inode usage was also not exhausted. The important Xorg
log error was:

``` text
XKB: Couldn't open rules file
/usr/share/X11/xkb/rules/evdev
XKB: Failed to load keymap.
Keyboard initialization failed.
Fatal server error:
Failed to activate virtual core keyboard
```

The package database reported `xkb-data` as installed, but the required
`evdev` rules file was missing. The cached `xkb-data` package was
reinstalled manually with `dpkg`. After restoring the file, LightDM was
reset and restarted, and the graphical desktop returned.

A separate APT/dpkg conflict involving two packages that provided
PyInstaller hook files was also repaired during the same maintenance
session.

### Outcome

-   The missing XKB rules file was restored.
-   LightDM started successfully after its failed-start limit was reset.
-   The Kali graphical desktop returned.
-   The PyInstaller hooks package conflict was repaired.
-   `dpkg --audit` returned no output after the repair.

**Important distinction:** The missing XKB rules file was the immediate,
observed reason Xorg could not initialise its virtual keyboard. The
original reason that file disappeared was not established. The Windows
host's low disk space and VirtualBox storage errors may have contributed
to interrupted writes, but that connection was not proven. A `vmwgfx`
warning was also present in the logs, but it was not established as the
cause of this incident.

------------------------------------------------------------------------

## 2. System and Environment

  -----------------------------------------------------------------------
  Item                                Observed information
  ----------------------------------- -----------------------------------
  Guest OS                            Kali Linux

  Virtualisation                      Oracle VirtualBox

  Host OS                             Windows

  Display manager                     LightDM

  Display server                      Xorg

  Shell                               Zsh

  Root filesystem                     Approximately 79 GB total

  Root filesystem usage during        Approximately 23 GB used, later
  investigation                       about 55 GB available

  Inode usage                         Approximately 9%

  Relevant package                    `xkb-data`

  Package manager                     APT with dpkg
  -----------------------------------------------------------------------

The figures above are the values observed during this incident, not
universal Kali defaults.

------------------------------------------------------------------------

## 3. Symptoms and Initial Observations

### 3.1 Host storage pressure

The Windows host's C: drive was nearly full:

-   Total capacity shown: approximately 447 GB
-   Used: approximately 443 GB
-   Free: approximately 3.91 GB

After the laptop was shut down and reopened, the displayed free space
increased to approximately 21.1 GB. The exact reason for that increase
was not identified.

The Windows storage breakdown also showed large folders or applications,
including Downloads, LM Studio, `Major_critd`, Support, PyCharmProjects
and `.vscode`.

A duplicate Kali package/archive in the Windows Downloads folder was
deleted. There was no evidence that this file was an installed
VirtualBox VM disk or that deleting it caused the Kali boot problem. The
VM's actual virtual disk and project files should not be deleted as part
of ordinary Downloads cleanup.

### 3.2 VirtualBox errors

VirtualBox displayed:

``` text
VERR_DISK_FULL
BLKCACHE_IOERR
```

These messages indicated a host-side virtual storage or block-cache
write problem. They were important clues, but they did not by themselves
identify the later Xorg failure inside Kali.

### 3.3 Guest boot behaviour

Kali showed its boot logo and then a black screen with a blinking
cursor. We switched to a text console to continue diagnosing the guest
OS without relying on the graphical desktop.

------------------------------------------------------------------------

## 4. Recovery Procedure: Accessing the TTY

### Step 1 --- Switch to a text console

**Keys used:**

``` text
Ctrl + Alt + F2
```

A different function key such as `F3` was also tried.

**What this does:**\
Linux virtual terminals (VTs) provide text-based login sessions separate
from the graphical desktop. Switching to a TTY lets an administrator log
in and run diagnostic commands even when the display manager or desktop
session is broken.

**Why it was needed:**\
The graphical session was unavailable, but the operating system was
still booting far enough to provide a text console. This gave us a way
to inspect files, services and packages.

**Expected result:**\
A text login prompt. Log in with the Kali account before running the
commands below.

------------------------------------------------------------------------

## 5. Filesystem and Resource Checks

Before changing packages or graphics configuration, we checked whether
the guest filesystem itself had run out of space.

### Step 2 --- Check filesystem space

``` bash
df -h
```

**What it checks:**\
Displays mounted filesystems and their capacity, used space, available
space and mount points. `-h` formats sizes in human-readable units such
as GB and MB.

**Why it was needed:**\
A full guest filesystem can prevent applications, services and package
operations from writing files. Since the host had reported disk-space
errors, we needed to determine whether Kali's own root filesystem was
also full.

**Observed result:**\
The root filesystem was approximately 79 GB in size, with around 23 GB
used and roughly 52 GB available at the time of the initial check. A
later package-repair output showed approximately 55.1 GB available.

**Conclusion:**\
The Kali root filesystem was not full. The VirtualBox storage error on
the Windows host and the guest's current filesystem capacity were
separate things to investigate.

### Step 3 --- Check inode availability

``` bash
df -i
```

**What it checks:**\
Displays inode usage for mounted filesystems. An inode stores filesystem
metadata about a file or directory. A filesystem can run out of inodes
even when it still has free disk space.

**Why it was needed:**\
A system can fail to create files when it has exhausted its inodes.
Checking only `df -h` would not rule that out.

**Observed result:**\
Inode usage was approximately 9%.

**Conclusion:**\
Inode exhaustion was not the cause.

------------------------------------------------------------------------

## 6. Display Manager Investigation

### Step 4 --- Inspect LightDM service status

``` bash
systemctl status display-manager
```

**What it checks:**\
Shows the status of the system's configured display-manager service. On
this Kali installation, the display manager was LightDM.

**Why it was needed:**\
The black screen suggested that the graphical login service might not
have started or might have crashed. This command helped establish
whether the display manager was running.

**Observed result:**\
LightDM was failed, with a status similar to:

``` text
Result: start-limit-hit
```

**Meaning of `start-limit-hit`:**\
Systemd had observed repeated failed starts and stopped trying to
restart the service automatically for the time being. It does not, by
itself, explain why LightDM failed; the underlying service or Xorg logs
must be inspected.

### Step 5 --- Inspect display-manager logs

``` bash
journalctl
```

**What it does:**\
Displays entries from the systemd journal, which stores logs from system
services and the kernel.

**Why it was needed:**\
The service status showed that LightDM had failed, but we needed more
detail about the failure. The journal showed LightDM attempting to
launch the X server and the X server exiting with an error.

**Observed findings:**\
The logs showed LightDM trying to launch Xorg, followed by the X server
exiting with return code 1. This narrowed the investigation from a
general desktop problem to an Xorg startup failure.

> The command was run without additional filters during the
> investigation. For a future incident, a narrower command such as
> `journalctl -u lightdm -b` can make the current-boot LightDM log
> easier to inspect. That filtered command is a useful follow-up, not a
> command confirmed as run during this incident.

### Step 6 --- Inspect Xorg's error output

The Xorg log contained the following fatal error:

``` text
XKB: Couldn't open rules file
/usr/share/X11/xkb/rules/evdev
XKB: Failed to load keymap.
Keyboard initialization failed.
Fatal server error:
Failed to activate virtual core keyboard
```

**What this tells us:**

-   XKB is the X Keyboard Extension, which provides keyboard layout and
    keymap handling for Xorg.
-   Xorg attempted to load the `evdev` rules file.
-   The file could not be opened at the expected path.
-   Xorg failed to initialise its virtual core keyboard.
-   The X server terminated, preventing LightDM from presenting the
    graphical login screen.

**Why it mattered:**\
This was the strongest direct evidence of the immediate failure. Rather
than changing random VirtualBox graphics settings, we investigated why
the required XKB file was unavailable.

------------------------------------------------------------------------

## 7. Checking the Missing XKB File and Package

### Step 7 --- Check whether the expected file exists

``` bash
ls -l /usr/share/X11/xkb/rules/evdev
```

**What it checks:**\
`ls` lists a filesystem path. `-l` requests a detailed listing,
including file permissions, ownership, size and modification
information.

**Why it was needed:**\
The Xorg log named this exact path. We checked whether the file was
actually present.

**Observed result:**\
The file was missing.

### Step 8 --- Check which package owns the file

``` bash
dpkg -S /usr/share/X11/xkb/rules/evdev
```

**What it checks:**\
Searches dpkg's installed-package file database for the package that
claims ownership of a given path.

**Why it was needed:**\
If a package owns the missing file, reinstalling that package is usually
safer than manually creating a replacement file. This command helps
identify the package responsible for the path.

**Observed result:**

``` text
no path found matching pattern
```

**Interpretation:**\
The installed dpkg file database did not identify an owning package for
that exact path. This did not prove which event caused the file to
disappear.

### Step 9 --- Check the installed state of `xkb-data`

The package status was inspected and showed:

``` text
ii  xkb-data  2.48-1  all
```

**How to read the status:**

-   `ii` indicates that dpkg considered the package installed.
-   `xkb-data` is the package name.
-   `2.48-1` is the observed installed version.
-   `all` indicates an architecture-independent package.

**Why it was needed:**\
The file was missing even though the package was recorded as installed.
That suggested the package's installed files might be incomplete or
inconsistent with the package database.

------------------------------------------------------------------------

## 8. First Repair Attempt: Reinstall Through APT

### Step 10 --- Attempt to reinstall `xkb-data`

``` bash
sudo apt install --reinstall xkb-data
```

**What it does:**\
- `sudo` runs the command with administrative privileges. -
`apt install` asks APT to install a package. - `--reinstall` requests
reinstallation even if APT considers the package already installed. -
`xkb-data` is the package being repaired.

**Why it was needed:**\
Reinstalling the package should restore files that belong to it,
including the missing XKB rules, if the package installation can
complete normally.

**Observed result:**\
The operation was blocked by an unrelated unresolved PyInstaller
dependency conflict. APT could not complete the requested reinstall
while the package state was inconsistent.

**Lesson:**\
A failed repair command can expose a second package-management problem.
We did not try to work around it by manually fabricating the missing
`evdev` file. Instead, we inspected the package cache and repaired the
package using the available package archive.

------------------------------------------------------------------------

## 9. Restore `xkb-data` from the Local APT Cache

### Step 11 --- Inspect cached package archives

``` bash
ls /var/cache/apt/archives
```

**What it checks:**\
Lists package archive files cached locally by APT.

**Why it was needed:**\
The normal APT reinstall was blocked. We checked whether the exact
`xkb-data` package archive was already present on the Kali VM, so it
could be installed directly without first downloading it.

**Observed result:**\
The cache contained:

``` text
xkb-data_2.48-1_all.deb
```

### Step 12 --- Install the cached package archive

``` bash
sudo dpkg -i /var/cache/apt/archives/xkb-data_2.48-1_all.deb
```

**What it does:**

-   `sudo` runs dpkg with administrative privileges.
-   `dpkg` is the lower-level Debian package manager.
-   `-i` installs a local `.deb` package archive.
-   The final argument is the exact cached package archive.

**Why it was needed:**\
APT's reinstall attempt could not proceed because of the separate
PyInstaller dependency issue. The cached archive allowed us to reinstall
`xkb-data` directly.

**Observed result:**

``` text
Unpacking xkb-data (2.48-1) ...
Setting up xkb-data (2.48-1) ...
```

**Conclusion:**\
The package was unpacked and configured successfully.

### Step 13 --- Verify that the missing file has returned

``` bash
ls -l /usr/share/X11/xkb/rules/evdev
```

**What it checks:**\
Checks the same path that Xorg previously reported as missing.

**Why it was needed:**\
A successful package-install message is useful, but checking the exact
file verifies that the resource needed by Xorg is present again.

**Observed result:**\
The file listing succeeded. The missing XKB rules file had been
restored.

------------------------------------------------------------------------

## 10. Recover LightDM and the Graphical Desktop

### Step 14 --- Clear LightDM's systemd failed-start state

``` bash
sudo systemctl reset-failed lightdm
```

**What it does:**\
Clears the recorded failed state and the start-limit counter for the
specified systemd service.

**Why it was needed:**\
Earlier, LightDM had reached `start-limit-hit` after repeated failed
starts. Even after restoring the missing XKB file, systemd's
failed-start limit could prevent another automatic start. Resetting the
failed state allows a fresh start attempt.

**Important:**\
This command does not repair LightDM or Xorg. It only clears systemd's
failure tracking. The missing XKB file had to be restored first.

### Step 15 --- Restart LightDM

``` bash
sudo systemctl restart lightdm
```

**What it does:**\
Asks systemd to restart the LightDM service.

**Why it was needed:**\
After the missing keyboard rules were restored and the failed-start
state was cleared, LightDM needed to launch Xorg again.

**Observed result:**\
The Kali graphical desktop returned.

```{=html}
<details>
```
```{=html}
<summary>
```
Recovery checkpoint
```{=html}
</summary>
```
At this point, the immediate graphical boot issue was resolved:

1.  The Xorg log identified the missing XKB `evdev` rules file.
2.  The cached `xkb-data` archive was reinstalled.
3.  The file was verified as present.
4.  LightDM's failed-start state was reset.
5.  LightDM was restarted.
6.  The desktop appeared again.

```{=html}
</details>
```

------------------------------------------------------------------------

## 11. Separate Package-Management Issue: PyInstaller Conflict

While checking and repairing the package state, APT reported an
unresolved dependency involving PyInstaller.

### 11.1 Initial dependency error

The package state included:

  Package                               Observed version / state
  ------------------------------------- ----------------------------------------
  `pyinstaller`                         `6.22.2+ds-3`
  `python3-pyinstaller`                 `6.22.2+ds-3`
  `python3-pyinstaller-hooks-contrib`   `2025.1-0kali1`
  APT's proposed replacement            `pyinstaller-hooks-contrib` `2026.8-1`

The package `python3-pyinstaller` depended on
`pyinstaller-hooks-contrib`, which APT wanted to install. However,
installation failed because the new package attempted to overwrite a
file already owned by the older package:

``` text
trying to overwrite
'/usr/lib/python3/dist-packages/_pyinstaller_hooks_contrib/__init__.py',
which is also in package python3-pyinstaller-hooks-contrib (2025.1-0kali1)
```

**What this means:**\
Two differently named packages claimed ownership of the same installed
path. dpkg refused to overwrite the file because doing so could leave
package ownership records inconsistent.

### Step 16 --- Inspect reverse dependencies of the old hooks package

``` bash
apt-cache rdepends python3-pyinstaller-hooks-contrib
```

**What it checks:**\
Displays packages that depend on the specified package, according to
APT's package metadata.

**Why it was needed:**\
Before removing the old conflicting hooks package, we checked whether
other installed packages depended on it.

**Observed result:**\
The output showed no reverse dependencies.

**Caution:**\
A reverse-dependency listing is useful evidence, but it should not be
treated as a guarantee that a package is safe to remove in every system
configuration. We also checked the proposed removal before performing
it.

### Step 17 --- Simulate removal before changing the system

``` bash
sudo apt -s remove python3-pyinstaller-hooks-contrib
```

**What it does:**\
The `-s` option simulates the APT operation. It shows the proposed
package changes without actually removing the package.

**Why it was needed:**\
A simulation helps reveal whether removing a package would also remove
important software or trigger a larger package change.

**Observed result:**\
The simulation was inspected before proceeding. A separate simulation
involving removal of the PyInstaller packages showed that
`powershell-empire` depended on `python3-pyinstaller`. This was a reason
not to remove the main PyInstaller packages.

**Important distinction:**\
The command above was a simulation. It did not remove the package.

### Step 18 --- Remove only the obsolete conflicting hooks package

``` bash
sudo dpkg -r python3-pyinstaller-hooks-contrib
```

**What it does:**

-   `dpkg -r` removes the named package.
-   It removes the package's installed files while retaining
    configuration files where applicable.
-   It does not remove the other PyInstaller packages named separately.

**Why it was needed:**\
The old `python3-pyinstaller-hooks-contrib` package owned a file that
the replacement package also needed to install. Removing the old
conflicting package cleared the ownership collision.

**Observed result:**\
dpkg confirmed removal of:

``` text
python3-pyinstaller-hooks-contrib (2025.1-0kali1)
```

### Step 19 --- Correct a command typo

The following command was accidentally entered:

``` bash
sudo apr --fix-broken install
```

**What happened:**\
The shell reported that `apr` was not found. This was a typo; `apr` is
not the APT command.

**Correct command:**

``` bash
sudo apt --fix-broken install
```

**Why document the typo:**\
It did not change the system, but recording it makes the troubleshooting
history clear. If a similar error appears in a terminal, check the
command spelling before assuming the package manager itself is broken.

### Step 20 --- Repair broken dependencies

``` bash
sudo apt --fix-broken install
```

**What it does:**\
Asks APT to resolve broken dependencies by installing, upgrading or
removing packages as needed to reach a consistent dependency state.

**Why it was needed:**\
After removing the conflicting old hooks package, APT could install the
replacement package and complete the pending PyInstaller configuration.

**Observed result:**\
APT installed:

``` text
pyinstaller-hooks-contrib 2026.8-1
```

It then configured the related packages, including:

``` text
Setting up pyinstaller (6.22.2+ds-3) ...
Setting up pyinstaller-hooks-contrib (2026.8-1) ...
Setting up python3-pyinstaller (6.22.2+ds-3) ...
```

**Conclusion:**\
The file ownership conflict was resolved and the PyInstaller packages
were configured.

------------------------------------------------------------------------

## 12. Final Package-State Checks

### Step 21 --- Finish any pending package configuration

``` bash
sudo dpkg --configure -a
```

**What it does:**\
Configures all unpacked packages that have not yet completed their
configuration stage.

**Why it was needed:**\
A package installation can be interrupted or left partially configured
after an error. This command asks dpkg to complete configuration for
packages that are already unpacked.

**Observed result:**\
The command returned without additional output.

### Step 22 --- Audit the dpkg database

``` bash
sudo dpkg --audit
```

**What it checks:**\
Reports packages with incomplete installations, missing control
information or other package-database issues that dpkg considers in need
of attention.

**Why it was needed:**\
After repairing the dependency conflict, we wanted to see whether dpkg
still reported packages in an incomplete state.

**Observed result:**\
The command returned no output.

**Interpretation:**\
No package problems were reported by this audit. This is a good sign,
although it is not a complete test of every installed application.

### Step 23 --- An unsupported APT command was tried

``` bash
sudo apt check
```

**Observed result:**

``` text
Error: Invalid operation check
```

**What happened:**\
This APT version did not recognise `check` as a valid operation. The
error was about the command syntax supported by that APT executable, not
proof of another package failure.

**Suggested alternative:**

``` bash
sudo apt-get check
```

**What the alternative does:**\
Checks package dependencies and reports broken dependencies without
performing a normal upgrade.

**Status:**\
The alternative was suggested as the next verification step. Its output
was not recorded in this incident log, so do not treat it as a completed
check.

------------------------------------------------------------------------

## 13. Other Diagnostic Observations

### 13.1 `vmwgfx` warning

The journal also contained a warning similar to:

``` text
vmwgfx seems to be running on an unsupported hypervisor.
This configuration is likely broken. Please switch to a supported graphics device.
```

The loaded modules included:

``` text
vboxguest
vboxsf
vmwgfx
```

**Interpretation:**\
The warning concerns the VMware graphics driver (`vmwgfx`) running in a
hypervisor environment it does not consider supported. It was worth
recording because it appeared during the investigation.

**Why it was not treated as the confirmed root cause:**\
The Xorg log contained a specific fatal keyboard/XKB error. Restoring
the missing XKB file and restarting LightDM brought the desktop back
without a documented graphics-controller change. Therefore, the `vmwgfx`
warning was not demonstrated to be the cause of this particular failure.

### 13.2 Input devices

The `/dev/input` directory contained event and mouse device entries.
This was inspected while investigating whether Linux could see input
devices.

**Interpretation:**\
The presence of device nodes is useful context, but it does not prove
that Xorg successfully initialised its keyboard. In this case, Xorg
explicitly failed to load the XKB rules file.

### 13.3 Zsh history warning

Zsh reported that the history file was corrupt:

``` text
/home/kali/.zsh_history
```

This was a separate shell-history issue. It was not established as
related to the LightDM/Xorg failure and was not repaired as part of this
incident.

------------------------------------------------------------------------

## 14. Root Cause Analysis

### Immediate observed cause

Xorg could not open:

``` text
/usr/share/X11/xkb/rules/evdev
```

As a result, XKB could not load the keyboard rules/keymap. Xorg failed
to initialise its virtual core keyboard and exited. LightDM therefore
could not bring up the graphical login session.

### Repair that resolved the incident

The cached `xkb-data` package archive was installed using dpkg:

``` bash
sudo dpkg -i /var/cache/apt/archives/xkb-data_2.48-1_all.deb
```

The restored file was verified, then LightDM was reset and restarted:

``` bash
sudo systemctl reset-failed lightdm
sudo systemctl restart lightdm
```

The desktop returned after these steps.

### Underlying cause: not confirmed

The initial host-side storage pressure and VirtualBox errors may have
been related to the missing file, but no evidence established exactly
how or when the XKB file was removed. The incident log therefore
distinguishes the **observed immediate cause** from the **unknown
underlying cause**.

### Separate package issue

The PyInstaller issue was a dpkg file-ownership conflict between:

-   `python3-pyinstaller-hooks-contrib` `2025.1-0kali1`
-   `pyinstaller-hooks-contrib` `2026.8-1`

Removing the old conflicting hooks package and running APT's
broken-dependency repair allowed the replacement package and related
PyInstaller packages to configure successfully.

------------------------------------------------------------------------

## 15. Command Reference

This section provides a quick index of the commands used or discussed
during the incident.

  ----------------------------------------------------------------------------------------------------
  Command                                                          Purpose
  ---------------------------------------------------------------- -----------------------------------
  `df -h`                                                          Check filesystem capacity and free
                                                                   space

  `df -i`                                                          Check inode availability

  `systemctl status display-manager`                               Inspect display-manager status

  `journalctl`                                                     Inspect system journal logs

  `ls -l /usr/share/X11/xkb/rules/evdev`                           Check whether the XKB rules file
                                                                   exists

  `dpkg -S /usr/share/X11/xkb/rules/evdev`                         Search installed package ownership
                                                                   records for the path

  `ls /var/cache/apt/archives`                                     Inspect cached `.deb` archives

  `sudo apt install --reinstall xkb-data`                          Attempt to reinstall XKB data
                                                                   through APT

  `sudo dpkg -i /var/cache/apt/archives/xkb-data_2.48-1_all.deb`   Install the cached XKB data package

  `sudo systemctl reset-failed lightdm`                            Clear LightDM's systemd
                                                                   failed-start state

  `sudo systemctl restart lightdm`                                 Restart LightDM

  `apt-cache rdepends python3-pyinstaller-hooks-contrib`           Inspect reverse dependencies

  `sudo apt -s remove python3-pyinstaller-hooks-contrib`           Simulate removal before performing
                                                                   it

  `sudo dpkg -r python3-pyinstaller-hooks-contrib`                 Remove the old conflicting hooks
                                                                   package

  `sudo apt --fix-broken install`                                  Repair broken package dependencies

  `sudo dpkg --configure -a`                                       Complete pending package
                                                                   configuration

  `sudo dpkg --audit`                                              Audit dpkg for
                                                                   incomplete/problematic package
                                                                   states

  `sudo apt check`                                                 Tried, but unsupported by this APT
                                                                   version

  `sudo apt-get check`                                             Suggested dependency check; result
                                                                   not recorded
  ----------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 16. Lessons Learned

1.  **Separate host and guest storage problems.** A VirtualBox
    `VERR_DISK_FULL` error can point to host-side storage pressure.
    Always inspect both the Windows host and the guest filesystem before
    deciding that Kali's root partition is full.
2.  **Use the logs to narrow the failure.** A black screen is a symptom,
    not a diagnosis. The LightDM status and Xorg's fatal error
    identified the missing XKB rules file.
3.  **Check the exact missing resource.** When a log gives a precise
    path, test that path directly before changing unrelated settings.
4.  **Installed package status does not guarantee every file is
    present.** dpkg reported `xkb-data` as installed even though the
    expected file was missing.
5.  **Prefer package-managed repairs.** Reinstalling the package
    restored the expected file and preserved package-management
    consistency.
6.  **Inspect package conflicts before removing packages.** Reverse
    dependencies and simulated APT operations help show what a removal
    might affect.
7.  **Do not remove a parent application just to fix a plugin
    conflict.** The PyInstaller packages were retained because other
    software depended on `python3-pyinstaller`.
8.  **Reset a service's failed state only after addressing the cause.**
    `systemctl reset-failed` does not repair Xorg; it only clears
    systemd's start-limit state.
9.  **Record what is known and what is not.** The missing XKB file was
    confirmed. The original reason it disappeared was not.

------------------------------------------------------------------------

## 17. Follow-up and Preventive Actions

-   [ ] Run `sudo apt-get check` and record the result.
-   [ ] Verify the final PyInstaller package versions with
    `dpkg -l | grep -i pyinstaller`.
-   [ ] Avoid running `apt autoremove` until the proposed removals have
    been reviewed carefully.
-   [ ] Do not start a large system upgrade until the package state is
    confirmed healthy and the VM has a reliable backup.
-   [ ] Create a VirtualBox snapshot while the VM is powered off and in
    a stable state.
-   [ ] Keep sufficient free space on the Windows host before starting
    the VM.
-   [ ] Keep important project files outside disposable temporary
    locations and maintain a separate backup.
-   [ ] If the graphical desktop fails again, first inspect the service
    and Xorg logs rather than immediately changing display-controller
    settings.
-   [ ] Investigate the Zsh history warning separately if it persists.

------------------------------------------------------------------------

## 18. Useful Commands for a Future Recurrence

These are additional, practical commands for a future investigation.
They are included as a reference and were **not all confirmed as
executed** during this incident.

### Inspect LightDM logs for the current boot

``` bash
journalctl -u lightdm -b --no-pager
```

-   `-u lightdm` filters entries to the LightDM service.
-   `-b` limits results to the current boot.
-   `--no-pager` prints the output directly instead of opening an
    interactive pager.

### Check the service state concisely

``` bash
systemctl is-active lightdm
systemctl is-failed lightdm
```

These commands report whether LightDM is active or failed.

### Inspect package versions

``` bash
dpkg -l | grep -i pyinstaller
```

-   `dpkg -l` lists package records.
-   `grep -i pyinstaller` filters the list for package names containing
    "pyinstaller", ignoring case.

### Check dependency consistency

``` bash
sudo apt-get check
```

This checks whether the package dependency state has unresolved
problems. It does not perform a full system upgrade.

------------------------------------------------------------------------

## 19. Final Status

  Component                              Final recorded status
  -------------------------------------- ------------------------------------
  Kali TTY access                        Working
  Guest root filesystem                  Not full during investigation
  Inode availability                     Not exhausted
  XKB `evdev` rules file                 Restored and verified
  LightDM                                Restarted successfully
  Kali graphical desktop                 Recovered
  PyInstaller hooks conflict             Repaired through dpkg and APT
  `dpkg --audit`                         No output
  `apt-get check`                        Suggested; result not yet recorded
  Original reason for missing XKB file   Unknown
  Zsh history warning                    Separate; not addressed

**Incident conclusion:** The Kali desktop was recovered by restoring the
missing XKB rules from the cached `xkb-data` package and restarting
LightDM. A separate PyInstaller package ownership conflict was repaired
afterward. The exact event that caused the XKB file to go missing
remains unknown.
