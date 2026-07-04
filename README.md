# Fixing “Virtualization isn’t fully set up” for Claude Code / Cowork on Linux

If Claude Code or Cowork shows a virtualization/KVM error on Linux, the issue is usually that **KVM is available on the machine but your user account does not have permission to access `/dev/kvm`**.

This guide shows how to check and fix it.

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
