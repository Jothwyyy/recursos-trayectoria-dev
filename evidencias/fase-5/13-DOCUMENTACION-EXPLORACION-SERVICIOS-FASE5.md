# 01 - Exploración de servicios principales de AWS

## Actividad 1: Explorar servicios principales de AWS

---

## 1. Introducción

Amazon Web Services, conocido como AWS, es una plataforma de computación en la nube que ofrece servicios para crear, desplegar, administrar y escalar aplicaciones modernas.

AWS cuenta con servicios organizados por categorías, como cómputo, almacenamiento, bases de datos, redes, seguridad, monitoreo, serverless, contenedores, inteligencia artificial y herramientas para desarrolladores.

El objetivo de esta actividad es explorar los servicios principales de AWS y comprender qué función cumple cada uno dentro de una arquitectura cloud moderna.

---

## 2. Objetivo de la actividad

El objetivo principal es identificar y clasificar servicios importantes de AWS según su función.

Esta actividad permite:

- Reconocer servicios principales de AWS.
- Clasificar servicios por categoría.
- Comprender la función de cada servicio.
- Relacionar servicios AWS con casos de uso reales.
- Identificar servicios útiles en arquitecturas modernas.
- Preparar una base para analizar casos de uso y flujos cloud.

---

## 3. ¿Qué es AWS?

AWS es una plataforma de servicios cloud que permite usar recursos tecnológicos bajo demanda mediante internet.

En lugar de comprar y administrar servidores físicos, las empresas pueden utilizar servicios en la nube para ejecutar aplicaciones, almacenar datos, crear bases de datos, proteger recursos, monitorear sistemas y automatizar despliegues.

AWS funciona bajo un modelo de pago por uso, lo que permite pagar principalmente por los recursos utilizados.

---

## 4. Categorías principales de servicios AWS

AWS ofrece una gran variedad de servicios. Para esta exploración se organizaron en las siguientes categorías:

| Categoría | Propósito general |
|---|---|
| Cómputo | Ejecutar aplicaciones, servidores, funciones o contenedores. |
| Almacenamiento | Guardar archivos, objetos, discos, respaldos y datos. |
| Bases de datos | Administrar datos relacionales, NoSQL, analíticos o especializados. |
| Redes y CDN | Conectar recursos, distribuir contenido y administrar tráfico. |
| Seguridad e identidad | Administrar accesos, permisos, claves y protección. |
| Monitoreo y administración | Observar rendimiento, logs, métricas y eventos. |
| Serverless | Ejecutar código y servicios sin administrar servidores. |
| Contenedores | Ejecutar aplicaciones empaquetadas en contenedores. |
| Analítica | Procesar, consultar y analizar grandes volúmenes de datos. |
| Inteligencia artificial | Integrar modelos, servicios de IA y aprendizaje automático. |
| Herramientas de desarrollo | Automatizar despliegues, compilación y control del ciclo de vida. |

---

## 5. Servicios de cómputo

Los servicios de cómputo permiten ejecutar aplicaciones, servidores, procesos, funciones o contenedores dentro de la nube.

### 5.1 Amazon EC2

Amazon EC2 permite crear y administrar servidores virtuales en la nube.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon EC2 |
| Categoría | Cómputo |
| Tipo | Máquina virtual |
| Función principal | Ejecutar aplicaciones en servidores virtuales configurables |
| Caso de uso | Hospedar una aplicación web, API o backend tradicional |
| Ventaja | Alto control sobre el sistema operativo y configuración |
| Consideración | Requiere administración de infraestructura |

### 5.2 AWS Lambda

AWS Lambda permite ejecutar código sin administrar servidores.

| Elemento | Descripción |
|---|---|
| Nombre | AWS Lambda |
| Categoría | Serverless / Cómputo |
| Tipo | Función como servicio |
| Función principal | Ejecutar funciones bajo demanda |
| Caso de uso | Procesar formularios, eventos, webhooks o tareas automáticas |
| Ventaja | Escalado automático y pago por uso |
| Consideración | Tiene límites de tiempo y recursos por ejecución |

