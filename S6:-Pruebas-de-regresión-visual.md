# Entrega S6: Pruebas de regresión visual
## Herramientas seleccionadas
En la anterior entrega se utilizaron las herramientas Kraken y Playwright (Node.js) para crear las pruebas E2E. Por lo tanto, se seleccionaron las siguientes herramientas de regresión visual (VR) para este ejercicio:
| Herramienta | Framework      | Versión |
| ----------- | -------------  | ------- |
| resemblejs  | Node 18.20.4   | 5.0.0   |
| pixelmatch  | Node 18.20.4   | 6.0.0   |

La creación de la herramienta se realizó en **Ubuntu 22.04.5 LTS**, por lo que, aunque no es necesario, en caso de problemas de ejecución sería el sistema operativo recomendado.

### Arquitectura de la aplicación
![pa-arquitectura-entrega-s6](https://github.com/user-attachments/assets/706e79b9-68f8-44b2-ac11-e2212d19e83a)
Se creó la implementación del análisis VR por separado de las pruebas. De este modo, se puede utilizar cualquier suite de tests y analizar los resultados posteriormente con distintas herramientas de comparación visual.

### Justificación
La solución se diseñó de este modo con las siguientes justificaciones:
1. **Separación de responsabilidades**: la ejecución de los tests, aunque a veces integrable con la regresión visual, es una responsabilidad separada. Por lo tanto, lo correcto es separar en distintos componentes.
2. **Bajo acoplamiento**: integrar el análisis VR directamente en los tests los acopla a las pruebas creadas, dificultando el mantenimiento y modificación de su comportamiento.
3. **Flexibilidad**: asociado con lo dicho anteriormente, esta arquitectura permite utilizar distintas _suites _de pruebas y distintos comparadores de imágenes con mayor facilidad, incluso dejando la posibilidad de integrar estas herramientas en un _pipeline_

### Comparación de las herramientas de regresión visual utilizadas
#### Pros
| ResembleJS | PixelMatch |
| ---------- | ---------- |


## Evidencias
| Funcionalidad | Escenario | Incidencia | Evidencias VR |
| ------------- | --------- | ---------- | ------------- |
