# Primeros pasos con Cypress y Page Objects

Mi primer proyecto de automatización con Cypress, sobre un sitio real de venta de entradas. Lo uso como registro de cómo arranqué y de cómo fui ordenando el código.

## Qué pruebo

- Que la home muestre los subtítulos "Buscar evento" y "Calendario de eventos".
- Que el menú principal tenga todas sus secciones, en orden, recorriendo los botones con `.each()`.

## Cómo está armado

- **Tests:** en `cypress/e2e/EDEN`.
- **Page Objects:** en `cypress/Page` hay una clase por parte del sitio (home, header y evento), con los selectores separados de los tests.
- **Ejemplos de Cypress:** las carpetas `1-getting-started` y `2-advanced-examples` son los ejemplos oficiales que trae Cypress, y los dejé como referencia.

## Cómo correrlo

```bash
npm install
npx cypress open
```

## Stack

Cypress · JavaScript · Node.js

## Qué aprendí

Pasar de selectores escritos dentro de cada test a Page Objects reutilizables, y recorrer listas de elementos en vez de repetir una línea por botón. Ese orden es la base de mi proyecto con Cucumber, [cypressCucumberPil](https://github.com/VeronLorena/cypressCucumberPil).

---
Hecho por [Lorena Verón](https://github.com/VeronLorena) · Analista QA Manual y Automation
