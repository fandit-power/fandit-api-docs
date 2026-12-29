# Documentación técnica de la API de FANDIT (referencia única)

Este documento reúne en un solo archivo continuo toda la documentación técnica de la API REST v2 de FANDIT (y los endpoints legacy v1 de Single Sign-On), pensado para ser leído de un tirón por un LLM sin depender de navegación entre páginas. Cubre: autenticación, manejo de errores, paginación, y la referencia completa de los 51 endpoints agrupados por bloque funcional (Filtros, Autenticación, Usuarios, Subvenciones, Expedientes, Clientes, Contactos, SSO legacy). No cubre otras áreas del producto FANDIT (Buscador web, Asistente IA, Alertas, Automatizaciones, etc.) más allá de lo que se expone vía esta API.

## URLs base

- Dominio genérico: `https://api.fandit.es`
- Marca blanca: `https://{plataforma}.api.fandit.es`, sustituyendo `{plataforma}` por el subdominio de tu marca (por ejemplo, `https://tu-marca.api.fandit.es/api/v2/`). Usa este dominio si tu cuenta está configurada como marca blanca; la URL debe contener el nombre de tu marca para que la API devuelva la información propia de esa marca en vez de la genérica.

Todos los endpoints de la versión 2 cuelgan de `/api/v2/`. Los endpoints legacy de Single Sign-On (sección "Autenticación (legacy / SSO)" más abajo) cuelgan de `/api/v1/users/partners-brand/` y solo están disponibles para marcas configuradas con SSO habilitado.

## Autenticación

La API usa dos tokens distintos según el bloque de endpoints, enviados en la cabecera `Authorization` con un prefijo distinto cada uno:

```
Authorization: Token TU_API_KEY          (token de usuario)
Authorization: ExpertToken TU_API_KEY    (token de experto)
```

- **Token de usuario** (prefijo `Token`): necesario para el bloque Buscador/Subvenciones completo (filtros generales, búsqueda y detalle de convocatorias, concesiones, normativa, evaluación, documentación requerida, convocatorias relacionadas y chatbot) y para `GET /api/v2/users/current/`. Se obtiene mediante `POST /api/v2/users/login/` (email + contraseña).
- **Token de experto** (prefijo `ExpertToken`): necesario para el resto de endpoints de gestión — usuarios (alta/baja/edición), clientes, contactos y expedientes — y para `GET /api/v2/experts/current/`. Se obtiene mediante `POST /api/v2/experts/login` (email + contraseña).

Los propios endpoints de login (`/users/login/`, `/experts/login`) y los endpoints legacy de SSO en `/api/v1/users/partners-brand/` **no** llevan cabecera `Authorization`: en el caso de login porque es lo que se está solicitando, y en el caso de SSO porque el token (o un OTP) viaja como parámetro dentro del body de la propia petición, no como cabecera.

Dentro del bloque Subvenciones, la mayoría de endpoints además requieren **créditos disponibles** en la cuenta del usuario. Un `403` en esos endpoints puede significar dos cosas distintas y conviene distinguirlas de cara al usuario final: token ausente/incorrecto, o token válido pero sin créditos suficientes. Los únicos endpoints del bloque Subvenciones que **no** consumen créditos son los catálogos de filtros: `GET /api/v2/data-filters/` y `GET /api/v2/search-filters/`.

## Códigos de respuesta estándar

Salvo que se indique lo contrario en la ficha de un endpoint concreto, estos son los códigos que se pueden recibir en cualquier endpoint de la API:

- **200** — Todo correcto.
- **400** — Petición inválida: parámetros faltantes, con formato incorrecto, o que no pasan las validaciones del endpoint (ver notas específicas de cada endpoint; por ejemplo, rangos de fecha o de importe invertidos o fechas sin formato `aaaa-mm-dd` en el listado de subvenciones, o un NIF con dígito de control incorrecto en mínimis).
- **401** — La API key falta o no es válida. Revisa la cabecera `Authorization` y que lleve el prefijo `Token`.
- **403** — Dependiendo del endpoint: el token es del tipo que no corresponde (se necesita token de experto y se envió uno de usuario, o viceversa), o el token es válido pero la cuenta no tiene créditos suficientes para ese endpoint concreto.
- **404** — El recurso no existe. Ojo: en los endpoints de detalle de subvención (`fund-details`), un 404 no siempre significa que el id/slug esté mal escrito — esos endpoints solo cubren convocatorias **activas**; una convocatoria histórica/ya resuelta da 404 ahí aunque el identificador sea perfectamente válido (para esas, usar los endpoints de concesiones).
- **409** — Solo en contactos: ya existe un contacto con ese correo, o el cambio de contacto principal necesita confirmación (`requires_confirmation`; se repite con `confirm: true`).
- **502** — Solo en `POST /api/v2/funds/chatbot/` (el servicio externo de chatbot no devolvió una respuesta JSON válida) y en `POST /api/v2/fund-minimis-by-nif/` (no se ha podido consultar BDNS; `code: "bdns_unavailable"`). Es un fallo temporal de un servicio externo: se puede reintentar más tarde.


## Paginación

Todos los listados paginados de la API (incluidos los del bloque Subvenciones que usan `requestData`: `GET /funds/`, `GET /funds/concessions/beneficiaries*`) usan el mismo esquema: el parámetro `page` va como query param independiente en la URL (empieza en `1`), **no** dentro del JSON de `requestData`. La respuesta trae `count`, `next`, `previous` y `results`.

El tamaño de página se ajusta con `page_size`, que también va como query param independiente (fuera de `requestData`, igual que `page`): en `GET /funds/` son 20 resultados por defecto y como máximo 200; en `GET /funds/concessions/beneficiaries*`, 500 filas por defecto y como máximo 1000; en `GET /contacts/`, 25 por defecto y como máximo 100.

`GET /funds/fund-related/{id}/` no está paginado: devuelve un array plano con todos los resultados.

Algunas convocatorias tienen más de 1.000 concesiones asociadas (por ejemplo, una edición de "Adelante Inversión" con 1.266). Si la pregunta que se está respondiendo requiere el total de resultados (importes agregados, conteos, "todas las empresas que..."), no basta con la primera página: hay que seguir pidiendo páginas siguientes usando `count` para saber cuántas faltan, hasta agotar los resultados.

## Otras particularidades a tener en cuenta

**Formato de fechas.** Los campos de fecha del bloque Subvenciones (`start_date`, `end_date`, `final_period_start_date`, `final_period_end_date`, `update_date_start`, `update_date_end`) deben enviarse en formato exacto `YYYY-MM-DD`. Con cualquier otro formato, `GET /funds/` devuelve `400` con `{"errors": "Formato de fecha inválido en *start_date*, usa aaaa-mm-dd"}` (con el nombre del campo que falla).


**`start_date` sin `end_date` filtra un único día.** En `GET /funds/`, `start_date` + `end_date` devuelve las convocatorias del rango; **solo `start_date`** devuelve las de **ese mismo día**, no «desde esa fecha»; y `end_date` sin `start_date` se ignora. Para «desde X hasta hoy», envía también `end_date` con la fecha de hoy, por ejemplo `{"communities": [10], "start_date": "2025-01-01", "end_date": "2026-10-05", "with_concessions": true}`.


**`bdns` debe ser un número entero.** El filtro `bdns` (código BDNS) del listado de subvenciones espera un valor numérico entero.


**Búsqueda semántica combinada con otros filtros.** `search_by_vectorized_text` se puede combinar con otros filtros (por ejemplo `is_open`) en la misma llamada; los filtros actúan de forma acumulativa. Con un texto muy largo o específico junto con filtros restrictivos, el resultado puede acotarse mucho e incluso llegar a 0 si ninguna convocatoria cumple todos los criterios a la vez — es el comportamiento esperado, no un error.


**`GET /funds/concessions/` ya no existe.** Para listar solo convocatorias con concesiones publicadas, usa `GET /funds/` con `with_concessions: true` en `requestData`. Se combina con el resto de filtros de `/funds/` y con `with_related_funds` (solo convocatorias con convocatorias relacionadas).


**`beneficiaries-by-cif` y `beneficiaries` devuelven listados distintos.** `GET /funds/concessions/beneficiaries-by-cif/` (filtra por `nif`) devuelve el listado de subvenciones/concesiones recibidas por una empresa concreta: una fila por cada convocatoria que esa empresa ha recibido. `GET /funds/concessions/beneficiaries/` (filtra por `fund_id`/`fund_slug`) devuelve el listado de beneficiarios de una convocatoria concreta: una fila por cada empresa que la ha recibido. No son intercambiables: cada uno solo acepta su propio filtro, que es obligatorio (sin él devuelve 400), e ignora el del otro. Las filas de `beneficiaries-by-cif` traen fund_id, fund_title, beneficiary_name, concession_date y awarded_amount: ya no traen fund_slug (para identificar o enlazar la convocatoria usa fund_id; su URL pública es el campo `url` de `fund-details/{fund_id}/`) ni beneficiary_cif (es siempre el nif enviado en la petición). Las de `beneficiaries` traen fund_id, beneficiary_cif, beneficiary_name, concession_date y awarded_amount, pero no fund_slug ni fund_title, porque son los mismos en todas las filas: si los necesitas, pídelos una vez a `fund-details` con el id de la convocatoria. Ambos ordenan por `concession_date` descendente y, a igualdad, por `id` descendente; el orden es estable entre páginas (no repite ni omite filas) y las concesiones sin fecha aparecen primero.


**Usa la `url` que devuelve la API para enlazar una convocatoria.** `GET /funds/`, `GET /fund-details/{identifier}/` y `GET /funds/fund-related/{id}/` devuelven en cada convocatoria el campo `url`, su URL pública en el dominio de la marca con la que se autentica la llamada. Úsalo tal cual en lugar de construir la URL a mano.


**Las URLs de los PDF caducan.** Los enlaces a PDF que devuelven `fund-normative`, `fund-evaluation` y `fund-required-documents` (el campo `url` cuando se envía `pdf_id`, y `pdf_files[].source` en la normativa) son una URL firmada de S3 que caduca (1 hora por defecto): descarga el PDF en el momento o vuelve a pedir la URL, no la guardes para más tarde.


## Referencia de endpoints

### Filtros

#### Filtros generales — `GET /api/v2/data-filters/`

**Autenticación:** Token de usuario


