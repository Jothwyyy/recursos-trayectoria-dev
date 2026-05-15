# Documentación técnica: Conceptos de infraestructura Cloud

## Modelos de servicio, despliegue, red, escalabilidad, despliegue moderno y seguridad

---

## 1. Introducción

La infraestructura cloud se compone de recursos tecnológicos como servidores, almacenamiento, redes, software, bases de datos y servicios administrados que se entregan bajo demanda a través de Internet.

A diferencia de la infraestructura tradicional, donde una organización debe comprar, instalar y mantener hardware físico propio, la nube permite consumir recursos según la necesidad del proyecto. Esto reduce costos iniciales, mejora la escalabilidad y facilita la administración de sistemas modernos.

Esta documentación organiza los conceptos fundamentales de infraestructura cloud, incluyendo modelos de servicio, modelos de despliegue, componentes de red, escalabilidad, estrategias modernas de despliegue y principios de seguridad.

---

## 2. Objetivo del documento

El objetivo de este documento es explicar los conceptos principales que permiten comprender cómo funciona la infraestructura cloud moderna.

Esta documentación busca:

- Definir qué es la infraestructura cloud.
- Explicar los modelos de servicio: IaaS, PaaS, SaaS y Serverless.
- Describir los modelos de despliegue cloud.
- Documentar conceptos de red y disponibilidad.
- Explicar escalabilidad, elasticidad e infraestructura como código.
- Describir estrategias modernas de despliegue.
- Presentar conceptos de seguridad y gobernanza en la nube.

---

## 3. Concepto de infraestructura Cloud

La infraestructura cloud es el conjunto de recursos tecnológicos que se ofrecen mediante Internet y que pueden utilizarse bajo demanda.

Estos recursos incluyen:

- Servidores virtuales.
- Almacenamiento.
- Redes.
- Bases de datos.
- Plataformas de desarrollo.
- Servicios de seguridad.
- Herramientas de monitoreo.
- Funciones serverless.
- Software administrado.

El uso de infraestructura cloud permite a las organizaciones evitar la inversión directa en servidores físicos y reducir la carga de mantenimiento, actualización y operación de centros de datos propios.

---

## 4. Modelos de servicio Cloud

Los modelos de servicio cloud se clasifican según el nivel de control que tiene el usuario y el nivel de administración que asume el proveedor.

Los principales modelos son:

- IaaS.
- PaaS.
- SaaS.
- Serverless o FaaS.

---

## 4.1 IaaS: Infraestructura como Servicio

IaaS significa Infrastructure as a Service o Infraestructura como Servicio.

Este modelo proporciona recursos básicos de infraestructura, como máquinas virtuales, redes y almacenamiento. El usuario tiene un alto nivel de control sobre el sistema operativo, las configuraciones, las aplicaciones y los servicios que instala.

### Características principales

- Proporciona servidores virtuales.
- Permite configurar sistema operativo.
- Ofrece redes virtuales.
- Incluye almacenamiento por bloques u objetos.
- Brinda alto control sobre la infraestructura.
- Requiere mayor administración por parte del usuario.

### Ejemplo

Amazon EC2 es un ejemplo de IaaS, ya que permite crear y administrar servidores virtuales dentro de AWS.

### Casos de uso

- Hospedar aplicaciones web.
- Migrar servidores tradicionales a la nube.
- Ejecutar bases de datos autoadministradas.
- Crear ambientes de prueba.
- Configurar infraestructura personalizada.

### Ventajas

- Alto nivel de control.
- Flexibilidad en configuración.
- Escalabilidad.
- Pago por uso.
- Permite migrar sistemas existentes.

### Consideraciones

- El usuario debe administrar sistema operativo.
- Requiere mantenimiento y actualizaciones.
- La seguridad del sistema depende en gran parte del cliente.
- Puede ser más complejo que modelos más administrados.

---

## 4.2 PaaS: Plataforma como Servicio

PaaS significa Platform as a Service o Plataforma como Servicio.

Este modelo proporciona un entorno completo para desarrollar, ejecutar y desplegar aplicaciones sin que el usuario tenga que administrar directamente servidores, sistemas operativos o infraestructura base.

