# 📘 **CMSR Desktop**

### *Capsuled MicroService Runner — Desktop Environment & System Capsules*

**Version:** 1.0-pre
**Component:** `cmsr-desktop`
**License:** Apache 2.0
**Language:** Rust + TypeScript (UI), GraphEngine Core in Rust

---

# 🌐 Overview

**CMSR Desktop** is the official desktop environment built on top of the **CMSR Kernel**, designed to bring the capsule-based operating system model into a full graphical desktop experience.

It is **not** a traditional UNIX-style system.
It does not use:

* a process tree
* `/usr/bin`
* a global filesystem
* sockets
* shared memory

Instead, CMSR Desktop builds a completely modern OS environment around:

* **Capsules** (isolated applications)
* **Capabilities** (fine-grained, revocable permissions)
* **Objects** (storage, network, timers, window surfaces, logs)
* **Graph Wiring** (explicit message flows)
* **Message Passing Only** (no system calls, no implicit access)

This repository contains everything required to run a full graphical CMSR Desktop session.

---

# 🌟 Features

## ✔ Full Desktop Environment

* Capsule-based app model
* Secure, revocable runtime permissions
* Live rewiring of system graph
* Hardware-accelerated compositor
* Reactive UI framework for capsule windows
* Secure object-based storage viewer
* Settings app for system configuration

## ✔ VisualGraphExplorer (VGE)

A real-time graph visualization and editing tool:

* View all capsules and objects
* Inspect message flows
* Edit connections via drag & drop
* Modify capabilities visually
* Monitor resource usage live

## ✔ Capsule Store

A secure, OS-native app distribution system:

* Capsules install instantly
* No dependencies
* No conflicts
* Every capsule sandboxed
* Permissions declared upfront

## ✔ System Applications

Included by default:

* **System Settings** (capsule permissions, session, networking)
* **VGE** (graph editor)
* **Desktop Shell**
* **Storage Viewer**
* **GUI Settings**
* **Capsule Store**
* **Document Viewer**
* **Image Viewer**

## ✔ Security by Design

* No shared memory
* No global file access
* Apps run inside isolated capsules
* Capabilities can be revoked live
* Audit trails for sensitive events
* Message-only communication

---

# 🧩 Repository Structure

```
cmsr-desktop/
 ├── compositor/              # GPU-accelerated window compositor
 ├── shell/                   # Desktop shell (launcher, app switcher, top bar)
 ├── vge/                     # VisualGraphExplorer UI + runtime
 ├── capsule-store/           # App store backend + frontend
 ├── system-apps/
 │     ├── settings/          # System Settings capsule
 │     ├── storage-viewer/    # Object-based storage management
 │     ├── gui-settings/      # Theme + display settings
 │     ├── doc-viewer/        # Document viewer capsule
 │     ├── img-viewer/        # Image viewer capsule
 ├── runtime/
 │     ├── window-api/        # Window capabilities
 │     ├── gui-kit/           # UI Framework for capsules
 │     ├── message-sdk/       # Messaging helpers for apps
 │     ├── object-sdk/        # Storage/Network/Timer object access
 │     └── devtools/          # Developer tooling
 ├── assets/                  # Icons, wallpapers, themes
 ├── docs/                    # Architecture docs
 ├── scripts/                 # Build + installation scripts
 ├── Cargo.toml
 ├── package.json
 └── README.md
```

---

# 🖥️ Desktop Architecture

CMSR Desktop is built on three core layers:

```
+---------------------------------------------+
|                 Applications                |
|              (Capsules w/ GUI)              |
+---------------------------------------------+
|            CMSR Desktop Runtime             |
|        - Compositor                         |
|        - Window capabilities                |
|        - GUI Kit                            |
|        - Capsule Store client               |
|        - VGE Runtime                         |
+---------------------------------------------+
|                 CMSR Kernel                 |
|     - Capsules, Capabilities, Objects       |
|     - Message-based syscalls                |
|     - Graph routing                         |
+---------------------------------------------+
```

