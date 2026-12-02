# Arquitectura empresarial · Verifish · YakuControl + YakuTrace

Lámina única que organiza YakuControl + YakuTrace por capas: actores, estrategia y capacidades arriba; demanda y oferta de valor a los lados; negocio, aplicaciones, datos y tecnología en el centro, y dos capas laterales que atraviesan las cuatro: confianza blockchain y, nueva, inteligencia artificial.

## Archivos

- `arquitectura-empresarial-ia.html`: Lámina interactiva y fuente visual. Se abre en el navegador y se ajusta al ancho de la ventana.
- `arquitectura-empresarial-ia.png`: Imagen en alta resolución para insertar en documentos.
- `README.md`: Esta explicación, generada desde la misma especificación que la lámina.

## Cómo leer la lámina

La lámina no usa conectores: cada elemento pertenece a la caja que lo contiene y la posición indica su capa. Arriba están los actores, el alineamiento estratégico y las capacidades. A la izquierda está la demanda (el problema) y a la derecha la oferta de valor (el resultado). En el centro se apilan las capas de negocio, aplicaciones, datos y tecnología. Las flechas → entre las etapas de los procesos solo indican el orden de lectura del flujo de valor.

Las columnas laterales atraviesan las capas y muestran qué aporta cada una a ese tema transversal:

- **CAPA DE CONFIANZA BLOCKCHAIN · YakuTrace**
- **CAPA DE INTELIGENCIA ARTIFICIAL · YakuIA**

### Íconos de esquina

| Ícono | Tipo de elemento |
| :--- | :--- |
| `actor` | Actor o rol |
| `goal` | Meta u objetivo |
| `principle` | Principio o regla |
| `capability` | Capacidad |
| `framework` | Marco o norma de referencia |
| `service` | Servicio |
| `function` | Función o etapa de proceso |
| `component` | Aplicación o módulo |
| `data` | Dato o almacén de datos |
| `device` | Dispositivo |
| `node` | Nodo de infraestructura |
| `risk` | Riesgo |
| `chain` | Elemento transversal (p. ej. blockchain) |

## Explicación por capa

### ACTORES

Quién participa: los compradores y consumidores de la cadena comercial, el administrador y el piscicultor de la piscigranja cliente, y el entorno (equipo Verifish, proveedores de servicios y entidades del sector).

- **Externos (cadena comercial y mercado)**
  - **Comprador de supermercado**: Compras y aseguramiento de calidad _(fuente: 1.3)_
  - **Consumidor final**: Visitante que escanea el QR _(fuente: 1.3)_
  - **Cadenas de supermercados**: Cencosud, Supermercados Peruanos, Tottus _(fuente: 1.3)_
- **Internos (piscigranja cliente)**
  - **Administrador de piscigranja**: ROLE\_ADMIN _(fuente: 1.3)_
  - **Piscicultor**: Operario de campo _(fuente: 1.3)_
- **Proveedor de la solución y entorno**
  - **Equipo Verifish**: Startup, 5 integrantes _(fuente: 1.1.2)_
  - **Proveedores de servicios**: Stripe, Firebase, RPC _(fuente: 4.1.2.3)_
  - **SANIPES / PRODUCE**: Entidades del sector _(inferido; fuente: 2.1)_

### ALINEAMIENTO ESTRATÉGICO

La misión y la visión de la startup, los cinco objetivos SMART del Impact Mapping y el modelo de negocio SaaS B2B con el complemento TRACE.

- **Declaraciones**
  - **MISIÓN**: Transformación digital acuícola con IoT de monitoreo y trazabilidad verificable por lote _(fuente: 1.1.1)_
  - **VISIÓN 2030**: Referente en monitoreo, analítica y trazabilidad verificable en América Latina _(fuente: 1.1.1)_
- **Objetivos**
  - **G1 · 50 estanques con monitoreo activo en 6 meses** _(fuente: 3.3)_
  - **G2 · Reducir al menos 15% los eventos de mortalidad masiva** _(fuente: 3.3)_
  - **G3 · Certificado verificable para el 100% de los lotes piloto** _(fuente: 3.3)_
  - **G4 · 20% de las granjas piloto contrata TRACE** _(fuente: 3.3)_
  - **G5 · Un supermercado verifica lotes reales en menos de 1 minuto** _(fuente: 3.3)_
