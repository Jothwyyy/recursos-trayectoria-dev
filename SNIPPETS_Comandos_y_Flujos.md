# Snippets - Comandos y flujos reutilizables

## Desarrollo Moderno y Workflow Profesional

## 1. Descripción general

Este documento reúne snippets reutilizables relacionados con las actividades realizadas durante las fases de trabajo.

Un snippet es un fragmento breve de código, comando, estructura o flujo que puede reutilizarse en futuros proyectos para ahorrar tiempo y mantener buenas prácticas.

En este archivo se incluyen snippets de:

- Linux y terminal.
- WSL.
- Git.
- GitHub.
- Markdown.
- Organización de carpetas.
- Flujos Jamstack.
- Flujos AWS.
- Plantillas básicas de documentación.

Este archivo forma parte del apartado de recursos personales de la entrega final.

## 2. Snippets de Linux

### 2.1 Ver ubicación actual

```bash
pwd
```

Uso: muestra la ruta actual dentro de la terminal.

### 2.2 Listar archivos y carpetas

```bash
ls
```

```bash
ls -la
```

Uso: lista archivos y carpetas. La opción `-la` muestra detalles y archivos ocultos.

### 2.3 Cambiar de carpeta

```bash
cd nombre-carpeta
```

```bash
cd ..
```

```bash
cd ~
```

Uso: permite navegar entre directorios.

### 2.4 Crear carpetas

```bash
mkdir docs
```

```bash
mkdir evidencias src assets
```

Uso: crea una o varias carpetas.

### 2.5 Crear archivos

```bash
touch README.md
```

```bash
touch docs/documentacion.md
```

Uso: crea archivos vacíos.

### 2.6 Copiar archivos

```bash
cp archivo.txt copia.txt
```

```bash
cp -r carpeta copia-carpeta
```

Uso: copia archivos o carpetas.

### 2.7 Mover o renombrar archivos

```bash
mv archivo.txt nuevo-nombre.txt
```

```bash
mv archivo.txt docs/
```

Uso: mueve o renombra archivos.

### 2.8 Eliminar archivos o carpetas

```bash
rm archivo.txt
```

```bash
rm -r carpeta
```

Uso: elimina archivos o carpetas.

Precaución: usar con cuidado, ya que puede borrar información permanentemente.

### 2.9 Ver contenido de un archivo

```bash
cat archivo.txt
```

```bash
less archivo.txt
```

Uso: permite visualizar contenido de archivos desde terminal.

### 2.10 Editar archivo con nano

```bash
nano README.md
```

Uso: abre un editor de texto en terminal.

## 3. Snippets de organización de workspace

### 3.1 Crear estructura básica de proyecto

```bash
mkdir docs evidencias src assets
touch README.md
```

### 3.2 Crear estructura para documentación

```bash
mkdir docs
touch docs/investigacion.md
touch docs/troubleshooting.md
touch docs/aprendizajes.md
touch docs/workflow.md
```

### 3.3 Crear estructura para evidencias

```bash
mkdir -p evidencias/capturas evidencias/infografias evidencias/mapas-mentales
```

### 3.4 Crear estructura por fases

```bash
mkdir Fase_1 Fase_2 Fase_3 Fase_4 Fase_5
```

### 3.5 Crear documentación y evidencias por fase

```bash
mkdir -p Fase_1/Documentacion Fase_1/Evidencias
mkdir -p Fase_2/Documentacion Fase_2/Evidencias
mkdir -p Fase_3/Documentacion Fase_3/Evidencias
mkdir -p Fase_4/Documentacion Fase_4/Evidencias
mkdir -p Fase_5/Documentacion Fase_5/Evidencias
```

## 4. Snippets de WSL

### 4.1 Ver distribuciones instaladas

```powershell
wsl --list --verbose
```

Uso: muestra distribuciones Linux instaladas y su estado.

### 4.2 Apagar WSL

```powershell
wsl --shutdown
```

Uso: detiene todas las distribuciones activas de WSL.

### 4.3 Actualizar paquetes en Ubuntu

```bash
sudo apt update
sudo apt upgrade
```

Uso: actualiza la lista de paquetes y los paquetes instalados.

### 4.4 Instalar un paquete

```bash
sudo apt install nombre-paquete
```

Ejemplo:

```bash
sudo apt install git
```

### 4.5 Abrir VS Code desde WSL

```bash
code .
```

Uso: abre la carpeta actual en Visual Studio Code usando la integración con WSL.

### 4.6 Abrir carpeta actual en el explorador de Windows

```bash
explorer.exe .
```

Uso: abre la ruta actual de WSL en el explorador de archivos de Windows.

### 4.7 Acceder al disco C desde WSL

```bash
cd /mnt/c/
```

Ejemplo:

```bash
cd /mnt/c/Users/usuario
```

## 5. Snippets de Git básico

