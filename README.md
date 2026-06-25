# Gava Simracing — Releases

Repositorio **público** con las **releases** (binarios) de todos los productos
Gava Simracing. El **código fuente vive en repos privados** (uno por producto);
acá solo se publican los artefactos para descarga y para el chequeo de versiones
de la app **Gava Hub**.

## Productos

| Producto | Prefijo de tag | Artefactos |
|----------|----------------|------------|
| Gava Hub (GUI) | `gava-hub-` | `GavaHub-vX.Y.Z.exe` |
| Belt Tensioner (firmware) | `belt-tensioner-fw-` | `belt-tensioner-vX.Y.Z.hex` / `.bin` |
| GT One DD / BASE (firmware) | `base-dd-` | `base-dd-vX.Y.Z.hex` / `.bin` |
| PlateBox (firmware) | `platebox-` | `platebox-vX.Y.Z.*` |
| TouchDeck (firmware) | `touchdeck-` | `touchdeck-vX.Y.Z.*` |

## Convención de versionado

- Como un solo repo aloja releases de **varios productos**, cada tag lleva
  **prefijo de producto + SemVer**: por ej. `gava-hub-v1.0.0`,
  `belt-tensioner-fw-v0.2.0`, `base-dd-v2.2.0`.
- `GET /releases` lista todas; el cliente filtra por prefijo y elige el SemVer
  más alto (no usar `/releases/latest`, que es global al repo).
- Cada release adjunta el binario del producto como **asset**.

## Chequeo de versiones (Gava Hub)

La app consulta `https://api.github.com/repos/martingava/gavasimracing/releases`
(repo público → sin token), filtra por el prefijo del producto, compara el
SemVer más alto contra la versión instalada/conectada y ofrece actualizar.
