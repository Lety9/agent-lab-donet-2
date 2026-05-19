# Instrucciones para agentes de GitHub Copilot

Este repositorio contiene una aplicación web Blazor WebAssembly llamada `Soc Ops`.
Su código principal está en `SocOps/` y el objetivo es mantener y mejorar un juego social de bingo para eventos en persona.

## Qué hace este proyecto
- Es una app Blazor WebAssembly que se ejecuta desde `SocOps/SocOps.csproj`.
- El juego presenta un tablero de bingo social cuya lógica está en servicios y modelos.
- La UI está construida con componentes Razor reutilizables.

## Comandos principales
- Ejecutar la app: `cd SocOps && dotnet run`
- Compilar el proyecto: `cd SocOps && dotnet build`

## Estructura clave
- `SocOps/Program.cs`: inicialización de Blazor WebAssembly y registro de servicios.
- `SocOps/App.razor`: punto de entrada de la aplicación.
- `SocOps/Components/`: componentes del tablero, modal y pantalla de juego.
- `SocOps/Pages/`: páginas de navegación y contenido.
- `SocOps/Services/`: lógica de juego y estado compartido.
- `SocOps/Models/`: modelos de datos del bingo.
- `SocOps/Data/Questions.cs`: preguntas usadas en el juego.
- `SocOps/wwwroot/css/app.css`: estilos globales de la app.

## Directrices de edición
- Haz cambios en el proyecto principal `SocOps/`, no en las carpetas `.solutions/` de ejemplo.
- Para UI, trabaja en componentes Razor y en el CSS de `wwwroot/css/app.css`.
- Para la lógica del juego, actualiza `Services/` y `Models/` sin romper la experiencia existente.
- Usa patrones de Blazor: componentes `@code`, inyección de servicios, y vinculación de datos.

## Referencias y documentación
- Lee `README.md` y `README.es.md` para contexto general.
- La carpeta `workshop/` contiene la guía del laboratorio y ejemplos de uso.
- Existen instrucciones y agentes específicos bajo `.github/instructions/` y `.github/agents/`.

## Comportamiento esperado
- Prioriza soluciones sencillas, mantenibles y consistentes con la app ya existente.
- Evita cambios que requieran migrar fuera de Blazor WebAssembly o reescribir el flujo principal del juego.
- Si creas nuevas funcionalidades, conserva la experiencia de bingo social y el diseño de componentes actual.

## Lineamientos de Diseño - Corporate Clean Blue

### Paleta de Colores
- **Azul Primario**: `#1e5a96` — encabezados, botones principales, acentos corporativos.
- **Azul Claro**: `#3b82f6` — estados hover, acentos secundarios.
- **Azul Muy Claro**: `#ecf5ff` — fondos suaves, superficies alternativas.
- **Gris Oscuro**: `#1f2937` — texto principal.
- **Gris Medio**: `#6b7280` — texto secundario, hints.
- **Gris Claro**: `#f3f4f6` — separadores, bordes suaves.
- **Verde Éxito**: `#10b981` — marcar casillas completadas.
- **Azul Ganador**: `#0ea5e9` — casillas ganadoras, alertas especiales.

### Componentes y Estilos

#### Botones
- **Botón Primario** (`.btn-primary`): Fondo azul corporativo `#1e5a96`, texto blanco, `padding: 0.75rem 1.5rem`, `border-radius: 0.5rem`.
  - Hover: fondo más oscuro `#1d4f7f` con sombra suave.
  - Active: fondo aún más oscuro `#1a4464`.
- **Botón Secundario** (`.btn-secondary`): Fondo gris claro `#f8fbff`, borde gris `#d1d5db`, texto gris oscuro `#1f2937`.
  - Hover: fondo azul claro con borde azul.

#### Superficies
- **Surface Principal** (`.app-surface`): Fondo blanco, `border-radius: 0.75rem`, sombra `0 2px 8px rgba(0, 0, 0, 0.08)`, borde gris suave.
- **Tarjeta** (`.app-card`): Similar pero con `border-radius: 0.5rem` y sombra más sutil.
- **Header** (`.app-header`): Borde inferior gris claro `#e5e7eb`, fondo blanco.

