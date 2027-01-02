# ThreadLine desktop preview

Make things together in Blender, FreeCAD and Godot.

**[Website and downloads](https://threadline-desktop.ace70710.workers.dev)**

Version **0.2.6** adds tested legacy particle/dynamic-hair bakes and Geometry Nodes packed/disk cache synchronization. Real editor cases cover rebaking in both directions, referenced materials, bake deletion, idle convergence and late joining. VDB sequences and recovery of supplied packed VDB data pass source-offline grid-loading checks. Live external-media changes retain per-file reconciliation and immutable conflict backups. Ten pinned free extensions have representative operations tested through local GUI peers; see the [extension guide](https://threadline-desktop.ace70710.workers.dev/guide#free-blender-extensions).

Blender modeling, materials, animation and scene data can exchange between editors. Edit Mode, Multires/Dyntopo Sculpt, UVs, weights and image-pixel updates have real-peer fixtures. Named surface pointers and a host-local activity log show who is editing. Independent datablocks can be edited together; competing changes preserve a local project backup. Late joiners catch up with accepted updates.

Use matching Blender 5.3 builds and ThreadLine 0.2.6 / Blender add-on 0.10.0 on both computers. Native protocol v6 rejects older native peers. This is an incremental development preview: complex solver/component combinations, modern hair grooming, linked libraries and exhaustive Blender/add-on workflows remain unfinished. Sessions do not distribute or execute third-party extension code. FreeCAD and Godot retain placement/transform limits.

Use your own Google account or an email/password account. Provider secrets stay on the account server; no OAuth key imports are needed. Friends/Teams directories and workspace preferences remain local. Use a reachable LAN or trusted VPN for collaboration.

Find the [setup guide](https://threadline-desktop.ace70710.workers.dev/guide), [changelog](https://threadline-desktop.ace70710.workers.dev/changelog), [support](https://threadline-desktop.ace70710.workers.dev/support), [terms](https://threadline-desktop.ace70710.workers.dev/terms) and [privacy notice](https://threadline-desktop.ace70710.workers.dev/privacy) on the website.

This repository hosts release downloads and release information. Desktop source is not published here. Windows desktop/engine code is compiled natively; editor plugins remain scripts. Linux uses PyInstaller packaging. The Windows installer is unsigned. Install creative editors separately. macOS and ARM packages are not available. Compare downloads with their SHA-256 files.