### 5.3 AWS Fargate

AWS Fargate permite ejecutar contenedores sin administrar servidores directamente.

| Elemento | Descripción |
|---|---|
| Nombre | AWS Fargate |
| Categoría | Cómputo / Contenedores |
| Tipo | Serverless para contenedores |
| Función principal | Ejecutar contenedores sin administrar infraestructura |
| Caso de uso | Aplicaciones en contenedores con menor administración |
| Ventaja | Reduce la gestión de servidores |
| Consideración | Requiere comprender contenedores y servicios asociados |

### 5.4 Amazon ECS

Amazon ECS permite administrar y ejecutar contenedores en AWS.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon ECS |
| Categoría | Contenedores |
| Tipo | Orquestador de contenedores |
| Función principal | Ejecutar aplicaciones empaquetadas en contenedores |
| Caso de uso | Microservicios o aplicaciones distribuidas |
| Ventaja | Integración directa con servicios AWS |
| Consideración | Requiere configurar tareas, servicios y redes |

### 5.5 Amazon EKS

Amazon EKS permite ejecutar Kubernetes administrado en AWS.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon EKS |
| Categoría | Contenedores |
| Tipo | Kubernetes administrado |
| Función principal | Ejecutar clústeres Kubernetes en AWS |
| Caso de uso | Aplicaciones empresariales basadas en Kubernetes |
| Ventaja | Compatible con el ecosistema Kubernetes |
| Consideración | Mayor complejidad que ECS o Fargate |

---

## 6. Servicios de almacenamiento

Los servicios de almacenamiento permiten guardar archivos, objetos, discos, respaldos y datos de diferentes tipos.

### 6.1 Amazon S3

Amazon S3 es un servicio de almacenamiento de objetos.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon S3 |
| Categoría | Almacenamiento |
| Tipo | Almacenamiento de objetos |
| Función principal | Guardar archivos, imágenes, videos, respaldos o sitios estáticos |
| Caso de uso | Almacenar imágenes de usuarios o archivos estáticos |
| Ventaja | Alta escalabilidad y durabilidad |
| Consideración | No funciona como base de datos relacional |

### 6.2 Amazon EBS

Amazon EBS proporciona volúmenes de almacenamiento en bloque para instancias EC2.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon EBS |
| Categoría | Almacenamiento |
| Tipo | Almacenamiento en bloque |
| Función principal | Proporcionar discos persistentes para EC2 |
| Caso de uso | Disco para servidor, sistema operativo o base de datos en EC2 |
| Ventaja | Persistencia y rendimiento configurable |
| Consideración | Se asocia principalmente con instancias EC2 |

### 6.3 Amazon EFS

Amazon EFS proporciona almacenamiento de archivos compartido.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon EFS |
| Categoría | Almacenamiento |
| Tipo | Sistema de archivos compartido |
| Función principal | Compartir archivos entre varias instancias |
| Caso de uso | Aplicaciones que necesitan acceso compartido a archivos |
| Ventaja | Escalabilidad automática |
| Consideración | Puede ser más costoso que otras opciones según uso |

### 6.4 Amazon S3 Glacier

Amazon S3 Glacier se utiliza para archivado de datos a largo plazo.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon S3 Glacier |
| Categoría | Almacenamiento |
| Tipo | Archivado |
| Función principal | Guardar datos de baja consulta por largo tiempo |
| Caso de uso | Respaldos históricos, archivos legales o auditorías |
| Ventaja | Bajo costo para archivado |
| Consideración | Recuperación más lenta que S3 estándar |

---

## 7. Servicios de bases de datos

Los servicios de bases de datos permiten almacenar, consultar y administrar datos de aplicaciones.

### 7.1 Amazon RDS

