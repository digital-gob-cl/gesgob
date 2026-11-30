# GestorDoc — Gestor Documental del Estado

![Estado: alfa experimental](https://img.shields.io/badge/estado-alfa%20experimental-orange)
![Licencia: AGPL-3.0](https://img.shields.io/badge/licencia-AGPL--3.0-blue)

> [!WARNING]
> **Versión alfa experimental.** GestorDoc está en desarrollo activo y se publica para un piloto.
> Puede contener errores, funcionalidades incompletas y cambios incompatibles entre versiones, sin
> aviso previo. Se entrega **"tal cual", sin garantía de ningún tipo**, explícita o implícita
> (ver [Aviso de responsabilidad](#aviso-de-responsabilidad)).

GestorDoc es un Sistema de Gestión Documental Electrónica (SGDE) de código abierto para los
órganos de la Administración del Estado de Chile. Lo impulsa la Secretaría de Gobierno Digital.

## Participa en el piloto

El piloto está dirigido a **instituciones públicas**. Ambas solicitudes se hacen en la
[mesa de ayuda de Gobierno Digital](https://gobdigitalcl.freshdesk.com/support/tickets/new?tipo=requerimiento)
con tu correo institucional. Completa el formulario así:

| Campo | Qué ingresar |
|---|---|
| Correo de Solicitante | Tu correo institucional |
| Rut de Solicitante | Tu RUT |
| Tipo de Institución | El que corresponda a tu institución |
| Producto/Plataforma | **GestorDoc** |
| Motivo de la Solicitud | **Sumarse al piloto** o **Acceso al código**, según tu solicitud |
| Tipo de Ticket | **Solicitud o Requerimiento** |
| Asunto | Copia el recuadro **Asunto** de la solicitud que corresponda |
| Descripción | Copia el recuadro **Descripción** y completa los datos (máximo 350 caracteres) |

### 1. Sumarse al piloto

[Abrir el formulario de solicitud](https://gobdigitalcl.freshdesk.com/support/tickets/new?tipo=requerimiento)

**Motivo de la Solicitud:** Sumarse al piloto

**Asunto:**

```text
GestorDoc: Sumarse al piloto
```

**Descripción:**

```text
Solicito sumar a mi institución al piloto de GestorDoc.
Nombre y cargo:
Institución:
Necesidad o uso previsto:
```

### 2. Acceder al código durante el piloto

Durante el piloto el código fuente se comparte **a pedido**. Responderemos tu solicitud en un
plazo máximo de **3 días hábiles** desde que ingreses el ticket. Si la aprobamos, agregaremos tu
cuenta de GitHub con acceso de lectura al repositorio del código. GitHub te enviará una invitación
por correo: acéptala dentro de 7 días, porque después vence.

[Abrir el formulario de solicitud](https://gobdigitalcl.freshdesk.com/support/tickets/new?tipo=requerimiento)

**Motivo de la Solicitud:** Acceso al código

**Asunto:**

```text
GestorDoc: Acceso al código del piloto
```

**Descripción:**

```text
Solicito acceso de lectura al código de GestorDoc durante el piloto.
Nombre y cargo:
Institución:
Usuario de GitHub:
Uso previsto:
```

## Qué busca resolver

Hoy muchas instituciones públicas tramitan sus expedientes en papel o con sistemas aislados que
no conversan entre sí. La [Ley 21.180 de Transformación Digital del Estado](https://www.bcn.cl/leychile/navegar?idNorma=1138479)
exige que los procedimientos administrativos se lleven en expedientes electrónicos. La
[Guía Técnica de Documentos y Expedientes Electrónicos](https://wikiguias.digital.gob.cl/guias/guia-tecnica-documentosyexpedientes)
define cómo hacerlo.

GestorDoc busca darle al Estado una base común y reutilizable para cumplir esa guía, sin que
cada institución tenga que desarrollar o licenciar su propio gestor documental:

- **Expedientes y documentos electrónicos**: creación, incorporación de documentos, metadatos y
  ficha del expediente según la Guía Técnica.
- **Procedimientos administrativos y flujos de tareas**: pasos configurables por procedimiento,
  asignación de tareas y plazos, alineados con el Codificador de procedimientos.
- **Firma y timbrado**: integración con FirmaGob y timbrado de documentos PDF.
- **Integración con plataformas del Estado**: ClaveÚnica, DocDigital (comunicaciones oficiales)
  y Casilla Única (notificaciones).
- **Ventanilla Ciudadana** (en desarrollo): para que las personas inicien trámites y consulten sus
  expedientes con ClaveÚnica.

## Estado del proyecto

| Aspecto | Estado |
|---|---|
| Madurez | Alfa experimental, en piloto |
| Código fuente | Acceso a pedido durante el piloto |
| Estabilidad de APIs y modelo de datos | Puede cambiar sin aviso |
| Soporte | Solo dentro del piloto |

**Stack:** Java 21 y Spring Boot (microservicios con Spring Cloud Gateway), Angular, PostgreSQL y
Keycloak con ClaveÚnica.

## Aviso de responsabilidad

- GestorDoc es una **versión alfa experimental**. No ha pasado por un proceso completo de
  aseguramiento de calidad ni por auditorías de seguridad, y **puede tener errores** que afecten
  la disponibilidad, integridad o confidencialidad de la información.
- Las funcionalidades, APIs, el modelo de datos y la documentación **pueden cambiar o eliminarse**
  sin aviso previo y sin una ruta de migración garantizada.
- El software se entrega **"tal cual" (AS IS), sin garantía de ningún tipo**, incluidas las
  garantías de comerciabilidad o idoneidad para un propósito particular. Ni la Secretaría de
  Gobierno Digital ni los autores responden por daños derivados de su uso, según las secciones 15
  y 16 de la [licencia AGPL-3.0](LICENSE).
- Cada institución que lo use es responsable de evaluar si es adecuado para su caso, de cómo lo
  configura y opera, y de respaldar su información.

## Seguridad

Si encuentras una vulnerabilidad, **no abras un issue público ni un ticket en la mesa de ayuda**.
Escribe a [ciberseguridad@digital.gob.cl](mailto:ciberseguridad@digital.gob.cl?subject=GestorDoc%3A%20Reporte%20de%20vulnerabilidad)
siguiendo las instrucciones de [SECURITY.md](SECURITY.md).

## Licencia

Copyright (C) 2026 Secretaría de Gobierno Digital, Ministerio de Hacienda, Gobierno de Chile.

GestorDoc es software libre, distribuido bajo la
[GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0). Puedes usarlo, estudiarlo,
modificarlo y redistribuirlo bajo sus términos. Si modificas GestorDoc y lo ofreces a otras
personas a través de una red (por ejemplo, como servicio web), debes poner a su disposición el
código fuente de tu versión modificada (sección 13 de la licencia).

## Créditos

GestorDoc fue desarrollado por [Newtenberg](https://www.newtenberg.com) mediante licitación
pública de la Secretaría de Gobierno Digital.
