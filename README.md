# netdevsim DKMS Driver

Out-of-tree DKMS package for the enhanced **netdevsim** kernel module with
fake PCI device simulation, DPLL/GNSS emulation, PTP EXTTS support, and
logical clock ID sharing.

Based on Linux 6.9.5 kernel sources.

## Modules Included

| Module | Description |
|--------|-------------|
| `netdevsim.ko` | Enhanced netdevsim with fake PCI, DPLL, ethtool, logical clock IDs |
| `nsim_ptp_mock.ko` | Mock PTP clock with kref lifecycle, 5-pin layout, EXTTS and PEROUT simulation |
| `nsim_ptp.ko` | PTP core with `nsim_ptp_class` export and `get_ptp_clock_info()` helper |
| `nsim_dpll.ko` | DPLL subsystem with `genlmsg_multicast_allns` for cross-namespace events |

> **Note:** Modules are renamed from the upstream names (`ptp` → `nsim_ptp`,
> `dpll` → `nsim_dpll`, `ptp_mock` → `nsim_ptp_mock`) to avoid symbol
> conflicts with the kernel's built-in PTP and DPLL subsystems.

## T-BC / E810 DPLL emulation

The DPLL device exposes a PPS and an EEC DPLL with the pins used by the E810
T-BC plugin: `GNSS-1PPS`, `SMA1`, `SMA2`, `U.FL1`, `U.FL2`,
`CVL-SDP20`…`CVL-SDP23`, and one SyncE pin per netdevsim PF port. Pin
state-on-DPLL/state-on-pin, priority, direction, frequency, phase-adjust, and
FFO are writable, so the plugin can apply its T-BC pin map and holdover
configuration. The mock PHC accepts `PTP_CLK_REQ_PEROUT` so the SDP22 1PPS
output setup succeeds, and generates EXTTS 1PPS events for `ts2phc`.

This is a control-plane emulation. The mock PHC 1PPS/PEROUT is not physically
routed into the DPLL, DPLL lock/phase values are synthetic, and the precise
T-GM→T-BC phase-recovery loop is not modeled. See the ptp-operator
`docs/tbc-netdevsim.md` page for the full emulated/not-emulated matrix and the
T-BC test topology.

## Kernel Compatibility

This package is based on **Linux 6.9.5** sources. `include/dkms_compat.h`
shims the same tree onto nearby kernels:

| Ubuntu | Kernel |
|--------|--------|
| 22.04 HWE | 6.8.x |
| 24.04.4 HWE | 6.17.x |
| 24.04.5 HWE | 7.0.x |

Building against a kernel outside this range will likely need more shims.

## Prerequisites

- `dkms` package installed
- Kernel headers for the target kernel (`linux-headers-$(uname -r)`)

## Installation

### Using DKMS (recommended)

```bash
# One-shot install (copy sources, dkms add/build/install, udev rules)
make dkms-install

# Or manually:
# sudo cp -r . /usr/src/netdevsim-6.9.5
# sudo dkms add netdevsim/6.9.5
# sudo dkms build netdevsim/6.9.5
# sudo dkms install netdevsim/6.9.5
```

### Manual build (without DKMS)

```bash
make
sudo make modules_install
```

## Uninstallation

```bash
make dkms-uninstall

# Or manually:
# sudo dkms remove netdevsim/6.9.5 --all
# sudo rm -rf /usr/src/netdevsim-6.9.5
```

## Loading the modules

Load the modules in dependency order:

```bash
sudo modprobe nsim_ptp
sudo modprobe nsim_dpll
sudo modprobe netdevsim pci_bus_nr=0x1f
```

## udev Rule

Install the udev rule to create `/dev/ptp*` compat device nodes:

```bash
sudo cp 99-nsim-ptp.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
```

The `nsim_ptp` module registers a separate device class (`/dev/nsim_ptp*`)
to avoid colliding with the kernel's built-in PTP subsystem. The udev rule
creates real `/dev/ptpN` device nodes (via `mknod`, same major:minor) so
that `ethtool -T` PHC indices resolve correctly for `ptp4l` and other
linuxptp tools. Real device nodes propagate into containers, unlike
symlinks which only exist on the host devtmpfs.

## Usage

Create netdevsim devices via the bus interface:

```bash
# Format: "id pci_addr clk_id [num_ports]"
echo "1 0000:1f:02.0 1 2" | sudo tee /sys/bus/netdevsim/new_device
```