#### Texto
- **Principal**: Gris oscuro `#1f2937`, font-family del sistema moderno.
- **Secundario** (`.text-muted`): Gris medio `#6b7280`, `font-size: 0.875rem`.
- **Énfasis**: Azul corporativo `#1e5a96` para títulos y enlaces.

#### Fondos
- **Página completa**: Gradiente suave `linear-gradient(135deg, #ecf5ff 0%, #f0f9ff 100%)`.
- **Secciones alternativas**: Azul muy claro `#ecf5ff` o gris muy claro `#f8fbff`.

#### Casillas de Bingo
- **Estado Normal**: Fondo blanco `#ffffff`, borde gris `#d1d5db`, text gris oscuro.
  - Hover: Borde azul claro `#bfdbfe` con sombra suave.
- **Estado Marcado**: Fondo verde suave `#d1fae5`, borde verde `#10b981` (ancho 2px), texto gris oscuro.
- **Estado Ganador**: Fondo azul claro `#cffafe`, borde azul `#0ea5e9` (ancho 2px), texto azul oscuro.
- **Libre**: Texto azul corporativo `#1e5a96`, font-weight bold, font-size ligeramente mayor.
- **Marca de completado**: Checkmark verde `✓`, posición superior-derecha, color verde `#10b981`.

#### Indicadores y Alertas
- **Alerta de Bingo**: Fondo azul muy claro `#ecf5ff`, borde izquierdo azul corporativo (ancho 4px), texto azul.
- **Modal de Bingo**: Tarjeta blanca con borde azul claro (2px), sombra grande, emoji grande (6xl), título azul corporativo, botón primario.

### Tipografía
- **Fuente**: Sistema nativo: `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue'`.
- **Títulos Principales**: `font-size: 1.875rem-3rem`, `font-weight: 700`, color azul corporativo.
- **Títulos Secundarios**: `font-size: 1.125rem-1.5rem`, `font-weight: 600`, color gris oscuro.
- **Texto Regular**: `font-size: 0.875rem-1rem`, `font-weight: 400-500`, color gris.
- **Instrucciones**: `font-size: 0.875rem`, `font-weight: 500`, color gris medio.

### Espaciado
- **Padding Interno**: Componentes principales: `1.5rem-2rem`, tarjetas: `1rem`, botones: `0.75rem-1.5rem`.
- **Gap en Grid**: Casillas de bingo: `0.25rem` entre ellas (mantener compacto).
- **Margen Entre Secciones**: `1.5rem-2rem`.

### Sombras y Bordes
- **Sombra Suave**: `0 1px 3px rgba(0, 0, 0, 0.06)`.
- **Sombra Media**: `0 2px 8px rgba(0, 0, 0, 0.08)`.
- **Sombra Grande (Modales)**: `0 20px 25px rgba(0, 0, 0, 0.1)`.
- **Bordes**: Generalmente `1px` en gris claro, excepto estados especiales (ganadoras: `2px`).
- **Border-Radius**: Global: `0.375rem-0.5rem`, superficies mayores: `0.75rem`, botones: `0.5rem`.

### Transiciones
- **Duración Default**: `150ms cubic-bezier(0.4, 0, 0.2, 1)`.
- **Propiedades**: `transition-all`, `transition-colors`, `transition-shadow` según sea necesario.

### Aplicación en Componentes
- **StartScreen**: Tarjeta blanca centralizada con título azul, lista con puntos azules, botón primario.
- **GameScreen**: Gradiente de fondo azul suave, header blanco con botón secundario, alerta de bingo azul.
- **BingoBoard**: Grid 5x5 compacto con casillas blancas y bordes grises.
- **BingoSquare**: Transiciones suaves entre estados (marcado/ganador), checkmark verde visible.
- **BingoModal**: Modal con borde azul claro, título azul corporativo, emoji grande, botón primario.

