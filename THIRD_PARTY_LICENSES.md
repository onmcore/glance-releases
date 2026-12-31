# Third Party Licenses

Glance includes or depends on the following third-party open source software and libraries. This document lists the licenses for these dependencies.

---

## Core Dependencies

### Rust
- **License**: MIT OR Apache-2.0
- **URL**: https://www.rust-lang.org/
- **Description**: A systems programming language that runs blazingly fast, prevents segfaults, and guarantees thread safety.
- **Usage**: Language and compiler used to build Glance

### GPUI
- **License**: Apache-2.0
- **URL**: https://www.gpui.rs/
- **Description**: A fast, GPU-accelerated UI framework for Rust from the creators of Zed.
- **Usage**: User interface

### gitoxide (gix)
- **License**: MIT OR Apache-2.0
- **URL**: https://github.com/GitoxideLabs/gitoxide
- **Description**: An idiomatic, lean, fast & safe pure Rust implementation of Git.
- **Usage**: Git operations backend for repository management

### libgit2
- **License**: GPL-2.0 with linking exception
- **URL**: https://libgit2.org/
- **Description**: A portable, pure C implementation of the Git core methods.
- **Usage**: Push, pull and other Git operations

### xdiff
- **License**: LGPL-2.1-or-later
- **URL**: https://github.com/libgit2/libgit2
- **Description**: The diff library used by libgit2.
- **Usage**: Shipped as the separate file `glance_xdiff.dll`, which you may replace. Its source code is attached to each release that contains it.

The complete list, with full license texts, is in the app under **Help**.

---

## License Texts

The full text of these licenses can be found at:

- **MIT License**: https://opensource.org/licenses/MIT
- **Apache License 2.0**: https://opensource.org/licenses/Apache-2.0
- **GPL-2.0**: https://opensource.org/licenses/GPL-2.0
- **LGPL-2.1**: https://opensource.org/licenses/LGPL-2.1

---

## Compliance

Glance respects the terms of all third-party licenses. When distributing Glance binaries, we include appropriate license notices and copyright information in accordance with the requirements of these licenses.

For more information about Glance's licensing:
- See [LICENSE](./LICENSE) for Glance's own license terms
- See [README](./README.md) for project overview

---

**Last Updated**: 2027-01-01