The `pci_bus_nr` module parameter controls the fake PCI host bridge bus:

```bash
sudo modprobe netdevsim pci_bus_nr=0x1f
```

Link two netdevsim interfaces as peers (required for packet forwarding):

```bash
exec 3< /proc/self/ns/net
IF0_IDX=$(cat /sys/class/net/eth0/ifindex)
IF1_IDX=$(cat /sys/class/net/eth1/ifindex)
echo "3:${IF0_IDX} 3:${IF1_IDX}" > /sys/bus/netdevsim/link_device
exec 3<&-
```

The mock PHC exposes a per-device `extts_delay_ms` sysfs attribute under
`/sys/class/nsim_ptp/nsim_ptpN/`. It delays EXTTS/PPS event delivery after each
`CLOCK_TAI` second boundary while keeping the event timestamp aligned to the
configured delayed edge. The default is `0`; values from `0` to `900` ms are
accepted. For example, a 400 ms delay exceeds linuxptp ts2phc's 333 ms poll
window:

```bash
echo 400 | sudo tee /sys/class/nsim_ptp/nsim_ptp0/extts_delay_ms
# Restore normal PPS timing
echo 0 | sudo tee /sys/class/nsim_ptp/nsim_ptp0/extts_delay_ms
```

## Container / Kubernetes Notes

When using netdevsim inside containers or Kubernetes pods:

- **Device permissions:** The `nsim_ptp` char devices use a non-standard
  major number (234) that may be blocked by cgroup device allowlists. The
  udev rule sets `MODE="0666"` to work around this. If devices were created
  before the rule was installed, run `chmod 666 /dev/nsim_ptp*`.

- **Systemd services:** Services with `DevicePolicy=closed` only allow
  `char-ptp` class devices. Override with a drop-in:
  `DeviceAllow=char-* rw` and `DevicePolicy=auto`.

- **Kubernetes pods:** The udev rule creates real `/dev/ptpN` device
  nodes (not symlinks) so they propagate into containers.

- **Virtual CLOCK_REALTIME (CI):** Kind workers share one host
  `CLOCK_REALTIME`. Use `scripts/create-vrt-clocks.sh` plus the
  `shim/` LD_PRELOAD (packaged in the linuxptp-daemon image) so each
  node's `phc2sys -a -r` disciplines a dedicated stand-in mock PHC.
  See [shim/README.md](shim/README.md). This is not a second kernel
  realtime clock.

## Unit Tests

Requires root and DKMS modules installed (`make dkms-install`). Scripts load
modules unless `--no-load` is passed.

```bash
make test-dpll       # DPLL sysfs / netlink / lock_status
make test-phc        # mock PHC get/set/adj/EXTTS / sharing
make test-gnss-ubx   # GNSS UBX + NMEA signal block/restore
make test-all        # all of the above
```

Or run the scripts directly:

```bash
sudo ./scripts/test-dpll.sh [--no-load] [--verbose]
sudo ./scripts/test-phc.sh [--no-load] [--verbose]
sudo ./scripts/test-gnss-ubx.sh [--no-load] [--verbose]
```

## Local libvirt/KVM VMs (Linux x86_64)

### Prerequisites

1. A Linux x86_64 host with KVM support.
2. Install libvirt, QEMU, and cloud-image-utils:

```bash
sudo apt-get install -y qemu-kvm libvirt-daemon-system virtinst cloud-image-utils
```

3. Add your user to the `libvirt` and `kvm` groups (no root needed after this):

```bash
sudo usermod -aG libvirt,kvm $USER
# Log out and back in for group membership to take effect
```

4. VM disks are stored in `~/.local/share/netdevsim-dkms/`. QEMU needs
   search permission (`+x`) on each parent directory. The script grants
   this automatically via ACL, but if you hit permission errors, run:

```bash
# Find the QEMU user on your system (libvirt-qemu on Debian/Ubuntu, qemu on RHEL/Fedora)
QEMU_USER=$(id -nu libvirt-qemu 2>/dev/null || id -nu qemu 2>/dev/null)
setfacl -m "u:${QEMU_USER}:x" ~  ~/.local  ~/.local/share
```

### Quick Setup (no tests)

`scripts/setup-libvirt-ubuntu.sh` creates a libvirt VM with the DKMS modules
installed and loaded, adds an SSH config entry, and stops — no tests are run.

```bash
./scripts/setup-libvirt-ubuntu.sh

# Then connect:
ssh netdevsim-ubuntu-test
```