Devuelve el catálogo completo de valores de referencia usados por el resto de endpoints: tipos de solicitante, actividades/sectores, comunidades autónomas y provincias (con provinces anidadas), líneas de crédito, orígenes de fondos, tipos de ayuda, CNAEs, grupos de acción, etc. Cada elemento trae su id, que es el que hay que usar como filtro en los demás endpoints. Los ids devueltos aquí bajo applicants, activities y actions son compatibles con los campos applicants_v2/activities_v2/actions_v2 usados en /funds/ (mismo espacio de ids, a pesar de la diferencia de nombre). Las actividades (activities) ya no incluyen su lista de CNAE. El catálogo de CNAE sigue disponible en la lista de primer nivel cnaes, pero está previsto eliminarla en una próxima versión. Para un catálogo más ligero, con todos los elementos como {id, name}, los grupos de acciones (action_groups), los estados (status_code) y el nombre del parámetro de /funds/ de cada categoría, usa `GET /api/v2/search-filters/`. No consume créditos, solo requiere token de usuario.


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/data-filters/' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "action_items": [
    {
      "name": "Digitalización",
      "action_groups": [
        {
          "name": "Transformación digital",
          "action_items": [
            {
              "id": 1,
              "name": "Implantación de ERP"
            },
            {
              "id": 2,
              "name": "Comercio electrónico"
            }
          ]
        }
      ]
    }
  ],
  "activities": [
    {
      "id": 4,
      "name": "Industria manufacturera"
    },
    {
      "id": 6,
      "name": "Energías renovables"
    }
  ],
  "applicants": [
    {
      "id": 1,
      "name": "Autónomo"
    },
    {
      "id": 2,
      "name": "Pyme"
    }
  ],
  "cnaes": [
    {
      "code": "4321",
      "code2009": "4321",
      "id": 4321,
      "title": "Instalaciones eléctricas"
    }
  ],
  "communities": [
    {
      "action": "update",
      "code": "MD",
      "country": 1,
      "id": 13,
      "name": "Comunidad de Madrid",
      "provinces": [
        {
          "id": 28,
          "name": "Madrid"
        }
      ]
    }
  ],
  "credits": [
    {
      "description": "Línea ICO Empresas y Emprendedores",
      "id": 1,
      "name": "ICO Empresas"
    }
  ],
  "groups": [
    {
      "id": 1,
      "name": "Administradores"
    },
    {
      "id": 2,
      "name": "Gestores"
    }
  ],
  "origins": [
    {
      "action": "update",
      "id": 1,
      "name": "Fondos Next Generation EU"
    }
  ],
  "provinces": [
    {
      "id": 28,
      "name": "Madrid"
    },
    {
      "id": 46,
      "name": "Valencia"
    }
  ],
  "regions_types": [
    {
      "code": 1,
      "id": 1,
      "name": "Objetivo Transición Justa"
    }
  ],
  "types_fund": [
    {
      "id": 1,
      "name": "Subvención"
    },
    {
      "id": 2,
      "name": "Préstamo"
    }
  ],
  "user_profile": [
    {
      "id": 1,
      "name": "Básico"
    },
    {
      "id": 2,
      "name": "Pro"
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**




---


#### Catálogo de filtros de búsqueda — `GET /api/v2/search-filters/`

**Autenticación:** Token de usuario


Devuelve, agrupado por categoría, el catálogo de valores con los que se filtra `GET /funds/`. Cada categoría trae `param_name` (la clave que hay que enviar en `requestData` de `/funds/`; `null` si la categoría no es un filtro), una `description` y sus `items`, todos ligeros: `{id, name}`, y en `actions_v2` además `group_id` y `group_name`. `GET /api/v2/data-filters/` sigue disponible sin cambios. No consume créditos, solo requiere token de usuario.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `categories` | query | string | No | Categorías a devolver, separadas por comas (p. ej. `provinces,actions_v2`). Sin este parámetro devuelve todas. Una categoría desconocida devuelve 400 con `code: "invalid_category"`. |
| `platform` | query | string | No | Slug de la plataforma (marca blanca) cuyas restricciones se aplican al catálogo. |


**Categorías disponibles:**


| Categoría | `param_name` (clave en `requestData` de `/funds/`) | Campos de cada elemento |
|---|---|---|
| `provinces` | `provinces` | `id`, `name` |
| `communities` | `communities` | `id`, `name` |
| `applicants_v2` | `applicants_v2` | `id`, `name` |
| `actions_v2` | `actions_v2` | `id`, `name`, `group_id`, `group_name` |
| `action_groups` | `null` (no es un filtro) | `id`, `name` |
| `activities_v2` | `activities_v2` | `id`, `name` |
| `types` | `types` | `id`, `name` |
| `region_types` | `region_types` | `id`, `name` |
| `origins` | `origins` | `id`, `name` |
| `status_code` | `status_code` | `id`, `name` (`0` Pendiente, `1` Abierta, `2` Cerrada) |

**Diferencias con `GET /data-filters/`:**

- No incluye CNAE (`cnaes`), planes de usuario (`groups`), `credits` ni `user_profile`.
- Incluye los grupos temáticos de acciones (`action_groups`) y los estados de la convocatoria (`status_code`).
- Nombres unificados: `types_fund` pasa a `types` y `regions_types` a `region_types`.
- Todos los elementos son ligeros: `{id, name}`.

**Cómo usarlo para filtrar en `GET /funds/`:** envía los ids en `requestData` bajo la clave que indica `param_name`. `action_groups` no es un filtro: para filtrar por un grupo temático, envía en `actions_v2` los ids de las acciones de `actions_v2` que tienen ese `group_id`.


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/search-filters/' \
  --get \
  --data-urlencode 'categories=provinces,actions_v2,action_groups,status_code' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "categories": {
    "provinces": {
      "param_name": "provinces",
      "description": "Provincia donde aplica la convocatoria",
      "items": [
        {
          "id": 1,
          "name": "Álava"
        }
      ]
    },
    "actions_v2": {
      "param_name": "actions_v2",
      "description": "Acción a llevar a cabo por el solicitante",
      "items": [
        {
          "id": 69,
          "name": "Implantación de ERP",
          "group_id": 3,
          "group_name": "Transformación digital"
        }
      ]
    },
    "action_groups": {
      "param_name": null,
      "description": "Grupo temático de acciones",
      "items": [
        {
          "id": 3,
          "name": "Transformación digital"
        }
      ]
    },
    "status_code": {
      "param_name": "status_code",
      "description": "Estado de la convocatoria",
      "items": [
        {
          "id": 0,
          "name": "Pendiente"
        },
        {
          "id": 1,
          "name": "Abierta"
        },
        {
          "id": 2,
          "name": "Cerrada"
        }
      ]
    }
  }
}
```


**Notas de errores específicas de este endpoint:**


- `400`: Alguna categoría de `categories` no existe. Cuerpo: `{"error": "Categorías no válidas: cnaes", "code": "invalid_category", "valid_categories": ["provinces", "communities", "applicants_v2", "actions_v2", "action_groups", "activities_v2", "types", "region_types", "origins", "status_code"]}`.



---


### Autenticación

#### Current de experto — `GET /api/v2/experts/current/`

**Autenticación:** Token de experto


Petición para obtener toda la información del expert logueado.


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/experts/current/' \
  --header 'Authorization: ExpertToken TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "id": 542,
  "first_name": "Carlos",
  "last_name": "Ruiz",
  "email": "carlos.ruiz@example.com",
  "phone": "+34600000005",
  "communities_list": [
    1,
    13
  ],
  "provinces_list": [
    28,
    41
  ],
  "fund_types_list": [
    1,
    4
  ],
  "region_types_list": [
    1
  ],
  "expert_types_list": [
    2
  ],
  "solution_types_list": [
    1
  ],
  "groups": [
    "Expert"
  ],
  "marketplace_name": "Consultora Ayudas y Subvenciones",
  "title": "Consultor senior en subvenciones públicas",
  "experience": "Más de 10 años gestionando ayudas y subvenciones para pymes.",
  "services": "Diagnóstico de ayudas, tramitación y justificación de subvenciones.",
  "areas": "Digitalización, Internacionalización, I+D+i",
  "extra_info": "Colegiado en el Colegio de Economistas de Madrid.",
  "marketplace_membership": {
    "id": 2,
    "name": "Premium",
    "funds_limit": 50,
    "leads_limit": 20,
    "leads_etg": true,
    "priority": 1
  },
  "marketplace_partners_info": [
    {
      "name": "FANDIT",
      "schema": "api",
      "url": "https://fandit.es/marketplace/detalles-proveedor/542"
    }
  ],
  "actions_v2_list": [
    12
  ],
  "activities_v2_list": [
    15
  ],
  "applicant_types_v2_list": [
    2
  ]
}
```


**Notas de errores específicas de este endpoint:**




---


#### Login de experto — `POST /api/v2/experts/login`

**Autenticación:** Ninguna (login/registro; el token se obtiene o viaja en el body)


Petición para obtener el token de experto.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `email` | string | Sí | Correo electrónico con el que registrar el usuario. |
| `password` | string | Sí | Contraseña. |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/experts/login' \
  --data '{"email":"tu@example.com","password":"TU_CONTRASEÑA"}' \
  --header 'Content-Type: application/json'
```


**Ejemplo de respuesta:**


```json
{
  "token": "EXPERT_TOKEN_DE_EJEMPLO",
  "expert": {
    "id": 542,
    "first_name": "Carlos",
    "last_name": "Ruiz",
    "email": "carlos.ruiz@example.com",
    "phone": "+34600000005",
    "communities_list": [
      1,
      13
    ],
    "provinces_list": [
      28,
      41
    ],
    "fund_types_list": [
      1,
      4
    ],
    "region_types_list": [
      1
    ],
    "expert_types_list": [
      2
    ],
    "solution_types_list": [
      1
    ],
    "groups": [
      "Expert"
    ],
    "marketplace_name": "Consultora Ayudas y Subvenciones",
    "title": "Consultor senior en subvenciones públicas",
    "experience": "Más de 10 años gestionando ayudas y subvenciones para pymes.",
    "services": "Diagnóstico de ayudas, tramitación y justificación de subvenciones.",
    "areas": "Digitalización, Internacionalización, I+D+i",
    "extra_info": "Colegiado en el Colegio de Economistas de Madrid.",
    "marketplace_membership": {
      "id": 2,
      "name": "Premium",
      "funds_limit": 50,
      "leads_limit": 20,
      "leads_etg": true,
      "priority": 1
    },
    "marketplace_partners_info": [
      {
        "name": "FANDIT",
        "schema": "api",
        "url": "https://fandit.es/marketplace/detalles-proveedor/542"
      }
    ],
    "actions_v2_list": [
      12
    ],
    "activities_v2_list": [
      15
    ],
    "applicant_types_v2_list": [
      2
    ]
  }
}
```


**Notas de errores específicas de este endpoint:**




---


#### Current de usuario — `GET /api/v2/users/current/`

**Autenticación:** Token de usuario


Petición para obtener toda la información del usuario logueado.


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/users/current/' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "id": 10482,
  "email": "laura.gomez@example.com",
  "username": "laura.gomez",
  "first_name": "Laura",
  "last_name": "Gómez",
  "platform": 3,
  "is_active": true,
  "communities_list": [
    1,
    8
  ],
  "provinces_list": [
    28,
    41
  ],
  "applicants_v2_list": [
    2,
    5
  ],
  "region_types_list": [
    1
  ],
  "actions_v2_list": [
    3,
    7,
    12
  ],
  "activities_v2_list": [
    15,
    22
  ],
  "general_notifications": true,
  "distributor": "FANDIT",
  "business_name": "Innovatech Soluciones S.L.",
  "phone": "+34600000000",
  "fund_types_list": [
    1,
    4
  ],
  "origins_list": [
    2
  ]
}
```


**Notas de errores específicas de este endpoint:**




---


#### Login de usuario — `POST /api/v2/users/login/`

**Autenticación:** Ninguna (login/registro; el token se obtiene o viaja en el body)


Petición para obtener los token de usuario y experto si es el caso.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `email` | string | Sí | Correo electrónico con el que registrar el usuario. |
| `password` | string | Sí | Contraseña. |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/users/login/' \
  --data '{"email":"tu@example.com","password":"TU_CONTRASEÑA"}' \
  --header 'Content-Type: application/json'
```


**Ejemplo de respuesta:**


```json
{
  "token": "TOKEN_DE_EJEMPLO",
  "ExpertToken": "EXPERT_TOKEN_DE_EJEMPLO",
  "user": {
    "id": 10482,
    "email": "laura.gomez@example.com",
    "username": "laura.gomez",
    "first_name": "Laura",
    "last_name": "Gómez",
    "platform": 3,
    "is_active": true,
    "communities_list": [
      1,
      8
    ],
    "provinces_list": [
      28,
      41
    ],
    "applicants_v2_list": [
      2,
      5
    ],
    "region_types_list": [
      1
    ],
    "actions_v2_list": [
      3,
      7,
      12
    ],
    "activities_v2_list": [
      15,
      22
    ],
    "general_notifications": true,
    "distributor": "FANDIT",
    "business_name": "Innovatech Soluciones S.L.",
    "phone": "+34600000000",
    "fund_types_list": [
      1,
      4
    ],
    "origins_list": [
      2
    ]
  }
}
```


**Notas de errores específicas de este endpoint:**




---


### Autenticación (legacy / SSO)

#### Validar correo — `GET /api/v1/users/partners-brand/check-user/{email}`

**Autenticación:** Ninguna (login/registro; el token se obtiene o viaja en el body)


Petición para validar si un correo ya existe en la plataforma.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `email` | path | string | Sí | Correo electrónico a validar. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v1/users/partners-brand/check-user/laura.gomez@example.com'
```


**Ejemplo de respuesta:**


```json
{
  "username": "laura.gomez"
}
```


**Notas de errores específicas de este endpoint:**




---


#### Eliminar de usuario — `DELETE /api/v1/users/partners-brand/delete-user/`

**Autenticación:** Ninguna (login/registro; el token se obtiene o viaja en el body)


Petición para eliminar un usuario registrado.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `token` | query | string | Sí | OTP del usuario. |


**Ejemplo de petición:**


```bash
curl --request DELETE \
  --url 'https://api.fandit.es/api/v1/users/partners-brand/delete-user/' \
  --data '{"token":"927154"}' \
  --header 'Content-Type: application/json'
```


**Ejemplo de respuesta:**


```json
"Usuario eliminado correctamente."
```


**Notas de errores específicas de este endpoint:**




---


#### Login de usuario — `POST /api/v1/users/partners-brand/login/`

**Autenticación:** Ninguna (login/registro; el token se obtiene o viaja en el body)


Petición para iniciar sesión de un usuario con su correo y contraseña.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `email` | string | Sí | Correo electrónico con el que registrar el usuario. |
| `password` | string | Sí | Contraseña. |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v1/users/partners-brand/login/' \
  --data '{"email":"laura.gomez@example.com","password":"TU_CONTRASEÑA"}' \
  --header 'Content-Type: application/json'
```


**Ejemplo de respuesta:**


```json
{
  "otp": "482913",
  "uuid": "3f2504e0-4f89-11d3-9a0c-0305e82c3301"
}
```


**Notas de errores específicas de este endpoint:**




---


#### Cambio de contraseña — `PUT /api/v1/users/partners-brand/password-change/`

**Autenticación:** Ninguna (login/registro; el token se obtiene o viaja en el body)


Petición para cambiar la contraseña de un usuario ya registrado.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `token` | string | Sí | Token de usuario. |
| `password` | string | Sí | Contraseña. |
| `password_confirm` | string | Sí | Confirmación de contraseña. |


**Ejemplo de petición:**


```bash
curl --request PUT \
  --url 'https://api.fandit.es/api/v1/users/partners-brand/password-change/' \
  --data '{"token":"TU_TOKEN","password":"TU_NUEVA_CONTRASEÑA","password_confirm":"TU_NUEVA_CONTRASEÑA"}' \
  --header 'Content-Type: application/json'
```


**Ejemplo de respuesta:**


```json
"Contraseña actualizada correctamente."
```


**Notas de errores específicas de este endpoint:**




---


#### Registro de usuarios — `POST /api/v1/users/partners-brand/registration/`

**Autenticación:** Ninguna (login/registro; el token se obtiene o viaja en el body)


Petición para registrar un nuevo usuario en la plataforma.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `first_name` | string | Sí | Nombre del usuario. |
| `last_name` | string | No | Apellido del usuario. |
| `email` | string | Sí | Correo electrónico con el que registrar el usuario. |
| `password1` | string | Sí | Contraseña. |
| `password2` | string | Sí | Confirmación de contraseña. |
| `platform` | string | No | Plataforma hija, en caso de tener. |
| `general_notifications` | boolean | No | Recibir notificaciones generales. |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v1/users/partners-brand/registration/' \
  --data '{"first_name":"Laura","last_name":"Gómez","email":"laura.gomez@example.com","password1":"TU_CONTRASEÑA","password2":"TU_CONTRASEÑA","platform":"","general_notifications":false}' \
  --header 'Content-Type: application/json'
```


**Ejemplo de respuesta:**


```json
{
  "otp": "927154",
  "uuid": "7c9e6679-7425-40de-944b-e07fc1f90ae7"
}
```


**Notas de errores específicas de este endpoint:**




---


### Usuarios

#### Listado de usuarios — `GET /api/v2/users/`

**Autenticación:** Token de experto


Petición paginada para obtener todos los usuarios registrados.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `page` | query | number | Sí | Página del listado a visualizar. |
| `page_size` | query | number | Sí | Tamaño de la paginación. |
| `platform` | query | string | No | Marca gris seleccionada. |
| `requestData` | query | object | No | Filtros adicionales de búsqueda, serializados como JSON en un único query param. |