- **Modelo de negocio**
  - **MODELO DE NEGOCIO SaaS B2B**: Suscripción mensual por estanque y complemento TRACE _(fuente: 1.1.1)_

### CAPACIDADES DE VERIFISH

Lo que la organización debe saber hacer para cumplir su estrategia, desde el monitoreo IoT hasta la certificación con blockchain y el despliegue continuo.

- **Monitoreo IoT en tiempo real** _(fuente: 1.1.1)_
- **Cálculo del Índice de Calidad del Agua (ICA)** _(fuente: 1.2.1)_
- **Alerta temprana y respuesta a emergencias** _(fuente: 4.2.2)_
- **Control remoto de actuadores** _(fuente: 1.3)_
- **Operación autónoma en el borde (Edge)** _(fuente: 4.1.4)_
- **Trazabilidad por lote** _(fuente: 4.2.2)_
- **Certificación verificable con blockchain** _(fuente: 1.1.1)_
- **Gestión de estanques y equipos** _(fuente: 4.2.2)_
- **Analítica histórica y reportes** _(fuente: 3.4)_
- **Gestión de suscripciones y cobros** _(fuente: 4.2.2)_
- **Seguridad y aislamiento por granja** _(fuente: 4.1.2.2)_
- **Interoperabilidad con terceros** _(fuente: 4.1.2.3)_
- **Experiencia del cliente (web, móvil, i18n)** _(fuente: 4.1.2.3)_
- **Integración y despliegue continuo** _(fuente: 7.1.1)_

### DEMANDA

Las piscigranjas de trucha altoandinas sufren mortalidad masiva por cambios en la calidad del agua que se detectan tarde: el control es manual, esporádico y sin historial.

Un solo evento puede matar hasta 200 000 truchas y costar más de S/ 300 000.

Los supermercados no tienen evidencia verificable del origen ni de las condiciones de cría de cada lote.

_Fuente: Informe del proyecto Verifish (capítulos I a VII), 1.2.1 (5W+2H)_

### ARQUITECTURA DE NEGOCIO

Marcos de referencia, gestión del conocimiento y del cambio, estructura organizacional, servicios, el ciclo productivo y de trazabilidad del lote, y el gobierno de los datos.

- **ALINEAMIENTO NORMATIVO / MARCOS DE REFERENCIA**
  - **Marcos para la trazabilidad**: Estándar GDST (eventos críticos y datos clave) y GS1 EPCIS 2.0 _(fuente: 4.1.4)_
  - **Marcos para la certificación**: Marca de Certificación SANIPES y ASC (complementarias) _(fuente: 2.1.1)_
  - **Marcos para los procesos**: Scrum por sprints, GitFlow, SemVer y Conventional Commits _(fuente: 7.1.2)_
  - **Marcos para las aplicaciones**: Material Design, i18n en\_US / es\_419 y ARIA (TC10) _(fuente: 4.1.2.3)_
  - **Marcos para los datos**: Solo hashes on-chain, nunca datos comerciales (TC08) _(fuente: 4.1.2.3)_
  - **Marcos para la seguridad**: JWT por granja, firma HMAC y pagos sin datos de tarjeta (TC06) _(fuente: 4.1.2.3)_
  - **Marcos para la infraestructura**: Bajo costo (TC01) y conectividad rural intermitente (TC03) _(fuente: 4.1.2.3)_
- **GESTIÓN DEL CONOCIMIENTO**
  - **Entrevistas a los 3 segmentos y User Personas** _(fuente: 2.2)_
  - **Ubiquitous Language compartido** _(fuente: 2.4)_
  - **EventStorming y Domain Message Flows** _(fuente: 4.2.1)_
  - **Documentación OpenAPI y del informe en GitHub** _(fuente: 7.1.1)_
- **GESTIÓN DEL CAMBIO**
  - **Del cuaderno y WhatsApp al registro digital** _(fuente: 1.2.1)_
  - **Interfaz de campo en 2 toques (QA-09)** _(fuente: 4.1.2.2)_
  - **Piloto con granjas y un supermercado** _(fuente: 3.3)_
  - **Demostración con maqueta en ferias de PRODUCE** _(fuente: 2.1.2)_
