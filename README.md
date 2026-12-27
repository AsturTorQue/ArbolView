<p align="center">
  <img src="packaging/arbolview.png" width="96" alt="">
</p>

<h1 align="center">ÁrbolView</h1>

<p align="center">
  <b>Mira qué carpetas llenan tus discos.</b><br>
  Analizador de espacio en disco para <b>Linux, Windows y macOS</b> — árbol de carpetas,
  mapa de bloques, historial, duplicados y limpieza.<br>
  <i>See which folders fill your disks — <a href="#english">English below</a>.</i>
</p>

<p align="center">
  <a href="https://github.com/AsturTorQue/ArbolView/releases/latest"><img src="https://img.shields.io/github/v/release/AsturTorQue/ArbolView?label=descargar" alt="Última versión"></a>
  <a href="https://github.com/AsturTorQue/ArbolView/actions/workflows/ci.yml"><img src="https://github.com/AsturTorQue/ArbolView/actions/workflows/ci.yml/badge.svg" alt="Compilación"></a>
  <img src="https://img.shields.io/badge/Linux%20·%20Windows%20·%20macOS-x64%20%2B%20ARM-2e8b57" alt="Plataformas">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-blue" alt="MIT"></a>
</p>

![ÁrbolView: árbol de carpetas y mapa de bloques](docs/screenshot.png)

## Capturas

| | |
|---|---|
| ![Tema oscuro, tipos de archivo](docs/dark-types.png) | ![Tema Océano, archivos más grandes](docs/ocean-largest.png) |
| **Tema oscuro** · espacio por tipo de archivo | **Tema Océano** · los archivos más grandes |
| ![Tema Atardecer, antigüedad](docs/sunset-age.png) | ![Interfaz en inglés, tema Bosque](docs/english-forest.png) |
| **Tema Atardecer** · archivos por antigüedad | **En inglés**, tema Bosque · mapa de bloques |

## Descargar