### 5.1 Inicializar repositorio

```bash
git init
```

### 5.2 Revisar estado del repositorio

```bash
git status
```

### 5.3 Agregar archivos al staging

```bash
git add .
```

O agregar un archivo específico:

```bash
git add README.md
```

### 5.4 Crear commit

```bash
git commit -m "chore: crear estructura inicial"
```

### 5.5 Ver historial de commits

```bash
git log --oneline
```

### 5.6 Ver diferencias

```bash
git diff
```

```bash
git diff --staged
```

## 6. Snippets de ramas en Git

### 6.1 Crear y cambiar a una nueva rama

```bash
git checkout -b docs/actualizacion
```

O con `switch`:

```bash
git switch -c docs/actualizacion
```

### 6.2 Ver ramas

```bash
git branch
```

### 6.3 Cambiar de rama

```bash
git checkout main
```

O:

```bash
git switch main
```

### 6.4 Fusionar una rama

```bash
git checkout main
git merge docs/actualizacion
```

### 6.5 Eliminar rama local

```bash
git branch -d docs/actualizacion
```

### 6.6 Forzar eliminación de rama local

```bash
git branch -D docs/actualizacion
```

## 7. Snippets de Git remoto y GitHub

### 7.1 Agregar repositorio remoto

```bash
git remote add origin https://github.com/usuario/repositorio.git
```

### 7.2 Ver remotos configurados

```bash
git remote -v
```

### 7.3 Subir rama principal

```bash
git push -u origin main
```

### 7.4 Subir rama nueva

```bash
git push -u origin nombre-rama
```

Ejemplo:

```bash
git push -u origin docs/actualizacion
```

### 7.5 Descargar cambios

```bash
git pull
```

### 7.6 Clonar repositorio

```bash
git clone https://github.com/usuario/repositorio.git
```

## 8. Snippets de configuración de Git

### 8.1 Configurar nombre de usuario

```bash
git config --global user.name "Tu Nombre"
```

### 8.2 Configurar correo

```bash
git config --global user.email "correo@example.com"
```

### 8.3 Ver configuración

```bash
git config --list
```

### 8.4 Cambiar rama principal a main

```bash
git branch -M main
```

## 9. Snippets de solución rápida en Git

### 9.1 Error: src refspec main does not match any

Causa común: no existe commit inicial.

Solución:

```bash
git add .
git commit -m "chore: crear commit inicial"
git branch -M main
git push -u origin main
```

### 9.2 Error: current branch has no upstream branch

Causa común: la rama local no está conectada con una rama remota.

Solución:

```bash
git push -u origin nombre-rama
```

Ejemplo:

```bash
git push -u origin docs/actualizacion
```

### 9.3 Revisar en qué rama estás antes de hacer commit

```bash
git branch
```

O:

```bash
git status
```

### 9.4 Quitar archivo del staging

```bash
git reset archivo.txt
```

### 9.5 Deshacer cambios no confirmados en un archivo

```bash
git restore archivo.txt
```

## 10. Snippets de Conventional Commits

### 10.1 Commit de documentación

```bash
git commit -m "docs: agregar documentacion tecnica"
```

### 10.2 Commit de nueva funcionalidad

```bash
git commit -m "feat: agregar pagina principal"
```

### 10.3 Commit de corrección

```bash
git commit -m "fix: corregir error en navegacion"
```

### 10.4 Commit de configuración

```bash
git commit -m "chore: configurar estructura inicial"
```

### 10.5 Commit de estilos

```bash
git commit -m "style: mejorar formato visual"
```

## 11. Snippets de Markdown

### 11.1 Títulos

```markdown
# Título principal
## Subtítulo
### Sección
```

### 11.2 Lista

```markdown
- Elemento 1
- Elemento 2
- Elemento 3
```

### 11.3 Lista numerada

```markdown
1. Primer paso
2. Segundo paso
3. Tercer paso
```

### 11.4 Tabla

```markdown
| Columna 1 | Columna 2 |
|---|---|
| Dato 1 | Dato 2 |
| Dato 3 | Dato 4 |
```

### 11.5 Bloque de código

````markdown
```bash
git status
```
````

### 11.6 Enlace

```markdown
[Texto del enlace](https://ejemplo.com)
```

### 11.7 Imagen

```markdown
![Texto alternativo](ruta/imagen.png)
```

## 12. Snippets de plantillas Markdown

### 12.1 Plantilla de documentación técnica

```markdown
# Título del documento

## 1. Introducción

Descripción general del tema.

## 2. Objetivo

Explicación del propósito del documento.

## 3. Desarrollo

Contenido principal organizado por secciones.

## 4. Buenas prácticas

Lista de buenas prácticas identificadas.

## 5. Conclusión

Cierre del documento.
```

### 12.2 Plantilla de troubleshooting