El proveedor se encarga de la infraestructura subyacente, mientras que el usuario se concentra principalmente en el código de la aplicación.

### Características principales

- Proporciona entorno de desarrollo y despliegue.
- El proveedor administra servidores y sistema operativo.
- Reduce tareas de configuración.
- Facilita despliegues rápidos.
- Permite centrarse en la lógica de la aplicación.

### Ejemplos

- AWS Elastic Beanstalk.
- Google App Engine.

### Casos de uso

- Desarrollo de aplicaciones web.
- Despliegue rápido de proyectos.
- Prototipos.
- Aplicaciones empresariales.
- Proyectos donde se busca reducir administración de infraestructura.

### Ventajas

- Menor administración de servidores.
- Mayor rapidez de desarrollo.
- Escalabilidad integrada.
- Facilita despliegues.
- Reduce complejidad operativa.

### Consideraciones

- Menor control sobre la infraestructura.
- Puede existir dependencia del proveedor.
- Algunas configuraciones avanzadas pueden estar limitadas.
- Los costos pueden variar según el uso.

---

## 4.3 SaaS: Software como Servicio

SaaS significa Software as a Service o Software como Servicio.

Este modelo ofrece aplicaciones listas para usar, administradas completamente por el proveedor. El usuario solo accede al software mediante navegador, aplicación o interfaz web, sin preocuparse por servidores, bases de datos, actualizaciones o mantenimiento.

### Características principales

- Aplicaciones listas para usar.
- El proveedor administra toda la infraestructura.
- Acceso mediante Internet.
- Actualizaciones automáticas.
- Bajo mantenimiento para el usuario.
- Pago por suscripción o uso.

### Ejemplos

- Google Workspace.
- Salesforce.
- Microsoft 365.
- Dropbox.
- Slack.

### Casos de uso

- Correo empresarial.
- Gestión de clientes.
- Colaboración de documentos.
- Comunicación interna.
- Almacenamiento en línea.
- Herramientas de productividad.

### Ventajas

- No requiere administración técnica.
- Fácil acceso.
- Actualizaciones automáticas.
- Reduce costos de mantenimiento.
- Implementación rápida.

### Consideraciones

- Menor personalización.
- Dependencia del proveedor.
- Requiere conexión a Internet.
- La gestión de datos depende de las políticas del servicio.

---

## 4.4 Serverless o FaaS

Serverless es un modelo donde el usuario ejecuta código sin aprovisionar ni administrar servidores directamente.

FaaS significa Function as a Service o Función como Servicio. En este modelo, el código se ejecuta en respuesta a eventos, como solicitudes HTTP, cambios en archivos, mensajes en colas o eventos internos de otros servicios.

### Características principales

- No se administran servidores directamente.
- El código se ejecuta por eventos.
- Escalado automático.
- Pago por uso real.
- Ideal para funciones pequeñas o procesos específicos.
- El proveedor administra la infraestructura.

### Ejemplo

AWS Lambda es un ejemplo de servicio serverless o FaaS.

### Casos de uso

- APIs pequeñas.
- Procesamiento de archivos.
- Webhooks.
- Automatizaciones.
- Validación de formularios.
- Procesamiento de eventos.
- Tareas programadas.

### Ventajas

- No requiere administrar servidores.
- Escala automáticamente.
- Reduce costos en cargas variables.
- Facilita arquitecturas modernas.
- Se integra con múltiples servicios cloud.

### Consideraciones

- Puede tener límites de tiempo de ejecución.
- Puede existir latencia inicial.
- No es ideal para procesos largos o constantes.
- Requiere buena gestión de eventos y permisos.

---

## 5. Comparativa de modelos de servicio

| Modelo | Nivel de control del usuario | Qué administra el proveedor | Ejemplo | Caso de uso principal |
|---|---|---|---|---|
| IaaS | Alto | Hardware físico, virtualización y red base | Amazon EC2 | Servidores virtuales y migración de sistemas |
| PaaS | Medio | Infraestructura, sistema operativo y plataforma | AWS Elastic Beanstalk | Desarrollo y despliegue de aplicaciones |
| SaaS | Bajo | Toda la aplicación e infraestructura | Google Workspace | Aplicaciones listas para usar |
| Serverless / FaaS | Medio-bajo | Servidores, escalado y ejecución bajo demanda | AWS Lambda | Funciones por evento y automatización |