- **ESTRUCTURA ORGANIZACIONAL**
  - **PISCIGRANJA CLIENTE (Granja → Estanques → Lotes)**
    - **Administrador**: Planifica, paga y certifica _(fuente: 1.3)_
    - **Piscicultores**: Rondas, alertas y equipos _(fuente: 1.3)_
    - **Estanques y lotes**: Unidad de producción _(fuente: 2.4)_
  - **VERIFISH (Áreas de trabajo del equipo)**
    - **Producto y UX** _(fuente: TB2)_
    - **Backend** _(fuente: TB2)_
    - **Web y móvil** _(fuente: TB2)_
    - **Edge / IoT** _(fuente: TB2)_
    - **Despliegue** _(fuente: TB2)_
  - **CANAL MODERNO (316 supermercados en el Perú)**
    - **Cencosud**: Wong, Metro _(fuente: 1.3)_
    - **Supermercados Peruanos**: Plaza Vea, Vivanda, Mass _(fuente: 1.3)_
    - **Tottus** _(fuente: 1.3)_
- **SERVICIOS DE NEGOCIO**
  - **SERVICIOS EXTERNOS (públicos)**
    - **Verificación de lotes por QR, sin cuenta** _(fuente: 3.2)_
    - **Catálogo de planes y contacto de ventas** _(fuente: 3.2)_
    - **Propuesta de valor, sección YakuTrace y FAQ** _(fuente: 3.2)_
  - **SERVICIOS INTERNOS (para la piscigranja)**
    - **Monitoreo de estanques** _(fuente: 3.4)_
    - **Alertas push y por correo** _(fuente: 3.4)_
    - **Control de aireador y filtros** _(fuente: 3.4)_
    - **Gestión de lotes e hitos** _(fuente: 3.4)_
    - **Emisión y revocación de certificados** _(fuente: 3.4)_
    - **Reportes, tendencias y auditoría de respuesta** _(fuente: 3.4)_
    - **Gestión de usuarios y estanques** _(fuente: 3.4)_
    - **Suscripción y plan TRACE** _(fuente: 3.4)_
- **PROCESOS: CICLO PRODUCTIVO Y DE TRAZABILIDAD DEL LOTE**
  - **Etapas**
    - **Siembra del lote** _(fuente: 4.2.3)_
    - **Monitoreo y respuesta** _(fuente: 4.2.3)_
    - **Registro de hitos** _(fuente: 4.2.3)_
    - **Cosecha** _(fuente: 4.2.3)_
    - **Certificación y anclaje** _(fuente: 4.2.3)_
    - **Verificación del comprador** _(fuente: 4.2.3)_
  - **Procesos transversales**
    - **SUSCRIPCIÓN Y FACTURACIÓN RECURRENTE (proceso transversal)** _(fuente: 4.2.3)_
- **GESTIÓN Y GOBIERNO DE DATOS**
  - **Recolección**: pH, temperatura y turbidez _(fuente: 1.2.1)_
  - **Validación**: Firma HMAC y filtro de falsos positivos _(fuente: 4.1.4)_
  - **Análisis**: ICA y rangos óptimos por estanque _(fuente: 4.3.3)_
  - **Consolidación**: Resúmenes de calidad cerrados _(fuente: 3.4)_
  - **Indicadores**: % en rango, cobertura y tiempo de respuesta _(fuente: 3.4)_

### ARQUITECTURA DE APLICACIONES

El backend es un monolito modular con seis Bounded Contexts y tres procesos programados. Lo acompañan las aplicaciones cliente en Flutter y la landing, los servicios de TI comunes y las soluciones de terceros.

- **YAKUCONTROL BACKEND · MONOLITO MODULAR (Spring Boot 3.4, Spring Modulith)**
  - **IAM**: JWT, roles y Farm Key (Generic) _(fuente: 4.2.2)_
  - **Equipment**: Estanques, sensores y actuadores (Supporting) _(fuente: 4.2.2)_
  - **Telemetry**: Ingesta, ICA y resúmenes (Core) _(fuente: 4.2.2)_
  - **Notification**: Alertas y acciones de emergencia (Core) _(fuente: 4.2.2)_
  - **Payment**: Suscripción y add-on TRACE (Generic) _(fuente: 4.2.2)_
  - **Traceability**: Lotes, hitos y certificados (Core) _(fuente: 4.2.2)_
  - **Procesos programados**
    - **QualitySummaryScheduler** _(fuente: 4.1.4 (AD-14))_
    - **AnchorOutboxWorker** _(fuente: 4.1.4 (AD-14))_
    - **NotificationDeliveryRetryJob** _(fuente: 4.1.4 (AD-14))_