```markdown
# Troubleshooting

## Descripción general

Contexto de la actividad.

## Problema encontrado

Descripción del problema.

## Causa probable

Explicación de la posible causa.

## Solución aplicada

Pasos utilizados para resolverlo.

## Resultado

Resultado obtenido después de aplicar la solución.

## Aprendizaje

Qué se aprendió del problema.
```

### 12.3 Plantilla de aprendizajes relevantes

```markdown
# Aprendizajes relevantes

## Descripción general

Resumen de la fase o actividad.

## Conceptos aprendidos

Lista de conceptos importantes.

## Herramientas utilizadas

Herramientas aplicadas durante la fase.

## Aprendizajes principales

Reflexión sobre lo aprendido.

## Conclusión

Cierre general.
```

## 13. Snippets de flujos Git y GitHub

### 13.1 Flujo básico de Git

```text
Modificar archivos
      ↓
git status
      ↓
git add .
      ↓
git commit -m "mensaje"
      ↓
git push
```

### 13.2 Flujo con rama de documentación

```text
main
  ↓
crear rama docs/actualizacion
  ↓
modificar documentación
  ↓
commit
  ↓
push -u origin docs/actualizacion
  ↓
Pull Request
  ↓
merge a main
```

### 13.3 Flujo local y remoto

```text
Repositorio local
      ↓
git remote add origin
      ↓
GitHub
      ↓
git push -u origin main
```

## 14. Snippets de flujos Jamstack

### 14.1 Flujo Jamstack básico

```text
Desarrollador
   ↓
Framework frontend
   ↓
Build
   ↓
Archivos estáticos
   ↓
CDN
   ↓
Usuario
```

### 14.2 Flujo con APIs

```text
Frontend
   ↓
JavaScript
   ↓
API externa
   ↓
Servicio o base de datos
   ↓
Respuesta al usuario
```

### 14.3 Flujo con CMS headless

```text
Editor crea contenido
      ↓
CMS headless
      ↓
API
      ↓
Frontend
      ↓
Build / Deploy
      ↓
CDN
      ↓
Usuario
```

### 14.4 Flujo con Supabase

```text
Frontend
   ↓
Cliente Supabase
   ↓
API de Supabase
   ↓
PostgreSQL
   ↓
Respuesta al frontend
```

## 15. Snippets de flujos AWS

### 15.1 Sitio estático en AWS

```text
Usuario
   ↓
CloudFront
   ↓
S3
```

### 15.2 API serverless

```text
Usuario
   ↓
API Gateway
   ↓
Lambda
   ↓
DynamoDB
   ↓
CloudWatch
```

### 15.3 Aplicación tradicional en cloud

```text
Usuario
   ↓
Load Balancer
   ↓
EC2
   ↓
RDS
```

### 15.4 Aplicación con contenedores

```text
Desarrollador
   ↓
Imagen Docker
   ↓
Amazon ECR
   ↓
ECS / EKS / Fargate
   ↓
Aplicación
```

### 15.5 Flujo de almacenamiento de archivos

```text
Usuario
   ↓
Aplicación web
   ↓
S3
   ↓
IAM / Políticas de acceso
   ↓
CloudFront opcional
```

### 15.6 Flujo de analítica

```text
Fuentes de datos
   ↓
S3
   ↓
Glue
   ↓
Athena / Redshift
   ↓
QuickSight
```

## 16. Snippets de comparación rápida

### 16.1 EC2 vs Lambda

```text
EC2 = servidores virtuales persistentes con mayor control.
Lambda = funciones bajo demanda sin administrar servidores.
```

### 16.2 S3 vs IAM

```text
S3 = almacena objetos y archivos.
IAM = administra usuarios, roles y permisos.
```

### 16.3 RDS vs DynamoDB

```text
RDS = base de datos relacional SQL.
DynamoDB = base de datos NoSQL escalable.
```

### 16.4 CloudFront vs S3

```text
S3 = almacena archivos.
CloudFront = distribuye contenido mediante CDN.
```

## 17. Snippets de comandos útiles para entrega

### 17.1 Ver estructura de carpetas

```bash
tree
```

Si no está instalado:

```bash
sudo apt install tree
```

### 17.2 Listar archivos por fecha

```bash
ls -lt
```

### 17.3 Crear archivo README

```bash
touch README.md
```

### 17.4 Comprimir carpeta

```bash
zip -r entrega.zip carpeta/
```

### 17.5 Ver tamaño de archivos

```bash
du -sh *
```

## 18. Conclusión

Este documento reúne snippets reutilizables que pueden servir como apoyo en futuros proyectos.

Los snippets incluidos permiten trabajar con terminal Linux, WSL, Git, GitHub, Markdown, flujos Jamstack y arquitecturas AWS.

Tener estos fragmentos organizados facilita repetir procesos, evitar errores comunes y mantener una forma de trabajo más profesional.