---

## 6. Modelos de despliegue Cloud

Los modelos de despliegue definen cómo se comparte, administra y accede a la infraestructura cloud.

Los principales modelos son:

- Nube pública.
- Nube privada.
- Nube híbrida.
- Nube comunitaria.

---

## 6.1 Nube pública

La nube pública ofrece servicios a través de Internet y sus recursos son compartidos entre múltiples organizaciones o usuarios.

Aunque los recursos físicos pueden ser compartidos, cada cliente mantiene aislamiento lógico mediante configuraciones de seguridad, redes y permisos.

### Características

- Recursos compartidos entre múltiples clientes.
- Acceso mediante Internet.
- Pago por uso.
- Alta escalabilidad.
- Administrada por un proveedor cloud.

### Ejemplos de proveedores

- AWS.
- Microsoft Azure.
- Google Cloud.

### Ventajas

- Bajo costo inicial.
- Alta disponibilidad.
- Escalabilidad rápida.
- Amplia variedad de servicios.
- No requiere administrar centros de datos propios.

### Consideraciones

- Menor control físico.
- Dependencia del proveedor.
- Requiere buena configuración de seguridad.
- Puede haber regulaciones específicas sobre ubicación de datos.

---

## 6.2 Nube privada

La nube privada es una infraestructura dedicada exclusivamente a una sola organización.

Puede estar alojada en un centro de datos propio o ser administrada por un proveedor externo, pero los recursos no se comparten con otras organizaciones.

### Características

- Infraestructura dedicada.
- Mayor control.
- Mayor personalización.
- Seguridad más específica.
- Uso interno o restringido.

### Casos de uso

- Instituciones financieras.
- Gobierno.
- Salud.
- Organizaciones con altos requisitos de cumplimiento.
- Empresas con información altamente sensible.

### Ventajas

- Mayor control sobre recursos.
- Seguridad personalizada.
- Cumplimiento normativo más controlado.
- Configuración adaptada a la organización.

### Consideraciones

- Mayor costo.
- Requiere más administración.
- Menor elasticidad que la nube pública.
- Implementación más compleja.

---

## 6.3 Nube híbrida

La nube híbrida combina nube pública y nube privada, permitiendo que datos y aplicaciones se muevan entre ambos entornos.

Este modelo busca equilibrar costo, seguridad, rendimiento y flexibilidad.

### Características

- Combina infraestructura pública y privada.
- Permite mover cargas de trabajo entre entornos.
- Mejora flexibilidad.
- Permite mantener datos sensibles en nube privada.
- Puede usar nube pública para escalar en momentos de alta demanda.

### Casos de uso

- Empresas con datos sensibles y aplicaciones públicas.
- Migración gradual a la nube.
- Respaldo y recuperación ante desastres.
- Escalamiento temporal.
- Cumplimiento regulatorio.

### Ventajas

- Flexibilidad.
- Mejor control sobre datos sensibles.
- Optimización de costos.
- Permite transición gradual a cloud.
- Combina beneficios de ambos modelos.

### Consideraciones

- Mayor complejidad de administración.
- Requiere integración entre entornos.
- Puede necesitar herramientas especializadas.
- La seguridad debe planificarse cuidadosamente.

---

## 6.4 Nube comunitaria

La nube comunitaria es una infraestructura compartida por varias organizaciones con intereses, requisitos o regulaciones comunes.

### Características

- Compartida por organizaciones similares.
- Diseñada para necesidades específicas.
- Puede enfocarse en seguridad, cumplimiento o sector.
- Administración compartida o tercerizada.

### Casos de uso

- Instituciones gubernamentales.
- Organizaciones educativas.
- Sector salud.
- Asociaciones con necesidades comunes.
- Entidades con requisitos regulatorios similares.

### Ventajas

- Costos compartidos.
- Cumplimiento adaptado al sector.
- Infraestructura especializada.
- Colaboración entre organizaciones.

### Consideraciones

- Menos común que otros modelos.
- Requiere acuerdos de gobernanza.
- Puede tener menor flexibilidad.
- La administración compartida debe estar bien definida.

