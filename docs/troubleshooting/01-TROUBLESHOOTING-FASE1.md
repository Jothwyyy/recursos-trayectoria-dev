# Troubleshooting - Fase 1

## Fundamentos UNIX y Entorno de Desarrollo

## 1. Descripción general

Durante la Fase 1 se trabajaron temas relacionados con UNIX, Linux, terminal, shell, estructura de archivos, WSL, Ubuntu y la integración de Visual Studio Code con un entorno Linux.

La principal herramienta de apoyo para la investigación y generación de materiales fue NotebookLM. Esta herramienta se utilizó para crear resúmenes, mapas mentales, infografías, presentaciones y otros recursos de aprendizaje.

Aunque la fase se completó correctamente, se presentaron algunos problemas relacionados principalmente con la búsqueda de fuentes y la generación de materiales dentro de NotebookLM.

## 2. Problemas identificados

Los problemas encontrados durante esta fase fueron:

- NotebookLM entregaba fuentes que se desviaban del tema principal.
- Algunas fuentes sugeridas no tenían relación directa con la consulta realizada.
- La generación de materiales como presentaciones, infografías y mapas mentales tardaba demasiado.
- En algunos intentos, la plataforma mostraba errores al generar documentos.
- Fue necesario repetir varios intentos hasta lograr generar correctamente los materiales de aprendizaje.

## 3. Problema 1: Fuentes poco relacionadas con el tema

### Descripción del problema

Al utilizar NotebookLM para investigar temas relacionados con UNIX, Linux y entornos de desarrollo, algunas consultas devolvían fuentes que no se relacionaban directamente con el tema principal.

Esto dificultaba el proceso de investigación, ya que era necesario revisar cuidadosamente cada fuente antes de utilizarla como base para la documentación.

### Causa probable

La causa probable fue que algunas consultas eran demasiado generales o podían interpretarse de diferentes formas. Como resultado, NotebookLM sugería fuentes amplias o poco específicas.

### Impacto

El impacto principal fue la pérdida de tiempo al revisar fuentes que no aportaban información útil para la investigación.

También existía el riesgo de incluir información incorrecta o poco relevante dentro de la documentación.

### Solución aplicada

Para solucionar este problema se revisaron manualmente las fuentes antes de utilizarlas.

También se mejoró la forma de realizar consultas, procurando que fueran más específicas y relacionadas con los temas de la fase.

Ejemplo de consulta mejorada:

```text
Explica qué es UNIX, su importancia en infraestructura moderna y su relación con Linux y entornos de desarrollo.
```

En lugar de una consulta demasiado general como:

```text
Información sobre sistemas operativos.
```

### Resultado

Al hacer consultas más específicas y revisar las fuentes, fue posible obtener información más útil para la investigación y organizar mejor los contenidos de la fase.

## 4. Problema 2: Lentitud al generar materiales en NotebookLM

### Descripción del problema

Durante la generación de materiales de aprendizaje, como presentaciones, infografías y mapas mentales, NotebookLM tardaba demasiado en cargar.

En algunos casos, la plataforma mostraba errores al intentar generar los documentos.

### Causa probable

La causa pudo estar relacionada con la carga de la plataforma, el tamaño de la información procesada o problemas temporales del servicio.

También pudo influir la cantidad de materiales solicitados o la complejidad del contenido que se estaba intentando generar.

### Impacto

El problema retrasó la creación de evidencias visuales para la fase.

Los materiales afectados fueron principalmente:

- Infografías.
- Mapas mentales.
- Presentaciones.
- Recursos de aprendizaje generados por NotebookLM.

### Solución aplicada

La solución fue realizar varios intentos hasta que la plataforma logró generar los materiales correctamente.

También se optó por dividir mejor las solicitudes y pedir materiales más específicos, en lugar de solicitar demasiados elementos al mismo tiempo.

Ejemplo de solicitud más específica:

```text
Genera una infografía sobre la estructura de archivos en Linux, explicando directorios como /home, /etc, /bin, /usr y /var.
```

En lugar de:

```text
Genera materiales sobre Linux.
```

### Resultado