Campos de `requestData`:

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `order` | string | No | Nombre de atributo por el que ordenar los resultados. |
| `general_text` | string | No | Texto a buscar en todas las columnas. |
| `user` | string | No | Correo electrónico o nombre del usuario a filtrar. |
| `profile` | string | No | Perfil de los usuarios a filtrar (Básico, Pro, Equipo). |
| `start_date` | string | No | Fecha de creación (inicio de rango). |
| `end_date` | string | No | Fecha de creación (fin de rango). |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/users/' \
  --get \
  --data-urlencode 'page=1' \
  --data-urlencode 'page_size=20' \
  --data-urlencode 'requestData={"order":"-date_joined"}' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "count": 2,
  "next": null,
  "previous": null,
  "results": {
    "users": [
      {
        "id": 10482,
        "email": "usuario@example.com",
        "username": "usuario_empresa",
        "first_name": "Laura",
        "last_name": "Gómez",
        "platform": "fandit",
        "is_active": true,
        "communities_list": [
          1,
          8
        ],
        "provinces_list": [
          28,
          8
        ],
        "applicants_v2_list": [
          1,
          2
        ],
        "region_types_list": [
          1
        ],
        "actions_v2_list": [
          1,
          2,
          3
        ],
        "activities_v2_list": [
          4
        ],
        "general_notifications": true,
        "distributor": "FANDIT",
        "business_name": "Empresa Ejemplo SL",
        "phone": "600000000",
        "fund_types_list": [
          1,
          2
        ],
        "origins_list": [
          1
        ],
        "groups_data": [
          {
            "id": 1,
            "name": "Administradores"
          },
          {
            "id": 2,
            "name": "Gestores"
          }
        ]
      },
      {
        "id": 10501,
        "email": "contacto@example.com",
        "username": "innovatech_sl",
        "first_name": "Carlos",
        "last_name": "Fernández",
        "platform": "fandit",
        "is_active": true,
        "communities_list": [
          10
        ],
        "provinces_list": [
          46
        ],
        "applicants_v2_list": [
          1
        ],
        "region_types_list": [
          2
        ],
        "actions_v2_list": [
          2
        ],
        "activities_v2_list": [
          6
        ],
        "general_notifications": false,
        "distributor": "FANDIT",
        "business_name": "Innovatech Soluciones SL",
        "phone": "600000004",
        "fund_types_list": [
          3
        ],
        "origins_list": [
          2
        ],
        "groups_data": [
          {
            "id": 2,
            "name": "Gestores"
          }
        ]
      }
    ]
  }
}
```


**Notas de errores específicas de este endpoint:**




---


#### Crear usuario — `POST /api/v2/users/`

**Autenticación:** Token de experto


Petición para crear un nuevo usuario.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `email` | string | Sí | Correo electrónico con el que registrar el usuario. |
| `password` | string | Sí | Contraseña. |
| `username` | string | Sí | Username del usuario. |
| `first_name` | string | Sí | Nombre del usuario. |
| `last_name` | string | No | Apellido del usuario. |
| `business_name` | string | No | Nombre o razón social. |
| `phone` | string | No | Número telefónico del usuario. |
| `distributor` | string | No | Nombre del distribuidor. |
| `general_notifications` | boolean | No | Recibir notificaciones generales. |
| `communities` | array[integer] | No | Comunidades de interes del usuario. |
| `provinces` | array[integer] | No | Provincias de interes del usuario. |
| `applicants_v2` | array[integer] | No | Tipo de solicitante del usuario. |
| `region_types` | array[integer] | No | Regiones de interes del usuario. |
| `actions_v2` | array[integer] | No | Acción a llevar a cabo por el usuario. |
| `activities_v2` | array[integer] | No | Sector económico del usuario. |
| `fund_types` | array[integer] | No | Tipo de ayuda. |
| `origins` | array[integer] | No | Origen de los fondos. |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/users/' \
  --data '{"email":"nuevo.usuario@example.com","password":"TU_CONTRASEÑA","username":"nuevo_usuario","first_name":"Marta","last_name":"Ruiz","business_name":"Consultora Ejemplo SL","phone":"600000003","distributor":"FANDIT","general_notifications":true,"communities":[1],"provinces":[28],"applicants_v2":[1],"region_types":[1],"actions_v2":[1],"activities_v2":[3],"fund_types":[1],"origins":[1]}' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "id": 10530,
  "email": "nuevo.usuario@example.com",
  "username": "nuevo_usuario",
  "first_name": "Marta",
  "last_name": "Ruiz",
  "platform": "fandit",
  "is_active": true,
  "general_notifications": true,
  "distributor": "FANDIT",
  "business_name": "Consultora Ejemplo SL",
  "phone": "600000003",
  "communities_list": [
    1
  ],
  "provinces_list": [
    28
  ],
  "applicants_v2_list": [
    1
  ],
  "region_types_list": [
    1
  ],
  "actions_v2_list": [
    1
  ],
  "activities_v2_list": [
    3
  ],
  "fund_types_list": [
    1
  ],
  "origins_list": [
    1
  ],
  "groups_data": [
    {
      "id": 2,
      "name": "Gestores"
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**




---


#### Eliminar usuario — `DELETE /api/v2/users/{id}/`

**Autenticación:** Token de experto


Petición para eliminar un usuario específico.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | path | string | Sí | Identificador del usuario a buscar. |


**Ejemplo de petición:**


```bash
curl --request DELETE \
  --url 'https://api.fandit.es/api/v2/users/10482/' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
