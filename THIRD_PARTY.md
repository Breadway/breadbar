# Third-party components

## GPL dependency and binary licensing

* `hyprland` 0.4.0-beta.3 (`GPL-3.0-or-later`), used in
  `src/bar/workspaces.rs` and `src/main.rs`. Linking it makes the shipped
  breadbar binaries GPL-3.0-or-later; the full licence text is
  [GPL-3.0-or-later.txt](GPL-3.0-or-later.txt).
* `hyprland-macros` (proc-macro crate pulled in by `hyprland`,
  `GPL-3.0-or-later`).

## Lucide icons

The 30 SVG icons under `assets/` are from
[Lucide](https://lucide.dev), licensed under the ISC License
(Copyright (c) 2026 Lucide Icons and Contributors). The licence text is
[`assets/Lucide-LICENSE.txt`](assets/Lucide-LICENSE.txt).

## Other Rust crates

`bread-theme`, `bread-utils`, `bread-shared`, `bread-screenshots` and
`bread-launcher` are MIT-licensed crates from the Breadway `bread` and
`bread-ecosystem` repositories by the same author. The remaining crates are
pinned in `Cargo.lock` (GTK4 bindings, relm4, zbus, tokio, resvg, serde and
transitives) under MIT, Apache-2.0, BSD, MPL-2.0 and Unicode licences. Release
third-party notices are generated from `Cargo.lock` with `cargo-about` and
shipped as `THIRD_PARTY_NOTICES.txt`.