### Running ptp-operator Tests

Once the VM is set up, SSH in and run the ptp-operator test suite. Clone the
[ptp-operator](https://github.com/k8snetworkplumbingwg/ptp-operator) repo on
the VM, then run:

```bash
cd ptp-operator/scripts
./run-on-vm.sh --dkms --mode oc,bc,dualnicbc,dualnicbcha,dualfollower <VM_IP> | tee logs.txt
```

This builds and deploys the ptp-operator on a Kind cluster inside the VM and
runs all five test scenarios (ordinary clock, boundary clock, dual-NIC boundary
clock, dual-NIC boundary clock HA, dual follower). Results are streamed to
`logs.txt`.

To run a single scenario:

```bash
./run-on-vm.sh --dkms --mode bc <VM_IP> | tee logs.txt
```

### Managing the VM

```bash
virsh list --all                         # list VMs
virsh domifaddr netdevsim-ubuntu-test    # get VM IP
virsh shutdown netdevsim-ubuntu-test     # stop VM
virsh undefine --remove-all-storage netdevsim-ubuntu-test  # delete VM
```

## Local UTM VMs (macOS)

### Prerequisites

1. Install UTM from https://mac.getutm.app or `brew install --cask utm`.
2. Symlink `utmctl` so it's on your PATH:

```bash
sudo ln -sf /Applications/UTM.app/Contents/MacOS/utmctl /usr/local/bin/utmctl
```

### Quick Setup (no tests)

`scripts/setup-utm-ubuntu.sh` creates a UTM VM with the DKMS modules
installed and loaded, adds an SSH config entry, and stops — no tests are run.

```bash
# Default: Ubuntu 24.04, DKMS installed, SSH config added
./scripts/setup-utm-ubuntu.sh

# Then connect:
ssh netdevsim-ubuntu-test

# Ubuntu 22.04 with a custom VM name
./scripts/setup-utm-ubuntu.sh --release 22.04 --vm-name my-dev-vm
ssh my-dev-vm

# Drop into a shell immediately after setup
./scripts/setup-utm-ubuntu.sh --shell

# Tear down VM and remove the SSH config entry
./scripts/setup-utm-ubuntu.sh --vm-name my-dev-vm --cleanup
```

If an SSH config entry for the VM name already exists, the script prompts
you to remove it or pick a different `--vm-name`.

### DPLL Unit Tests

`scripts/test-dpll.sh` exercises the DPLL emulation in `netdevsim/dpll.c`.
It requires root privileges and loaded modules:

```bash
# Run after DKMS install (modules will be loaded automatically)
sudo ./scripts/test-dpll.sh

# If modules are already loaded, skip load/unload
sudo ./scripts/test-dpll.sh --no-load

# Verbose mode (set -x)
sudo ./scripts/test-dpll.sh --verbose
```

Or via `make`:

```bash
make test-dpll
```

The test suite covers:
- Module loading (`nsim_dpll`, `netdevsim`)
- Device creation with `wpc=1` (DPLL activation) and `wpc=0` (no DPLL)
- Sysfs `lock_status` read/write/transitions/invalid input/rapid cycling
- Generic netlink DPLL device and pin dump (PPS+EEC devices, GNSS/EXT/SyncE pins)
- Sysfs-to-netlink lock status consistency
- GNSS device presence and NMEA echo
- PTP clock and network interface verification
- Device teardown and re-creation
- dmesg sanity (no kernel warnings/errors)

### Testing with UTM

`scripts/test-utm-ubuntu.sh` does the same VM setup plus smoke tests and
(optionally) the full ptp-operator test suite.

```bash
# Ubuntu 22.04 (kernel 6.8 HWE) — smoke tests only
./scripts/test-utm-ubuntu.sh --release 22.04 --skip-ptp-operator --shell

# Ubuntu 24.04 (kernel 7.0 HWE) — smoke tests only
./scripts/test-utm-ubuntu.sh --release 24.04 --skip-ptp-operator --shell
```

The `--shell` flag drops you into an SSH session after the tests pass.
Use `--skip-ptp-operator` to only run the DKMS build and smoke tests.

### Managing the VM

```bash
utmctl list                              # list VMs
utmctl ip-address netdevsim-ubuntu-test  # get VM IP
utmctl stop netdevsim-ubuntu-test        # stop VM
utmctl delete netdevsim-ubuntu-test      # delete VM
```

## License

GPL-2.0