---

## 7. Comparativa de modelos de despliegue

| Modelo | Acceso | Recursos | Control | Uso recomendado |
|---|---|---|---|---|
| Nube pública | Internet público | Compartidos entre clientes | Medio | Aplicaciones escalables y servicios generales |
| Nube privada | Acceso restringido | Dedicados a una organización | Alto | Datos sensibles y cumplimiento estricto |
| Nube híbrida | Público y privado | Combinados | Alto-medio | Migraciones, regulación y flexibilidad |
| Nube comunitaria | Organizaciones específicas | Compartidos por una comunidad | Medio | Sectores con requisitos comunes |

---

## 8. Componentes de red y disponibilidad

La infraestructura cloud global se organiza para mejorar disponibilidad, baja latencia y tolerancia a fallos.

Los conceptos más importantes son:

- Regiones.
- Zonas de disponibilidad.
- VPC.
- Subredes.
- Tablas de enrutamiento.

---

## 8.1 Regiones

Una región es una ubicación geográfica donde un proveedor cloud agrupa centros de datos.

Al elegir una región, se decide dónde se ejecutarán los recursos principales de una aplicación.

### Características

- Se ubican en distintas partes del mundo.
- Ayudan a acercar recursos a los usuarios.
- Permiten cumplir requisitos de residencia de datos.
- Pueden tener diferentes costos.
- No todos los servicios están disponibles en todas las regiones.

### Importancia

Elegir una región cercana a los usuarios puede mejorar la latencia y el rendimiento de una aplicación.

---

## 8.2 Zonas de disponibilidad

Las zonas de disponibilidad, también conocidas como Availability Zones o AZ, son centros de datos separados dentro de una misma región.

Cada zona cuenta con alimentación, refrigeración y conectividad independiente.

### Características

- Están aisladas entre sí.
- Se encuentran dentro de una misma región.
- Permiten tolerancia a fallos.
- Facilitan alta disponibilidad.
- Pueden usarse para distribuir aplicaciones y bases de datos.

### Ejemplo de uso

Una aplicación crítica puede ejecutarse en varias zonas de disponibilidad para evitar que una falla en un centro de datos detenga todo el sistema.

---

## 8.3 VPC: Virtual Private Cloud

Una VPC es una red virtual aislada dentro de la infraestructura de un proveedor cloud.

Permite definir rangos de IP, subredes, tablas de enrutamiento, gateways y reglas de seguridad.

### Características

- Aísla recursos dentro de una red virtual.
- Permite definir subredes públicas y privadas.
- Controla tráfico de entrada y salida.
- Facilita la seguridad de aplicaciones.
- Es base para muchas arquitecturas cloud.

### Ejemplo de arquitectura con VPC

```text
VPC
├── Subred pública
│   └── Load Balancer
├── Subred privada
│   └── Servidores de aplicación
└── Subred privada
    └── Base de datos
```

---

## 9. Gestión y escalabilidad

La nube se diferencia de la infraestructura tradicional por su capacidad de crecer, reducirse y automatizar recursos según la demanda.

Los conceptos principales son:

- Escalabilidad.
- Elasticidad.
- Infraestructura como Código.

---

## 9.1 Escalabilidad

La escalabilidad es la capacidad de un sistema para aumentar su capacidad de procesamiento, almacenamiento o respuesta cuando aumenta la demanda.

### Tipos de escalabilidad

| Tipo | Descripción | Ejemplo |
|---|---|---|
| Escalabilidad vertical | Aumentar recursos de una máquina existente | Más CPU o RAM en una instancia |
| Escalabilidad horizontal | Agregar más máquinas o nodos | Más instancias detrás de un balanceador |

### Importancia

La escalabilidad permite que una aplicación atienda más usuarios o procese más datos sin degradar su rendimiento.

---

## 9.2 Elasticidad

La elasticidad es la capacidad de ajustar recursos de forma dinámica y automática según la demanda actual.

A diferencia de la escalabilidad, que se enfoca en poder crecer, la elasticidad se enfoca en crecer y reducir recursos automáticamente.

### Ejemplo

Si una aplicación recibe más tráfico durante el día, la nube puede agregar instancias automáticamente. Cuando el tráfico baja, puede reducirlas para evitar gasto innecesario.

