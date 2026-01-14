# ASCII Styles Reference

Guía de estilos para renderizar diagramas en ASCII.

## Estilos Disponibles

| Estilo | Comando | Descripción |
|--------|---------|-------------|
| `detallado` | `/diagram style detallado` | **Default**. Unicode boxes con labels en conexiones |
| `unicode` | `/diagram style unicode` | Unicode boxes, sin labels en conexiones |
| `clasico` | `/diagram style clasico` | ASCII puro (+, -, \|), máxima compatibilidad |
| `compacto` | `/diagram style compacto` | Una línea, ideal para diagramas simples |

---

## 1. Estilo Detallado (Default)

El más completo. Muestra boxes con Unicode y labels en las conexiones.

### Características
- Boxes con esquinas redondeadas Unicode
- Labels de conexiones visibles
- Notas y anotaciones incluidas
- Mejor para documentación y revisión

### Ejemplo

```
┌────────┐  1. Request   ┌──────────┐  2. Process   ┌─────────┐
│ Client │──────────────▶│ Gateway  │──────────────▶│ Service │
└────────┘               └──────────┘               └─────────┘
                               │
                               │ 3. Query
                               ▼
                         ╭──────────╮
                         │    DB    │
                         ╰──────────╯
```

### Símbolos Utilizados

| Elemento | Símbolo |
|----------|---------|
| Esquina superior izq | `┌` |
| Esquina superior der | `┐` |
| Esquina inferior izq | `└` |
| Esquina inferior der | `┘` |
| Línea horizontal | `─` |
| Línea vertical | `│` |
| Flecha derecha | `▶` |
| Flecha izquierda | `◀` |
| Flecha abajo | `▼` |
| Flecha arriba | `▲` |
| Database superior | `╭` `╮` |
| Database inferior | `╰` `╯` |

---

## 2. Estilo Unicode

Similar al detallado pero sin labels en las conexiones. Más limpio visualmente.

### Características
- Boxes Unicode
- Conexiones limpias sin texto
- Ideal para diagramas grandes
- Buena legibilidad

### Ejemplo

```
┌────────┐     ┌──────────┐     ┌─────────┐
│ Client │────▶│ Gateway  │────▶│ Service │
└────────┘     └──────────┘     └─────────┘
                    │
                    ▼
              ╭──────────╮
              │    DB    │
              ╰──────────╯
```

---

## 3. Estilo Clásico

ASCII puro para máxima compatibilidad. Funciona en cualquier terminal o editor.

### Características
- Solo caracteres ASCII estándar
- Compatible con cualquier sistema
- Fácil de copiar/pegar
- Funciona en monospace fonts básicas

### Ejemplo

```
+--------+     +----------+     +---------+
| Client |---->| Gateway  |---->| Service |
+--------+     +----------+     +---------+
                    |
                    v
               +----------+
               |    DB    |
               +----------+
```

### Símbolos Utilizados

| Elemento | Símbolo |
|----------|---------|
| Esquinas | `+` |
| Línea horizontal | `-` |
| Línea vertical | `\|` |
| Flecha derecha | `>` |
| Flecha izquierda | `<` |
| Flecha abajo | `v` |
| Flecha arriba | `^` |

---

## 4. Estilo Compacto

Una línea para diagramas simples. Ideal para flujos lineales.

### Características
- Mínimo espacio
- Una sola línea
- Rápido de leer
- Para flujos simples

### Ejemplo

```
Client → Gateway → Service → DB
```

### Con ramificaciones

```
Client → Gateway ─┬─→ Service A → DB-A
                  └─→ Service B → DB-B
```

### Símbolos Utilizados

| Elemento | Símbolo |
|----------|---------|
| Conexión | `→` |
| Bifurcación | `─┬─` |
| Continuación | `└─` |

---

## Símbolos por Tipo de Nodo

### Estilo Detallado/Unicode