"User deleted successfully"
```


**Notas de errores específicas de este endpoint:**




---


#### Detalles del usuario — `GET /api/v2/users/{id}/`

**Autenticación:** Token de experto


Petición para obtener toda la información de un usuario usuario específico.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | path | number | Sí | Identificador del usuario a buscar. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/users/10482/' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "id": 10482,
  "email": "usuario@example.com",
  "username": "usuario_empresa",
  "first_name": "Laura",
  "last_name": "Gómez",
  "platform": "fandit",
  "is_active": true,
  "general_notifications": true,
  "distributor": "FANDIT",
  "business_name": "Empresa Ejemplo SL",
  "phone": "600000000",
  "communities_list": [
    1,
    8
  ],
  "provinces_list": [
    28,
    8
  ],
  "applicants_v2_list": [
    1,
    2
  ],
  "region_types_list": [
    1
  ],
  "actions_v2_list": [
    1,
    2,
    3
  ],
  "activities_v2_list": [
    4
  ],
  "fund_types_list": [
    1,
    2
  ],
  "origins_list": [
    1
  ],
  "groups_data": [
    {
      "id": 1,
      "name": "Administradores"
    },
    {
      "id": 2,
      "name": "Gestores"
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**




---


#### Actualizar usuario — `PATCH /api/v2/users/{id}/`

**Autenticación:** Token de experto


Petición para actualizar los datos de un usuario específico. `PUT` también está soportado en esta misma URL y se comporta de forma idéntica a `PATCH` (actualización parcial en ambos casos); se documenta solo `PATCH` porque es el método recomendado.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | path | string | Sí | Identificador del usuario a buscar. |


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `password` | string | No | Contraseña. |
| `username` | string | No | Username del usuario. |
| `first_name` | string | No | Nombre del usuario. |
| `last_name` | string | No | Apellido del usuario. |
| `business_name` | string | No | Nombre o razón social. |
| `phone` | string | No | Número telefónico del usuario. |
| `distributor` | string | No | Nombre del distribuidor. |
| `general_notifications` | boolean | No | Recibir notificaciones generales. |
| `communities` | array[integer] | No | Comunidades de interes del usuario. |
| `provinces` | array[integer] | No | Provincias de interes del usuario. |
| `applicants_v2` | array[integer] | No | Tipo de solicitante del usuario. |
| `region_types` | array[integer] | No | Regiones de interes del usuario. |
| `actions_v2` | array[integer] | No | Acción a llevar a cabo por el usuario. |
| `activities_v2` | array[integer] | No | Sector económico del usuario. |
| `fund_types` | array[integer] | No | Tipo de ayuda. |
| `origins` | array[integer] | No | Origen de los fondos. |


**Ejemplo de petición:**


```bash
curl --request PATCH \
  --url 'https://api.fandit.es/api/v2/users/10482/' \
  --data '{"phone":"600000000","business_name":"Empresa Ejemplo SL","general_notifications":true}' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "id": 10482,
  "email": "usuario@example.com",
  "username": "usuario_empresa",
  "first_name": "Laura",
  "last_name": "Gómez",
  "platform": "fandit",
  "is_active": true,
  "general_notifications": true,
  "distributor": "FANDIT",
  "business_name": "Empresa Ejemplo SL",
  "phone": "600000000",
  "communities_list": [
    1,
    8
  ],
  "provinces_list": [
    28,
    8
  ],
  "applicants_v2_list": [
    1,
    2
  ],
  "region_types_list": [
    1
  ],
  "actions_v2_list": [
    1,
    2,
    3
  ],
  "activities_v2_list": [
    4
  ],
  "fund_types_list": [
    1,
    2
  ],
  "origins_list": [
    1
  ],
  "groups_data": [
    {
      "id": 1,
      "name": "Administradores"
    },
    {
      "id": 2,
      "name": "Gestores"
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**




---


### Subvenciones

#### Detalles de una subvención — `GET /api/v2/fund-details/{identifier}/`

**Autenticación:** Token de usuario


Detalle completo de una convocatoria activa. Acepta como identificador el id numérico o el slug de la convocatoria (el slug se normaliza a minúsculas). Este endpoint solo cubre convocatorias activas: una convocatoria histórica o ya resuelta devuelve 404 aunque el identificador sea válido; para consultar sus beneficiarios, usa /funds/concessions/beneficiaries/. La respuesta incluye el número e importe total de concesiones (concessions, concessions_amount), si tiene convocatorias relacionadas (related_funds), el origen de los datos (source) y la URL pública de la convocatoria (url), que usa el dominio de la marca con la que se autentica la llamada: usa siempre ese valor en lugar de construirla. Para preguntas sobre cómo aumentar las probabilidades de éxito de una solicitud, combina este endpoint con fund-evaluation y fund-required-documents. Requiere token de usuario y créditos disponibles en la cuenta: devuelve 403 si el usuario no tiene créditos suficientes, distinto de un fallo de autenticación.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `identifier` | path | string | Sí | ID numérico o slug de la convocatoria. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/fund-details/kit-digital-segmento-iii/' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "slug": "kit-digital-segmento-iii",
  "formatted_title": "Kit Digital - Segmento III (0-2 empleados)",
  "goal_extra": "Fomentar la digitalización de pequeñas empresas y autónomos mediante la adopción de soluciones de digitalización disponibles en el mercado.",
  "status_text": "Abierta",
  "scope": "Nacional",
  "total_amount": 500000000,
  "request_amount": 2000,
  "publisher": "Red.es",
  "applicants": "Autónomos y microempresas de 0 a 2 empleados",
  "term": "Hasta agotar presupuesto o el 31/12/2026",
  "help_type": "Subvención directa",
  "expenses": "Servicios de digitalización prestados por Agentes Digitalizadores adheridos",
  "fund_execution_period": "12 meses desde la fecha de concesión",
  "line": "Programa Kit Digital",
  "extra_limit": 2000,
  "info_extra": "Convocatoria financiada por el Plan de Recuperación, Transformación y Resiliencia - Next Generation EU",
  "concessions": 4820,
  "concessions_amount": 1050000,
  "related_funds": true,
  "source": "InfoSubvenciones",
  "url": "https://fandit.es/subvenciones/detalles-subvencion/5891"
}
```


**Notas de errores específicas de este endpoint:**


- `404`: No existe o no está activa (ver nota en la descripción sobre convocatorias históricas).



---


#### Ayudas de mínimis por NIF — `POST /api/v2/fund-minimis-by-nif/`

**Autenticación:** Token de usuario


Devuelve todas las concesiones sujetas al reglamento de mínimis recibidas por un NIF/CIF concreto. La respuesta es un array plano, sin paginar. Útil para calcular cuánto ha recibido ya un beneficiario en régimen de mínimis antes de solicitar una nueva ayuda. Si el NIF no tiene concesiones devuelve 200 con un array vacío. Antes de consultar BDNS se valida el NIF: formato, longitud y dígito o letra de control de DNI, NIE (X/Y/Z), NIF K/L/M y CIF. Los errores devuelven un objeto {"error": "...", "code": "..."} con un code estable (ver notas de errores): decide según code, no según el texto del mensaje. Solo un 200 con [] significa que el NIF no tiene mínimis registrados: un 400 o un 502 nunca equivale a «0 de mínimis» ni permite calcular el margen disponible. Cada concesión incluye concession_id (identificador único de la concesión en BDNS), concession_code (código público, p. ej. SB137062769), registration_date (fecha de registro en BDNS) e instrument (tipo de ayuda: subvención, préstamo, garantía…). Usa concession_id para no contar duplicados al sumar el total de mínimis: dos filas con el mismo concession_id son la misma concesión y cuentan una vez; con ids distintos son concesiones reales y cuentan todas, aunque coincidan convocatoria, fecha e importe. concession_amount es la ayuda equivalente concedida, también en préstamos y garantías. Si BDNS no envía algún campo (por ejemplo activity), sale null. Los datos se consultan en tiempo real en BDNS (infosubvenciones.es): si BDNS no responde, tarda más de 15 s, devuelve un error HTTP o una respuesta que no es JSON, devuelve 502 con {"error": "No se ha podido consultar BDNS, inténtalo más tarde", "code": "bdns_unavailable"}. Un 502 es un fallo temporal del servicio externo, no significa que el NIF no tenga ayudas de mínimis: no lo trates como un array vacío y reintenta más tarde. En el peor caso la respuesta puede tardar unos 30 s (dos llamadas a BDNS de hasta 15 s cada una), así que usa un timeout de cliente mayor. Requiere token de usuario y créditos disponibles en la cuenta: devuelve 403 si el usuario no tiene créditos suficientes, distinto de un fallo de autenticación.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `nif` | string | Sí | NIF o CIF del beneficiario a consultar. |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/fund-minimis-by-nif/' \
  --data '{ "nif": "B12345678" }' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
[
  {
    "bdns": "787822",
    "organs": "ESTADO MINISTERIO DE INDUSTRIA Y TURISMO FUNDACIÓN EOI, F.S.P.",
    "minimis": "REG (UE) 2023/2831 de minimis, General",
    "concession_date": "2025-05-12",
    "activity": "62 - Programación, consultoría y otras actividades relacionadas con la informática",
    "concession_amount": 9500.0,
    "concession_id": 118734521,
    "concession_code": "SB118734521",
    "registration_date": "2025-05-20",
    "instrument": "SUBVENCIÓN y ENTREGA DINERARIA SIN CONTRAPRESTACIÓN"
  },
  {
    "bdns": "748908",
    "organs": "LOCAL MADRID ÁREA DE GOBIERNO DE ECONOMÍA, INNOVACIÓN Y HACIENDA",
    "minimis": "REG (UE) 2023/2831 de minimis, General",
    "concession_date": "2024-12-10",
    "activity": "H - TRANSPORTE Y ALMACENAMIENTO; T - OTROS SERVICIOS",
    "concession_amount": 50000.0,
    "concession_id": 104562387,
    "concession_code": "SB104562387",
    "registration_date": "2024-12-18",
    "instrument": "SUBVENCIÓN y ENTREGA DINERARIA SIN CONTRAPRESTACIÓN"
  }
]
```


**Campos de cada elemento de la respuesta:**


| Campo | Tipo | Descripción |
|---|---|---|
| `bdns` | string \| null | Número de convocatoria BDNS. |
| `organs` | string \| null | Órgano convocante. |
| `minimis` | string \| null | Reglamento de mínimis aplicado. |
| `concession_date` | date \| null | Fecha de concesión (`YYYY-MM-DD`). |
| `activity` | string \| null | Sector de actividad. Puede ser `null` si BDNS no lo publica. |
| `concession_amount` | number \| null | Ayuda equivalente concedida (también en préstamos y garantías). |
| `concession_id` | integer \| null | Identificador único de la concesión en BDNS. Es la clave para no contar duplicados. |
| `concession_code` | string \| null | Código público de la concesión (p. ej. `SB137062769`). |
| `registration_date` | date \| null | Fecha de registro de la concesión en BDNS (`YYYY-MM-DD`). |
| `instrument` | string \| null | Tipo de ayuda (subvención, préstamo, garantía…). |

Si BDNS no envía algún campo, sale `null`.

**Cómo calcular el total de mínimis recibido:** suma `concession_amount` sin repetir ningún `concession_id`. Dos filas con el mismo `concession_id` son un duplicado y cuentan una vez; si los ids son distintos, son concesiones reales y cuentan todas, aunque coincidan convocatoria, fecha e importe.


**Notas de errores específicas de este endpoint:**


Los errores son un objeto con `error` (mensaje legible, puede cambiar) y `code` (estable). Decide siempre según `code`:

| HTTP | `code` | Cuándo | Cuerpo |
|---|---|---|---|
| `400` | `nif_required` | No se envía `nif` | `{"error": "El NIF es requerido", "code": "nif_required"}` |
| `400` | `invalid_nif` | Formato, longitud o dígito/letra de control inválido (DNI, NIE X/Y/Z, NIF K/L/M o CIF) | `{"error": "El dígito de control del NIF es inválido", "code": "invalid_nif"}` (el texto varía según el fallo) |
| `502` | `bdns_unavailable` | BDNS no responde o devuelve error | `{"error": "No se ha podido consultar BDNS, inténtalo más tarde", "code": "bdns_unavailable"}` |
| `200` | — | Sin resultados | `[]` |

- `400` con `nif_required` o `invalid_nif`: es un error del usuario. Pide que revise el NIF; nunca lo muestres como «Total: 0» ni calcules el margen de mínimis. Un NIF con dígito de control incorrecto (p. ej. `B4524548X`) ya no llega a BDNS: antes devolvía `[]` y no se distinguía de una empresa sin mínimis.
- Antes, el `400` de NIF inválido devolvía un texto suelto; ahora es un objeto con `error` y `code`.
- Si el NIF no tiene concesiones de mínimis, la respuesta es `200` con un array vacío (`[]`), no un `404`. Es el único caso que significa «sin mínimis registrados».
- `502` con `bdns_unavailable`: no se ha podido consultar BDNS (no responde, tarda más de 15 s, devuelve un error HTTP o una respuesta que no es JSON). Es un fallo temporal: reintenta más tarde y no lo interpretes como `[]` (una empresa sin mínimis y una consulta fallida son cosas distintas, y para el límite de mínimis importa la diferencia).
- La respuesta puede tardar hasta unos 30 s en el peor caso: configura el timeout del cliente HTTP por encima de ese valor.



---


#### Listado de subvenciones — `GET /api/v2/funds/`

**Autenticación:** Token de usuario


Listado de convocatorias activas (active=True) con un amplio sistema de filtros, incluyendo búsqueda semántica vectorizada (search_by_vectorized_text) que puede autocompletar filtros. Si se necesita el total de resultados y la respuesta no cabe en una página, seguir pidiendo páginas siguientes con el parámetro page hasta agotar los resultados (usar count). Para obtener solo convocatorias con concesiones publicadas (lo que antes devolvía /funds/concessions/, ya eliminado) envía with_concessions: true en requestData. Cada resultado incluye el número e importe de concesiones (concessions, concessions_amount), si tiene convocatorias relacionadas (related_funds), el origen de los datos (source) y la URL pública de la convocatoria (url) en el dominio de tu marca; usa siempre ese valor en lugar de construirla. Con solo start_date (sin end_date) el resultado se limita a las convocatorias de ese mismo día, no «desde esa fecha»: para «desde X hasta hoy» envía también end_date con la fecha de hoy. Si alguna fecha no tiene formato aaaa-mm-dd devuelve 400. Para conocer los ids y la clave de cada filtro, usa `GET /search-filters/`. Requiere token de usuario y créditos disponibles en la cuenta: devuelve 403 si el usuario no tiene créditos suficientes, distinto de un fallo de autenticación.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `requestData` | query | object | No | Objeto de filtros serializado como JSON. Ejemplo: {"provinces":[33],"is_open":true,"sizes":[2],"order":"-total_amount"} |
| `page` | query | integer | No | Página del listado. Es un parámetro de query independiente, no va dentro de requestData. |
| `page_size` | query | integer | No | Resultados por página: 20 por defecto, máximo 200. Es un parámetro de query independiente, como page: no va dentro de requestData. |

Campos de `requestData` (Todos los campos son opcionales. Se envía serializado como JSON dentro del query param `requestData` (no como query params individuales). Si `requestData` no se envía, se aplican los valores por defecto (equivale a una búsqueda sin filtros).):

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `provinces` | array[integer] | No | IDs de provincia. |
| `communities` | array[integer] | No | IDs de comunidad autónoma. |
| `types` | array[integer] | No | IDs de tipo de convocatoria. |
| `region_types` | array[integer] | No | IDs de ámbito territorial. |
| `applicants_v2` | array[integer] | No | IDs de tipo de solicitante (mismo espacio de ids que `applicants` en /data-filters/). |
| `actions_v2` | array[integer] | No | IDs de acción/línea de ayuda (mismo espacio de ids que `actions` en /data-filters/). |
| `activities_v2` | array[integer] | No | IDs de actividad/sector (mismo espacio de ids que `activities` en /data-filters/). |
| `origins` | array[integer] | No | IDs de origen de fondos. |
| `credit_types` | array[integer] | No | IDs de tipo de ayuda. |
| `sizes` | array[integer] | No | IDs de tamaño de empresa. |
| `profiles` | array[integer] | No | IDs de perfil de solicitante. |
| `search_by_text` | string | No | Búsqueda de texto literal (coincidencia de palabras en el título). Úsalo para nombres concretos de convocatoria. |
| `search_by_vectorized_text` | string | No | Búsqueda semántica vía embeddings: encuentra convocatorias relacionadas con una idea aunque no compartan las palabras exactas. Puede autocompletar automáticamente applicants_v2/actions_v2/communities/provinces si vienen vacíos. Al combinarlo con otros filtros estructurados (por ejemplo `is_open`), estos actúan de forma acumulativa: cuanto más específico sea el texto y más restrictivos los filtros adicionales, menos resultados devolverá la búsqueda, pudiendo llegar a cero si ninguna convocatoria cumple todos los criterios a la vez. |
| `is_open` | boolean | No | Si se indica, filtra solo convocatorias abiertas (true) o no abiertas (false). Para distinguir entre pendientes y cerradas usa `status_code`. |
| `with_concessions` | boolean | No | Solo convocatorias con al menos una concesión publicada. Por defecto false. Acepta true/"true"/1/"1" como verdadero. |
| `with_related_funds` | boolean | No | Solo convocatorias con convocatorias relacionadas. Por defecto false. Se combina con with_concessions y con el resto de filtros. Acepta true/"true"/1/"1" como verdadero. |
| `reviewed` | boolean | No | Acepta true/"true"/1/"1" como verdadero; cualquier otro valor se trata como falso. |
| `start_date` | string | No | Fecha de apertura. Junto con `end_date`, inicio del rango. Si se envía sin `end_date` devuelve solo las convocatorias de ese mismo día (no «desde esa fecha»): para «desde X hasta hoy» envía también `end_date` con la fecha de hoy. Formato YYYY-MM-DD; con otro formato devuelve 400. |
| `end_date` | string | No | Fecha de apertura, fin de rango. Solo se aplica junto con `start_date`: sin `start_date` se ignora. Formato YYYY-MM-DD; con otro formato devuelve 400. |
| `final_period_start_date` | string | No | Fecha de cierre, inicio de rango. Formato YYYY-MM-DD; con otro formato devuelve 400. |
| `final_period_end_date` | string | No | Fecha de cierre, fin de rango. Formato YYYY-MM-DD; con otro formato devuelve 400. |
| `update_date_start` | string | No | Fecha de actualización, inicio de rango. Formato YYYY-MM-DD; con otro formato devuelve 400. Devuelve convocatorias con cualquier hito en el rango salvo la apertura del plazo de solicitud (convocatoria general, bases reguladoras, modificación o resolución, creación de fecha de inicio y modificación de fecha). |
| `update_date_end` | string | No | Fecha de actualización, fin de rango. Formato YYYY-MM-DD; con otro formato devuelve 400. |
| `platform` | string | No | Slug de plataforma. |
| `office` | - | No | Filtro de oficina/organismo (int o string). |
| `bdns` | integer | No | Código BDNS. Debe enviarse como número entero. |
| `min_budget` | number | No | Presupuesto de la ayuda, mínimo de rango. |
| `max_budget` | number | No | Presupuesto de la ayuda, máximo de rango. |
| `order` | string | No | Atributo por el que ordenar los resultados. Antepón un guion (-) para orden descendente. Valores admitidos: `order_score` (afinidad/relevancia con la búsqueda, valor por defecto), `total_amount` (presupuesto), `start_date`, `end_date`, `final_period_start_date` y `final_period_end_date` (fechas). Ejemplos: `-total_amount` (mayor presupuesto primero), `-end_date` (cierre más próximo primero). |
| `zip_code` | string | No | Código postal por el que filtrar. |
| `status_code` | integer | No | Filtro por estado de la convocatoria: `0` = pendiente (aún no abierta), `1` = abierta, `2` = cerrada. Valores: 0, 1, 2. |
| `minimis` | boolean | No | Filtra por régimen de minimis. |
| `min_total_amount` | number | No | Importe total de la convocatoria, mínimo de rango. |
| `max_total_amount` | number | No | Importe total de la convocatoria, máximo de rango. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/funds/' \
  --get \
  --data-urlencode 'page=1' \
  --data-urlencode 'requestData={"provinces":[33],"is_open":true,"sizes":[2],"order":"-total_amount"}' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "count": 245,
  "next": "https://api.fandit.es/api/v2/funds/?page=2&requestData=...",
  "previous": null,
  "results": [
    {
      "id": 1,
      "slug": "kit-consulting-2026",
      "formatted_title": "Kit Consulting",
      "status_text": "Abierta",
      "new_entity": 1,
      "total_amount": 12000,
      "entity": "Ministerio para la Transformación Digital y de la Función Pública",
      "concessions": 0,
      "concessions_amount": 0,
      "related_funds": true,
      "source": "Sede electrónica",
      "url": "https://fandit.es/subvenciones/detalles-subvencion/1"
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**


- `400`: Filtros de fecha/monto inválidos, p.ej. {"errors": "Rango de fechas inválidas"} o {"errors": "Rango de montos inválidos"}.
- `400`: Fecha sin formato `aaaa-mm-dd` en `start_date`, `end_date`, `final_period_start_date`, `final_period_end_date`, `update_date_start` o `update_date_end`: {"errors": "Formato de fecha inválido en *start_date*, usa aaaa-mm-dd"} (con el nombre del campo que falla). Antes, una búsqueda con `start_date` y sin `end_date` devolvía 500; ya no.



---


#### Chatbot de subvención — `POST /api/v2/funds/chatbot/`

**Autenticación:** Token de usuario


Proxy hacia un servicio externo de chatbot, con RAG acotado por fund_id. Diseño recomendado: stateless — reenviar el historial completo (record) en cada llamada, sin que Fandit guarde sesión en servidor. Requiere token de usuario y créditos disponibles en la cuenta: devuelve 403 si el usuario no tiene créditos suficientes, distinto de un fallo de autenticación.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `fund_id` | integer | Sí | Id de la convocatoria (404 si no existe). |
| `prompt` | string | Sí | Pregunta del usuario. |
| `record` | array[object] | No | Historial de conversación. |
| `max_tokens` | integer | No | Límite de tokens de la respuesta. |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/funds/chatbot/' \
  --data '{"fund_id":5891,"prompt":"¿Cuál es el plazo de solicitud?","record":[],"max_tokens":2048}' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "response": "El plazo de solicitud para el Kit Digital - Segmento III permanece abierto hasta agotar el presupuesto asignado o, como máximo, hasta el 31 de diciembre de 2026. Se recomienda presentar la solicitud lo antes posible, ya que la concesión se realiza por estricto orden de entrada."
}
```


**Notas de errores específicas de este endpoint:**


- `400`: Faltan campos o tipos inválidos.

- `404`: fund_id inexistente.

- `502`: El servicio externo de chatbot no devolvió JSON válido.



---


#### Concesiones por CIF — `GET /api/v2/funds/concessions/beneficiaries-by-cif/`

**Autenticación:** Token de usuario


Devuelve el listado de subvenciones/concesiones recibidas por una empresa concreta, identificada por su NIF/CIF: una fila por cada convocatoria que esa empresa ha recibido (nif fijo, fund_id variable). Filtra solo por nif: es obligatorio y, si no se envía, devuelve 400 con el error «Es necesario enviar el campo nif». fund_id y fund_slug ya no se admiten aquí y se ignoran: para los beneficiarios de una convocatoria usa /funds/concessions/beneficiaries/. Las filas se ordenan por concession_date descendente y, a igualdad, por id descendente; el orden es estable entre páginas (no repite ni omite filas) y las concesiones sin fecha aparecen primero. Las filas no incluyen fund_slug ni beneficiary_cif: identifica la convocatoria con fund_id (su URL pública es el campo url de /fund-details/{fund_id}/) y el CIF es siempre el nif enviado en la petición. beneficiary_name puede variar ligeramente entre filas según cómo lo publique BDNS. Requiere token de usuario y créditos disponibles en la cuenta: devuelve 403 si el usuario no tiene créditos suficientes, distinto de un fallo de autenticación. Algunas empresas tienen decenas de concesiones asociadas: si necesitas el total, sigue pidiendo páginas siguientes con page hasta agotar los resultados (usa count) o sube page_size.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `requestData` | query | object | Sí | Ejemplo: {"nif": "B88445358"}. |
| `page` | query | integer | No | Página del listado. Es un parámetro de query independiente, no va dentro de requestData. |
| `page_size` | query | integer | No | Filas por página: 500 por defecto, máximo 1000. Es un parámetro de query independiente, como page: no va dentro de requestData. |

Campos de `requestData`:

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `nif` | string | Sí | CIF/NIF del beneficiario. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/funds/concessions/beneficiaries-by-cif/' \
  --get \
  --data-urlencode 'page=1' \
  --data-urlencode 'requestData={"nif":"B88445358"}' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "count": 15,
  "next": null,
  "previous": null,
  "results": [
    {
      "fund_id": 833338,
      "fund_title": "Subvenciones dirigidas al fomento de modernización tecnológica y digitalización de las PYMEs, año 2024.",
      "beneficiary_name": "FANDIT POWER SL . .",
      "concession_date": "2024-12-10",
      "awarded_amount": 50000
    },
    {
      "fund_id": 777794,
      "fund_title": "Ayudas del Centro para el Desarrollo Tecnológico y la Innovación para la financiación de proyectos de I+D en el año 2023.",
      "beneficiary_name": "FANDIT POWER SL",
      "concession_date": "2023-11-30",
      "awarded_amount": 225206.65
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**


- `400`: requestData inválido o no se envió nif («Es necesario enviar el campo nif»). `fund_id` y `fund_slug` no se admiten aquí y se ignoran.



---


#### Concesiones por subvención — `GET /api/v2/funds/concessions/beneficiaries/`

**Autenticación:** Token de usuario


Devuelve el listado de beneficiarios de una convocatoria concreta, identificada por fund_id o fund_slug: una fila por cada empresa que ha recibido esa convocatoria (fund_id fijo, beneficiario variable). Filtra solo por convocatoria: si no se envía fund_id ni fund_slug devuelve 400 con el error «Es necesario enviar el campo fund_id o el campo fund_slug». El filtro nif ya no se admite aquí y se ignora: para las concesiones de una empresa usa /funds/concessions/beneficiaries-by-cif/. Las filas ya no incluyen fund_slug ni fund_title: si los necesitas, pídelos una vez a fund-details con el id de la convocatoria. Las filas se ordenan por concession_date descendente y, a igualdad, por id descendente; el orden es estable entre páginas (no repite ni omite filas) y las concesiones sin fecha aparecen primero. Requiere token de usuario y créditos disponibles en la cuenta: devuelve 403 si el usuario no tiene créditos suficientes, distinto de un fallo de autenticación. Algunas convocatorias tienen más de 1000 concesiones asociadas: si necesitas el total, sigue pidiendo páginas siguientes con page hasta agotar los resultados (usa count).


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `requestData` | query | object | Sí | Ejemplo: {"fund_id": 916430}. Admite fund_id o fund_slug (no combinar ambos). |
| `page` | query | integer | No | Página del listado. Es un parámetro de query independiente, no va dentro de requestData. |
| `page_size` | query | integer | No | Filas por página: 500 por defecto, máximo 1000. Es un parámetro de query independiente, como page: no va dentro de requestData. |

Campos de `requestData`:

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `fund_id` | integer | No | Id de la convocatoria. No combinar con fund_slug. Hay que enviar fund_id o fund_slug. |
| `fund_slug` | string | No | Slug de la convocatoria. No combinar con fund_id. Hay que enviar fund_id o fund_slug. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/funds/concessions/beneficiaries/' \
  --get \
  --data-urlencode 'page=1' \
  --data-urlencode 'requestData={"fund_id":916430}' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "count": 130,
  "next": "https://api.fandit.es/api/v2/funds/concessions/beneficiaries/?page=2&requestData=%7B%22fund_id%22%3A916430%7D",
  "previous": null,
  "results": [
    {
      "fund_id": 916430,
      "beneficiary_cif": "B44562163",
      "beneficiary_name": "EXXN ENGINEERING AI AND TELECOM SL",
      "concession_date": "2025-12-22",
      "awarded_amount": 335000
    },
    {
      "fund_id": 916430,
      "beneficiary_cif": "B72486095",
      "beneficiary_name": "MUSE SCENE LAB SL",
      "concession_date": "2025-12-22",
      "awarded_amount": 335000
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**


- `400`: requestData inválido o no se envió fund_id ni fund_slug («Es necesario enviar el campo fund_id o el campo fund_slug»). El filtro `nif` no se admite aquí y se ignora.



---


#### Evaluación de una subvención — `GET /api/v2/funds/fund-evaluation/{id}/`

**Autenticación:** Token de usuario


Devuelve los criterios de evaluación de la convocatoria (requisitos y si está sujeta a régimen de minimis). Consultar siempre que se pregunte cómo aumentar probabilidades de éxito, qué se valora o cómo preparar mejor una solicitud, aunque no se mencione explícitamente "evaluación". Con el parámetro pdf_id, el campo url es una URL firmada de S3 que caduca (1 hora por defecto): descarga el PDF en el momento o vuelve a pedir la URL, no la guardes para más tarde. Requiere token de usuario y créditos disponibles en la cuenta: devuelve 403 si el usuario no tiene créditos suficientes, distinto de un fallo de autenticación.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | path | integer | Sí | Id de la convocatoria. |
| `pdf_id` | query | integer | No | Id de un PDF de la convocatoria. Si se envía, la respuesta incluye el campo url con la URL firmada de ese PDF. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/funds/fund-evaluation/5891/' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "id": 5891,
  "requirements": "Se evaluará el cumplimiento de los requisitos de admisibilidad y la disponibilidad de crédito presupuestario en el momento de la solicitud, por estricto orden de presentación.",
  "minimis": false
}
```


**Notas de errores específicas de este endpoint:**


- `404`: Convocatoria inexistente.



---


#### Normativa de una subvención — `GET /api/v2/funds/fund-normative/{id}/`

**Autenticación:** Token de usuario


Devuelve el listado de normativa disponible: enlaces, PDFs (cada uno con su URL directa y metadatos de clasificación), si es competitiva/no competitiva/minimis, BDNS. Si se envía el parámetro opcional pdf_id, devuelve los metadatos y la url de ese PDF en concreto en vez del detalle normativo. Cada enlace a PDF (url con pdf_id, pdf_files[].source sin pdf_id) es una URL firmada de S3 que caduca (1 hora por defecto): descarga el PDF en el momento o vuelve a pedir la URL, no la guardes para más tarde. Requiere token de usuario y créditos disponibles en la cuenta: devuelve 403 si el usuario no tiene créditos suficientes, distinto de un fallo de autenticación.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | path | integer | Sí | Id de la convocatoria. |
| `pdf_id` | query | integer | No | Id de un PDF de pdf_files. Si se envía, la respuesta son los metadatos y la url de ese PDF en vez del detalle normativo. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/funds/fund-normative/5891/' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "office": "Red.es",
  "department": "Ministerio para la Transformación Digital y de la Función Pública",
  "has_regulation_url": true,
  "pdf_files": [
    {
      "id": 5023,
      "title": "Bases reguladoras Kit Digital Segmento III",
      "filename": "bases_reguladoras_kit_digital_iii.pdf",
      "primary": true,
      "document_type": "Bases reguladoras",
      "coincidence_category": "Múltiple",
      "coincidence_percent": 0.95,
      "source": "https://s3.eu-west-1.amazonaws.com/media.fandit.es/files/bases_reguladoras_kit_digital_iii.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Expires=3600&X-Amz-Signature=..."
    },
    {
      "id": 5024,
      "title": "Modificación de las bases reguladoras",
      "filename": "modificacion_bases_kit_digital_iii.pdf",
      "primary": false,
      "document_type": "Modificaciones",
      "coincidence_category": "Múltiple",
      "coincidence_percent": 0.85,
      "source": "https://s3.eu-west-1.amazonaws.com/media.fandit.es/files/modificacion_bases_kit_digital_iii.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Expires=3600&X-Amz-Signature=..."
    }
  ],
  "has_link": true,
  "bdns_list": [
    "639942",
    "651203"
  ],
  "competitiva": false,
  "no_competitiva": true,
  "minimis": false
}
```


**Ejemplo de respuesta con `pdf_id`** (`GET /api/v2/funds/fund-normative/5891/?pdf_id=5023`):


```json
{
  "id": 5023,
  "title": "Bases reguladoras Kit Digital Segmento III",
  "primary": true,
  "url": "https://s3.eu-west-1.amazonaws.com/media.fandit.es/files/bases_reguladoras_kit_digital_iii.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Expires=3600&X-Amz-Signature=..."
}
```


**Notas de errores específicas de este endpoint:**


- `404`: Convocatoria inexistente.



---


#### Subvenciones relacionadas — `GET /api/v2/funds/fund-related/{id}/`

**Autenticación:** Token de usuario


Devuelve las convocatorias relacionadas con una convocatoria (otras ediciones de la misma ayuda), sin paginar. Usa id para consultar el detalle de cada convocatoria relacionada y url para enlazarla. previous tiene el mismo valor que id y se mantiene solo por compatibilidad. total_amount y concessions_amount vienen redondeados a 2 decimales. Requiere token de usuario y créditos disponibles en la cuenta: devuelve 403 si el usuario no tiene créditos suficientes, distinto de un fallo de autenticación.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | path | integer | Sí | Id de la convocatoria. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/funds/fund-related/916430/' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
[
  {
    "id": 916430,
    "url": "https://fandit.es/subvenciones/detalles-subvencion/916430",
    "register_date": "2025-05-02",
    "slug": "ayudas-destinadas-a-nuevos-proyectos-empresariales-de-empresas-innovadora-programa-neotec-2025",
    "cleaned_title": "Ayudas destinadas a nuevos proyectos empresariales de empresas innovadora. Programa NEOTEC 2025.",
    "status_text": "Apertura el 12/05/2025 y cierre el 12/06/2025",
    "total_amount": 40000000.00,
    "fund_scope": "Estatal",
    "concessions_count": 130,
    "concessions_amount": 40000000.00,
    "entity": "ESTADO",
    "department": "MINISTERIO DE CIENCIA, INNOVACIÓN Y UNIVERSIDADES",
    "office": "CENTRO PARA EL DESARROLLO TECNOLÓGICO Y LA INNOVACIÓN (CDTI)",
    "start_date": "2025-05-12",
    "previous": 916430
  },
  {
    "id": 838550,
    "url": "https://fandit.es/subvenciones/detalles-subvencion/838550",
    "register_date": "2024-04-04",
    "slug": "ayudas-para-startups-tecnologicas-innovadoras-del-programa-neotec-ano-2024",
    "cleaned_title": "Ayudas destinadas a nuevos proyectos empresariales de empresas innovadora. Programa NEOTEC 2024.",
    "status_text": "Apertura el 10/04/2024 y cierre el 10/05/2024",
    "total_amount": 20000000.00,
    "fund_scope": "Estatal",
    "concessions_count": 64,
    "concessions_amount": 20000000.00,
    "entity": "ESTADO",
    "department": "MINISTERIO DE CIENCIA, INNOVACIÓN Y UNIVERSIDADES",
    "office": "CENTRO PARA EL DESARROLLO TECNOLÓGICO Y LA INNOVACIÓN (CDTI)",
    "start_date": "2024-04-10",
    "previous": 838550
  }
]
```


**Notas de errores específicas de este endpoint:**




---


#### Documentos requeridos de una subvención — `GET /api/v2/funds/fund-required-documents/{id}/`

**Autenticación:** Token de usuario


Devuelve la documentación requerida para solicitar la convocatoria. Combinar con fund-evaluation cuando se pregunte por estrategia de éxito: sin la documentación correcta ni siquiera se evalúa la solicitud. Con el parámetro pdf_id, el campo url es una URL firmada de S3 que caduca (1 hora por defecto): descarga el PDF en el momento o vuelve a pedir la URL, no la guardes para más tarde. Requiere token de usuario y créditos disponibles en la cuenta: devuelve 403 si el usuario no tiene créditos suficientes, distinto de un fallo de autenticación.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | path | integer | Sí | Id de la convocatoria. |
| `pdf_id` | query | integer | No | Id de un PDF de la convocatoria. Si se envía, la respuesta incluye el campo url con la URL firmada de ese PDF. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/funds/fund-required-documents/5891/' \
  --header 'Authorization: Token TU_API_KEY'
```


**Ejemplo de respuesta:**


```json
{
  "required_documents": "DNI o NIE del solicitante, certificado de estar al corriente de pagos con la Agencia Tributaria y la Seguridad Social, y formulario de solicitud cumplimentado.",
  "template_document": [
    {
      "id": 7745,
      "title": "Formulario de solicitud",
      "filename": "formulario_solicitud_kit_digital.pdf",
      "primary": true
    },
    {
      "id": 7746,
      "title": "Modelo de declaración responsable",
      "filename": "declaracion_responsable.pdf",
      "primary": false
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**


- `404`: Convocatoria inexistente.



---


### Expedientes

#### Gestores disponibles — `GET /api/v2/experts/available-experts/`

**Autenticación:** Token de experto


Petición para obtener todos los gestores con los que se puede compartir o asignar expedientes y clientes.


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/experts/available-experts/' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "count": 3,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 12,
      "email": "javier.ortega@example.com",
      "first_name": "Javier",
      "last_name": "Ortega"
    },
    {
      "id": 34,
      "email": "marta.sanchez@example.com",
      "first_name": "Marta",
      "last_name": "Sánchez"
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**




---


#### Listado de expedientes — `GET /api/v2/forms/`

**Autenticación:** Token de experto


Petición paginada para obtener todos los expedientes creados.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `page` | query | number | Sí | Página del listado a visualizar. |
| `page_size` | query | number | Sí | Tamaño de la paginación. |
| `isActive` | query | number | No | Mostrar solo los expedientes activos o no. |
| `general_text` | query | string | No | Texto a buscar en todos los campos del expediente. |
| `guest_email` | query | string | No | Correo electrónico del solicitante. |
| `guest_name` | query | string | No | Cliente o razón social. |
| `client_name` | query | string | No | contacto del expediente. |
| `status` | query | string | No | Estado del expediente. |
| `sub_status` | query | string | No | Subestado del expediente. |
| `start_date` | query | string | No | Fecha de creación (inicio de rango). |
| `end_date` | query | string | No | Fecha de creación (fin de rango). |
| `expert_name` | query | string | No | Nombre del gestor. |
| `fund_title` | query | string | No | Título del expediente. |
| `reference` | query | string | No | Referencia del expediente. |
| `concession_date_start` | query | string | No | Fecha de concesión (inicio de rango). |
| `concession_date_end` | query | string | No | Fecha de concesión (fin de rango). |
| `presentation_date_start` | query | string | No | Fecha de presentación (inicio de rango). |
| `presentation_date_end` | query | string | No | Fecha de presentación (fin de rango). |
| `requested_amount_min` | query | string | No | Monto solicitado (inicio de rango). |
| `requested_amount_max` | query | string | No | Monto solicitado (fin de rango). |
| `awarded_amount_min` | query | string | No | Monto concedido (inicio de rango). |
| `awarded_amount_max` | query | string | No | Monto concedido (fin de rango). |
| `my_workflows` | query | boolean | No | Mostrar solo los expediente asignados al experto logueado. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/forms/' \
  --get \
  --data-urlencode 'page=1' \
  --data-urlencode 'page_size=10' \
  --data-urlencode 'isActive=1' \
  --data-urlencode 'requestData={"general_text":"kit digital"}' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "count": 128,
  "next": "https://api.fandit.es/api/v2/forms/?page=2&page_size=10",
  "previous": null,
  "results": [
    {
      "id": 4521,
      "identifier": "EXP-2026-04521",
      "uuid": "a1b2c3d4-5e6f-4a1b-8c9d-0e1f2a3b4c5d",
      "title": "Ayuda Kit Digital - Segmento III",
      "client_data": {
        "id": 982,
        "business_name": "Innovaciones Digitales SL",
        "email": "contacto@example.com",
        "nif": "B12345678"
      },
      "expert_data": {
        "id": 34,
        "name": "Marta Sánchez",
        "email": "marta.sanchez@example.com"
      },
      "company": "Innovaciones Digitales SL",
      "phone": "600000002",
      "platform": "fandit",
      "reference": "REF-2026-0088",
      "additional_data": "Solicitud vinculada a la convocatoria Kit Digital 2026",
      "status_group": {
        "id": 2,
        "name": "En trámite"
      },
      "current_status": {
        "id": 5,
        "name": "Pendiente de documentación"
      },
      "requested_amount": 12000,
      "awarded_amount": null,
      "presentation_date": "2026-03-14",
      "concession_date": null,
      "shared_client": true
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**




---


#### Crear expediente — `POST /api/v2/forms/`

**Autenticación:** Token de experto


Petición crear un nuevo expediente.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `template_id` | number | No | Id de plantilla de expediente. |
| `title` | string | Sí | Título del nuevo expediente. |
| `shared_client` | boolean | No | Compartir los datos del solicitante. |
| `expert_id` | number | No | Id del gestor asignado. |
| `client` | number | Sí | Id del cliente asignado. |
| `applicant_additional_data` | string | No | Nº Expediente (información adicional). |
| `applicant_reference` | string | No | Referencia. |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/forms/' \
  --data '{"template_id":58,"title":"Ayuda Kit Digital - Segmento III","shared_client":true,"expert_id":34,"client":982,"applicant_additional_data":"Solicitud vinculada a la convocatoria Kit Digital 2026","applicant_reference":"REF-2026-0088"}' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "workflow_id": 4837,
  "exist_applicant": true,
  "uuid": "f3a1b2c4-6d7e-4f8a-9b0c-1d2e3f4a5b6c"
}
```


**Notas de errores específicas de este endpoint:**




---


#### Asignar expedientes a un gestor — `POST /api/v2/forms/expert-assign/`

**Autenticación:** Token de experto


Petición para asignarle un mismo gestor a expedientes de forma masiva.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `workflows` | array[integer] | Sí | Array de ids de expedientes a actualizar. |
| `expert_id` | number | Sí | Id del experto a asignar. |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/forms/expert-assign/' \
  --data '{"workflows":[4521,4498,4390],"expert_id":34}' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "response": "Se han asignado 3 expedientes al gestor seleccionado."
}
```


**Notas de errores específicas de este endpoint:**




---


#### Importar expedientes — `POST /api/v2/forms/list-import/`

**Autenticación:** Token de experto


Petición para importar expedientes de forma masiva a partir de un excel.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `file` | string | Sí | Archivo con expedientes a importar. |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/forms/list-import/' \
  --File 'Remove-Content-Type=True' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "response": "Se han importado 12 expedientes correctamente."
}
```


**Notas de errores específicas de este endpoint:**




---


#### Estados y subestados de expedientes — `GET /api/v2/forms/status-groups-list/`

**Autenticación:** Token de experto


Petición paginada para obtener todos los posibles estados y subestados que puede tener un expediente, y poder seleccionarlos al momento de crear uno.


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/forms/status-groups-list/' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "count": 6,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 1,
      "name": "En trámite",
      "status": [
        {
          "id": 1,
          "initial_state": true,
          "name": "Pendiente de documentación",
          "template": 1
        },
        {
          "id": 2,
          "initial_state": false,
          "name": "En revisión",
          "template": 1
        }
      ]
    },
    {
      "id": 2,
      "name": "Concedido",
      "status": [
        {
          "id": 3,
          "initial_state": false,
          "name": "Concedido - pendiente de justificación",
          "template": 1
        },
        {
          "id": 4,
          "initial_state": false,
          "name": "Justificado",
          "template": 1
        }
      ]
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**




---


#### Actualizar estados y subestados de expedientes — `POST /api/v2/forms/update-status/`

**Autenticación:** Token de experto


Petición para actualizar el estado de expedientes de forma masiva.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `workflows` | array[integer] | Sí | Array de ids de expedientes a actualizar. |
| `new_status_group` | number | Sí | Estado del expediente. |
| `new_status` | number | Sí | Subestado del expediente. |
| `observation` | string | No | Nota de observación. |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/forms/update-status/' \
  --data '{"workflows":[4521,4498,4390],"new_status_group":2,"new_status":9,"observation":"Actualización masiva de estado tras revisión documental."}' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "response": "Se han actualizado 3 expedientes correctamente."
}
```


**Notas de errores específicas de este endpoint:**


- `400`: hay que enviar `new_status_group` y `new_status`. Con uno solo no se actualiza nada.



---


#### Eliminar, archivar o restaurar expedientes — `POST /api/v2/forms/update/`

**Autenticación:** Token de experto


Petición para eliminar, archivar o restaurar expedientes de forma masiva.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `workflows` | array[integer] | Sí | Array de ids de expedientes a actualizar. |
| `action` | string | Sí | Acción a llevar a cabo (Eliminar, archivar, desarchivar). |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/forms/update/' \
  --data '{"workflows":[4521,4498,4390],"action":"archive"}' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "response": "Se han archivado 3 expedientes correctamente."
}
```


**Notas de errores específicas de este endpoint:**




---


#### Detalle de un expediente — `GET /api/v2/forms/{workflow_id}/`

**Autenticación:** Token de experto


Petición para obtener toda la información de un expediente específico.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `workflow_id` | path | string | Sí | Id del expediente a buscar. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/forms/4521/' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "id": 4521,
  "identifier": "EXP-2026-04521",
  "uuid": "a1b2c3d4-5e6f-4a1b-8c9d-0e1f2a3b4c5d",
  "title": "Ayuda Kit Digital - Segmento III",
  "client_data": {
    "id": 982,
    "business_name": "Innovaciones Digitales SL",
    "email": "contacto@example.com",
    "nif": "B12345678"
  },
  "expert_data": {
    "id": 34,
    "name": "Marta Sánchez",
    "email": "marta.sanchez@example.com"
  },
  "company": "Innovaciones Digitales SL",
  "phone": "600000002",
  "platform": "fandit",
  "reference": "REF-2026-0088",
  "additional_data": "Solicitud vinculada a la convocatoria Kit Digital 2026",
  "status_group": {
    "id": 2,
    "name": "En trámite"
  },
  "current_status": {
    "id": 5,
    "name": "Pendiente de documentación"
  },
  "requested_amount": 12000,
  "awarded_amount": null,
  "presentation_date": "2026-03-14",
  "concession_date": null,
  "shared_client": true
}
```


**Notas de errores específicas de este endpoint:**




---


#### Plantillas de expedientes — `GET /api/v2/templates/`

**Autenticación:** Token de experto


Petición paginada para obtener todas las plantillas necesarias para la creación de un expediente.


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/templates/' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "count": 14,
  "next": "https://api.fandit.es/api/v2/templates/?page=2",
  "previous": null,
  "results": [
    {
      "copied": false,
      "created_at": "2025-11-04T09:32:11Z",
      "custom_forms": {
        "mine": 3,
        "others": 8
      },
      "expert_data": {
        "email": "marta.sanchez@example.com",
        "id": 34,
        "name": "Marta Sánchez"
      },
      "experts": [
        12,
        34,
        56
      ],
      "fund_data": {
        "id": 210,
        "title": "Kit Digital - Segmento III"
      },
      "id": 58,
      "platform": "fandit",
      "public": true,
      "title": "Plantilla Kit Digital",
      "updated_at": "2026-02-18T14:05:44Z"
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**




---


### Clientes

#### Listado de clientes — `GET /api/v2/clients/`

**Autenticación:** Token de experto


Petición paginada para obtener todos los clientes que correspondan según el permiso del gestor.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `page` | query | number | Sí | Página del listado a visualizar. |
| `page_size` | query | number | Sí | Tamaño de la paginación (Obligatorio, máximo 200). |
| `order` | query | string | No | Nombre de atributo por el que ordenar los resultados. |
| `general_text` | query | string | No | Texto a buscar en todos los campos del cliente. |
| `email__contains` | query | string | No | Correo electrónico del cliente. |
| `nif__icontains` | query | string | No | NIF/CIF del cliente. |
| `reference__icontains` | query | string | No | Referencia del cliente. |
| `business_name__icontains` | query | string | No | Nombre o razón social. |
| `contacts__icontains` | query | string | No | Contacto del cliente. |
| `simulator_check` | query | string | No | Cliente con perfil de solicitante completo. |
| `status__in` | query | string | No | Estado del usuario. |
| `expert__in` | query | array[integer] | No | Mostrar solo mis clientes asignados. |
| `provinces_to_work__id__in` | query | array[integer] | No | Provincias de interés del cliente. |
| `applicant_types_v2__id__in` | query | array[integer] | No | Tipo de solicitante (mismo espacio de ids que `applicants` en /data-filters/). |
| `province_id__in` | query | array[integer] | No | Provincia de la sede. |
| `cnaes__id__in` | query | array[integer] | No | CNAE(s) del cliente. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/clients/' \
  --get \
  --data-urlencode 'page=1' \
  --data-urlencode 'page_size=10' \
  --data-urlencode 'filters={"business_name__icontains":"innovatech","status__in":"1"}' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "count": 128,
  "next": "https://api.fandit.es/api/v2/clients/?page=2&page_size=10",
  "previous": null,
  "results": [
    {
      "id": 3021,
      "expert_data": {
        "id": 45,
        "name": "María Fernández",
        "email": "maria.fernandez@example.com"
      },
      "experts": [
        45,
        52
      ],
      "public": false,
      "status": 1,
      "platform_data": {
        "id": 2,
        "client": "Marca Ejemplo",
        "slug": "marca-ejemplo"
      },
      "nif": "B12345678",
      "business_name": "Innovatech Soluciones SL",
      "reference": null,
      "notes": null,
      "province": 28,
      "address": "Calle Alcalá 120, 3ºB",
      "postal_code": "28009",
      "location": "Madrid",
      "legal_representative_name": "Carlos Ruiz Gómez",
      "legal_representative_nif": "12345678Z",
      "legal_representation_type": "Administrador único",
      "contacts": [
        {
          "id": 27,
          "name": "Carlos Ruiz Gómez",
          "email": "carlos.ruiz@example.com",
          "phones": [
            {
              "type": "mobile",
              "phone": "600000001"
            }
          ],
          "role": "Administrador",
          "notes": "",
          "is_main": true
        }
      ],
      "cnaes": [
        6201,
        6202
      ],
      "provinces_to_work": [
        28,
        8
      ],
      "applicant_types_v2": [
        1,
        3
      ],
      "actions_v2": [
        1,
        2
      ],
      "employees_quantity": 18,
      "constitution_date": "2015-03-12",
      "last_year_billing": 850000,
      "investment_budget": 120000,
      "project_description": "Digitalización de procesos internos y desarrollo de nueva plataforma de gestión."
    },
    {
      "id": 3045,
      "expert_data": {
        "id": 52,
        "name": "Javier Ortega",
        "email": "javier.ortega@example.com"
      },
      "experts": [
        52
      ],
      "public": true,
      "status": 1,
      "platform_data": {
        "id": 2,
        "client": "Marca Ejemplo",
        "slug": "marca-ejemplo"
      },
      "nif": "44556677Q",
      "business_name": "Panadería Hermanos Soler",
      "reference": "REF-2024-0198",
      "notes": "Cliente interesado en ayudas de digitalización",
      "province": 8,
      "address": "Avinguda Diagonal 455",
      "postal_code": "08036",
      "location": "Barcelona",
      "legal_representative_name": "Marta Soler Puig",
      "legal_representative_nif": "87654321X",
      "legal_representation_type": "Autónomo",
      "contacts": [
        {
          "id": 34,
          "name": "Marta Soler Puig",
          "email": "marta.soler@example.com",
          "phones": [
            {
              "type": "mobile",
              "phone": "600000005"
            }
          ],
          "role": "Titular",
          "notes": "",
          "is_main": true
        }
      ],
      "cnaes": [
        1071
      ],
      "provinces_to_work": [
        8
      ],
      "applicant_types_v2": [
        2
      ],
      "actions_v2": [
        3
      ],
      "employees_quantity": 6,
      "constitution_date": "2019-07-01",
      "last_year_billing": 210000,
      "investment_budget": 35000,
      "project_description": "Ampliación de obrador y compra de maquinaria."
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**




---


#### Crear cliente — `POST /api/v2/clients/`

**Autenticación:** Token de experto


Petición crear un nuevo cliente.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `nif` | string | Sí | NIF/CIF del cliente. |
| `business_name` | string | No | Nombre o razón social del cliente. |
| `platform` | integer | No | Id de la marca gris del cliente. Sin este parámetro, el cliente es de la marca blanca. |
| `contacts` | array[object] | No | Lista de contactos del cliente. |


**Campos de cada elemento de `contacts`:**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `name` | string | Sí | Nombre del contacto. |
| `email` | string | Sí | Correo electrónico del contacto. |
| `phones` | array[object] | No | Lista de teléfonos, cada uno {type, phone}, con type mobile, landline o vacío. |
| `role` | string | No | Cargo del contacto en el cliente. |
| `notes` | string | No | Notas sobre el contacto en el cliente. |
| `is_main` | boolean | No | Marca el contacto como principal. |

- Solo un contacto puede ser el principal y no se pueden repetir correos. Sin `is_main`, el cliente queda sin contacto principal.
- Si el correo ya es de un contacto de la marca, se asocia ese contacto.


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/clients/' \
  --data '{"nif":"B98765432","business_name":"Talleres Mecánicos Rivas SL","contacts":[{"name":"Ana López","email":"ana@example.com","phones":[{"type":"mobile","phone":"600000000"}],"role":"Gerente","is_main":true}]}' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "id": 3102,
  "expert_data": {
    "id": 45,
    "name": "María Fernández",
    "email": "maria.fernandez@example.com"
  },
  "experts": [
    45
  ],
  "public": false,
  "status": 1,
  "platform_data": {
    "id": 2,
    "client": "Marca Ejemplo",
    "slug": "marca-ejemplo"
  },
  "nif": "B98765432",
  "business_name": "Talleres Mecánicos Rivas SL",
  "reference": null,
  "notes": null,
  "province": null,
  "address": "",
  "postal_code": "",
  "location": "",
  "legal_representative_name": "",
  "legal_representative_nif": "",
  "legal_representation_type": "",
  "contacts": [
    {
      "id": 41,
      "name": "Ana López",
      "email": "ana@example.com",
      "phones": [
        {
          "type": "mobile",
          "phone": "600000000"
        }
      ],
      "role": "Gerente",
      "notes": "",
      "is_main": true
    }
  ],
  "cnaes": [],
  "provinces_to_work": [],
  "applicant_types_v2": [],
  "actions_v2": [],
  "employees_quantity": null,
  "constitution_date": null,
  "last_year_billing": null,
  "investment_budget": null,
  "project_description": ""
}
```


**Notas de errores específicas de este endpoint:**


- `400`: si se envía `email`, `phone` o `name` no se guarda nada. Son datos de los contactos: van en `contacts`.
- `400`: si un contacto lleva cualquier otra clave (por ejemplo `details`), si se repiten correos o si hay más de un principal.



---


#### Compartir clientes — `POST /api/v2/clients/share/`

**Autenticación:** Token de experto


Petición para compartir clientes con otros gestores. Los contactos de cada cliente se comparten también con los gestores añadidos.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `client_ids` | array[integer] | Sí | Array de ids de clientes a compartir (Obligatorio, formato: 1, 2, 3). |
| `experts` | array[integer] | Sí | Array de ids de experts con los que compartir (Obligatorio, formato: 1, 2, 3). |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/clients/share/' \
  --data '{"client_ids":[3021,3045,3102],"experts":[45,52]}' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "response": "Se han compartido 3 cliente(s) con 2 experto(s) correctamente."
}
```


**Notas de errores específicas de este endpoint:**


- `403`: si quien llama no ve alguno de los clientes de `client_ids`, responde `{"error": "...", "client_ids": [...]}` con esos clientes y no comparte ninguno.



---


#### Eliminar cliente — `DELETE /api/v2/clients/{client_id}/`

**Autenticación:** Token de experto


Petición un cliente en específico.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `client_id` | path | string | Sí | Id del cliente. |


**Ejemplo de petición:**


```bash
curl --request DELETE \
  --url 'https://api.fandit.es/api/v2/clients/3021/' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "Response": "Cliente eliminado correctamente."
}
```


**Notas de errores específicas de este endpoint:**




---


#### Detalle del cliente — `GET /api/v2/clients/{client_id}/`

**Autenticación:** Token de experto


Petición para obtener toda la información de una cliente específico.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `client_id` | path | string | Sí | client_id del cliente a buscar. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/clients/3021/' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "id": 3021,
  "expert_data": {
    "id": 45,
    "name": "María Fernández",
    "email": "maria.fernandez@example.com"
  },
  "experts": [
    45,
    52
  ],
  "public": false,
  "status": 1,
  "platform_data": {
    "id": 2,
    "client": "Marca Ejemplo",
    "slug": "marca-ejemplo"
  },
  "nif": "B12345678",
  "business_name": "Innovatech Soluciones SL",
  "reference": null,
  "notes": null,
  "province": 28,
  "address": "Calle Alcalá 120, 3ºB",
  "postal_code": "28009",
  "location": "Madrid",
  "legal_representative_name": "Carlos Ruiz Gómez",
  "legal_representative_nif": "12345678Z",
  "legal_representation_type": "Administrador único",
  "contacts": [
    {
      "id": 27,
      "name": "Carlos Ruiz Gómez",
      "email": "carlos.ruiz@example.com",
      "phones": [
        {
          "type": "mobile",
          "phone": "600000001"
        }
      ],
      "role": "Administrador",
      "notes": "",
      "is_main": true
    }
  ],
  "cnaes": [
    6201,
    6202
  ],
  "provinces_to_work": [
    28,
    8
  ],
  "applicant_types_v2": [
    1,
    3
  ],
  "actions_v2": [
    1,
    2
  ],
  "employees_quantity": 18,
  "constitution_date": "2015-03-12",
  "last_year_billing": 850000,
  "investment_budget": 120000,
  "project_description": "Digitalización de procesos internos y desarrollo de nueva plataforma de gestión."
}
```


**Notas de errores específicas de este endpoint:**




---


#### Actualizar cliente — `PATCH /api/v2/clients/{client_id}/`

**Autenticación:** Token de experto


Petición para actualizar los datos de un cliente específico. `PUT` también está soportado en esta misma URL y se comporta de forma idéntica a `PATCH` (actualización parcial en ambos casos); se documenta solo `PATCH` porque es el método recomendado.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `client_id` | path | string | Sí | Identificador del cliente a actualizar. |


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `nif` | string | No | NIF/CIF del cliente. |
| `business_name` | string | No | Nombre o razón social del cliente. |
| `public` | boolean | No | Cliente disponible para compartir con otros gestores. |
| `status` | string | No | Estado del usuario. |
| `address` | string | No | Dirección del cliente. |
| `postal_code` | string | No | Codigo postal del cliente. |
| `location` | string | No | Localización del cliente. |
| `legal_representative_name` | string | No | Nombre de representante legal. |
| `legal_representative_nif` | string | No | NIF/CIF de representante legal. |
| `legal_representation_type` | string | No | Tipo de representación legal. |
| `province` | number | No | Provincia de la sede. |
| `cnaes` | array[integer] | No | CNAE(s) del cliente. |
| `provinces_to_work` | array[integer] | No | Provincias de interés del cliente. |
| `applicant_types_v2` | array[integer] | No | Tipo de solicitante. |
| `actions_v2` | array[integer] | No | Acciones a llevar a cabo. |
| `employees_quantity` | number | No | Cantidad de empleados. |
| `constitution_date` | string | No | Fecha de constitución. |
| `last_year_billing` | number | No | Facturación anual. |
| `investment_budget` | number | No | Inversión prevista. |
| `project_description` | string | No | Descripción del proyecto. |


**Ejemplo de petición:**


```bash
curl --request PATCH \
  --url 'https://api.fandit.es/api/v2/clients/3021/' \
  --data '{"business_name":"Innovatech Soluciones SL","public":true,"employees_quantity":22,"last_year_billing":920000,"investment_budget":150000}' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "id": 3021,
  "expert_data": {
    "id": 45,
    "name": "María Fernández",
    "email": "maria.fernandez@example.com"
  },
  "experts": [
    45,
    52
  ],
  "public": true,
  "status": 1,
  "platform_data": {
    "id": 2,
    "client": "Marca Ejemplo",
    "slug": "marca-ejemplo"
  },
  "nif": "B12345678",
  "business_name": "Innovatech Soluciones SL",
  "reference": null,
  "notes": null,
  "province": 28,
  "address": "Calle Alcalá 120, 3ºB",
  "postal_code": "28009",
  "location": "Madrid",
  "legal_representative_name": "Carlos Ruiz Gómez",
  "legal_representative_nif": "12345678Z",
  "legal_representation_type": "Administrador único",
  "contacts": [
    {
      "id": 27,
      "name": "Carlos Ruiz Gómez",
      "email": "carlos.ruiz@example.com",
      "phones": [
        {
          "type": "mobile",
          "phone": "600000001"
        }
      ],
      "role": "Administrador",
      "notes": "",
      "is_main": true
    }
  ],
  "cnaes": [
    6201,
    6202
  ],
  "provinces_to_work": [
    28,
    8
  ],
  "applicant_types_v2": [
    1,
    3
  ],
  "actions_v2": [
    1,
    2
  ],
  "employees_quantity": 22,
  "constitution_date": "2015-03-12",
  "last_year_billing": 920000,
  "investment_budget": 150000,
  "project_description": "Digitalización de procesos internos y desarrollo de nueva plataforma de gestión."
}
```


**Notas de errores específicas de este endpoint:**


- `400`: si se envía `email`, `phone`, `name` o `contacts`. Los contactos del cliente se cambian en `clients/{client_id}/contacts/` y su nombre y sus teléfonos, en `contacts/{contact_id}/`.



---


#### Contactos de un cliente — `GET /api/v2/clients/{client_id}/contacts/`

**Autenticación:** Token de experto


Petición para obtener los contactos asociados a un cliente, con el principal primero.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `client_id` | path | integer | Sí | Identificador del cliente. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/clients/5/contacts/' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "results": [
    {
      "id": 27,
      "name": "Ana López",
      "email": "ana@example.com",
      "phones": [
        {
          "type": "mobile",
          "phone": "600000000"
        }
      ],
      "role": "Gerente",
      "notes": "",
      "is_main": true
    },
    {
      "id": 31,
      "name": "Luis Pérez",
      "email": "luis@example.com",
      "phones": [
        {
          "type": "landline",
          "phone": "910000000"
        }
      ],
      "role": "Administración",
      "notes": "",
      "is_main": false
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**




---


#### Añadir un contacto a un cliente — `POST /api/v2/clients/{client_id}/contacts/`

**Autenticación:** Token de experto


Petición para añadir un contacto a un cliente: uno que ya existe, con contact_id, o uno nuevo, con name y email. Responde 201 con la lista de contactos del cliente.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `client_id` | path | integer | Sí | Identificador del cliente. |


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `contact_id` | integer | No | Id de un contacto que ya existe. Obligatorio si no se envían name y email. |
| `name` | string | No | Nombre del contacto nuevo. Obligatorio sin contact_id. |
| `email` | string | No | Correo electrónico del contacto nuevo. Obligatorio sin contact_id. |
| `phones` | array[object] | No | Lista de teléfonos, cada uno {type, phone}, con type mobile, landline o vacío. Solo para un contacto nuevo. |
| `role` | string | No | Cargo del contacto en el cliente. |
| `notes` | string | No | Notas sobre el contacto en el cliente. |
| `is_main` | boolean | No | Marca el contacto como principal del cliente. |
| `confirm` | boolean | No | Enviar true para repetir la petición cuando la API ha respondido 409 con requires_confirmation. |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/clients/5/contacts/' \
  --data '{"name":"Luis Pérez","email":"luis@example.com","phones":[{"type":"landline","phone":"910000000"}],"role":"Administración"}' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "results": [
    {
      "id": 27,
      "name": "Ana López",
      "email": "ana@example.com",
      "phones": [
        {
          "type": "mobile",
          "phone": "600000000"
        }
      ],
      "role": "Gerente",
      "notes": "",
      "is_main": true
    },
    {
      "id": 31,
      "name": "Luis Pérez",
      "email": "luis@example.com",
      "phones": [
        {
          "type": "landline",
          "phone": "910000000"
        }
      ],
      "role": "Administración",
      "notes": "",
      "is_main": false
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**


- `409`: al enviar name y email, ya existe un contacto con ese correo. Incluye contact_id si el gestor puede ver ese contacto.
- `409` con requires_confirmation: el contacto principal actual tiene usuario y expedientes. No se hace nada hasta repetir la petición con confirm: true. Solo al enviar is_main: true.

```json
{
  "error": "Confirma el cambio de contacto principal.",
  "requires_confirmation": true,
  "confirmation": {
    "previous": {
      "id": 27,
      "name": "Ana López",
      "email": "ana@example.com"
    },
    "workflows": 3
  }
}
```



---


#### Cambiar el contacto principal — `POST /api/v2/clients/{client_id}/contacts/main/`

**Autenticación:** Token de experto


Petición para poner como principal del cliente al contacto con ese correo, que se crea si no existe. Responde 200 con la lista de contactos del cliente. El correo de un contacto no se edita: para cambiar el del cliente se pone otro contacto principal. El anterior sigue asociado al cliente.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `client_id` | path | integer | Sí | Identificador del cliente. |


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `email` | string | Sí | Correo electrónico del contacto. |
| `name` | string | No | Nombre del contacto, si se crea. |
| `phones` | array[object] | No | Lista de teléfonos, cada uno {type, phone}, con type mobile, landline o vacío. Solo si el contacto se crea. |
| `confirm` | boolean | No | Enviar true para repetir la petición cuando la API ha respondido 409 con requires_confirmation. |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/clients/5/contacts/main/' \
  --data '{"email":"luis@example.com","name":"Luis Pérez","phones":[{"type":"landline","phone":"910000000"}]}' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "results": [
    {
      "id": 31,
      "name": "Luis Pérez",
      "email": "luis@example.com",
      "phones": [
        {
          "type": "landline",
          "phone": "910000000"
        }
      ],
      "role": "",
      "notes": "",
      "is_main": true
    },
    {
      "id": 27,
      "name": "Ana López",
      "email": "ana@example.com",
      "phones": [
        {
          "type": "mobile",
          "phone": "600000000"
        }
      ],
      "role": "Gerente",
      "notes": "",
      "is_main": false
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**


- `409` con requires_confirmation: el contacto principal actual tiene usuario y expedientes. No se hace nada hasta repetir la petición con confirm: true.

```json
{
  "error": "Confirma el cambio de contacto principal.",
  "requires_confirmation": true,
  "confirmation": {
    "previous": {
      "id": 27,
      "name": "Ana López",
      "email": "ana@example.com"
    },
    "workflows": 3
  }
}
```



---


#### Actualizar un contacto de un cliente — `PATCH /api/v2/clients/{client_id}/contacts/{contact_id}/`

**Autenticación:** Token de experto


Petición para cambiar el cargo y las notas de un contacto en un cliente, o marcarlo como principal. Solo cambia lo que se envía. Responde 200 con la lista de contactos del cliente.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `client_id` | path | integer | Sí | Identificador del cliente. |
| `contact_id` | path | integer | Sí | Identificador del contacto. |


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `role` | string | No | Cargo del contacto en el cliente. |
| `notes` | string | No | Notas sobre el contacto en el cliente. |
| `is_main` | boolean | No | Solo admite true: marca el contacto como principal del cliente. |
| `confirm` | boolean | No | Enviar true para repetir la petición cuando la API ha respondido 409 con requires_confirmation. |


**Ejemplo de petición:**


```bash
curl --request PATCH \
  --url 'https://api.fandit.es/api/v2/clients/5/contacts/31/' \
  --data '{"role":"Responsable financiero","notes":"Prefiere el correo"}' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "results": [
    {
      "id": 27,
      "name": "Ana López",
      "email": "ana@example.com",
      "phones": [
        {
          "type": "mobile",
          "phone": "600000000"
        }
      ],
      "role": "Gerente",
      "notes": "",
      "is_main": true
    },
    {
      "id": 31,
      "name": "Luis Pérez",
      "email": "luis@example.com",
      "phones": [
        {
          "type": "landline",
          "phone": "910000000"
        }
      ],
      "role": "Responsable financiero",
      "notes": "Prefiere el correo",
      "is_main": false
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**


- `400`: si se envía email, name o phones. El correo no se edita; el nombre y los teléfonos se cambian en contacts/{contact_id}/. También con is_main: false: para cambiar de principal se marca otro contacto.
- `409` con requires_confirmation: el contacto principal actual tiene usuario y expedientes. No se hace nada hasta repetir la petición con confirm: true.

```json
{
  "error": "Confirma el cambio de contacto principal.",
  "requires_confirmation": true,
  "confirmation": {
    "previous": {
      "id": 27,
      "name": "Ana López",
      "email": "ana@example.com"
    },
    "workflows": 3
  }
}
```



---


#### Quitar un contacto de un cliente — `DELETE /api/v2/clients/{client_id}/contacts/{contact_id}/`

**Autenticación:** Token de experto


Petición para quitar un contacto de un cliente. El contacto se conserva. Responde 204 sin contenido. Si era el principal, el cliente se queda sin contacto principal.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `client_id` | path | integer | Sí | Identificador del cliente. |
| `contact_id` | path | integer | Sí | Identificador del contacto. |
| `confirm` | query | boolean | No | Enviar true para repetir la petición cuando la API ha respondido 409 con requires_confirmation. |


**Ejemplo de petición:**


```bash
curl --request DELETE \
  --url 'https://api.fandit.es/api/v2/clients/5/contacts/31/' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


`204` sin contenido.


**Notas de errores específicas de este endpoint:**


- `409` con requires_confirmation: el contacto principal actual tiene usuario y expedientes. No se hace nada hasta repetir la petición con ?confirm=true.

```json
{
  "error": "Confirma el cambio de contacto principal.",
  "requires_confirmation": true,
  "confirmation": {
    "previous": {
      "id": 27,
      "name": "Ana López",
      "email": "ana@example.com"
    },
    "workflows": 3
  }
}
```



---


### Contactos

#### Listado de contactos — `GET /api/v2/contacts/`

**Autenticación:** Token de experto


Petición paginada para obtener los contactos que puede ver el gestor, con lo último modificado primero. counts trae cuántos contactos hay por origen con la búsqueda y la plataforma aplicadas.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `page` | query | integer | No | Página del listado a visualizar. Por defecto, 1. |
| `page_size` | query | integer | No | Tamaño de la paginación. Por defecto 25, máximo 100. |
| `search` | query | string | No | Texto a buscar en el nombre y el correo del contacto, en sus clientes (razón social y NIF) y en los formularios que ha enviado (empresa y convocatoria). |
| `origin` | query | string | No | Origen del contacto: clients (asociado a un cliente), forms (formulario de captación), requests (solicitud entrante) o manual (creado a mano). |
| `platform` | query | string | No | partner para la marca blanca o el slug de una marca gris. Sin este parámetro devuelve los de todas. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/contacts/' \
  --get \
  --data-urlencode 'page=1' \
  --data-urlencode 'page_size=25' \
  --data-urlencode 'search=ana' \
  --data-urlencode 'origin=clients' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "counts": {
    "all": 1,
    "clients": 1,
    "forms": 0,
    "requests": 0,
    "manual": 1
  },
  "results": [
    {
      "id": 27,
      "email": "ana@example.com",
      "name": "Ana López",
      "phones": [
        {
          "type": "mobile",
          "phone": "600000000"
        }
      ],
      "company": "",
      "is_new": false,
      "origins": {
        "clients": [
          {
            "id": 5,
            "name": "Empresa SL"
          }
        ],
        "funds": [],
        "requests": [],
        "created_by": {
          "id": 3,
          "name": "Gestor"
        }
      },
      "expert": {
        "id": 3,
        "name": "Gestor"
      },
      "platform": null,
      "created_at": "2026-12-16T10:00:00+01:00",
      "updated_at": "2026-12-16T10:00:00+01:00"
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**




---


#### Crear contacto — `POST /api/v2/contacts/`

**Autenticación:** Token de experto


Petición para crear un contacto y, si se envía client_id, asociarlo a un cliente. Responde 201 con la ficha del contacto.


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `name` | string | Sí | Nombre del contacto. |
| `email` | string | Sí | Correo electrónico del contacto. |
| `phones` | array[object] | No | Lista de teléfonos, cada uno {type, phone}, con type mobile, landline o vacío. |
| `platform_id` | integer | No | Id de la marca gris del contacto. Con client_id, el contacto toma la marca del cliente. |
| `client_id` | integer | No | Id del cliente al que asociar el contacto. |
| `role` | string | No | Cargo del contacto en el cliente. Solo con client_id. |
| `notes` | string | No | Notas sobre el contacto en el cliente. Solo con client_id. |
| `is_main` | boolean | No | Marca el contacto como principal del cliente. Solo con client_id. |
| `confirm` | boolean | No | Enviar true para repetir la petición cuando la API ha respondido 409 con requires_confirmation. |


**Ejemplo de petición:**


```bash
curl --request POST \
  --url 'https://api.fandit.es/api/v2/contacts/' \
  --data '{"name":"Ana López","email":"ana@example.com","phones":[{"type":"mobile","phone":"600000000"}],"client_id":5,"role":"Gerente","is_main":true}' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "id": 27,
  "email": "ana@example.com",
  "name": "Ana López",
  "phones": [
    {
      "type": "mobile",
      "phone": "600000000"
    }
  ],
  "company": "",
  "is_new": false,
  "origins": {
    "clients": [
      {
        "id": 5,
        "name": "Empresa SL"
      }
    ],
    "funds": [],
    "requests": [],
    "created_by": {
      "id": 3,
      "name": "Gestor"
    }
  },
  "expert": {
    "id": 3,
    "name": "Gestor"
  },
  "platform": null,
  "created_at": "2026-12-16T10:00:00+01:00",
  "updated_at": "2026-12-16T10:00:00+01:00",
  "permissions": {
    "can_edit": true,
    "can_share": true,
    "can_assign": false
  },
  "shared_with": [],
  "clients": [
    {
      "id": 5,
      "name": "Empresa SL",
      "nif": "B00000000",
      "role": "Gerente",
      "notes": "",
      "is_main": true
    }
  ],
  "submissions": []
}
```


**Notas de errores específicas de este endpoint:**


- `409`: ya existe un contacto con ese correo. Incluye contact_id si el gestor puede ver ese contacto.
- `409` con requires_confirmation: el contacto principal actual tiene usuario y expedientes. No se hace nada hasta repetir la petición con confirm: true. Solo al enviar client_id con is_main: true.

```json
{
  "error": "Confirma el cambio de contacto principal.",
  "requires_confirmation": true,
  "confirmation": {
    "previous": {
      "id": 27,
      "name": "Ana López",
      "email": "ana@example.com"
    },
    "workflows": 3
  }
}
```



---


#### Detalle del contacto — `GET /api/v2/contacts/{contact_id}/`

**Autenticación:** Token de experto


Petición para obtener la ficha de un contacto, con sus clientes y los formularios que ha enviado.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `contact_id` | path | integer | Sí | Identificador del contacto. |


**Ejemplo de petición:**


```bash
curl --request GET \
  --url 'https://api.fandit.es/api/v2/contacts/27/' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "id": 27,
  "email": "ana@example.com",
  "name": "Ana López",
  "phones": [
    {
      "type": "mobile",
      "phone": "600000000"
    }
  ],
  "company": "Empresa SL",
  "is_new": false,
  "origins": {
    "clients": [
      {
        "id": 5,
        "name": "Empresa SL"
      }
    ],
    "funds": [
      {
        "id": 1204,
        "title": "Kit Digital Segmento III"
      }
    ],
    "requests": [],
    "created_by": {
      "id": 3,
      "name": "Gestor"
    }
  },
  "expert": {
    "id": 3,
    "name": "Gestor"
  },
  "platform": null,
  "created_at": "2026-12-16T10:00:00+01:00",
  "updated_at": "2026-12-16T10:00:00+01:00",
  "permissions": {
    "can_edit": true,
    "can_share": true,
    "can_assign": false
  },
  "shared_with": [],
  "clients": [
    {
      "id": 5,
      "name": "Empresa SL",
      "nif": "B00000000",
      "role": "Gerente",
      "notes": "",
      "is_main": true
    }
  ],
  "submissions": [
    {
      "id": 88,
      "type": "capture",
      "channel": "email",
      "channel_label": "Correo",
      "fund": {
        "id": 1204,
        "title": "Kit Digital Segmento III",
        "summary": "Autónomos, Microempresas"
      },
      "submitted_at": "2026-12-16T09:30:00+01:00",
      "fit": "yes",
      "fit_label": "Encaja",
      "fit_reason": "",
      "company": "Empresa SL",
      "locality": "Madrid",
      "phone": "600000000",
      "answers": [
        {
          "question": "¿Cuántos empleados tiene la empresa?",
          "answer": "De 0 a 2"
        }
      ],
      "archived": false
    }
  ]
}
```


**Notas de errores específicas de este endpoint:**


- `404`: el contacto no existe o el gestor no puede verlo.



---


#### Actualizar contacto — `PATCH /api/v2/contacts/{contact_id}/`

**Autenticación:** Token de experto


Petición para actualizar el nombre y los teléfonos de un contacto. Solo cambia lo que se envía.


**Parámetros:**


| Nombre | Ubicación | Tipo | Obligatorio | Descripción |
|---|---|---|---|---|
| `contact_id` | path | integer | Sí | Identificador del contacto. |


**Cuerpo de la petición (JSON):**


| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `name` | string | No | Nombre del contacto. |
| `phones` | array[object] | No | Lista de teléfonos, cada uno {type, phone}, con type mobile, landline o vacío. Sustituye la lista entera. |


**Ejemplo de petición:**


```bash
curl --request PATCH \
  --url 'https://api.fandit.es/api/v2/contacts/27/' \
  --data '{"name":"Ana López García","phones":[{"type":"landline","phone":"910000000"}]}' \
  --header 'Authorization: ExpertToken TU_EXPERT_TOKEN'
```


**Ejemplo de respuesta:**


```json
{
  "id": 27,
  "email": "ana@example.com",
  "name": "Ana López García",
  "phones": [
    {
      "type": "landline",
      "phone": "910000000"
    }
  ],
  "company": "",
  "is_new": false,
  "origins": {
    "clients": [
      {
        "id": 5,
        "name": "Empresa SL"
      }
    ],
    "funds": [],
    "requests": [],
    "created_by": {
      "id": 3,
      "name": "Gestor"
    }
  },
  "expert": {
    "id": 3,
    "name": "Gestor"
  },
  "platform": null,
  "created_at": "2026-12-16T10:00:00+01:00",
  "updated_at": "2026-12-16T12:15:00+01:00",
  "permissions": {
    "can_edit": true,
    "can_share": true,
    "can_assign": false
  },
  "shared_with": [],
  "clients": [
    {
      "id": 5,
      "name": "Empresa SL",
      "nif": "B00000000",
      "role": "Gerente",
      "notes": "",
      "is_main": true
    }
  ],
  "submissions": []
}
```


**Notas de errores específicas de este endpoint:**


- `400`: si se envía email, role, notes o is_main. El correo de un contacto no se edita; el cargo, las notas y el principal se cambian en clients/{client_id}/contacts/{contact_id}/.



---


## Apéndice: qué endpoint usar según la necesidad

| Si se necesita... | Usar |
|---|---|
| Traducir un filtro en texto libre a un id numérico | `GET /search-filters/` (trae el `param_name` de cada categoría; o dejar que `GET /funds/` lo infiera vía `search_by_vectorized_text`) |
| Filtrar por un grupo temático de acciones | `GET /search-filters/?categories=actions_v2,action_groups` y enviar en `actions_v2` los ids de las acciones con ese `group_id` |
| Buscar convocatorias desde una fecha hasta hoy | `GET /funds/` con `start_date` **y** `end_date` = hoy (solo `start_date` filtra un único día) |
| Explorar o filtrar el catálogo general de convocatorias abiertas | `GET /funds/` |
| Ver el detalle completo de una convocatoria activa concreta | `GET /fund-details/{identifier}/` (id o slug) |
| Ver convocatorias ya resueltas / con concesiones publicadas | `GET /funds/` con `with_concessions: true` en `requestData` |
| Ver qué ayudas ha recibido una empresa concreta (por CIF) | `GET /funds/concessions/beneficiaries-by-cif/` con `nif` |
| Ver quién recibió una convocatoria concreta | `GET /funds/concessions/beneficiaries/` con `fund_id`/`fund_slug` |
| Saber cuánto ha recibido una empresa en régimen de mínimis | `POST /fund-minimis-by-nif/` con `nif` (decide los errores por `code`; solo `200` con `[]` es «sin mínimis») |
| Ver la normativa/documentación legal de una convocatoria | `GET /funds/fund-normative/{id}/` |
| Saber cómo se evalúan las solicitudes | `GET /funds/fund-evaluation/{id}/` |
| Ver convocatorias relacionadas (otras ediciones de la misma ayuda) | `GET /funds/fund-related/{id}/`, o `GET /funds/` con `with_related_funds: true` para listar solo las que tienen |
| Enlazar una convocatoria en tu web o tu producto | El campo `url` de la respuesta, sin construir la URL a mano |
| Saber qué documentación hay que aportar | `GET /funds/fund-required-documents/{id}/` |
| Responder una pregunta abierta sobre una convocatoria concreta | `POST /funds/chatbot/` |
| Evaluar estrategia / probabilidad de éxito de una solicitud | Combinar `fund-evaluation` **+** `fund-required-documents`, no solo el detalle |
| Ver, añadir, quitar o elegir el principal de los contactos de un cliente | `clients/{client_id}/contacts/` (el nombre y los teléfonos, en `contacts/{contact_id}/`) |
| Cambiar el correo de un cliente | `POST /clients/{client_id}/contacts/main/` con el correo nuevo: el de un contacto no se edita |
| Gestionar usuarios, clientes, contactos o expedientes | Bloques correspondientes con **token de experto** |