Amazon RDS permite administrar bases de datos relacionales.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon RDS |
| Categoría | Base de datos |
| Tipo | Base de datos relacional administrada |
| Función principal | Ejecutar motores SQL administrados |
| Caso de uso | Sistemas de usuarios, inventarios, ventas o reservas |
| Ventaja | Reduce tareas de administración de base de datos |
| Consideración | Menos control que administrar una base de datos propia |

### 7.2 Amazon Aurora

Amazon Aurora es una base de datos relacional compatible con MySQL y PostgreSQL, optimizada para AWS.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon Aurora |
| Categoría | Base de datos |
| Tipo | Base de datos relacional administrada |
| Función principal | Ofrecer alto rendimiento y disponibilidad |
| Caso de uso | Aplicaciones empresariales críticas |
| Ventaja | Alto rendimiento y escalabilidad |
| Consideración | Puede ser más costosa según configuración |

### 7.3 Amazon DynamoDB

Amazon DynamoDB es una base de datos NoSQL administrada.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon DynamoDB |
| Categoría | Base de datos |
| Tipo | NoSQL clave-valor/documentos |
| Función principal | Manejar datos con alta escalabilidad |
| Caso de uso | Carritos de compra, sesiones, juegos o apps con alto tráfico |
| Ventaja | Escalabilidad y baja latencia |
| Consideración | Requiere diseñar bien las claves y patrones de consulta |

### 7.4 Amazon Redshift

Amazon Redshift es un servicio de análisis y data warehouse.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon Redshift |
| Categoría | Analítica / Base de datos |
| Tipo | Data warehouse |
| Función principal | Analizar grandes volúmenes de datos |
| Caso de uso | Reportes empresariales, BI y analítica |
| Ventaja | Optimizado para consultas analíticas |
| Consideración | No está pensado para transacciones comunes de una app |

---

## 8. Servicios de redes y CDN

Los servicios de redes permiten conectar recursos, administrar tráfico y entregar contenido de forma rápida.

### 8.1 Amazon VPC

Amazon VPC permite crear redes privadas dentro de AWS.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon VPC |
| Categoría | Redes |
| Tipo | Red privada virtual |
| Función principal | Aislar y conectar recursos cloud |
| Caso de uso | Crear una red para EC2, RDS y servicios internos |
| Ventaja | Control sobre subredes, rutas y seguridad |
| Consideración | Requiere comprensión de redes |

### 8.2 Amazon CloudFront

Amazon CloudFront es una red de distribución de contenido.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon CloudFront |
| Categoría | CDN |
| Tipo | Distribución de contenido |
| Función principal | Entregar contenido desde ubicaciones cercanas al usuario |
| Caso de uso | Acelerar sitios, imágenes, videos o APIs |
| Ventaja | Reduce latencia |
| Consideración | Requiere configuración de origen y caché |

### 8.3 Amazon Route 53

Amazon Route 53 es un servicio de DNS.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon Route 53 |
| Categoría | Redes |
| Tipo | DNS |
| Función principal | Administrar dominios y resolución de nombres |
| Caso de uso | Conectar un dominio con una aplicación en AWS |
| Ventaja | Alta disponibilidad |
| Consideración | Requiere configurar registros DNS correctamente |

### 8.4 Amazon API Gateway

Amazon API Gateway permite crear, publicar y administrar APIs.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon API Gateway |
| Categoría | Redes / Serverless |
| Tipo | Administración de APIs |
| Función principal | Exponer endpoints para aplicaciones |
| Caso de uso | Conectar frontend con Lambda o servicios backend |
| Ventaja | Facilita la creación de APIs escalables |
| Consideración | Requiere configurar rutas, permisos y límites |

---

## 9. Servicios de seguridad e identidad

Los servicios de seguridad permiten proteger recursos, administrar usuarios, controlar accesos y cumplir políticas.