| Tipo | Representación |
|------|----------------|
| `actor` | `┌──────┐`<br>`│ User │`<br>`└──────┘` |
| `component` | `┌───────────┐`<br>`│ Component │`<br>`└───────────┘` |
| `service` | `┌═══════════┐`<br>`║  Service  ║`<br>`└═══════════┘` |
| `database` | `╭───────────╮`<br>`│ Database  │`<br>`╰───────────╯` |
| `queue` | `≋≋≋≋≋≋≋≋≋≋≋`<br>`≋  Queue   ≋`<br>`≋≋≋≋≋≋≋≋≋≋≋` |
| `external` | `┌╌╌╌╌╌╌╌╌╌╌╌┐`<br>`╎ External  ╎`<br>`└╌╌╌╌╌╌╌╌╌╌╌┘` |
| `decision` | `    ◇`<br>`   ╱ ╲`<br>`  ◇   ◇`<br>`   ╲ ╱`<br>`    ◇` |

### Estilo Clásico

| Tipo | Representación |
|------|----------------|
| `actor` | `+------+`<br>`\| User \|`<br>`+------+` |
| `component` | `+-----------+`<br>`\| Component \|`<br>`+-----------+` |
| `service` | `+===========+`<br>`\|  Service  \|`<br>`+===========+` |
| `database` | `/----------\\`<br>`\| Database \|`<br>`\\----------/` |
| `queue` | `~~~~~~~~~~~~`<br>`~  Queue   ~`<br>`~~~~~~~~~~~~` |
| `external` | `+- - - - - -+`<br>`: External  :`<br>`+- - - - - -+` |
| `decision` | `    /\\`<br>`   /  \\`<br>`  / ?? \\`<br>`  \\    /`<br>`   \\  /`<br>`    \\/` |

---

## Símbolos de Conexiones

### Por Tipo de Conexión

| Tipo | Detallado/Unicode | Clásico | Compacto |
|------|-------------------|---------|----------|
| `sync` | `───▶` | `---->` | `→` |
| `async` | `- - ▶` | `- - >` | `⇢` |
| `return` | `◀───` | `<----` | `←` |
| `bidirectional` | `◀──▶` | `<-->` | `↔` |
| `dependency` | `───▷` | `----D` | `⊳` |
| `association` | `────` | `----` | `─` |

### Direcciones

| Dirección | Detallado | Clásico |
|-----------|-----------|---------|
| Derecha | `▶` | `>` |
| Izquierda | `◀` | `<` |
| Abajo | `▼` | `v` |
| Arriba | `▲` | `^` |

---

## Grupos (Contenedores)

### Estilo Detallado/Unicode

```
┌─────────────────────────────────┐
│ Backend Services                │
│                                 │
│  ┌─────────┐     ┌─────────┐   │
│  │ Svc A   │────▶│ Svc B   │   │
│  └─────────┘     └─────────┘   │
│                                 │
└─────────────────────────────────┘
```

### Estilo Clásico

```
+--------------------------------+
| Backend Services               |
|                                |
|  +---------+     +---------+   |
|  | Svc A   |---->| Svc B   |   |
|  +---------+     +---------+   |
|                                |
+--------------------------------+
```

---

## Notas y Anotaciones

### Estilo Detallado

```
┌─────────┐
│ Service │ (Rate limit: 100/min)
└─────────┘
```

### Con nota multilínea

```
┌─────────┐
│ Service │ ┌──────────────────┐
└─────────┘ │ Note: This is a  │
            │ critical service │
            └──────────────────┘
```

---

## Consejos de Renderizado

### Ancho de Boxes
- Mínimo: label + 2 espacios de padding
- Máximo: 20 caracteres (truncar con `...`)

### Espaciado
- Entre nodos horizontales: 5 caracteres
- Entre nodos verticales: 2 líneas
- Dentro de grupos: 2 caracteres de margen

### Alineación
- Centrar labels dentro de boxes
- Alinear flechas al centro del box

### Orden de Renderizado
1. Calcular dimensiones de todos los nodos
2. Determinar layout (horizontal/vertical según tipo)
3. Dibujar grupos primero (background)
4. Dibujar nodos
5. Dibujar conexiones
6. Añadir labels y notas

---

## Cambiar Estilo en Sesión

```
Usuario: /diagram style compacto

Claude: Estilo cambiado a: compacto

        Client → Gateway → Service → DB

        ¿Prefieres otro estilo?
```

El estilo se mantiene durante la sesión actual.