Después de varios intentos, se logró generar el material de aprendizaje necesario para completar las evidencias de la fase.

## 5. Problema 3: Selección y organización de información

### Descripción del problema

Durante la investigación se recopiló información sobre UNIX, Linux, WSL, Ubuntu, terminal y comandos básicos. Debido a la cantidad de conceptos nuevos, fue necesario organizar la información para evitar confusiones.

### Causa probable

La causa fue que los temas de la fase estaban relacionados entre sí, pero pertenecían a distintos niveles de conocimiento:

- Historia y fundamentos de UNIX.
- Uso práctico de Linux.
- Comandos de terminal.
- Configuración de WSL.
- Integración con VS Code.
- Organización de archivos y carpetas.

### Impacto

El principal impacto fue la necesidad de separar correctamente la información para que la documentación fuera clara.

### Solución aplicada

Se decidió organizar la información por apartados, separando investigación, notas personales, glosario, documentación técnica y evidencias.

También se utilizaron recursos visuales como mapas mentales e infografías para reforzar la comprensión.

### Resultado

La información quedó más clara y fue posible documentar los conceptos principales de la fase de forma organizada.

## 6. Tabla resumen de troubleshooting

| Problema | Causa probable | Solución aplicada | Resultado |
|---|---|---|---|
| NotebookLM entregaba fuentes poco relacionadas | Consultas demasiado generales o ambiguas | Revisar fuentes y mejorar los prompts | Se obtuvo información más relevante |
| Error o lentitud al generar materiales | Carga de la plataforma o solicitudes muy amplias | Reintentar y pedir materiales más específicos | Se lograron generar infografías y mapas mentales |
| Dificultad para organizar conceptos | Muchos temas relacionados entre sí | Separar información por apartados | Documentación más clara y ordenada |

## 7. Buenas prácticas aplicadas

Durante esta fase se aplicaron las siguientes buenas prácticas:

- Revisar las fuentes antes de utilizarlas.
- Formular consultas más específicas en NotebookLM.
- Dividir temas amplios en preguntas más pequeñas.
- No depender de una sola respuesta generada automáticamente.
- Validar que la información estuviera relacionada con UNIX, Linux y entornos de desarrollo.
- Reintentar la generación de materiales cuando la plataforma fallaba.
- Organizar la información en documentos separados.
- Registrar los problemas encontrados y sus soluciones.

## 8. Aprendizajes obtenidos

El principal aprendizaje fue que las herramientas de apoyo como NotebookLM son útiles, pero requieren supervisión y revisión crítica.

También se aprendió que no todas las fuentes generadas automáticamente son adecuadas para una investigación. Por eso, es importante revisar la relación entre la fuente y el tema principal.

Otro aprendizaje relevante fue que dividir las solicitudes en prompts más específicos facilita la generación de materiales de mejor calidad.

Además, se reforzó la importancia de UNIX y Linux en el desarrollo moderno, ya que estos sistemas siguen siendo fundamentales en servidores, infraestructura, herramientas de desarrollo y entornos de producción.

## 9. Prevención para futuras fases

Para evitar problemas similares en futuras fases, se recomienda:

1. Usar prompts más específicos desde el inicio.
2. Revisar manualmente las fuentes sugeridas.
3. Evitar consultas demasiado generales.
4. Generar materiales por partes.
5. Guardar avances importantes.
6. Reintentar cuando una herramienta falle temporalmente.
7. Contrastar información con documentación oficial.
8. Registrar problemas y soluciones desde el momento en que ocurren.

## 10. Conclusión

Durante la Fase 1 no se presentaron problemas graves de configuración del entorno, pero sí se identificaron dificultades relacionadas con el uso de NotebookLM como herramienta de investigación y generación de materiales.

Los principales problemas fueron fuentes poco relacionadas con el tema, lentitud al generar materiales y errores temporales al crear documentos visuales.

Estos problemas se resolvieron mediante revisión manual de fuentes, mejora de prompts, reintentos y organización de la información.

El troubleshooting permitió documentar de forma honesta las dificultades encontradas y las estrategias aplicadas para completar correctamente la fase.