### 9.1 AWS IAM

AWS IAM permite administrar identidades, usuarios, roles y permisos.

| Elemento | Descripción |
|---|---|
| Nombre | AWS IAM |
| Categoría | Seguridad e identidad |
| Tipo | Gestión de accesos |
| Función principal | Controlar quién puede acceder a qué recursos |
| Caso de uso | Dar permisos limitados a usuarios o aplicaciones |
| Ventaja | Control granular de permisos |
| Consideración | Una mala configuración puede generar riesgos de seguridad |

### 9.2 AWS KMS

AWS KMS permite administrar claves de cifrado.

| Elemento | Descripción |
|---|---|
| Nombre | AWS KMS |
| Categoría | Seguridad |
| Tipo | Gestión de claves |
| Función principal | Cifrar datos y administrar llaves |
| Caso de uso | Proteger datos en S3, RDS o EBS |
| Ventaja | Integración con múltiples servicios AWS |
| Consideración | Requiere buena gestión de permisos |

### 9.3 AWS WAF

AWS WAF ayuda a proteger aplicaciones web contra ataques comunes.

| Elemento | Descripción |
|---|---|
| Nombre | AWS WAF |
| Categoría | Seguridad |
| Tipo | Firewall de aplicaciones web |
| Función principal | Filtrar tráfico malicioso |
| Caso de uso | Proteger APIs y sitios web |
| Ventaja | Ayuda contra ataques comunes como inyección o bots |
| Consideración | Requiere reglas bien configuradas |

---

## 10. Servicios de monitoreo y administración

Estos servicios permiten observar el estado de aplicaciones, recursos, eventos y logs.

### 10.1 Amazon CloudWatch

Amazon CloudWatch permite monitorear métricas, logs y alarmas.

| Elemento | Descripción |
|---|---|
| Nombre | Amazon CloudWatch |
| Categoría | Monitoreo |
| Tipo | Observabilidad |
| Función principal | Monitorear recursos y aplicaciones |
| Caso de uso | Revisar errores, métricas y rendimiento |
| Ventaja | Integración con muchos servicios AWS |
| Consideración | Puede generar costos si se almacenan muchos logs |

### 10.2 AWS CloudTrail

AWS CloudTrail registra actividad dentro de una cuenta AWS.

| Elemento | Descripción |
|---|---|
| Nombre | AWS CloudTrail |
| Categoría | Auditoría / Seguridad |
| Tipo | Registro de actividad |
| Función principal | Registrar acciones realizadas en AWS |
| Caso de uso | Auditorías, seguridad y análisis de eventos |
| Ventaja | Permite rastrear cambios y accesos |
| Consideración | Requiere revisar y almacenar registros adecuadamente |

---

## 11. Servicios serverless

Los servicios serverless permiten construir aplicaciones sin administrar servidores directamente.

| Servicio | Función principal | Caso de uso |
|---|---|---|
| AWS Lambda | Ejecutar funciones bajo demanda | Procesar eventos, webhooks o APIs |
| API Gateway | Publicar endpoints HTTP | Crear APIs serverless |
| DynamoDB | Base de datos NoSQL administrada | Apps con alto tráfico |
| S3 | Almacenamiento de objetos | Archivos, imágenes o sitios estáticos |
| EventBridge | Eventos entre servicios | Automatización de flujos |
| Step Functions | Orquestación de procesos | Workflows con varios pasos |

### Flujo serverless básico

```text
Usuario
   ↓
API Gateway
   ↓
AWS Lambda
   ↓
DynamoDB
   ↓
CloudWatch
```

---

## 12. Servicios de contenedores

Los servicios de contenedores permiten ejecutar aplicaciones empaquetadas de forma consistente.

