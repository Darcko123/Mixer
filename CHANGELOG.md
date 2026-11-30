# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/); versiones según [SemVer](https://semver.org/lang/es/).

## [1.0.0] - 2026-11-30

Primer release.

### Catálogo

- 374 recetas: las 102 de la IBA y 272 importadas de TheCocktailDB, cada una con foto y perfil de sabor.
- Taxonomía jerárquica de ingredientes con alias, básicos y tabla de sustitutos.
- Seed idempotente del catálogo YAML a PostgreSQL e importador de TheCocktailDB con reporte de ingredientes sin mapear.

### Motor de recomendación

- Recetas que puedes preparar y recetas a las que les falta poco, teniendo en cuenta los sustitutos.
- Compras sugeridas según cuántas recetas desbloquea cada ingrediente.
- Lista de compras por receta con las recetas adicionales que desbloquea.

### API (FastAPI)

- Inventario: consultar, añadir y quitar ingredientes.
- Coincidencias, compras sugeridas, detalle de receta y árbol de ingredientes.
- Búsqueda difusa por nombre y alias.

### Web (Angular)

- Vistas Mi barra, Puedo preparar, Casi listos, Qué comprar y Buscar cóctel.
- Filtro por sabor, selector ml / oz recordado y fotos de los cócteles.
- Estados de carga, vacío y error, navegación por teclado y diseño adaptado a móviles.

[1.0.0]: https://github.com/Darcko123/Mixer/releases/tag/v1.0.0