- **APLICACIONES CLIENTE**
  - **App móvil**: Flutter (Android) · piscicultor _(fuente: 7.1.2)_
  - **Web App**: Flutter Web · administrador y verificación pública _(fuente: 7.1.2)_
  - **Landing Page**: HTML5, CSS3 y JavaScript _(fuente: 4.3.3)_
- **SERVICIOS DE TI**
  - **API REST + OpenAPI / Swagger** _(fuente: 4.1.2.3 (TC09))_
  - **Eventos de dominio en proceso** _(fuente: 4.1.4 (AD-03))_
  - **Puertos y adaptadores (ACL)** _(fuente: 4.1.4 (AD-05))_
  - **Edge API**: Ingesta MQTT, ICA y firma _(fuente: 4.3.3)_
- **SOLUCIONES DE TERCEROS**
  - **Stripe**: Pagos y webhooks firmados _(fuente: 4.1.4 (AD-07))_
  - **Firebase Cloud Messaging**: Notificaciones push _(fuente: 4.1.2.3 (TC11))_
  - **Servicio de correo** _(fuente: 4.1.2.3 (TC11))_
  - **API meteorológica** _(fuente: 4.3.2)_

### ARQUITECTURA DE DATOS

PostgreSQL con un esquema por contexto y la serie temporal en TimescaleDB, junto con los resúmenes, la trazabilidad, las suscripciones y la cola del Edge. Cada consulta se aísla por granja.

- **Almacenes y dominios de datos**
  - **Base operativa PostgreSQL 16**: Un esquema por Bounded Context _(fuente: 4.3.3)_
  - **Serie temporal de lecturas**: TimescaleDB (hypertables) _(fuente: 4.1.4 (AD-06))_
  - **Resúmenes de calidad**: Cerrados por día, semana y mes _(fuente: 3.4 (TS08))_
  - **Datos de trazabilidad**: Lotes, hitos y certificados _(fuente: 5.2.6.2)_
  - **Suscripciones y facturas**: Planes BASIC, PRO, ENTERPRISE _(fuente: 5.6.1)_
  - **Cola resiliente del Edge**: Redis _(fuente: 7.1.4)_
- **Gobierno de datos**
  - **GOBIERNO DE DATOS**: Aislamiento por farmId en cada consulta _(fuente: 7.2.1.3)_

### ARQUITECTURA TECNOLÓGICA

Los nodos reales del despliegue (dispositivo, Edge en Railway, Azure, Firebase, Netlify y el teléfono del piscicultor), la gestión de riesgos, la seguridad de la información y la gobernanza tecnológica.

- **Nodos**
  - **Dispositivo IoT**: Arduino UNO, sensores y actuadores _(fuente: 4.3.3)_
  - **Edge en Railway**: Flask, Mosquitto y Redis _(fuente: 7.1.4)_
  - **Azure App Service**: Java 17, Brazil South _(fuente: 7.1.4)_
  - **Azure Database for PostgreSQL**: Servidor flexible _(fuente: 7.1.4)_
  - **Firebase Hosting y App Distribution** _(fuente: 7.1.4)_
  - **Netlify**: Hosting estático con CDN _(fuente: 7.1.4)_
  - **Smartphone del piscicultor** _(fuente: 4.3.4)_
- **Gestión de riesgos**
  - **Conectividad intermitente → Edge (AD-01)** _(fuente: 4.1.4)_
  - **Red caída → Outbox (AD-10)** _(fuente: 4.1.4)_
  - **Réplicas → bloqueo (AD-14)** _(fuente: 4.1.4)_
- **Seguridad de la información / Ciberseguridad**
  - **Autenticación JWT** _(fuente: 4.1.4 (AD-04))_
  - **Autorización ROLE\_ADMIN / OPERATOR** _(fuente: 7.2.1.4)_
  - **Firma HMAC de lecturas (AD-12)** _(fuente: 4.1.4 (AD-12))_
  - **Webhooks de Stripe validados** _(fuente: 4.1.4 (AD-07))_