### Ventajas

- Optimiza costos.
- Evita capacidad ociosa.
- Mejora rendimiento.
- Permite responder a cambios de demanda.
- Reduce intervención manual.

---

## 9.3 Infraestructura como Código

Infraestructura como Código, o IaC, es la práctica de definir recursos cloud mediante archivos de configuración.

En lugar de crear recursos manualmente desde una consola gráfica, se describen en archivos reproducibles.

### Herramientas comunes

- Terraform.
- AWS CloudFormation.
- AWS CDK.
- Pulumi.
- Ansible.

### Ventajas

- Automatiza la creación de infraestructura.
- Reduce errores manuales.
- Permite versionar infraestructura en Git.
- Facilita reproducir entornos.
- Mejora la consistencia.
- Permite auditoría de cambios.

### Ejemplo conceptual

```text
Archivo de configuración
        ↓
Herramienta IaC
        ↓
Creación automática de recursos cloud
        ↓
Infraestructura lista
```

---

## 10. Estrategias de despliegue modernas

Las estrategias de despliegue modernas buscan publicar nuevas versiones de una aplicación reduciendo riesgos, interrupciones y errores en producción.

Las más comunes son:

- Blue-Green Deployment.
- Canary Deployment.
- Rolling Release.

---

## 10.1 Blue-Green Deployment

Blue-Green Deployment consiste en mantener dos entornos idénticos.

Uno de ellos atiende el tráfico actual, mientras el otro recibe la nueva versión.

Cuando la nueva versión ha sido validada, el tráfico se cambia al nuevo entorno.

### Flujo

```text
Entorno Blue: versión actual
Entorno Green: nueva versión
        ↓
Validación de Green
        ↓
Cambio de tráfico de Blue a Green
```

### Ventajas

- Cambio rápido entre versiones.
- Reduce tiempo de inactividad.
- Permite rollback rápido.
- Disminuye riesgos durante actualizaciones.

### Consideraciones

- Requiere duplicar entornos.
- Puede aumentar costos temporalmente.
- Se necesita sincronizar datos correctamente.

---

## 10.2 Canary Deployment

Canary Deployment introduce una nueva versión gradualmente a un pequeño porcentaje de usuarios.

Si la versión funciona correctamente, se incrementa el porcentaje hasta llegar al total de usuarios.

### Flujo

```text
Nueva versión
     ↓
5% de usuarios
     ↓
Monitoreo
     ↓
25% de usuarios
     ↓
Monitoreo
     ↓
100% de usuarios
```

### Ventajas

- Reduce impacto de errores.
- Permite probar en producción controladamente.
- Facilita monitoreo de comportamiento real.
- Permite detener el despliegue si hay problemas.

### Consideraciones

- Requiere monitoreo adecuado.
- Puede ser más complejo de administrar.
- Se deben definir métricas para decidir si avanzar o detenerse.

---

## 10.3 Rolling Release

Rolling Release consiste en actualizar las instancias de forma gradual, una por una o por grupos pequeños.

Mientras algunas instancias se actualizan, otras siguen atendiendo tráfico.

### Flujo

```text
Instancia 1 actualizada
        ↓
Instancia 2 actualizada
        ↓
Instancia 3 actualizada
        ↓
Todas las instancias en nueva versión
```

### Ventajas

- No detiene completamente el servicio.
- Requiere menos infraestructura duplicada que Blue-Green.
- Es útil para aplicaciones distribuidas.
- Permite actualización progresiva.

### Consideraciones

- Durante el proceso pueden coexistir versiones distintas.
- El rollback puede ser más complejo.
- Requiere compatibilidad entre versiones.

---

## 11. Seguridad y gobernanza

La seguridad cloud no depende únicamente del proveedor. También requiere que el cliente configure correctamente accesos, datos, aplicaciones y permisos.

Los conceptos principales son:

- Modelo de responsabilidad compartida.
- Zero Trust.
- Gestión de identidad y acceso.
- Cifrado.
- Monitoreo y auditoría.

---

## 11.1 Modelo de responsabilidad compartida

El modelo de responsabilidad compartida define qué aspectos de seguridad corresponden al proveedor cloud y cuáles corresponden al cliente.

