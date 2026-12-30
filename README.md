# kernel-tools

`xtask` del workspace: orquesta build, test, clippy, stub UEFI, imagen, QEMU y
el tarball de release. Sin dependencias externas (solo `std`); es un binario de
host, no un crate `no_std`.

Estado: `src/main.rs` (534 líneas; dispatch y comandos de build/QEMU) más
`src/dist.rs` (610 líneas; archivo reproducible); once comandos y 6 tests
unitarios de host. `uefi` compila el stub con `--features uefi,abi-linux`
(perfil Arch-compat: `kernel-services` + `abi-linux` + `kernel`) y `dist`
incluye los 16 repos de componentes bajo `repos/` (incluido `repos/services`).
Se valida con los smokes de `repos/tests`, `cargo test -p kernel-tools` y la
ejecución manual. Corte 2026-12-29 (extracción/neutralización de semántica
Linux residual y KNA-1 ampliada): `xtask uefi` sigue compilando
`--features uefi,abi-linux`; `kernel-services` (773 tests), `abi-linux`
(880 = 60 contrato + 820 adaptador, 60 standalone) y `kavrion-abi` (37) son los
conteos vigentes; el total del workspace es 3251 tests (0 failed, 7 ignored) y
el build native-only no enlaza `abi-linux`. Los fixtures Linux de
`repos/tests/userland/linux/` están gateados: `build.sh` sin
`KAVRION_ABI=linux`/`KAVRION_BUILD_LINUX_FIXTURES=1` sale con rc=2. Los
cambios de código de esa pasada están commiteados y pusheados a `dev` (mergeado a `main` mediante PR) en
los repos afectados.

| Documento | Contenido |
|---|---|
| [`docs/proposito-y-estado.md`](docs/proposito-y-estado.md) | Propósito, estado y límite de tamaño. |
| [`docs/comandos.md`](docs/comandos.md) | Lista de comandos y qué hace cada uno. |
| [`docs/reglas-y-workspace.md`](docs/reglas-y-workspace.md) | Reglas de operación, detección de OVMF y nota de workspace. |
| [`docs/licencia.md`](docs/licencia.md) | Licencia doble y archivos de licencia. |
| [`docs/tecnica.md`](docs/tecnica.md) | Diseño, tabla de comandos, detección de OVMF y próximos pasos. |
| [`docs/estructura.md`](docs/estructura.md) | Árbol, zonas de `src/main.rs` y dónde añadir comandos. |

Portal de documentación: [`docs/README.md`](docs/README.md) (índice y estado).

Licencia: doble GPL-3.0-or-later o comercial Kavrion - X - Xscriptor; ver [`LICENSE`](LICENSE), [`LICENSE-GPL-3.0`](LICENSE-GPL-3.0) y [`COMMERCIAL.md`](COMMERCIAL.md).

## `kma-sign`

`cargo xtask kma-sign <module.kmod> [--seed-hex HEX]` calcula el digest canónico
de KMA (SHA-512 con `.kma.signature` a cero), firma con Ed25519 y escribe la
firma y el `key_id` (`SHA-512(pubkey)[..16]`) en la sección. La semilla por
defecto es la clave de desarrollo de los fixtures, no una clave de producción.