| Servicio | Función principal | Caso de uso |
|---|---|---|
| Amazon ECS | Ejecutar contenedores en AWS | Microservicios y APIs |
| Amazon EKS | Ejecutar Kubernetes administrado | Plataformas empresariales |
| AWS Fargate | Ejecutar contenedores sin administrar servidores | Apps contenerizadas serverless |
| Amazon ECR | Almacenar imágenes de contenedores | Repositorio de imágenes Docker |

### Flujo con contenedores

```text
Desarrollador
   ↓
Imagen Docker
   ↓
Amazon ECR
   ↓
ECS / EKS / Fargate
   ↓
Aplicación en producción
```

---

## 13. Servicios de analítica

Los servicios de analítica ayudan a procesar, consultar y visualizar grandes volúmenes de datos.

| Servicio | Categoría | Función principal |
|---|---|---|
| Amazon Redshift | Data warehouse | Consultar grandes volúmenes de datos |
| Amazon Athena | Consultas | Consultar datos en S3 usando SQL |
| AWS Glue | Integración de datos | Preparar y transformar datos |
| Amazon QuickSight | Visualización | Crear dashboards |
| Amazon Kinesis | Streaming | Procesar datos en tiempo real |

---

## 14. Servicios de inteligencia artificial y machine learning

AWS ofrece servicios para construir, entrenar, ejecutar o consumir soluciones de inteligencia artificial.

| Servicio | Función principal | Caso de uso |
|---|---|---|
| Amazon SageMaker | Crear y entrenar modelos de machine learning | Proyectos de IA personalizados |
| Amazon Bedrock | Usar modelos fundacionales y generativos | Aplicaciones con IA generativa |
| Amazon Rekognition | Analizar imágenes y video | Reconocimiento visual |
| Amazon Comprehend | Procesar lenguaje natural | Análisis de texto |
| Amazon Polly | Convertir texto a voz | Asistentes o accesibilidad |

---

## 15. Herramientas de desarrollo y DevOps

Estos servicios apoyan el ciclo de vida de desarrollo, automatización y despliegue.

| Servicio | Función principal | Caso de uso |
|---|---|---|
| AWS CodePipeline | Automatizar pipelines CI/CD | Despliegues automáticos |
| AWS CodeBuild | Compilar y probar código | Builds automatizados |
| AWS CodeDeploy | Automatizar despliegues | Publicar nuevas versiones |
| AWS CloudFormation | Infraestructura como código | Crear recursos con plantillas |
| AWS CDK | Infraestructura como código usando lenguajes de programación | Definir infraestructura en TypeScript, Python, etc. |

---

## 16. Comparativa rápida de servicios principales

| Servicio | Categoría | Uso principal |
|---|---|---|
| EC2 | Cómputo | Servidores virtuales |
| Lambda | Serverless | Funciones bajo demanda |
| Fargate | Contenedores | Contenedores sin administrar servidores |
| S3 | Almacenamiento | Objetos, archivos y sitios estáticos |
| EBS | Almacenamiento | Discos para EC2 |
| RDS | Base de datos | Bases de datos relacionales |
| DynamoDB | Base de datos | NoSQL escalable |
| VPC | Redes | Red privada en AWS |
| CloudFront | CDN | Distribución global de contenido |
| Route 53 | Redes | DNS y dominios |
| IAM | Seguridad | Usuarios, roles y permisos |
| KMS | Seguridad | Claves de cifrado |
| CloudWatch | Monitoreo | Métricas, logs y alarmas |
| CloudTrail | Auditoría | Registro de acciones |
| API Gateway | APIs | Publicación y administración de APIs |

---

## 17. Servicios AWS en una arquitectura web básica

Una arquitectura web básica en AWS puede combinar varios servicios.

```text
Usuario
   ↓
Route 53
   ↓
CloudFront
   ↓
S3 / EC2 / Lambda
   ↓
RDS / DynamoDB
   ↓
CloudWatch
```

### Función de cada servicio

