# Julio — jucemepe2312
 
Programador de sistemas autodidacta. Construyo herramientas de bajo nivel en C puro, sin dependencias innecesarias.
 
Trabajo con `fork`, `pipe`, `read`, `write`, `open`, `/proc` y `/sys`. Prefiero entender la llamada al sistema antes que envolverla en una abstracción.

```md
[![My Skills](https://skillicons.dev/icons?i=c, bash, github, git, linux, nvim, raspberrypi, vscodium)](https://skillicons.dev)
``

## Principios
 
- Software libre, privacidad y cero telemetría.
- C, ASM y POSIX. Sin frameworks que no hagan falta.
- Sin hilos cuando basta con `g_unix_fd_add`.
- Uso IA como copiloto. Todo lo que genera se revisa, se adapta y lo defiendo. El arquitecto soy yo.
 
## Proyecto principal: Átomo
 
Ecosistema de 10 herramientas de sistema para Linux. Un solo monorepo, un Makefile maestro y un instalador global.
 
| Herramienta | Qué hace |
|---|---|
| **Átomo** | Launcher TUI para el resto de herramientas. |
| **Graviton** | Clona o actualiza el repo, compila con `make` e instala con `sudo make install`. |
| **Quark** | Editor de texto en GTK4 + GtkSourceView. Terminal integrada (Fermion), temas Material You y formateador de C propio. |
| **Electron** | `grep` recursivo con salida para humanos. Soporta `-i`. |
| **Neutron** | Grabador de ISOs en TUI. Detecta USBs vía `/sys/block`, lee MBR y verifica la grabación con Gluon. |
| **Gluon** | Verificador SHA-256 con OpenSSL EVP, en streaming y sin cargar el archivo en RAM. |
| **Muon** | Desensamblador x86 básico: opcodes a mnemónicos. |
| **Photon** | Benchmark de CPU, disco y memoria con `clock_gettime`, `fsync` y `volatile`. Sin números inflados. |
| **Tachyon** | Monitor de red en TUI sobre `/proc/net/dev`. |
| **Neutrino** | Sniffer con raw sockets. Captura TCP/UDP y muestra IPs y puertos. |
 
Repositorio: [jucemepe2312/ATOMO](https://github.com/jucemepe2312/ATOMO) · Sitio: https://jucemepe2312.github.io/ATOMO/
 
## Otros proyectos
 
- **Mini OS**: kernel multiboot que arranca con GRUB y escribe en VGA. En pausa mientras profundizo en ASM y ncurses.
- **aprendiendo_gtk4**: ejemplos progresivos de GTK4.
- **mis_proyectos_c**: mis primeros programas en C. Los conservo como historial.
 
## Stack
 
- **Lenguajes:** C, Bash, ASM (x86), Lua, HTML/CSS
- **Sistema:** Linux (Arch/Manjaro), POSIX, procesos, pipes, sockets, raw sockets, `/proc`, `/sys`
- **Librerías:** GTK4, GtkSourceView, GLib, OpenSSL (EVP), ncurses
- **Herramientas:** Git, Make, GCC, Clang, GDB, strace, Valgrind
 
## Entorno
 
Manjaro Linux, Hyprland, Serpantinum (shell Material You), Nunito como fuente del sistema, Floorp, VSCodium y Quark.
 
