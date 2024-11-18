# Estrategia de Pruebas actualizada
[Estrategia de Pruebas 2 Actualizada](https://uniandes-my.sharepoint.com/:b:/g/personal/m_diaza2_uniandes_edu_co/EeYGxlrtwmpFmmhlQMnHLJABzGXbPGozckR5Md_eUl459A?e=Ek7o3b)

# Estructura del Proyecto
El repositorio está dividido en dos ramas principales, que representan las versiones del código que se analizaron para la Aplicación Bajo Pruebas (ABP):

`version/5.96.0`: Contiene el código para realizar las pruebas en la versión 5.96.0

`version/4.5.0`: Contiene el código para realizar las pruebas en la versión 4.5.0

# Pruebas de Regresión Visual
El repositorio incluye un conjunto de pruebas de regresión visual que permiten comparar visualmente las diferencias entre ejecuciones.

Instrucciones para las pruebas de regresión visual:
1. Dirígete a la carpeta `VR` dentro del proyecto.
2. Allí encontrarás un archivo `README.md` con las instrucciones detalladas para configurar y ejecutar las pruebas visuales.
3. Sigue los pasos descritos en ese archivo para realizar las pruebas de regresión visual

# Pruebas seleccionadas para la versión 4.5.0 al hacer la regresión
Se seleccionaron 7 escenarios en total para cubrir 5 funcionalidades de Ghost para realizar las pruebas de regresión visual. Los detalles se encuentran en los links correspondientes:

## Kraken
[E1](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Escenarios-Seleccionados-para-Pruebas)
[E3](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Escenarios-Seleccionados-para-Pruebas)
[E5](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Escenarios-Seleccionados-para-Pruebas)

## Playwright
[E7](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Escenarios-Seleccionados-para-Pruebas)
[E8](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Escenarios-Seleccionados-para-Pruebas)
[E9](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Escenarios-Seleccionados-para-Pruebas)
[E10](https://github.com/c4ts0up/MISW4103-202420-G26/wiki/Escenarios-Seleccionados-para-Pruebas)

# Herramientas seleccionadas
En la anterior entrega se utilizaron las herramientas Kraken y Playwright (Node.js) para crear las pruebas E2E. Por lo tanto, se seleccionaron las siguientes herramientas de regresión visual (VR) para este ejercicio:
| Herramienta | Framework      | Versión |
| ----------- | -------------  | ------- |
| resemblejs  | Node 18.20.4   | 5.0.0   |
| pixelmatch  | Node 18.20.4   | 6.0.0   |

La creación de la herramienta se realizó en **Ubuntu 22.04.5 LTS**, por lo que, aunque no es necesario, en caso de problemas de ejecución sería el sistema operativo recomendado.

## Arquitectura de la aplicación
![pa-arquitectura-entrega-s6](https://github.com/user-attachments/assets/706e79b9-68f8-44b2-ac11-e2212d19e83a)
Se creó la implementación del análisis VR por separado de las pruebas. De este modo, se puede utilizar cualquier suite de tests y analizar los resultados posteriormente con distintas herramientas de comparación visual.

## Justificación
La solución se diseñó de este modo con las siguientes justificaciones:
1. **Separación de responsabilidades**: la ejecución de los tests, aunque a veces integrable con la regresión visual, es una responsabilidad separada. Por lo tanto, lo correcto es separar en distintos componentes.
2. **Bajo acoplamiento**: integrar el análisis VR directamente en los tests los acopla a las pruebas creadas, dificultando el mantenimiento y modificación de su comportamiento.
3. **Flexibilidad**: asociado con lo dicho anteriormente, esta arquitectura permite utilizar distintas _suites_ de pruebas y distintos comparadores de imágenes con mayor facilidad, incluso dejando la posibilidad de integrar estas herramientas en un _pipeline_

## Comparación de las herramientas de regresión visual utilizadas
### Pros
| ResembleJS | PixelMatch |
| ---------- | ---------- |
| Configurabilidad alta: ResembleJS permite ajustar la tolerancia de diferencias en los píxeles y definir qué cambios son relevantes. | Ligereza: Es una herramienta más ligera y rápida, ideal para comparaciones rápidas de imágenes. |
| Soporte para máscaras: Es posible ignorar áreas específicas de las imágenes durante la comparación, lo que resulta útil para omitir secciones dinámicas. | Precisión en píxeles: Ofrece alta precisión en la detección de diferencias, útil para evaluaciones donde cada píxel cuenta. |
| Fácil integración: Es compatible con múltiples flujos de trabajo y puede ser integrado directamente en proyectos Node.js. | Configuración sencilla: Tiene un API minimalista y fácil de configurar, lo que facilita su adopción en proyectos pequeños y medianos.|
| Reportes visuales claros: Genera imágenes diferenciadas que destacan las discrepancias entre las imágenes base y las capturas comparadas | Portabilidad: Funciona de forma independiente y no tiene dependencias complejas, lo que permite ejecutarse en diversos entornos. |
||Buen rendimiento: Adecuado para procesar grandes cantidades de imágenes sin comprometer significativamente el tiempo de ejecución |

### Cons
| ResembleJS | PixelMatch |
| ---------- | ---------- |
| Rendimiento moderado: Comparado con herramientas más ligeras como PixelMatch, puede ser más lento al procesar grandes volúmenes de imágenes | Menor configurabilidad: No ofrece tantas opciones avanzadas como ResembleJS, lo que puede ser una limitación para escenarios más complejos. |
| Curva de aprendizaje: La amplia configurabilidad puede ser un desafío para usuarios principiantes, especialmente si se requiere ajustar parámetros avanzados. | Falta de reportes detallados: Las imágenes generadas con las diferencias no son tan visualmente informativas como las de ResembleJS. |
| Dependencia de Node.js: Aunque es útil para proyectos basados en JavaScript, no es ideal para proyectos que no usen este entorno. | CNo soporta máscaras: No se pueden excluir áreas específicas de la comparación, lo que puede ser problemático para secciones dinámicas de las imágenes.|
| Menor precisión en ciertos casos: A veces puede ser menos preciso en la detección de pequeñas diferencias si los ajustes de tolerancia no están bien configurados. | Menor comunidad y soporte: Tiene una comunidad más pequeña y menos recursos disponibles en comparación con herramientas más maduras como ResembleJS. |


# Evidencias y resultados
Estas son [las evidencias](https://github.com/user-attachments/files/17794719/evidences.zip) utilizadas para realizar las pruebas de VR.

[*Resultados VR ResembleJS*](https://github.com/user-attachments/files/17794728/resemble_results.zip)

[*Resultados VR PixelMatch*](https://github.com/user-attachments/files/17794733/pixelmatch_results.zip)


| Funcionalidad | Escenario | Incidencia | Evidencias VR |
| ------------- | --------- | ---------- | ------------- |

# Demo
Video explicativo de funcionamiento de las pruebas de regresión visual junto a explicaciones del proceso de desarrollo realizado
[Ver en Stream en OneDrive Uniandes](https://uniandes-my.sharepoint.com/:v:/g/personal/a_baccap_uniandes_edu_co/Ec8OhOTHtmRAlDR8Zk8JYxEBp36KUhom9DwvJmOljAHAJQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=DZ4KBq)