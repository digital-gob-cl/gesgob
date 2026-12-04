# GesGob: Gestor Documental del Estado

![Estado: alfa experimental](https://img.shields.io/badge/estado-alfa%20experimental-orange)
![Licencia: AGPL-3.0-or-later](https://img.shields.io/badge/licencia-AGPL--3.0--or--later-blue)

> [!WARNING]
> **Versión alfa experimental.** GesGob está en desarrollo activo.
> Puede contener errores, funcionalidades incompletas y cambios incompatibles entre versiones, sin
> aviso previo. Se entrega **"tal cual", sin garantías, en la medida en que la ley lo permita**
> (ver [Aviso de responsabilidad](#aviso-de-responsabilidad)).

GesGob es un Sistema de Gestión Documental Electrónica (SGDE) de código abierto para los
órganos de la Administración del Estado de Chile. Lo impulsa la Secretaría de Gobierno Digital.

## Participa en la alfa experimental

### 1. Probar la demo

La demo de GesGob está disponible en un enlace directo, sin solicitud previa:

**[gesgob.demo.digital.gob.cl/gestor-expedientes](https://gesgob.demo.digital.gob.cl/gestor-expedientes/)**

La demo usa el ambiente de pruebas (sandbox) de ClaveÚnica. Pulsa el botón **ClaveÚnica** e
ingresa con uno de estos usuarios de prueba. Todos usan la clave `testing`:

| RUN | Clave | Usuario de prueba | Qué puedes probar |
|---|---|---|---|
| `99.999.999-9` | `testing` | Ciudadano | Ventanilla Ciudadana: iniciar un trámite, seguirlo, aportar antecedentes y descargar la respuesta |
| `55.555.555-5` | `testing` | Juan Abogado (rol abogado) | Redactar y revisar documentos, dar visto bueno |
| `88.888.888-8` | `testing` | Carmen Directora (rol director) | Firmar documentos con FirmaGob |
| `44.444.444-4` | `testing` | Gestor Admin (administrador) | Configurar procedimientos, ciclos de vida y Flujo Libre |

Para recorrer un trámite completo, sigue la
**[Guía rápida de la demo](docs/guia-rapida-gesgob.pdf)** (PDF, 4 páginas).

Es un ambiente de demostración: no ingreses información real ni datos personales. Los usuarios
de prueba son compartidos, así que otras personas ven y pueden modificar lo que hagas. La firma
se hace contra el sandbox de FirmaGob y ningún documento se envía a ambientes en producción.

### 2. Acceder al código durante la alfa experimental

Durante la alfa experimental el código fuente se comparte **a pedido**. Este acceso controlado
es **transitorio**: aplica solo mientras dure la alfa experimental, para acompañar a las
instituciones que participan, y la intención es publicar el código abiertamente cuando termine.
No restringe la licencia: quien recibe el código lo recibe bajo la AGPL y puede ejercer todos los
derechos que esta otorga, incluido redistribuirlo.

Responderemos tu solicitud en un
plazo máximo de **3 días hábiles** desde que ingreses el ticket. Si la aprobamos, agregaremos tu
cuenta de GitHub con acceso de lectura al repositorio del código. GitHub te enviará una invitación
por correo: acéptala dentro de 7 días, porque después vence.

La solicitud está dirigida a **instituciones públicas** y se hace en la
[mesa de ayuda de Gobierno Digital](https://gobdigitalcl.freshdesk.com/support/tickets/new?tipo=requerimiento)
con tu correo institucional. Completa el formulario así:

| Campo | Qué ingresar |
|---|---|
| Correo de Solicitante | Tu correo institucional |
| Rut de Solicitante | Tu RUT |
| Tipo de Institución | El que corresponda a tu institución |
| Producto/Plataforma | **GesGob** |
| Motivo de la Solicitud | **Acceso al código** |
| Tipo de Ticket | **Solicitud o Requerimiento** |
| Asunto | Copia el recuadro **Asunto** de más abajo |
| Descripción | Copia el recuadro **Descripción** de más abajo y completa los datos (máximo 250 caracteres en total, así que sé breve) |

> [!NOTE]
> **Aviso de privacidad.** Los datos personales que ingreses (nombre, cargo, RUT, correo
> institucional y usuario de GitHub) los trata la Subsecretaría de Hacienda, a través de la
> Secretaría de Gobierno Digital, solo para evaluar y gestionar tu solicitud y para contactarte
> durante la alfa experimental. No se usan para otros fines ni se comunican a terceros, salvo
> obligación legal. Puedes ejercer los derechos que te reconoce la
> [Ley 19.628 sobre Protección de la Vida Privada](https://www.bcn.cl/leychile/navegar?idNorma=141599)
> por la misma mesa de ayuda.

[Abrir el formulario de solicitud](https://gobdigitalcl.freshdesk.com/support/tickets/new?tipo=requerimiento)

**Motivo de la Solicitud:** Acceso al código

**Asunto:**

```text
GesGob: Acceso al código
```

**Descripción:**

```text
Nombre y cargo:
Institución:
GitHub:
Uso previsto:
```

## Qué busca resolver

Hoy muchas instituciones públicas tramitan sus expedientes en papel o con sistemas aislados que
no conversan entre sí. La [Ley 21.180 de Transformación Digital del Estado](https://www.bcn.cl/leychile/navegar?idNorma=1138479)
exige que los procedimientos administrativos se lleven en expedientes electrónicos. La
[Guía Técnica de Documentos y Expedientes Electrónicos](https://wikiguias.digital.gob.cl/guias/guia-tecnica-documentosyexpedientes)
define cómo hacerlo.

GesGob busca darle al Estado una base común y reutilizable para cumplir esa guía, sin que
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
| Madurez | Alfa experimental |
| Demo | [Enlace directo](https://gesgob.demo.digital.gob.cl/gestor-expedientes/), sin solicitud previa |
| Código fuente | Acceso a pedido, transitorio mientras dure la alfa experimental |
| Estabilidad de APIs y modelo de datos | Puede cambiar sin aviso |
| Soporte | Solo dentro de la alfa experimental |

**Stack:** Java 21 y Spring Boot (microservicios con Spring Cloud Gateway), Angular, PostgreSQL y
Keycloak con ClaveÚnica.

## Retorno de mejoras

Si tu institución corrige errores o agrega funcionalidades a GesGob, te pedimos devolver esas
mejoras al proyecto, para que las aprovechen los demás órganos del Estado y no se multipliquen
versiones incompatibles. Durante la alfa experimental, avísanos por la
[mesa de ayuda de Gobierno Digital](https://gobdigitalcl.freshdesk.com/support/tickets/new?tipo=requerimiento)
con el asunto `GesGob: Retorno de mejoras` y coordinaremos cómo incorporarlas.

Las mejoras se incorporan bajo la misma licencia del proyecto (AGPL-3.0-or-later).

## Aviso de responsabilidad

- GesGob es una **versión alfa experimental**. No ha pasado por un proceso completo de
  aseguramiento de calidad ni por auditorías de seguridad, y **puede tener errores** que afecten
  la disponibilidad, integridad o confidencialidad de la información.
- Las funcionalidades, APIs, el modelo de datos y la documentación **pueden cambiar o eliminarse**
  sin aviso previo y sin una ruta de migración garantizada.
- El software se entrega **"tal cual" (AS IS)**. En la medida en que la ley aplicable lo permita,
  se entrega sin garantías, incluidas las de comerciabilidad o idoneidad para un propósito
  particular, y con las limitaciones de responsabilidad de las secciones 15 y 16 de la
  [licencia AGPL](LICENSE).
- Este aviso no excluye ni limita la responsabilidad que la ley chilena impone a los órganos de
  la Administración del Estado y que no puede renunciarse.
- Cada institución que lo use es responsable de evaluar si es adecuado para su caso, de cómo lo
  configura y opera, y de respaldar su información.

## Seguridad

Si encuentras una vulnerabilidad, **no abras un issue público ni un ticket en la mesa de ayuda**.
Escribe a [ciberseguridad@digital.gob.cl](mailto:ciberseguridad@digital.gob.cl?subject=GesGob%3A%20Reporte%20de%20vulnerabilidad)
siguiendo las instrucciones de [SECURITY.md](SECURITY.md).

## Licencia

Copyright (C) 2026 Subsecretaría de Hacienda (Secretaría y Administración General del Ministerio
de Hacienda), Gobierno de Chile.

GesGob es software libre, distribuido bajo la
[GNU Affero General Public License](LICENSE), versión 3 o, a tu elección, cualquier versión
posterior (`AGPL-3.0-or-later`). Puedes usarlo, estudiarlo, modificarlo y redistribuirlo bajo sus
términos. Si modificas GesGob y lo ofreces a otras
personas a través de una red (por ejemplo, como servicio web), debes poner a su disposición el
código fuente de tu versión modificada (sección 13 de la licencia).

## Créditos

GesGob fue desarrollado por [Newtenberg](https://www.newtenberg.com) para la Secretaría de
Gobierno Digital, contratado por la Subsecretaría de Hacienda mediante una Gran Compra de convenio
marco (Resolución Exenta N° 433 de 2026).