### Responsabilidad del proveedor

El proveedor es responsable de la seguridad de la nube.

Esto incluye:

- Centros de datos.
- Infraestructura física.
- Hardware.
- Red base.
- Servicios administrados.
- Seguridad física.

### Responsabilidad del cliente

El cliente es responsable de la seguridad en la nube.

Esto incluye:

- Datos.
- Configuración de permisos.
- Usuarios y accesos.
- Aplicaciones.
- Sistemas operativos en algunos modelos.
- Cifrado.
- Reglas de red.
- Configuración de servicios.

### Ejemplo

En un servicio como Amazon EC2, el proveedor asegura la infraestructura física, pero el cliente debe proteger el sistema operativo, usuarios, parches y aplicaciones instaladas.

---

## 11.2 Zero Trust

Zero Trust es una filosofía de seguridad basada en la idea de no confiar automáticamente en ningún usuario, dispositivo, red o servicio.

En lugar de asumir que algo es confiable por estar dentro de una red, se requiere verificación continua.

### Principios de Zero Trust

- Verificar siempre.
- No confiar por defecto.
- Aplicar mínimo privilegio.
- Autenticar constantemente.
- Autorizar según contexto.
- Monitorear actividad.
- Segmentar recursos.

### Ejemplo

Aunque un usuario ya haya iniciado sesión, el sistema puede solicitar validaciones adicionales si intenta acceder a datos sensibles desde una ubicación inusual o dispositivo no reconocido.

---

## 12. Comparativa de conceptos principales

| Concepto | Definición breve | Ejemplo |
|---|---|---|
| IaaS | Infraestructura básica bajo demanda | Amazon EC2 |
| PaaS | Plataforma administrada para desplegar apps | AWS Elastic Beanstalk |
| SaaS | Software listo para usar | Google Workspace |
| Serverless | Ejecución de funciones sin administrar servidores | AWS Lambda |
| Nube pública | Recursos compartidos en Internet | AWS |
| Nube privada | Infraestructura dedicada | Cloud privada empresarial |
| Nube híbrida | Combinación de pública y privada | Empresa con datacenter y AWS |
| Región | Ubicación geográfica cloud | Región cercana al usuario |
| Zona de disponibilidad | Centro de datos aislado dentro de una región | AZ para alta disponibilidad |
| VPC | Red virtual aislada | Red privada para una app |
| Escalabilidad | Capacidad de crecer | Agregar más instancias |
| Elasticidad | Ajuste automático de recursos | Auto Scaling |
| IaC | Infraestructura definida en código | Terraform |
| Blue-Green | Dos entornos alternos | Cambio rápido de versión |
| Canary | Liberación gradual | 5% de usuarios primero |
| Rolling Release | Actualización progresiva | Instancias una por una |
| Responsabilidad compartida | Seguridad dividida entre proveedor y cliente | AWS + usuario |
| Zero Trust | No confiar por defecto | Validación continua |

---

## 13. Flujo general de infraestructura Cloud

Una arquitectura cloud puede combinar los conceptos documentados de la siguiente forma:

```text
Usuario
   ↓
Región cercana
   ↓
VPC
   ↓
Subred pública
   ↓
Balanceador o CDN
   ↓
Subred privada
   ↓
Aplicación
   ↓
Base de datos / almacenamiento
   ↓
Monitoreo y seguridad
```

Este flujo muestra cómo una aplicación puede organizarse dentro de una infraestructura cloud con separación de red, disponibilidad, seguridad y escalabilidad.

---

## 14. Buenas prácticas identificadas

A partir de los conceptos documentados, se identifican las siguientes buenas prácticas:

- Elegir el modelo de servicio según el nivel de control necesario.
- Usar IaaS cuando se requiere control sobre el sistema operativo.
- Usar PaaS cuando se busca rapidez en desarrollo y despliegue.
- Usar SaaS para aplicaciones listas para usar.
- Usar serverless para eventos, funciones y cargas variables.
- Seleccionar una región cercana a los usuarios.
- Usar varias zonas de disponibilidad para mejorar resiliencia.
- Diseñar redes privadas con VPC.
- Aplicar escalabilidad horizontal cuando se requiere alta demanda.
- Usar elasticidad para optimizar costos.
- Gestionar infraestructura con IaC.
- Elegir estrategias de despliegue según el nivel de riesgo.
- Aplicar el principio de mínimo privilegio.
- Adoptar prácticas de Zero Trust.
- Monitorear accesos, cambios y actividad.
- Cifrar datos sensibles.