| Servicio | Función dentro de la arquitectura |
|---|---|
| Route 53 | Administra el dominio. |
| CloudFront | Distribuye contenido globalmente. |
| S3 | Guarda archivos estáticos. |
| EC2 | Ejecuta aplicaciones tradicionales. |
| Lambda | Ejecuta funciones serverless. |
| RDS | Guarda datos relacionales. |
| DynamoDB | Guarda datos NoSQL. |
| IAM | Controla permisos. |
| CloudWatch | Monitorea la aplicación. |

---

## 18. Relación con arquitecturas modernas

Los servicios de AWS pueden utilizarse en diferentes tipos de arquitecturas modernas.

### 18.1 Arquitectura tradicional en cloud

```text
Usuario
   ↓
Load Balancer
   ↓
EC2
   ↓
RDS
```

Servicios relacionados:

- EC2
- RDS
- Load Balancer
- VPC
- CloudWatch
- IAM

### 18.2 Arquitectura serverless

```text
Usuario
   ↓
API Gateway
   ↓
Lambda
   ↓
DynamoDB
```

Servicios relacionados:

- API Gateway
- Lambda
- DynamoDB
- IAM
- CloudWatch

### 18.3 Arquitectura Jamstack o sitio estático

```text
Usuario
   ↓
CloudFront
   ↓
S3
   ↓
APIs externas
```

Servicios relacionados:

- S3
- CloudFront
- Route 53
- Lambda opcional
- API Gateway opcional

### 18.4 Arquitectura con contenedores

```text
Usuario
   ↓
Load Balancer
   ↓
ECS / EKS / Fargate
   ↓
RDS / DynamoDB
```

Servicios relacionados:

- ECS
- EKS
- Fargate
- ECR
- RDS
- CloudWatch

---

## 19. Aprendizajes de la exploración

Durante esta exploración se comprendió que AWS no es un solo servicio, sino un conjunto amplio de herramientas que pueden combinarse para construir soluciones cloud.

Los aprendizajes principales fueron:

- EC2 permite ejecutar servidores virtuales con alto control.
- Lambda permite ejecutar funciones sin administrar servidores.
- S3 permite guardar archivos, objetos y sitios estáticos.
- RDS y DynamoDB sirven para almacenar datos, pero con modelos diferentes.
- IAM es fundamental para controlar accesos y permisos.
- CloudFront mejora la entrega de contenido mediante CDN.
- CloudWatch permite monitorear recursos y aplicaciones.
- API Gateway conecta clientes con servicios backend o funciones.
- Los servicios AWS pueden combinarse para crear arquitecturas tradicionales, serverless, Jamstack o basadas en contenedores.

---

## 20. Conclusión

La exploración de servicios principales de AWS permitió identificar las categorías más importantes dentro de la plataforma cloud.

AWS ofrece servicios para cómputo, almacenamiento, bases de datos, redes, seguridad, monitoreo, serverless, contenedores, analítica, inteligencia artificial y DevOps.

Comprender la función de cada servicio es importante para diseñar arquitecturas cloud modernas. No todos los servicios cumplen la misma función; algunos ejecutan aplicaciones, otros almacenan datos, otros protegen recursos y otros automatizan procesos.

Esta actividad sirve como base para analizar casos de uso reales, identificar servicios en arquitecturas modernas y documentar flujos cloud más complejos.

---

## 21. Referencias consultadas

- AWS Products: https://aws.amazon.com/products/
- AWS Services by Category: https://docs.aws.amazon.com/whitepapers/latest/aws-overview/amazon-web-services-cloud-platform.html
- Overview of Amazon Web Services: https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html
- AWS Compute Services: https://aws.amazon.com/products/compute/
- AWS Storage Services: https://aws.amazon.com/products/storage/
- AWS Database Services: https://docs.aws.amazon.com/whitepapers/latest/aws-overview/database.html
- AWS Serverless: https://aws.amazon.com/serverless/
- AWS Security Services: https://aws.amazon.com/products/security/
