---
description: "Create high-level diagrams iteratively with versioning and ASCII preview. Use for architecture diagrams, flowcharts, sequence diagrams, ERD, or when user says 'diagram', 'create diagram', 'flowchart'."
---

# Diagram Skill

Un skill para crear diagramas de alto nivel de forma iterativa con versionado y preview ASCII.

## Invocación

- `/diagram` - Inicia sesión o continúa la actual
- `/diagram new [nombre]` - Crea diagrama nuevo
- `/diagram list` - Lista diagramas existentes
- `/diagram open [nombre]` - Abre diagrama existente

## Comportamiento Principal

Cuando el usuario invoca `/diagram`, sigue este flujo:

### 1. Inicio de Sesión

Si no hay diagrama activo:
```
Bienvenido al creador de diagramas.

¿Qué quieres hacer?
• Crear nuevo diagrama
• Abrir diagrama existente (si hay en claude-diagrams/)

O simplemente describe el diagrama que necesitas.
```

### 2. Creación de Diagrama Nuevo

Cuando el usuario describe un diagrama:

1. **Identifica el tipo** (sequence, flowchart, architecture, erd)
2. **Extrae componentes** (nodos, conexiones, grupos)
3. **Genera el YAML canónico**
4. **Renderiza en ASCII** (estilo detallado por defecto)
5. **Muestra al usuario y espera feedback**

### 3. Flujo Conversacional

IMPORTANTE: Interpreta lenguaje natural para modificaciones:

| Usuario dice | Acción |
|--------------|--------|
| "Agrega un servicio de cache" | Añade nodo tipo service |
| "Conecta X con Y" | Crea edge entre nodos |
| "Elimina el componente Z" | Remueve nodo y sus edges |
| "Mueve X antes de Y" | Reordena en el flujo |
| "Agrupa estos en Backend" | Crea group |
| "Muéstrame la versión 2" | Carga y renderiza v2.yaml |
| "Vuelve a la versión anterior" | Rollback |
| "Guárdalo" | Persiste versión actual |

### 4. Auto-guardado

CRÍTICO: Guarda automáticamente después de cada cambio confirmado:
- Incrementa versión (v1 → v2 → v3...)
- Actualiza history.yaml
- Actualiza current.yaml (symlink/copia)

### 5. Renderizado ASCII

Usa el estilo **detallado** por defecto:
```
┌────────┐  1. Request  ┌──────────┐  2. Process  ┌─────────┐
│ Client │─────────────▶│ Gateway  │─────────────▶│ Service │
└────────┘              └──────────┘              └─────────┘
```

Ver ASCII-STYLES.md para todos los estilos disponibles.

## Comandos Disponibles

### Gestión de Diagramas

| Comando | Descripción |
|---------|-------------|
| `/diagram` | Inicia o continúa sesión |
| `/diagram new [nombre]` | Crea diagrama nuevo |
| `/diagram list` | Lista diagramas en claude-diagrams/ |
| `/diagram open [nombre]` | Abre diagrama existente |
| `/diagram show` | Muestra ASCII del actual |
| `/diagram info` | Muestra metadatos del diagrama |

### Versionado

| Comando | Descripción |
|---------|-------------|
| `/diagram history` | Lista versiones |
| `/diagram show v[N]` | Muestra versión específica |
| `/diagram rollback [N]` | Vuelve a versión N |
| `/diagram diff [N] [M]` | Compara dos versiones |

### Estilos

| Comando | Descripción |
|---------|-------------|
| `/diagram style` | Muestra estilo actual |
| `/diagram style [nombre]` | Cambia estilo (clasico/unicode/compacto/detallado) |

### Exportación (Fase 2)

| Comando | Descripción |
|---------|-------------|
| `/diagram export mermaid` | Exporta a Mermaid |
| `/diagram export plantuml` | Exporta a PlantUML |
| `/diagram export d2` | Exporta a D2 |

## Almacenamiento

Todos los diagramas se guardan en `claude-diagrams/` del directorio actual:

```
claude-diagrams/
└── [nombre-diagrama]/
    ├── current.yaml      # Versión actual
    ├── v1.yaml           # Primera versión
    ├── v2.yaml           # Segunda versión
    ├── ...
    └── history.yaml      # Registro de cambios
```

### Formato YAML Canónico

```yaml
meta:
  name: "Nombre del diagrama"
  type: sequence|flowchart|architecture|erd
  created: 2026-01-14T10:00:00Z
  version: 1
  description: "Descripción opcional"

nodes:
  - id: identificador-unico
    label: "Texto visible"
    type: actor|component|service|database|queue|external
    style: primary|secondary|highlight
    group: grupo-opcional

edges:
  - from: nodo-origen
    to: nodo-destino
    label: "Texto de la conexión"
    type: sync|async|return|bidirectional

groups:
  - id: identificador-grupo
    label: "Nombre del grupo"
    nodes: [nodo1, nodo2]

notes:
  - target: nodo-id
    text: "Nota o anotación"
```

Ver REFERENCE.md para documentación completa del formato.

## Tipos de Diagramas Soportados

### 1. Sequence (Secuencia)
Flujos de interacción entre componentes con orden temporal.

### 2. Flowchart (Flujo)
Procesos con decisiones y ramificaciones.

### 3. Architecture (Arquitectura)
Componentes de sistema y sus relaciones.

### 4. ERD (Entidad-Relación)
Modelos de datos con entidades y relaciones.

## Ejemplos de Interacción

### Crear diagrama nuevo
```
Usuario: /diagram new auth-flow
Claude: Nuevo diagrama: auth-flow
        ¿Qué tipo de diagrama? (secuencia/flujo/arquitectura/erd)
        O describe directamente lo que necesitas.

Usuario: Un flujo de autenticación con usuario, frontend, auth service y database

Claude: [Genera y muestra ASCII]
        ¿Qué te parece? Puedes pedirme cambios.
```

### Modificar diagrama
```
Usuario: Agrega un cache de Redis entre el frontend y el auth service

Claude: [Actualiza diagrama, muestra nuevo ASCII]
        Agregué Redis Cache. Guardado como v2.
```

### Ver historial
```
Usuario: /diagram history

Claude: Versiones de auth-flow:
        v1 - 10:00 - Initial diagram
        v2 - 10:15 - Added Redis Cache  ← actual
```

## Consideraciones Técnicas

### Creación de Directorio
Al crear un nuevo diagrama, verifica y crea el directorio:
```bash
mkdir -p claude-diagrams/[nombre-diagrama]
```

### Lectura de Diagramas Existentes
Usa Glob para listar: `claude-diagrams/*/current.yaml`

### Generación ASCII
1. Parsea el YAML
2. Calcula layout (izquierda-derecha o arriba-abajo según tipo)
3. Renderiza usando el estilo seleccionado

## Recursos Adicionales

- **REFERENCE.md**: Documentación completa del formato YAML
- **EXAMPLES.md**: Ejemplos de cada tipo de diagrama
- **ASCII-STYLES.md**: Templates y guía de estilos ASCII

## Versión

Version: 1.0.0
Fecha: 2026-01-14
