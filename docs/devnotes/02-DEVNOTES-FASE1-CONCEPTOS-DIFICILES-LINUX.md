# Conceptos de mayor dificultad: UNIX y Linux

A continuación se documentan los conceptos de los sistemas operativos basados en UNIX y Linux que suelen presentar mayor dificultad de comprensión, explicados detalladamente.

---

## 1. La abstracción "Todo es un archivo"

Este es uno de los pilares de UNIX más difíciles de asimilar para usuarios acostumbrados a interfaces gráficas.

**Concepto:** En Linux, no solo los documentos de texto son archivos; también lo es el hardware, los procesos y las conexiones de red.

**Implicación práctica:** Esto permite que un programador use las mismas herramientas básicas (abrir, leer, escribir) para interactuar con un disco duro en `/dev/sda` que las que usaría para un archivo de texto. El directorio `/dev` contiene archivos que representan físicamente los dispositivos conectados al sistema.

---

## 2. Diferencia entre Terminal, Shell y CLI

A menudo se usan como sinónimos, pero representan capas distintas de interacción:

- **Terminal (Interfaz):** Es el "mostrador". Históricamente un dispositivo físico (teclado y pantalla), hoy es un emulador de terminal — una ventana de software como xterm o Windows Terminal — donde el usuario escribe.

- **Shell (Intérprete):** Es el "barista". Es el programa que recibe lo que escribes, analiza la sintaxis y lo traduce en instrucciones que el kernel puede ejecutar. Ejemplos: Bash, Zsh, PowerShell.

- **CLI (Línea de Comandos):** Es el mecanismo general de interacción basado en texto, a diferencia de la GUI (interfaz gráfica).

---

## 3. El sistema de archivos jerárquico y el FHS

A diferencia de Windows, que usa letras de unidad (C:, D:), Linux organiza todo bajo un único punto de origen: la raíz `/`.

**Filesystem Hierarchy Standard (FHS):** Convenio que define qué debe ir en cada carpeta para garantizar consistencia entre distribuciones.

Directorios que suelen generar confusión:

- **`/etc`:** No contiene programas, sino únicamente archivos de configuración del sistema y los servicios.

- **`/proc` y `/sys`:** Son sistemas de archivos virtuales. No ocupan espacio real en disco; exponen información del kernel y los procesos en tiempo real.

- **`/usr` (User System Resources):** No es para archivos de usuarios — eso es `/home` — sino para programas y librerías instaladas por el sistema.

---

## 4. Permisos en notación octal

Comprender por qué un archivo tiene permiso `755` o `644` requiere entender la base 8 y la suma de bits.

**Los tres niveles:** Los permisos se asignan al Usuario (propietario), al Grupo y a Otros.

**Los valores numéricos:**

| Acción | Símbolo | Valor |
|--------|---------|-------|
| Lectura | `r` | 4 |
| Escritura | `w` | 2 |
| Ejecución | `x` | 1 |

**Ejemplos de combinaciones:**

- `7` (4+2+1): Permisos totales — `rwx`
- `5` (4+0+1): Lectura y ejecución — `r-x`
- `4` (4+0+0): Solo lectura — `r--`

**Ejemplo completo — `chmod 755`:**

| Nivel | Valor | Permisos |
|-------|-------|----------|
| Usuario (dueño) | 7 | Lectura, escritura y ejecución |
| Grupo | 5 | Lectura y ejecución |
| Otros | 5 | Lectura y ejecución |

---

## 5. Tuberías (pipes) y redireccionamiento

Estos conceptos permiten la componibilidad: la capacidad de crear operaciones complejas uniendo programas simples.

**Tubería (`|`):** Toma la salida de un comando y la inyecta directamente como entrada del siguiente.

> Analogía: es como una cadena de montaje donde el producto terminado de un trabajador es la materia prima del siguiente.

```bash
cat /var/log/syslog | grep "error" | wc -l
# cat lee el archivo → grep filtra errores → wc cuenta las líneas
```

**Redireccionamiento:** Desvía la salida que normalmente iría a la pantalla hacia un archivo físico.

| Operador | Comportamiento | Ejemplo |
|----------|---------------|---------|
| `>` | Escribe en archivo (sobreescribe) | `ls > lista.txt` |
| `>>` | Escribe en archivo (añade al final) | `echo "ok" >> log.txt` |
| `<` | Toma entrada desde un archivo | `sort < nombres.txt` |
| `2>` | Redirige los errores | `cmd 2> errores.log` |

---

## 6. WSL 1 vs. WSL 2

La diferencia técnica es profunda aunque la experiencia de usuario parezca similar.

- **WSL 1:** Utilizaba una capa de traducción que mapeaba las llamadas al sistema de Linux a equivalentes de Windows. Esto limitaba la compatibilidad con muchas herramientas Linux.

- **WSL 2:** Utiliza una máquina virtual ligera con un kernel de Linux real. Esto permite compatibilidad total con herramientas Linux (como Docker nativo) y un rendimiento de sistema de archivos notablemente mayor.

| Aspecto | WSL 1 | WSL 2 |
|---------|-------|-------|
| Kernel | Capa de traducción | Kernel Linux real |
| Compatibilidad | Limitada | Total (ELF-64) |
| Docker | No soportado | Integración completa |
| Rendimiento de archivos | Mejor en archivos Windows | Mejor en archivos Linux |