- **GOBERNANZA TECNOLÓGICA**
  - **GitHub y GitHub Actions (CI/CD)** _(fuente: 7.1.1)_
  - **Pruebas JUnit, Cucumber y pytest** _(fuente: 7.1.1)_
  - **Arquitectura hexagonal (AD-05)** _(fuente: 4.1.4 (AD-05))_

### OFERTA DE VALOR

Monitoreo preventivo del agua con alertas en menos de 10 segundos y control remoto de equipos, para reducir la mortalidad en las piscigranjas.

Certificado por lote con código QR, verificable en menos de 3 segundos y sin crear cuenta.

Todo mediante una suscripción SaaS accesible para pequeños y medianos productores.

_Fuente: Informe del proyecto Verifish (capítulos I a VII), 4.1.2.2_

### CAPA DE CONFIANZA BLOCKCHAIN · YakuTrace

Recorre las cuatro capas para mostrar qué parte de cada una sostiene la trazabilidad verificable de YakuTrace.

- **NEGOCIO**
  - **Certificado verificable del lote**: Registro inalterado, no garantía absoluta _(fuente: 1.2.1)_
  - **Complemento TRACE** _(fuente: 1.1.1)_
  - **Estados: pendiente, anclado, revocado** _(fuente: 6.1)_
- **APLICACIONES**
  - **LedgerPort y adaptador**: Aísla la red del dominio (AD-05, AD-09) _(fuente: 4.2.5)_
  - **Verificación pública en servidor**: Recalcula y compara la huella (AD-11) _(fuente: 4.1.4 (AD-11))_
- **DATOS**
  - **Huella SHA-256**: Del contenido canónico (AD-08) _(fuente: 4.1.4 (AD-08))_
  - **anchor\_outbox**: tx hash, bloque y reintentos _(fuente: 5.2.6.2)_
- **TECNOLOGÍA**
  - **Smart contract (Solidity)**: Solo el backend puede escribir _(fuente: 4.1.4 (AD-09))_
  - **Red EVM de pruebas configurable** _(fuente: 4.1.2.3 (TC08))_
  - **Proveedor RPC**: JSON-RPC _(fuente: 4.3.3)_

### CAPA DE INTELIGENCIA ARTIFICIAL · YakuIA

Capa nueva que se apoya en los datos de monitoreo y trazabilidad que ya existen para anticipar la mortalidad y apoyar decisiones. El informe no describe IA: todos sus elementos son propuestos (inferidos) a partir de G2, el ICA, la serie temporal de lecturas y el Edge.

- **NEGOCIO**
  - **Alertas predictivas de mortalidad**: Anticipa el riesgo antes del umbral (G2) _(inferido)_
  - **Rangos óptimos sugeridos por estanque**: Aprende del ICA histórico _(inferido)_
  - **Detección de anomalías por lote**: Apoya la verificación de trazabilidad _(inferido)_
- **APLICACIONES**
  - **Servicio de inferencia**: Modelos expuestos por API a Telemetry y Notification _(inferido)_
  - **Pipeline de entrenamiento**: Reentrena con lecturas y eventos cerrados _(inferido)_
- **DATOS**
  - **Dataset histórico**: Lecturas y resúmenes de calidad _(inferido)_
  - **Registro de modelos y predicciones**: Versión, métricas y resultado _(inferido)_
- **TECNOLOGÍA**
  - **Inferencia ligera en el Edge**: Opera con conectividad intermitente (AD-01) _(inferido)_
  - **Entorno de entrenamiento y servicio**: Procesamiento de modelos en la nube _(inferido)_

## Notas y hallazgos

- El informe se contradice en la tecnología de la Web App: la decisión AD-13 (capítulo IV) dice Angular, pero los capítulos 7.1.1 y 7.1.4 indican Flutter Web publicado en Firebase Hosting. La lámina refleja lo implementado.
- SANIPES y PRODUCE aparecen en el informe como referencia de certificación y de ferias, no como actores formales; por eso se marcan como inferidos.
- La capa de IA es una propuesta: el informe no la describe, por lo que todos sus elementos están marcados como inferidos. Se derivan de G2 (reducir mortalidad), el ICA, la analítica histórica, TimescaleDB y el Edge Computing; no se asumieron proveedores, algoritmos ni métricas.

## Fuentes

- `informe`: Informe del proyecto Verifish (capítulos I a VII)

---
_Generado con ArquiChef._
