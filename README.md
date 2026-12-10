<!-- generated from template.md and entries/ on every merge to main. edit those, not this file. -->

# Mach Ecosystem

Every project written in or for the [Mach](https://github.com/briar-systems/mach) programming language.

Browse it with search, sorting, and project details at [machlang.org/ecosystem](https://machlang.org/ecosystem/). For a hand-picked selection, see [Awesome Mach](https://github.com/briar-systems/awesome-mach).

> This list is created via user submission. If your project is missing, please take a look at [CONTRIBUTING.md](CONTRIBUTING.md)!

## Contents

- [Language](#language)
- [Tooling](#tooling)
- [Editor support](#editor-support)
- [Web](#web)
- [Networking](#networking)
- [Cryptography](#cryptography)
- [Data and compression](#data-and-compression)
- [General libraries](#general-libraries)
- [Graphics](#graphics)
- [Media and assets](#media-and-assets)
- [GUI](#gui)
- [Game Dev](#game-dev)
- [Emulation](#emulation)
- [Simulation](#simulation)
- [Operating systems](#operating-systems)
- [Applications](#applications)
- [Examples](#examples)
- [Archived](#archived)

## Language

_The compiler, toolchain, and standard library._

- [mach](https://github.com/briar-systems/mach) - The Mach compiler and toolchain: a systems programming language with no hidden behavior.
- [mach-std](https://github.com/briar-systems/mach-std) - The Mach standard library.
- [masc](https://github.com/briar-systems/masc) - Assembler and instruction set catalog for x86-64, AArch64, RISC-V, wasm, and SPIR-V.
- [mink](https://github.com/briar-systems/mink) - Linker and target catalog for ELF, PE, Mach-O, wasm, and SPIR-V.
- [mirl](https://github.com/briar-systems/mirl) - Intermediate representation, optimizer, and code generation behind the Mach compiler.

## Tooling

_Language servers, grammars, templates, and benchmarks._

- [mach-bench](https://github.com/briar-systems/mach-bench) - Paired Mach and C benchmarks with identical kernels and data, checksum-verified, used to measure Mach codegen.
- [mach-template](https://github.com/briar-systems/mach-template) - Starting point for Mach projects with library layout, tiered CI, tag-driven releases, and branch rules as data.
- [mach-tree-sitter](https://github.com/briar-systems/mach-tree-sitter) - Tree-sitter grammar for Mach.

## Editor support

_Plugins and extensions for editors._

- [mach-vscode](https://github.com/briar-systems/mach-vscode) - Mach support for Visual Studio Code.
- [mach-zed](https://github.com/briar-systems/mach-zed) - Mach support for Zed with syntax highlighting, indentation, and code outline.
- [mach.vim](https://github.com/angluca/mach.vim) - Vim plugin for Mach language.

## Web

_Servers and frameworks for building on the web._

- [graft](https://github.com/briar-systems/graft) - Hosts laurel applications in-process in hedge.
- [hedge](https://github.com/briar-systems/hedge) - Lightweight production web server written in Mach.
- [laurel](https://github.com/briar-systems/laurel) - Lightweight production web application framework for Mach.

## Networking

_Protocols and transports._

- [mach-acme](https://github.com/briar-systems/mach-acme) - Lightweight ACME client.
- [mach-fetch](https://github.com/briar-systems/mach-fetch) - HTTP client over TCP and TLS.
- [mach-http](https://github.com/briar-systems/mach-http) - Lightweight HTTP protocol engines.
- [mach-quic](https://github.com/briar-systems/mach-quic) - Lightweight QUIC transport.
- [mach-tls](https://github.com/briar-systems/mach-tls) - Lightweight TLS.

## Cryptography

_Cryptographic primitives and protocols._

- [mach-crypto](https://github.com/briar-systems/mach-crypto) - Lightweight cryptographic primitives.
- [mach-pki](https://github.com/briar-systems/mach-pki) - X.509 certificates, CMS signed data, and PKI message formats.

## Data and compression

_Readers and writers for data formats, text encodings, and compression._

- [mach-deflate](https://github.com/briar-systems/mach-deflate) - DEFLATE compression with zlib and gzip framing, and CRC-32.
- [mach-encoding](https://github.com/briar-systems/mach-encoding) - Text encodings such as base64.
- [mach-json](https://github.com/briar-systems/mach-json) - JSON reading and writing.
- [mach-toml](https://github.com/briar-systems/mach-toml) - TOML reading.
- [mach-yaml](https://github.com/briar-systems/mach-yaml) - YAML reading and writing.
- [mach-zstd](https://github.com/briar-systems/mach-zstd) - Zstandard compression.

## General libraries

_Math, text processing, threading, and other building blocks._

- [mach-math](https://github.com/briar-systems/mach-math) - Vector, matrix, and quaternion math.
- [mach-posix-threads](https://github.com/briar-systems/mach-posix-threads) - Host thread backend for std, built on pthread_create.
- [mach-regex](https://github.com/briar-systems/mach-regex) - Linear-time regular expressions in RE2 syntax.

## Graphics

_GPU APIs, windowing, and shaders._

- [mach-gl](https://github.com/briar-systems/mach-gl) - OpenGL 4.6 core bindings generated from the Khronos registry.
- [mach-glfw](https://github.com/briar-systems/mach-glfw) - GLFW 3.4 bindings.
- [mach-shader](https://github.com/briar-systems/mach-shader) - Shader-side math that lowers to GLSL.std.450 on SPIR-V targets.
- [mach-vk](https://github.com/briar-systems/mach-vk) - Vulkan API declarations.

## Media and assets

_Images, fonts, documents, models, and audio._

- [mach-audio](https://github.com/briar-systems/mach-audio) - Audio with a minimal device-layer binding and pure Mach mixing and DSP.
- [mach-font](https://github.com/briar-systems/mach-font) - Pure Mach TrueType parsing and rasterization.
- [mach-gltf](https://github.com/briar-systems/mach-gltf) - Pure Mach glTF 2.0 loader.
- [mach-image](https://github.com/briar-systems/mach-image) - Pure Mach image decoding and encoding.
- [mach-pdf](https://github.com/briar-systems/mach-pdf) - PDF writing, reading, forms, signatures and PDF/A.

## GUI

_User interface libraries._

- [blit](https://github.com/briar-systems/blit) - Immediate-mode GUI library.
- [loom](https://github.com/briar-systems/loom) - Immediate-mode terminal UI library.

## Game Dev

_Engines, frameworks, and game tooling._

- [boom](https://github.com/briar-systems/boom) - 2D-first, 3D-capable game engine.
- [mach-raylib](https://github.com/Angluca/mach-raylib) - Mach bindings for Raylib.
- [mach-sdl](https://github.com/Wmakes/mach-sdl) - SDL3 bindings, with SDL3_ttf, SDL3_image and SDL3_mixer.

## Emulation

_Emulators, emulation APIs, and related tooling._

- [mach-libretro](https://github.com/Wmakes/mach-libretro) - Native libretro bindings.

## Simulation

_Physics and other simulation._

- [mach-phys](https://github.com/briar-systems/mach-phys) - Pure Mach 2D and 3D physics.

## Operating systems

_Operating systems, kernels, and bootloaders._

- [MachOS](https://github.com/Wmakes/MachOS) - Unix-like operating system for x86_64 with its own bootloader, kernel, and userland.

## Applications

_Programs written in Mach._

- [cellar](https://github.com/octalide/cellar) - Interactive cellular-automata editor and visualizer with weighted outer-totalistic kernels of any radius, multiple colour modes, and pattern saving.
- [DOOMACH](https://github.com/NickDrohan/DOOMACH) - Port of the Doom engine and its shareware episode, with lockstep co-op and deathmatch over a relay, an OPL2 music synthesizer, and neural-network bots.
- [machete](https://github.com/NickDrohan/machete) - UCI chess engine with a neural-network evaluation, named for what it does to a variation tree.
- [Machfuck](https://github.com/Wmakes/Machfuck) - Brainfuck interpreter and compiler that builds native executables for any Mach target by transpiling to Mach.
- [Ramjet](https://github.com/Wmakes/Ramjet) - Independent RAR-compatible archiver.

## Examples

_Small projects that show how Mach is written._

- [mach-sieve](https://github.com/briar-systems/mach-sieve) - Sieve of Eratosthenes showing the intended layout of a Mach project and its dependencies.

## Archived

_Projects no longer maintained, kept for the record._

- [mach-lsp](https://github.com/briar-systems/mach-lsp) - Language server, superseded by the compiler's own mach lsp from mach 7.10.
- [mach-mdns](https://github.com/briar-systems/mach-mdns) - mDNS and DNS-SD (RFC 6762 and 6763) library.
- [mach-mqtt](https://github.com/briar-systems/mach-mqtt) - MQTT 3.1.1 protocol library and broker.

## Contributing

Adding a project takes one json file. See [CONTRIBUTING.md](CONTRIBUTING.md).
