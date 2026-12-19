<div align="center">
  <img src="https://github.com/NexisOS/.github/blob/main/NexisOS2.png" width="50%" alt="NexisOS Logo">

---

**A declarative Linux distribution via NixOS-style reproducibility with a standard FHS layout, first-class SELinux, and TOML configuration.**

| Build Status | Latest Stable Release |
|--------------|-----------------------|
| ![nexisos](https://img.shields.io/github/actions/workflow/status/NexisOS/nexisos/main.yml?label=nexisos) | ![GitHub release](https://img.shields.io/github/v/release/NexisOS/nexisos?label=latest%20stable) |

</div>

---

## ⚠️ Project status

**Early development** No releases or ISOs. Not intended as production ready untill stable release.

[Website](https://nexisos.github.io/)
[Source](https://sourceforge.net/projects/nexisos/)

---

## What NexisOS is

NexisOS is a free and open-source Linux distribution focused on **transparency, control, reproducibility, security, and system integrity** through declarative system configuration.

It is inspired by NixOS, but takes a different position on the relationship between package management and the Linux runtime filesystem.

- Custom declarative package manager
- Custom init system (`nexis-init`)
- Schema-validated TOML configuration
- Content-addressed package artifacts
- SELinux as a first-class security mechanism
- Atomic activation and rollback
- enforced declarative purity ie. no imparitive installs
- full system management and gc ie. managed ehemral environments vs global user vs system wide

---

## The core idea

Systems that achieve reproducible builds and immutable state usually give up conventional filesystem semantics and mandatory access control. The reason is a single choice: **exposing content-addressed store paths as the runtime interface.**

That one decision is why prebuilt binaries need patching, why the dynamic linker needs `RPATH` and wrapper scripts, and why path-based SELinux policy cannot address anything meaningfully.

NexisOS therefore separates the **package store** from the **runtime filesystem**. The store holds immutable artifacts; applications never execute from it. The generation builder resolves the full runtime closure while composing the system image, so applications see `/usr/bin/foo`, not `/store/<hash>/bin/foo`.

Two consequences follow directly:

- **Prebuilt Linux binaries run unmodified.** A vendor tarball, AppImage, or `.deb` payload finds `/lib64/ld-linux-x86-64.so.2` where it expects it.
- **Upstream SELinux `refpolicy` file contexts apply nearly unchanged**, because paths are stable and meaningful.

--- 

## Further reading

[wiki](https://github.com/NexisOS/nexisos/wiki)


# NexisOS Organization Community Files

1. [DISCLAIMER.md](https://github.com/NexisOS/.github/blob/main/DISCLAIMER.md) - Legal and compliance information, including user responsibilities and jurisdiction warnings.
2. [PRIVACY.md](https://github.com/NexisOS/.github/blob/main/PRIVACY.md) - Privacy policy detailing data handling and user data responsibilities.
3. [CODE_OF_CONDUCT.md](https://github.com/NexisOS/.github/blob/main/CODE_OF_CONDUCT.md) - Guidelines for community behavior and interaction.
4. [CONTRIBUTING.md](https://github.com/NexisOS/.github/blob/main/CONTRIBUTING.md) - Instructions for contributing to NexisOS projects.
5. [SECURITY.md](https://github.com/NexisOS/.github/blob/main/SECURITY.md) - Reporting security vulnerabilities and responsible disclosure.
6. [PULL_REQUEST_TEMPLATE.md](https://github.com/NexisOS/.github/blob/main/PULL_REQUEST_TEMPLATE.md) - Template for submitting pull requests.
7. [GOVERNANCE.md](https://github.com/NexisOS/.github/blob/main/GOVERNANCE.md) - Overview of project governance structure.
8. [AI_POLICY.md](https://github.com/NexisOS/.github/blob/main/AI_POLICY.md) - Discuses proper use of AI-assisted design.

---

## Community, contact, license

Use **GitHub Issues** for discussion, bug reports, and feedback.

**Email:** [kyle.gortych.dev@gmail.com](mailto:kyle.gortych.dev@gmail.com) please prefer Issues where possible; as the sole maintainer, response times vary.

Licensed under the **GNU General Public License v3.0**. Provided "as is", without warranty of any kind.

NexisOS is an independent project. It does **not** collect user data, provides no hosted services, and is not affiliated with the Linux Foundation, the NixOS Foundation, or other organizations referenced in its documentation.