### 🪟 Window System

Windows are objects.
A capsule receives a **window capability** which allows:

* create window
* request resize
* draw buffer
* close window

All drawing is GPU-accelerated via the compositor capsule.

### 🔌 Message-Driven Desktop

Apps never get direct OS access.
Everything is mediated through capabilities and messages.

---

# 🎨 GUI Kit

CMSR Desktop ships with **GUI Kit**, a declarative UI framework for capsule apps.

* Components rendered through compositor
* 100% message-driven updates
* No direct rendering by apps (safe, isolated)
* Built in Rust + TypeScript bindings

Example capsule UI:

```rust
ui::window("File Viewer", |ui| {
    ui.text("Documents");
    ui.list(files, |file| {
        ui.button(&file.name, move || open(file));
    });
});
```

---

# 🕸️ VisualGraphExplorer (VGE)

VGE is the flagship desktop tool of CMSR.

### Capabilities:

* view system graph
* inspect capsule endpoints
* inspect capabilities
* visualize message throughput
* edit graph connections live
* freeze or restart capsules
* change capability limits

VGE is implemented as a capsule with extended system capabilities.

---

# 🏪 Capsule Store

A minimal, secure app store:

* Capsules are signed
* Declared capabilities visible before install
* Install/remove with 0 downtime
* Updates atomic
* Every app isolated by default

Capsules install instantly because they contain:

* their code
* their metadata
* their required object bindings

No dependencies.
No linking issues.
No DLL hell.

---

# 📂 Storage Viewer

CMSR does not have a global filesystem.

The Storage Viewer visualizes the object-based storage model:

* Buckets
* Key-value stores
* Blobs
* Logs

Each storage object is gated by capabilities.
You see only what you have permission to see.

---

# ⚙️ System Settings

A capsule that exposes:

* Capsule permissions
* Revocation
* Session configuration
* Theme, display, fonts
* Network (via sys.net UI bindings)
* User principals

All changes are applied through message APIs — no direct kernel access.

---

# 🛠️ Build & Run

### Requirements

* Rust nightly
* Node.js (for UI)
* CMSR Kernel running (qemu or hardware)
* Capsule toolchain (`cmsr-ctl`)

### Build Desktop Capsules

```
cargo build --workspace --release
```

### Run Entire Desktop Session Inside CMSR

```
cmsrctl session start cmsr-desktop
```

### Build Capsule Store Metadata

```
npm run build-store
```

---

# 📦 Creating a Desktop Capsule

A capsule with GUI contains:

```
/capsule.toml
/src/main.rs
/assets/
/build/
/manifest/
/permissions/
```

Example `capsule.toml`:

```toml
name = "image-viewer"
version = "1.0.0"

[capabilities]
window = true
read_storage = ["blob://images"]
```

Build:

```
cmsrctl capsule build .
```

Install:

```
cmsrctl capsule install target/capsule/image-viewer.capsule
```

---

# 🔒 Security Model

CMSR Desktop inherits the kernel’s capability-based security.

Apps cannot:

* access microphone without capability
* access storage without capability
* access GPU without capability
* create new connections outside the graph

Capabilities can be revoked **live**, causing immediate effect.

---

# 🧭 Roadmap

## v1.0

* Full compositor
* Capsule Store
* VGE 1.0
* Storage Viewer
* Settings app
* Firefox, VS Code, Steam capsules

## v1.1

* Theme engine
* Virtual desktops
* Notification capsule

## v2.0

* Distributed capsules
* Remote graph editing
* Live session replay
* Multi-machine graph

---

# 🤝 Contributing

We welcome contributions from:

* Rust developers
* UI/UX designers
* Security engineers
* Graph visualization specialists
* Documentation writers

Please read:

* `CONTRIBUTING.md`
* `ARCHITECTURE.md`
* `SECURITY-MODEL.md`

before submitting a PR.

---

# 📜 License

CMSR Desktop is licensed under the **Apache 2.0 License**.
See `LICENSE` for details.
