# Análisis del proceso de pruebas BDD

Luego de la realización de cada uno de los escenarios de prueba dados en el [Readme](https://github.com/dababativa/ghost-bdd/blob/f164a59c7b5290898b5c680ec6a03233b67d053e/README.md) del proyecto, podemos observar los diferentes pros y contras de las herramientas usadas de acuerdo con la experiencia obtenida para cada una de las funcionalidades presentadas.

## Kraken

### Pros
Es multiplataforma y tiene buena compatibilidad entre versiones del mismo software

### Contras
Tiene una doocumentación muy limitada, no es posible establecer facilmente lo que se puede o no se puede hacer

## Cypress

### Pros
La documentación es uy completa y bastante clara

### Contras
El manejo de excepciones no ayuda atener un buen flujo de desarrollo

## ResembleJS

### Pros
- Buena documentación, bastantes ejemplos
- Permite el total manejo de como sucede la prueba de regresión visual

### Contras
- La comparación depende mucho del delta de tolerancia, no es siempre confiable
- No viene con instrucciones para la generación de un reporte genérico 

## BackstopJS

### Pros
- Genera los reportes automáticamente
- Permite la comparación de imagenes, no solamente de sitios web

### Contras
- Poca documentación, comando no referenciados claramente 
- Puede ser complicado intentar modificar el flujo de la prueba dado que es una herramienta menos flexible al cambio


