#  UI Kit – Sistema de Gestión de Rescates
> Actividad #5: Desarrollo de una Librería de Componentes UI (Design System)
> Desarrollado con CSS3 puro, sin frameworks.

##  Descripción
Este repositorio contiene los componentes visuales reutilizables que servirán como base gráfica oficial para el Sistema de Gestión de Rescates.

##  Componentes desarrollados
1. **Botones**: Primario, Secundario y de Peligro (con estados `:hover` y `:focus`)
2. **Formularios**: Campos de texto (`input`) y listas desplegables (`select`)
3. **Tarjetas (Cards)**: Contenedores para mostrar información de animales rescatados
4. **Badges / Alertas**: Etiquetas para indicar nivel de urgencia (Alta, Media, Baja)

##  Paleta de colores corporativa
- Primario: `#1976D2`
- Secundario: `#424242`
- Éxito: `#2E7D32`
- Error: `#C62828`
- Advertencia: `#F57C00`

##  Cómo usar los componentes
```html
<!-- Botón primario -->
<button class="btn btn--primary">Guardar</button>

<!-- Campo de texto -->
<input type="text" class="input">

<!-- Tarjeta -->
<article class="card">
    <h3>Título</h3>
    <p>Descripción</p>
</article>

<!-- Badge de urgencia alta -->
<span class="badge badge--high">Alta</span>
