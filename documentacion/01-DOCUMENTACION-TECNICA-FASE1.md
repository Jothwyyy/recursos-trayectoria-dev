# UNIX, Linux y el entorno de desarrollo moderno

## 1. UNIX: Origen y dominio de la infraestructura moderna

UNIX es un sistema operativo creado a finales de los años 60 en los Laboratorios Bell de AT&T por Ken Thompson y Dennis Ritchie. No fue diseñado para dominar el mundo: fue una respuesta pragmática a las limitaciones técnicas de los sistemas de aquella época. Su éxito se explica por tres pilares filosóficos que resultaron ser extraordinariamente duraderos.

### 1.1 Pilares filosóficos

1. **DOTADIW (Do One Thing And Do It Well).** Cada programa debe resolver un único problema específico. La complejidad se construye componiendo herramientas simples, no creando programas monolíticos.
2. **Composibilidad y tuberías (pipes).** Los programas se encadenan: la salida de uno es la entrada del siguiente. Esto permite construir flujos de trabajo complejos sin escribir código nuevo.
3. **Todo es un archivo.** Dispositivos, sockets de red y procesos se representan como archivos y se acceden con operaciones de lectura y escritura.
4. **Portabilidad y lenguaje C.** Dennis Ritchie creó C específicamente para reescribir UNIX, logrando que el sistema fuera portable entre distintas arquitecturas de hardware con cambios mínimos en el código fuente.

### 1.2 Ejemplo de composibilidad

El siguiente ejemplo muestra cómo tres herramientas independientes se encadenan para contar errores en un archivo de log. Ninguna de las tres sabe de la existencia de las otras; la shell las conecta:

```bash
cat /var/log/syslog | grep 'error' | wc -l

# cat  -> lee el contenido del archivo
# grep -> filtra solo las líneas que contienen 'error'
# wc   -> cuenta cuántas líneas resultan
```

### 1.3 Línea de tiempo y legado

1. **1969:** Ken Thompson escribe el primer UNIX en un PDP-7 de Bell Labs.
2. **1972-73:** Dennis Ritchie crea el lenguaje C para reescribir UNIX y hacerlo portable.
3. **1983:** Richard Stallman lanza el proyecto GNU para crear un sistema operativo libre compatible con UNIX.
4. **1991:** Linus Torvalds, con 21 años, publica el kernel de Linux como proyecto personal.
5. **Actualidad:** Linux corre en servidores en la nube, Android, routers y dispositivos embebidos. macOS utiliza el núcleo Darwin, derivado de BSD. Docker y Kubernetes aplican directamente la filosofía de componibilidad de UNIX.

---

## 2. Windows vs. Linux en entornos de desarrollo

La elección del sistema operativo no es una preferencia estética: impacta directamente en el rendimiento, la compatibilidad con herramientas y la cantidad de problemas del tipo *“funciona en mi máquina pero no en el servidor”*.

### 2.1 Comparativa

| Categoría | Linux | Windows |
|---|---|---|
| Docker / contenedores | Nativo sobre el kernel. Sin overhead. | Requiere virtualización mediante Hyper-V o WSL2. Puede ser más lento en operaciones de entrada/salida. |
| Paridad con producción | Idéntico al entorno de servidores en la nube como AWS, GCP y Azure. | Diferencias en rutas, permisos y saltos de línea pueden generar errores. |
| Gestión de paquetes | `apt`, `dnf`, `pacman`. Un comando instala herramientas. | `winget` y PowerShell. Ecosistema menos maduro para desarrollo tipo UNIX. |
| Consumo de recursos | Ligero y eficiente por diseño. | Mayor consumo de RAM desde el inicio del sistema. |
| Seguridad / privacidad | Código abierto, modelo de permisos granular y sin telemetría obligatoria. | Telemetría activa por defecto y actualizaciones forzadas. |
| Software comercial | Puede requerir alternativas o soluciones externas. | Soporte nativo para software empresarial como Adobe y Office. |

### 2.2 Cuándo elegir cada sistema

1. **Linux:** desarrollo web, backend, DevOps y trabajo con contenedores.
2. **Windows:** software empresarial, videojuegos y desarrollo con DirectX.
3. **macOS:** punto intermedio; sistema UNIX por debajo con acceso a software propietario.
4. **WSL 2 sobre Windows:** permite trabajar con herramientas Linux sin abandonar Windows.

---

## 3. WSL: herramientas Linux dentro de Windows

El **Windows Subsystem for Linux (WSL)** permite ejecutar un entorno Linux completo directamente sobre Windows, sin arranque dual y sin instalar una máquina virtual convencional. Es la solución de Microsoft para desarrolladores que necesitan Linux pero trabajan en Windows.

### 3.1 WSL 1 vs WSL 2

| Aspecto | WSL 1 | WSL 2 |
|---|---|---|
| Kernel | Capa de traducción de llamadas al sistema. | Kernel de Linux real dentro de una VM ligera. |
| Compatibilidad | Limitada. Algunas aplicaciones Linux no funcionan correctamente. | Alta compatibilidad con binarios ELF-64, Docker y bases de datos. |
| Rendimiento de archivos | Mejor en archivos del sistema Windows. | Mejor en archivos del sistema Linux. |
| Docker | No soportado de forma nativa. | Integración completa con Docker Desktop. |

### 3.2 Interoperabilidad entre sistemas

La integración entre Windows y Linux en WSL 2 es bidireccional:

