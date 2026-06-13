# antiX Core Keymap Investigation

## Summary

This repository documents an investigation into a keyboard initialization issue observed in antiX 26 Core running under runit.

The problem was independently reproduced in:

- Physical hardware
- VirtualBox clean installation

In both environments, the system was configured for a Spanish keyboard layout, but the console still booted using a US keymap.

---

## Test Environments

The issue was reproduced independently in two different environments.

### Environment 1

- Physical machine
- antiX 26 Core
- runit

### Environment 2

- VirtualBox virtual machine
- Fresh antiX 26 Core installation
- runit

The behavior was identical in both environments.

---

## Observed Behavior

Configuration files contained:

```bash
XKBLAYOUT="es"
XKBVARIANT="deadtilde"
```

However:

- KEYMAP was never initialized
- The boot process loaded a US console keymap
- Pressing the Ñ key produced a semicolon ( ; )
- The issue was reproducible after reboot

---

## Investigation

Evidence collected includes:

- Init system identification
- Keyboard configuration files
- KEYMAP searches
- runit boot scripts
- setupcon presence
- Active keymap verification
- Reproduction before and after fixes

All screenshots are available in:

```text
screenshots/
```

---

## Findings

The investigation demonstrates that:

1. Keyboard configuration is correctly stored.
2. setupcon exists and works correctly when executed manually.
3. runit boot scripts depend on KEYMAP.
4. KEYMAP is never initialized.
5. The expected keyboard map is therefore never loaded.

---

## Workaround

A reproducible workaround was implemented by creating a boot-time script that executes:

```bash
setupcon --force
```

during system startup.

This restores the correct Spanish keyboard layout after reboot.

---

## Repository Structure

```text
screenshots/
├── 01-init-system.png
├── 02-keyboard-config.png
├── ...
└── 33-real-behavior-post-reboot.png
```

---

## Status

Investigation completed.

Evidence preserved for future comparison and possible upstream reporting to the antiX project.