---

## 15. Aplicación en proyectos reales

Los conceptos de infraestructura cloud pueden aplicarse en diferentes tipos de proyectos.

### 15.1 Aplicación web tradicional

```text
Usuario
   ↓
Balanceador
   ↓
Máquinas virtuales
   ↓
Base de datos
```

Modelo recomendado:

- IaaS.
- Nube pública o híbrida.
- Escalabilidad horizontal.
- Rolling Release o Blue-Green.

---

### 15.2 Aplicación serverless

```text
Evento
   ↓
Función serverless
   ↓
Base de datos o servicio externo
```

Modelo recomendado:

- Serverless.
- Pago por uso.
- Escalado automático.
- Ideal para eventos y automatizaciones.

---

### 15.3 Sistema empresarial con datos sensibles

```text
Nube privada
   ↓
Red interna
   ↓
Aplicación empresarial
   ↓
Datos críticos
```

Modelo recomendado:

- Nube privada o híbrida.
- Zero Trust.
- Cifrado.
- Gobernanza estricta.

---

### 15.4 Plataforma moderna escalable

```text
Usuarios globales
   ↓
CDN / Edge
   ↓
Servicios distribuidos
   ↓
Bases de datos administradas
   ↓
Monitoreo
```

Modelo recomendado:

- Nube pública.
- Microservicios.
- Serverless o contenedores.
- CI/CD.
- Observabilidad.

---

## 16. Aprendizajes obtenidos

Durante la documentación de conceptos de infraestructura cloud se comprendió que la nube no solo consiste en usar servidores remotos, sino en diseñar sistemas con modelos de servicio, despliegue, red, escalabilidad, automatización y seguridad.

Los aprendizajes principales fueron:

- IaaS ofrece mayor control, pero también mayor responsabilidad.
- PaaS facilita el desarrollo al reducir administración de infraestructura.
- SaaS permite consumir aplicaciones completas listas para usar.
- Serverless permite ejecutar código bajo demanda con escalado automático.
- Las regiones y zonas de disponibilidad ayudan a mejorar latencia y resiliencia.
- Las VPC permiten aislar recursos dentro de una red virtual.
- La elasticidad permite ajustar recursos automáticamente.
- IaC reduce errores manuales y permite reproducir infraestructura.
- Blue-Green, Canary y Rolling Release ayudan a desplegar cambios con menor riesgo.
- La seguridad cloud se basa en responsabilidad compartida y enfoques como Zero Trust.

---

## 17. Conclusión

La infraestructura cloud moderna se basa en servicios bajo demanda, automatización, redes virtuales, escalabilidad y seguridad compartida.

Comprender modelos como IaaS, PaaS, SaaS y Serverless permite elegir el nivel adecuado de control y administración para cada proyecto. Además, los modelos de despliegue como nube pública, privada, híbrida y comunitaria ayudan a definir cómo se compartirá y protegerá la infraestructura.

Los conceptos de regiones, zonas de disponibilidad y VPC son fundamentales para diseñar aplicaciones resilientes y seguras. Por otro lado, la escalabilidad, elasticidad e infraestructura como código permiten administrar recursos de manera eficiente.

Finalmente, estrategias como Blue-Green, Canary y Rolling Release ayudan a reducir riesgos durante los despliegues, mientras que el modelo de responsabilidad compartida y Zero Trust fortalecen la seguridad y gobernanza en la nube.

---

## 18. Referencias generales

- Documentación de Amazon Web Services sobre modelos cloud.
- Documentación de Google Cloud sobre infraestructura cloud.
- Documentación de Microsoft Azure sobre cloud computing.
- AWS Well-Architected Framework.
- Documentación sobre Terraform y CloudFormation.
- Documentación sobre estrategias de despliegue Blue-Green, Canary y Rolling Release.
- Documentación sobre Zero Trust y seguridad cloud.