1. `explorer.exe .` abre el Explorador de Windows desde la terminal Linux.
2. `/mnt/c/` permite acceder al disco C: de Windows desde Linux.
3. `\\wsl$\Ubuntu` permite acceder al sistema de archivos Linux desde el Explorador.
4. `code .` abre VS Code desde un directorio Linux.
5. `localhost` permite acceder desde Windows a servidores ejecutados en WSL.
6. `WSLENV` permite compartir variables de entorno entre ambos sistemas.

### 3.3 Instalación básica

```powershell
# Desde PowerShell como administrador
wsl --install

# Instalar una distribución específica
wsl --install -d Ubuntu

# Ver distribuciones disponibles
wsl --list --online
```

**Flujo de trabajo recomendado:** editar código con VS Code en Windows, ejecutar el código en Linux con rendimiento nativo y usar Docker Desktop integrado con WSL 2.

---

## 4. Estructura de archivos en Linux

Linux organiza todo en un único árbol jerárquico que parte del directorio raíz `/`. No existen letras de unidad como `C:\` o `D:\`. Los discos, USBs y particiones se montan como subdirectorios dentro de ese árbol.

### 4.1 Directorios principales

| Directorio | Descripción |
|---|---|
| `/` | Raíz del sistema completo. Todo el árbol cuelga de aquí. |
| `/bin` | Comandos esenciales disponibles para todos los usuarios. |
| `/sbin` | Comandos de administración del sistema. |
| `/etc` | Archivos de configuración de servicios y del sistema. |
| `/home` | Carpetas personales de los usuarios. |
| `/root` | Carpeta personal del superusuario. |
| `/dev` | Dispositivos representados como archivos. |
| `/proc` | Sistema de archivos virtual con información del kernel y procesos. |
| `/var` | Datos variables: logs, colas de correo y bases de datos. |
| `/tmp` | Archivos temporales. |
| `/usr` | Programas y librerías de usuario. |
| `/opt` | Software de terceros instalado manualmente. |

### 4.2 Diferencias clave frente a Windows

1. **Sensibilidad a mayúsculas:** `Archivo.txt` y `archivo.txt` son archivos distintos.
2. **Separador de ruta:** Linux usa `/`, mientras que Windows usa `\`.
3. **Archivos ocultos:** un punto al inicio oculta el archivo, por ejemplo `.bashrc`.
4. **Montado de dispositivos:** los discos externos se montan en rutas como `/media/usuario/disco`.

> **Advertencia:** el directorio `/etc` contiene la configuración de casi todo el sistema. Modificarlo sin cuidado puede dejar servicios inoperables.

```bash
cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak
```

---

## 5. Terminal, shell y comandos básicos

### 5.1 Terminal vs shell

Son dos componentes distintos que se confunden con frecuencia:

1. **Terminal:** ventana visual que muestra texto y recibe entrada del usuario, como GNOME Terminal, iTerm2, Windows Terminal o Alacritty.
2. **Shell:** programa que interpreta los comandos y se comunica con el kernel, como Bash, Zsh, Fish o sh.

> La terminal es el micrófono y los altavoces. La shell es el cerebro.

### 5.2 Mecanismos operativos del shell

#### Variable `PATH`

Cuando se escribe un comando como `python3`, la shell busca el ejecutable en cada directorio listado en la variable `PATH`.

```bash
echo $PATH
# Resultado: /usr/local/bin:/usr/bin:/bin:/home/user/.local/bin

# Agregar un directorio propio al PATH
export PATH="$PATH:/home/user/mis-scripts"
```

#### Redireccionamiento de entrada y salida

| Operador | Función | Ejemplo |
|---|---|---|
| `>` | Redirige la salida y sobrescribe el archivo. | `ls > lista.txt` |
| `>>` | Redirige la salida agregando al final. | `echo 'entrada' >> log.txt` |
| `<` | Toma la entrada desde un archivo. | `sort < nombres.txt` |
| `|` | Conecta la salida de un comando con otro. | `cat log.txt | grep error` |
| `2>` | Redirige errores. | `comando 2> errores.log` |

### 5.3 Comandos de referencia

#### Navegación

| Comando | Sintaxis básica | Descripción |
|---|---|---|
| `pwd` | `pwd` | Muestra la ruta del directorio actual. |
| `ls` | `ls -la` | Lista archivos con detalles, permisos y ocultos. |
| `cd` | `cd ~` / `cd -` | Cambia de directorio. |
| `find` | `find . -name '*.log'` | Busca archivos por nombre, tipo o fecha. |

#### Gestión de archivos

| Comando | Sintaxis básica | Descripción |
|---|---|---|
| `mkdir` | `mkdir -p ruta/completa` | Crea directorios. |
| `cp` | `cp -r origen destino` | Copia archivos o directorios. |
| `mv` | `mv origen destino` | Mueve o renombra archivos. |
| `rm` | `rm -rf directorio` | Elimina sin confirmación. Usar con cuidado. |

#### Administración del sistema

| Comando | Sintaxis básica | Descripción |
|---|---|---|
| `sudo` | `sudo comando` | Ejecuta con permisos de superusuario. |
| `chmod` | `chmod 755 script.sh` | Cambia permisos de archivos. |
| `chown` | `chown usuario:grupo archivo` | Cambia propietario y grupo. |
| `man` | `man grep` | Abre el manual de un comando. |
| `which` | `which python3` | Muestra la ruta del ejecutable. |
| `history` | `history` | Muestra el historial de comandos. |
| `grep` | `grep 'texto' archivo` | Busca texto en archivos o salidas de comandos. |

> **Advertencia sobre `rm -rf`:** este comando elimina archivos y directorios de forma permanente e irreversible. No existe papelera de reciclaje en la terminal. Verificar siempre la ruta antes de ejecutarlo.
