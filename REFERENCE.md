# Diagram Reference

Documentación completa del formato YAML canónico y tipos soportados.

## Estructura del Archivo YAML

```yaml
meta:
  name: string           # Nombre del diagrama (requerido)
  type: string           # Tipo: sequence|flowchart|architecture|erd (requerido)
  created: datetime      # Fecha de creación ISO 8601
  version: integer       # Número de versión
  description: string    # Descripción opcional
  author: string         # Autor opcional

nodes: []                # Lista de nodos
edges: []                # Lista de conexiones
groups: []               # Lista de agrupaciones (opcional)
notes: []                # Lista de anotaciones (opcional)
```

## Tipos de Diagramas

### sequence
Diagramas de secuencia para flujos temporales entre componentes.
- Layout: izquierda a derecha o arriba a abajo
- Enfoque: orden de interacciones
- Edges numerados por defecto

### flowchart
Diagramas de flujo con decisiones y ramificaciones.
- Layout: arriba a abajo
- Soporta nodos de decisión (diamond)
- Múltiples rutas posibles

### architecture
Diagramas de arquitectura de sistemas.
- Layout: flexible, con grupos
- Enfoque: componentes y sus relaciones
- Ideal para microservicios, cloud, etc.

### erd
Diagramas entidad-relación para modelado de datos.
- Layout: flexible
- Nodos representan entidades
- Edges representan relaciones con cardinalidad

## Nodos

### Estructura de un Nodo

```yaml
nodes:
  - id: string          # Identificador único (requerido, slug-format)
    label: string       # Texto a mostrar (requerido)
    type: string        # Tipo de nodo (requerido)
    style: string       # Estilo visual (opcional)
    group: string       # ID del grupo al que pertenece (opcional)
    properties: {}      # Propiedades adicionales (opcional)
```

### Tipos de Nodos

| Tipo | Uso | ASCII Representación |
|------|-----|---------------------|
| `actor` | Usuarios, personas, sistemas externos que inician | Stick figure o box simple |
| `component` | Aplicaciones, módulos, componentes de software | Box estándar |
| `service` | APIs, microservicios, servicios web | Box con borde doble |
| `database` | Bases de datos, almacenamiento | Cylinder (cilindro) |
| `queue` | Colas de mensajes, buffers | Box con ondas |
| `external` | Servicios externos, terceros | Box con borde punteado |
| `decision` | Puntos de decisión (flowchart) | Diamante |
| `process` | Procesos, acciones | Box redondeado |
| `entity` | Entidades de datos (ERD) | Box con título |

### Estilos de Nodos

| Estilo | Uso |
|--------|-----|
| `primary` | Componente principal, destacado |
| `secondary` | Componente secundario |
| `highlight` | Resaltado especial (nuevo, importante) |
| `dimmed` | Menos prominente |

### Propiedades Especiales por Tipo

**Para `entity` (ERD):**
```yaml
- id: users
  label: "Users"
  type: entity
  properties:
    attributes:
      - name: id
        type: uuid
        primary: true
      - name: email
        type: string
        unique: true
      - name: created_at
        type: timestamp
```

**Para `decision` (Flowchart):**
```yaml
- id: is-valid
  label: "Is Valid?"
  type: decision
```

## Edges (Conexiones)

### Estructura de un Edge

```yaml
edges:
  - from: string        # ID del nodo origen (requerido)
    to: string          # ID del nodo destino (requerido)
    label: string       # Texto de la conexión (opcional)
    type: string        # Tipo de conexión (opcional, default: sync)
    order: integer      # Orden en secuencias (opcional)
    properties: {}      # Propiedades adicionales (opcional)
```

### Tipos de Conexiones

| Tipo | ASCII | Descripción |
|------|-------|-------------|
| `sync` | `───▶` | Llamada síncrona, espera respuesta |
| `async` | `- - ▶` | Llamada asíncrona, no espera |
| `return` | `◀───` | Respuesta/retorno |
| `bidirectional` | `◀──▶` | Comunicación bidireccional |
| `dependency` | `───▷` | Dependencia (flecha hueca) |
| `association` | `────` | Asociación simple (sin flecha) |

### Propiedades Especiales para ERD

```yaml
edges:
  - from: users
    to: orders
    type: association
    properties:
      cardinality: "1:N"      # 1:1, 1:N, N:M
      from_label: "1"
      to_label: "*"
```

## Groups (Agrupaciones)

### Estructura de un Grupo

```yaml
groups:
  - id: string          # Identificador único (requerido)
    label: string       # Nombre del grupo (requerido)
    nodes: []           # Lista de IDs de nodos (requerido)
    style: string       # Estilo del grupo (opcional)
```

### Ejemplo

```yaml
groups:
  - id: backend
    label: "Backend Services"
    nodes: [auth-service, user-service, db]
    style: dashed

  - id: frontend
    label: "Frontend"
    nodes: [web-app, mobile-app]
```

### Representación ASCII de Grupos

```
┌─────────────────────────────────────┐
│ Backend Services                    │
│  ┌────────────┐   ┌──────────────┐  │
│  │ Auth Svc   │──▶│ User Svc     │  │
│  └────────────┘   └──────────────┘  │
│         │                │          │
│         └───────┬────────┘          │
│                 ▼                   │
│          ┌──────────┐               │
│          │    DB    │               │
│          └──────────┘               │
└─────────────────────────────────────┘
```

## Notes (Anotaciones)

### Estructura de una Nota

```yaml
notes:
  - target: string      # ID del nodo o edge (requerido)
    text: string        # Texto de la nota (requerido)
    position: string    # Posición: top|bottom|left|right (opcional)
```

### Ejemplo

```yaml
notes:
  - target: auth-service
    text: "Rate limited: 100 req/min"
    position: bottom

  - target: db
    text: "PostgreSQL 15"
```

## History.yaml

Registro de versiones del diagrama:

```yaml
versions:
  - version: 1
    timestamp: 2026-01-14T10:00:00Z
    message: "Initial diagram"

  - version: 2
    timestamp: 2026-01-14T10:15:00Z
    message: "Added cache layer"

  - version: 3
    timestamp: 2026-01-14T10:30:00Z
    message: "Simplified DB connections"

current: 3
```

## Convenciones de Nombrado

### IDs de Nodos
- Usar kebab-case: `auth-service`, `users-db`
- Descriptivos pero cortos
- Sin espacios ni caracteres especiales

### Labels
- Pueden incluir espacios y caracteres especiales
- Mantener concisos para mejor visualización ASCII

### Nombres de Diagramas
- kebab-case: `auth-flow`, `system-architecture`
- Descriptivos del contenido

## Validación

Un diagrama válido debe cumplir:

1. **Meta requerida**: `name` y `type` obligatorios
2. **Nodos únicos**: Cada `id` de nodo debe ser único
3. **Edges válidos**: `from` y `to` deben referenciar nodos existentes
4. **Groups válidos**: Nodos en `nodes` deben existir
5. **Notes válidas**: `target` debe referenciar nodo o edge existente

## Transformación a Otros Formatos

### A Mermaid

```yaml
# YAML
nodes:
  - id: a
    label: "Service A"
edges:
  - from: a
    to: b
    label: "calls"
```

```mermaid
graph LR
    a[Service A] -->|calls| b[Service B]
```

### A PlantUML

```plantuml
@startuml
component "Service A" as a
component "Service B" as b
a --> b : calls
@enduml
```

### A D2

```d2
a: Service A
b: Service B
a -> b: calls
```

## Ejemplos Completos

Ver EXAMPLES.md para diagramas completos de cada tipo.
