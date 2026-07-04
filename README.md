# Fixing “Virtualization isn’t fully set up” for Claude Code / Cowork on Linux

If Claude Code or Cowork shows a virtualization/KVM error on Linux, the issue is usually that **KVM is available on the machine but your user account does not have permission to access `/dev/kvm`**.

This guide shows how to check and fix it.

---

## Quick Fix

If you just want the most likely fix, run:

```bash
sudo usermod -aG kvm $USER
sudo reboot
```

After reboot, verify that your user is in the `kvm` group:

```bash
groups
```

If `kvm` appears in the output, try launching Claude Code / Cowork again.

---

## Problem

You may see an error like:

> **Virtualization isn’t fully set up**  
> Claude/Cowork needs access to KVM (`/dev/kvm`) to run properly.

---

## Step 1: Check whether CPU virtualization is enabled

Run:

```bash
egrep -c '(vmx|svm)' /proc/cpuinfo
```

### What the result means
- If the output is **0**, virtualization may be disabled in BIOS/UEFI.
- If the output is **1 or higher**, virtualization is enabled/supported.

Example:

```bash
64
```

This means virtualization support is available.

---

## Step 2: Check whether `/dev/kvm` exists

Run:

```bash
ls -l /dev/kvm
```

Example:

```bash
crw-rw----+ 1 root kvm 10, 232 Jul  4 15:35 /dev/kvm
```

This shows that KVM exists and belongs to the **`kvm`** group.

---

## Step 3: Check your current groups

Run:

```bash
groups
```

If `kvm` is **not** listed, your user does not currently have permission to access `/dev/kvm`.

Example:

```bash
mo adm dialout cdrom floppy sudo audio dip video plugdev users netdev bluetooth wireshark lpadmin scanner kaboxer
```

In this example, `kvm` is missing.

---

## Step 4: Add your user to the `kvm` group

Run:

```bash
sudo usermod -aG kvm $USER
```

This adds your current user to the `kvm` group.

---

## Step 5: Confirm the user was added

Run:

```bash
getent group kvm
```

Example:

```bash
kvm:x:994:mo
```

If your username appears at the end, it has been added successfully.

---

## Step 6: Start a new login session

Group changes do not apply to the current shell immediately.

Either reboot:

```bash
sudo reboot
```

or log out and log back in.

---

## Step 7: Verify the fix

After logging back in, run:

```bash
groups
```

You should now see `kvm` in the output.

Then launch Claude Code / Cowork again.

---

## Quick command summary

```bash
egrep -c '(vmx|svm)' /proc/cpuinfo
ls -l /dev/kvm
groups
sudo usermod -aG kvm $USER
getent group kvm
sudo reboot
```

---

## Example troubleshooting flow

### 1. CPU virtualization check
```bash
egrep -c '(vmx|svm)' /proc/cpuinfo
```

Output:
```bash
64
```

### 2. Check KVM device
```bash
ls -l /dev/kvm
```

Output:
```bash
crw-rw----+ 1 root kvm 10, 232 Jul  4 15:35 /dev/kvm
```

### 3. Check current groups
```bash
groups
```

Output:
```bash
mo adm dialout cdrom floppy sudo audio dip video plugdev users netdev bluetooth wireshark lpadmin scanner kaboxer
```

`kvm` is missing.

### 4. Add user to kvm
```bash
sudo usermod -aG kvm $USER
```

### 5. Confirm membership
```bash
getent group kvm
```

Output:
```bash
kvm:x:994:mo
```

### 6. Reboot
```bash
sudo reboot
```

### 7. Check again after login
```bash
groups
```

Now `kvm` should appear.

---

## Notes

- If `egrep -c '(vmx|svm)' /proc/cpuinfo` returns **0**, you may need to enable **Intel VT-x** or **AMD-V / SVM** in BIOS/UEFI.
- If `/dev/kvm` does not exist, you may need to install or load KVM support on your system.
- If you are running Claude Code / Cowork inside another VM or container, nested virtualization may also matter.
