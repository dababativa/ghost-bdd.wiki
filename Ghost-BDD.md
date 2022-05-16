# Análisis del proceso de pruebas BDD

Luego de la realización de cada uno de los escenarios de prueba dados en el [Readme](https://github.com/dababativa/ghost-bdd/blob/f164a59c7b5290898b5c680ec6a03233b67d053e/README.md) del proyecto, podemos observar los diferentes pros y contras de las herramientas usadas de acuerdo con la experiencia obtenida para cada una de las funcionalidades presentadas.

## Cypress
### Pros
- Una herramienta clara que permite utilizar conocimiento previo de otras áreas del desarrollo para la facilidad de ejecución de las pruebas
- Sigue una estructura parecida a las pruebas unitarias en donde se tiene una etapa de preparación, una de validación y finalmente una de limpieza
- Su documentación brinda varios ejemplos y es muy clara
- Es muy intuitivo y la velocidad en que realiza las pruebas es muy buena
- Su sintaxis es bastante clara para la realización de las pruebas lo que ayuda a que sea facil escibirlas
- La documentación es muy completa y bastante clara

### Contras
- A veces probar casos negativos puede ser complicado
- La descripción de algunos issues no es clara y es muy genérica otras veces
- Hace falta un mejor manejo de excepciones
- El manejo de excepciones no ayuda atener un buen flujo de desarrollo

## Kraken

### Pros
- Es una herramienta versatil que permite la creación de escenarios usando la premisa Given When Then
- Permite realizar pruebas en diferentes tipos de aplicaciones
- Es multiplataforma y tiene buen soporte para móviles
- Es multiplataforma y tiene buena compatibilidad entre versiones del mismo software

### Contras
- Presenta errores de compatibilidad dependiendo de en cual sistema operativo se ejecuta
- Debido a la falta de una documentación clara y ejemplos fáciles de encontrar, su desarrollo puede presentar problemas dificiles de entender
- Aunque usa WebdriverIO, no todas las funciones son soportadas completamente
- Hace falta un foro o más espacios de soporte
- Su sintaxis genera inconsistencias ya que dada la falta de documentación no es facil detectar en que punto la prueba puede estar mal escrita o si falta alguna dependencia o librería para ejecutar
- Tiene una doocumentación muy limitada, no es posible establecer facilmente lo que se puede o no se puede hacer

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