En **[Releases](https://github.com/AsturTorQue/ArbolView/releases/latest)** está la última
versión para cada sistema:

| Sistema | Archivo | Cómo abrirlo |
|---|---|---|
| Linux Intel/AMD | `ArbolView-<versión>-x86_64.AppImage` | `chmod +x ArbolView-*.AppImage` y doble clic |
| Linux ARM (Raspberry Pi 4/5…) | `ArbolView-<versión>-aarch64.AppImage` | igual |
| Windows Intel/AMD | `ArbolView-<versión>-windows-x64.zip` | Descomprimir y abrir `ArbolView.exe` (no se instala) |
| Windows ARM (Snapdragon, Surface…) | `ArbolView-<versión>-windows-arm64.zip` | igual |
| macOS Apple Silicon e Intel | `ArbolView-<versión>-macOS.dmg` (universal) | Arrastrar ÁrbolView a Aplicaciones |

> **macOS:** la app no está firmada por Apple; la primera vez ábrela con clic derecho ▸ Abrir
> (o Ajustes ▸ Privacidad y seguridad ▸ «Abrir igualmente»).
> **Windows:** SmartScreen puede avisar: «Más información» ▸ «Ejecutar de todas formas».

## Qué hace

**Ver el espacio**
- Árbol de carpetas ordenado por tamaño: tamaño, espacio real en disco, archivos, carpetas,
  peso relativo y fecha (en Linux y macOS también dueño y permisos).
- Mapa de bloques, tipos de archivo, archivos más grandes, antigüedad y discos montados.
- Buscador por nombre y filtros por tamaño, antigüedad y tipo (vídeos, imágenes, comprimidos…).

**Seguir el espacio en el tiempo**
- Cada escaneo se guarda: la pestaña **Historial** muestra qué carpetas crecieron, bajaron,
  son nuevas o desaparecieron, con una gráfica.
- **Escaneos programados** cada hora, día o semana aunque la app esté cerrada.

**Liberar espacio**
- Enviar a la papelera con **deshacer** (Supr / Ctrl+Z).
- **Buscar duplicados** por contenido, aunque se llamen distinto.
- **Limpieza rápida**: cachés, papelera, temporales, paquetes y registros viejos del sistema.
- **Comparar dos carpetas**: qué hay solo en una, solo en la otra o distinto.

**Y además**
- Informes en **PDF, HTML, CSV y JSON**.
- **Línea de comandos** para scripts y tareas automáticas.
- Abrir como **root** (Linux) o **administrador** (Windows) para ver todo el sistema.
- 4 idiomas (español, English, português, français) y 6 temas.
- Enlaces simbólicos sin seguir (nada se cuenta dos veces) y enlaces duros una sola vez.

## Línea de comandos

```sh
arbolview scan ~ --format pdf -o ~/informe.pdf      # informe en PDF
arbolview scan / --format json --depth 3            # datos para otros programas
arbolview scan /srv --warn-free 10 --quiet || echo "¡Disco casi lleno!"   # código 3 si <10 % libre
arbolview history ~                                 # evolución en el tiempo
arbolview schedule add ~ --every daily              # escaneo diario programado
arbolview --help
```

En Windows, desde una terminal: `ArbolView.exe scan C:\Users\<usuario> --format html`.

Códigos de salida: `0` bien · `1` error · `2` uso incorrecto · `3` poco espacio libre.

## Si no abre

- La app muestra un aviso con el motivo y guarda los detalles en `crash.log`:
  Windows `%APPDATA%\arbolview\crash.log` · Linux `~/.local/share/arbolview/crash.log` ·
  macOS `~/Library/Application Support/arbolview/crash.log`.
- Casi siempre son los controladores gráficos: actualízalos.
- Para forzar el modo de dibujo: `ARBOLVIEW_RENDERER=glow` (OpenGL) o
  `ARBOLVIEW_RENDERER=wgpu` (Direct3D / Vulkan / Metal).

## Privacidad

ÁrbolView no se conecta a internet ni envía nada. Sus ajustes, historial y escaneos
guardados se quedan en tu equipo (carpeta de datos de usuario, subcarpeta `arbolview`).

## Compilar

Hace falta [Rust](https://rustup.rs) (estable).

```sh
cargo build --release        # el programa queda en target/release/arbolview
cargo test                   # pruebas
```

Paquetes de cada sistema: ver [`packaging/README.md`](packaging/README.md).

### Publicar una versión

1. Cambia `version` en `Cargo.toml` y anota los cambios en `CHANGELOG.md`.
2. `git commit -am "Versión X.Y.Z"` y `git tag vX.Y.Z` (el mismo número que en `Cargo.toml`).
3. `git push && git push --tags`

GitHub Actions compila Linux y Windows (x64 y ARM) y macOS (universal) y publica los
archivos en *Releases*. Cada `push` comprueba además que compila y pasa las pruebas.

### Capturas del README

Se generan con la propia app, sobre una carpeta del sistema y sin datos de usuario:

```sh
ARBOLVIEW_THEME=dark ARBOLVIEW_SHOT_TAB=types \
  arbolview /usr/share/doc --screenshot docs/dark-types.png
```

`ARBOLVIEW_THEME`: light, dark, forest, ocean, sunset, contrast ·
`ARBOLVIEW_SHOT_TAB`: map, types, largest, age, history, disks ·
`ARBOLVIEW_LANG`: es, en, pt, fr.

---

## English

ÁrbolView shows which folders take up space: a size-sorted folder tree, a tree map, file
types, largest files and file age; history of every scan with charts and scheduled scans;
trash with undo, duplicate finder, quick clean-up, folder comparison and filters;
PDF/HTML/CSV/JSON reports and a command line (`arbolview --help`). It runs on Linux,
Windows and macOS, on Intel/AMD and ARM, in Spanish, English, Portuguese and French, and
never connects to the internet.

**Download** the AppImage (Linux), zip (Windows) or dmg (macOS) from the
[latest release](https://github.com/AsturTorQue/ArbolView/releases/latest).

**Build** with `cargo build --release`. To publish, bump the version in `Cargo.toml`, tag it
with the same number (`git tag vX.Y.Z`) and push the tag.

## Licencia / License

[MIT](LICENSE)
