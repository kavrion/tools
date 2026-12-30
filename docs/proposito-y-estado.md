# Propósito y estado

`xtask` del workspace: orquesta build, test, clippy, stub UEFI, imagen y QEMU.
Sin dependencias externas (solo `std`). Es un binario de host, no un crate
`no_std` ni parte del kernel.

Documentación: [README.md](README.md) (índice y estado),
[tecnica.md](tecnica.md) (diseño y comandos) y
[estructura.md](estructura.md) (árbol, límites y dónde añadir
comandos).

## Estado

- `src/main.rs` conserva el dispatch, build, imagen/QEMU y screenshot;
  `src/dist.rs` implementa el tarball de release reproducible.
- `src/dist.rs` tiene 6 tests unitarios (opciones, `pkgver`, filtros). `uefi`
  compila con `--features uefi,abi-linux` (perfil Arch-compat: `kernel-services`
  + `abi-linux` + `kernel`) y `dist` incluye los 16 repos de `SOURCE_REPOS`
  (incluido `repos/services`). Estado 2026-12-29: `kernel-services` 773 tests,
  `abi-linux` 880 (60 contrato + 820 adaptador; 60 standalone), total workspace
  3251 (0 failed, 7 ignored); `cargo xtask uefi --release --offline` y UEFI
  native-only `--features uefi` OK. `repos/tests/userland/build.sh` está
  gateado: por defecto sale rc=2 y solo compila/empaqueta los fixtures Linux
  con `KAVRION_ABI=linux` o `KAVRION_BUILD_LINUX_FIXTURES=1`. Deuda conocida:
  `prepare_image` aún busca `repos/kernel-tests/userland` (nombre previo al
  renombrado a `repos/tests`), por lo que no encuentra el initramfs/script en
  el árbol actual. La validación funcional de build/QEMU se hace con los
  smokes de `repos/tests` y con la ejecución manual de `cargo xtask`; en la
  última pasada no se ejecutaron QEMU/libvirt/ISO/E2E.
- `cargo xtask dist` genera `dist/kavrion-kernel-src-<pkgver>.tar.zst` (o
  `.tar.gz`), `SHA256SUMS` y `README`; `--with-kbi` añade el PE y el initramfs.
- `cargo xtask help` es la lista de referencia de comandos.
