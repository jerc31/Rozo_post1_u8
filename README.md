# Profiling y Optimización con Android Profiler

## Autor

**Nombre:** Jhoseth Esneider Rozo Carrillo  
**Código:** 02230131027  
**Programa:** Ingeniería de Sistemas  
**Unidad:** Unidad 8 – Rendimiento, Optimización y Experiencia Fluida  
**Actividad:** Post-Contenido 1  
**Fecha:** 24/04/2026

## Descripción del Proyecto

Este proyecto consiste en el desarrollo de una aplicación Android en Kotlin orientada al análisis y optimización del rendimiento de una lista implementada con RecyclerView.

La aplicación simula una pantalla de productos con actualizaciones frecuentes de inventario, similar a una aplicación de comercio electrónico o de gestión de almacén. En la primera versión, el RecyclerView actualiza toda la lista cada vez que cambia el stock de un solo producto, lo cual permite evidenciar un problema de rendimiento mediante Android Profiler.

Después de identificar el problema, se aplica una optimización usando DiffUtil y ListAdapter, con el objetivo de actualizar únicamente los elementos que realmente cambian. También se incorporan prácticas para mejorar el uso de memoria, como la limpieza de ViewBinding y la liberación del adaptador al destruir la vista del Fragment.

El proyecto documenta el proceso de medición, optimización y validación mediante capturas del CPU Profiler y Memory Profiler.

## Objetivo del Proyecto

El objetivo principal es configurar Android Profiler en un proyecto Android real para detectar problemas de rendimiento, aplicar mejoras sobre RecyclerView y documentar los resultados obtenidos.

La aplicación permite:

- Visualizar una lista de 500 productos.
- Simular actualizaciones frecuentes de stock cada 500 milisegundos.
- Analizar el impacto de una actualización ineficiente en RecyclerView.
- Medir el rendimiento inicial con Android Profiler.
- Optimizar la lista usando DiffUtil y ListAdapter.
- Reducir redibujados innecesarios.
- Mejorar la fluidez visual de la interfaz.
- Aplicar limpieza de recursos para evitar fugas de memoria.
- Validar el uso de memoria con Memory Profiler.
- Documentar las mejoras con evidencias visuales.

## Nombre del Repositorio

El repositorio público de GitHub debe tener el siguiente nombre:

**rozo-post1-u8**

## Prerrequisitos

Para ejecutar correctamente este proyecto se debe contar con el siguiente entorno:

- Android Studio Hedgehog o superior.
- Kotlin 1.9 o superior.
- Gradle 8 o superior.
- Dispositivo físico o emulador con API 29 o superior.
- API mínima del proyecto: 26.
- Conocimiento básico de RecyclerView.
- Conocimiento básico de Adapter y ViewHolder.
- Conocimiento básico de ViewModel y LiveData.
- Android Profiler disponible en Android Studio.

Se recomienda usar un emulador Pixel 6 con API 34 para obtener mediciones más cercanas al entorno sugerido en la actividad.

## Tecnologías Utilizadas

- Kotlin
- Android Studio
- RecyclerView
- ViewModel
- LiveData
- Coroutines
- DiffUtil
- ListAdapter
- ViewBinding
- Android Profiler
- CPU Profiler
- Memory Profiler
- System Trace
- Gradle

## Arquitectura Implementada

El proyecto utiliza una arquitectura sencilla, organizada por responsabilidades, con una separación clara entre la interfaz, la lógica de presentación y los componentes de la lista.

La estructura general de funcionamiento es la siguiente:

- La pantalla muestra una lista de productos en un RecyclerView.
- El ViewModel genera y actualiza la información de los productos.
- La lista recibe actualizaciones frecuentes simulando cambios de inventario.
- El adaptador recibe las listas actualizadas.
- En la versión inicial, el adaptador redibuja todos los elementos.
- En la versión optimizada, DiffUtil calcula los cambios reales.
- Android Profiler permite comparar el comportamiento antes y después de la optimización.

Esta arquitectura permite evidenciar claramente la diferencia entre una actualización ineficiente y una actualización optimizada.

## Estructura del Proyecto

La estructura principal del proyecto es la siguiente:

- app
  - src
    - main
      - java
        - com.example.profilingu8
          - data
            - ProductItem
          - ui
            - ProductFragment
            - ProductViewModel
            - ProductAdapter
            - ProductDiffCallback
          - MainActivity
      - res
        - layout
          - activity_main
          - fragment_product
          - item_product
- screenshots
  - cpu_profiler_antes_diffutil.png
  - cpu_profiler_despues_diffutil.png
  - memory_profiler_sin_retained_instances.png
- README.md

La carpeta `screenshots` contiene las capturas requeridas por la actividad.

## Capas del Proyecto

### data

Esta capa contiene el modelo de datos utilizado para representar los productos de la lista.

- **ProductItem:** representa un producto con identificador, nombre, precio y stock.

### ui

Esta capa contiene los componentes relacionados con la interfaz de usuario y la presentación de los datos.

- **ProductFragment:** pantalla principal donde se configura el RecyclerView, se observa la lista de productos y se realiza la limpieza de recursos.
- **ProductViewModel:** componente encargado de generar la lista de productos y simular actualizaciones frecuentes de stock.
- **ProductAdapter:** adaptador del RecyclerView encargado de mostrar los productos.
- **ProductDiffCallback:** componente encargado de comparar los elementos de la lista para actualizar únicamente los productos modificados.

### screenshots

Esta carpeta contiene las evidencias visuales tomadas desde Android Profiler.

- Captura del CPU Profiler antes de aplicar DiffUtil.
- Captura del CPU Profiler después de aplicar DiffUtil.
- Captura del Memory Profiler mostrando el estado del heap sin instancias retenidas.

## Funcionamiento General de la Aplicación

La aplicación muestra una lista de 500 productos. Cada producto tiene un nombre, un precio y un valor de stock.

El ViewModel simula una actualización automática cada 500 milisegundos. En cada actualización, solamente cambia el stock del primer producto de la lista. Este comportamiento permite analizar qué tan eficiente es el RecyclerView al procesar cambios frecuentes.

En la versión inicial, aunque solo cambia un producto, el adaptador actualiza toda la lista. Esto genera trabajo innecesario para la interfaz y se refleja en el CPU Profiler.

En la versión optimizada, DiffUtil permite detectar que solo cambió un elemento. De esta forma, RecyclerView actualiza únicamente el producto modificado y evita redibujar los demás 499 elementos.

## Implementación Inicial Ineficiente

La primera versión del proyecto utiliza un adaptador sin optimización. Esta versión fue creada intencionalmente para generar un escenario base de rendimiento y poder medirlo con Android Profiler.

En esta etapa, cada vez que llega una nueva lista de productos, el adaptador considera que todos los elementos cambiaron. Como resultado, RecyclerView vuelve a procesar la lista completa.

Este comportamiento permite evidenciar:

- Aumento en el uso de CPU.
- Trabajo innecesario en el hilo principal.
- Redibujado de elementos que no cambiaron.
- Posibles pérdidas de fluidez durante actualizaciones frecuentes.
- Mayor costo en el proceso de actualización de la lista.

Esta versión sirve como línea base para comparar las mejoras después de aplicar DiffUtil.

## ViewModel con Actualizaciones Frecuentes

El ViewModel simula un flujo de actualizaciones periódicas. La lista inicial contiene 500 productos y el stock del primer producto cambia cada 500 milisegundos.

Este comportamiento representa un caso común en aplicaciones reales, como sistemas de inventario, aplicaciones de ventas, paneles de monitoreo o aplicaciones donde la información cambia constantemente.

La simulación permite probar el rendimiento del RecyclerView bajo una carga frecuente de actualización, sin depender de una API externa.

## Checkpoint 1: Aplicación Ejecutando con RecyclerView Ineficiente

En este checkpoint se verifica que la aplicación compile y se ejecute correctamente antes de aplicar la optimización.

Condiciones verificadas:

- La aplicación ejecuta sin errores.
- La pantalla principal muestra 500 productos.
- El stock del primer producto cambia visualmente cada 500 milisegundos.
- El RecyclerView está configurado correctamente.
- La lista usa un LinearLayoutManager.
- El adaptador inicial actualiza toda la lista.
- El comportamiento ineficiente puede observarse en Android Profiler.

Este primer checkpoint permite confirmar que existe una versión base funcional para realizar la comparación de rendimiento.

## Perfilado Inicial con Android Profiler

Para medir el rendimiento inicial se utilizó Android Profiler desde Android Studio.

El proceso realizado fue el siguiente:

1. Ejecutar la aplicación en modo debug.
2. Abrir Android Profiler.
3. Seleccionar el proceso de la aplicación.
4. Observar el uso de CPU durante las actualizaciones automáticas.
5. Abrir System Trace.
6. Grabar una sesión de 10 segundos.
7. Identificar los picos de CPU durante las actualizaciones.
8. Revisar el comportamiento del RecyclerView.
9. Detectar el costo asociado al redibujado completo de la lista.

Durante esta medición se observa que la aplicación realiza más trabajo del necesario, ya que solo cambia un producto pero se actualiza toda la lista.

## Evidencia del CPU Profiler Antes de DiffUtil

La siguiente captura muestra el comportamiento de la aplicación antes de aplicar la optimización con DiffUtil.

![CPU Profiler antes de DiffUtil](screenshots/cpu_profiler_antes_diffutil.png)

En esta medición se evidencia el estado inicial del rendimiento. Los picos de CPU están relacionados con las actualizaciones frecuentes de la lista y con el redibujado innecesario de elementos que no cambiaron.

## Problema Detectado

El principal problema detectado fue la actualización completa del RecyclerView ante cambios mínimos en la lista.

Aunque solamente cambia el stock del primer producto, la versión inicial obliga al adaptador a volver a procesar toda la lista de 500 elementos.

Esto genera los siguientes efectos negativos:

- Mayor consumo de CPU.
- Mayor carga en el hilo principal.
- Redibujado innecesario de elementos.
- Posible jank durante las actualizaciones.
- Menor fluidez visual.
- Mayor dificultad para mantener frames cercanos al objetivo de 16 milisegundos para 60 fps.

Este problema justifica la implementación de DiffUtil como estrategia de optimización.

## Optimización con DiffUtil y ListAdapter

Para solucionar el problema se implementó DiffUtil junto con ListAdapter.

DiffUtil permite comparar la lista anterior con la lista nueva y determinar qué elementos cambiaron realmente. En este proyecto, como solamente cambia el stock del primer producto, DiffUtil evita que los otros 499 elementos sean redibujados.

ListAdapter facilita esta optimización porque integra el cálculo de diferencias y permite manejar actualizaciones de forma más eficiente.

Con esta mejora, el RecyclerView deja de actualizar toda la lista y se concentra únicamente en el producto modificado.

## Trazas Personalizadas para el Profiler

Además de observar las métricas generales de Android Profiler, se agregaron trazas personalizadas para identificar el momento exacto en el que se realiza la actualización de la lista.

Estas trazas permiten comparar el comportamiento antes y después de la optimización.

Se utilizaron dos nombres de referencia:

- `submitList_update`, para la versión inicial.
- `submitList_optimized`, para la versión optimizada.

Estas secciones facilitan la lectura del System Trace y permiten ubicar visualmente el costo de las actualizaciones dentro del profiler.

## Checkpoint 2: Optimización con DiffUtil

En este checkpoint se verifica que la optimización funcione correctamente.

Condiciones verificadas:

- La aplicación ejecuta sin errores.
- El RecyclerView sigue mostrando 500 productos.
- El stock del primer producto continúa actualizándose cada 500 milisegundos.
- Solo el primer producto se actualiza visualmente.
- Los otros 499 elementos permanecen sin redibujarse.
- El CPU Profiler muestra una reducción en los picos durante las actualizaciones.
- El tiempo promedio de frame mejora frente a la versión inicial.
- La interfaz se percibe más fluida.

Este checkpoint demuestra que la optimización aplicada tiene un impacto positivo en el rendimiento de la aplicación.

## Evidencia del CPU Profiler Después de DiffUtil

La siguiente captura muestra el comportamiento de la aplicación después de aplicar DiffUtil y ListAdapter.

![CPU Profiler después de DiffUtil](screenshots/cpu_profiler_despues_diffutil.png)

Después de la optimización, el trabajo realizado por RecyclerView disminuye porque únicamente se actualiza el elemento cuyo contenido cambió.

Esta evidencia permite comparar el estado optimizado frente al baseline inicial.

## Comparación de Rendimiento

| Métrica                             | Antes de DiffUtil                    | Después de DiffUtil                         |
| ----------------------------------- | ------------------------------------ | ------------------------------------------- |
| Estrategia de actualización         | Actualización completa de la lista   | Actualización solo de elementos modificados |
| Elementos afectados por cada cambio | 500 productos                        | 1 producto                                  |
| Uso de CPU                          | Más alto durante las actualizaciones | Más bajo y estable                          |
| Fluidez visual                      | Puede presentar jank                 | Más fluida                                  |
| Trabajo en hilo principal           | Alto                                 | Reducido                                    |
| Lectura en System Trace             | Mayor costo por actualización        | Menor costo por actualización               |
| Resultado general                   | Funcional, pero ineficiente          | Funcional y optimizado                      |

La mejora principal consiste en evitar trabajo innecesario. El cambio frecuente del stock ya no obliga al RecyclerView a redibujar toda la lista.

## Optimización de Memoria

Además de mejorar el rendimiento del RecyclerView, se aplicó una limpieza adecuada de recursos para evitar fugas de memoria.

La optimización de memoria se enfocó en dos puntos principales:

- Liberar el adaptador del RecyclerView cuando se destruye la vista.
- Limpiar la referencia de ViewBinding en el ciclo de vida correcto del Fragment.

Esta práctica es importante porque el ciclo de vida de la vista de un Fragment no es igual al ciclo de vida del Fragment. Si las referencias a la vista se conservan después de destruirla, pueden generarse objetos retenidos innecesariamente.

## Checkpoint 3: Validación con Memory Profiler

En este checkpoint se valida que la aplicación no conserve instancias retenidas después de salir de la pantalla del RecyclerView.

Proceso realizado:

1. Ejecutar la aplicación en modo debug.
2. Abrir Android Profiler.
3. Entrar al Memory Profiler.
4. Navegar hacia la pantalla con la lista de productos.
5. Esperar varias actualizaciones automáticas.
6. Salir de la pantalla.
7. Forzar garbage collection.
8. Revisar el estado del heap.
9. Confirmar que no existan instancias retenidas del Fragment ni del adaptador.

El resultado esperado es que el heap se estabilice después del garbage collection y que no aparezcan objetos retenidos asociados a la pantalla de productos.

## Evidencia del Memory Profiler

La siguiente captura muestra el estado de memoria después de salir de la pantalla y forzar garbage collection.

![Memory Profiler sin retained instances](screenshots/memory_profiler_sin_retained_instances.png)

La evidencia demuestra que la limpieza de recursos se realizó correctamente y que la aplicación no conserva referencias innecesarias del Fragment ni del adaptador.

## Capturas del Proyecto

Las evidencias solicitadas se encuentran en la carpeta `/screenshots/`.

## CPU Profiler antes de DiffUtil

![CPU Profiler antes de DiffUtil](screenshots/cpu_profiler_antes_diffutil.png)

## CPU Profiler después de DiffUtil

![CPU Profiler después de DiffUtil](screenshots/cpu_profiler_despues_diffutil.png)

## Memory Profiler sin instancias retenidas

![Memory Profiler sin retained instances](screenshots/memory_profiler_sin_retained_instances.png)

## Análisis de las Mejoras Obtenidas

Antes de la optimización, la aplicación actualizaba toda la lista cada vez que cambiaba el stock del primer producto. Esto generaba un uso innecesario de recursos, porque los 499 productos restantes no tenían cambios visibles.

Después de implementar DiffUtil y ListAdapter, el adaptador pudo identificar con precisión el elemento modificado. Como resultado, RecyclerView actualizó únicamente el producto necesario.

Las mejoras observadas fueron:

- Disminución de redibujados innecesarios.
- Reducción del trabajo en el hilo principal.
- Menores picos de CPU durante las actualizaciones.
- Mejor estabilidad en el tiempo de frame.
- Mayor fluidez visual.
- Mejor organización del proceso de actualización.
- Uso de memoria más estable después de salir de la pantalla.
- Ausencia de instancias retenidas del Fragment después del garbage collection.

Estas mejoras permiten que la aplicación tenga una experiencia más fluida, especialmente en escenarios donde los datos cambian con frecuencia.

## Commits Realizados

El proyecto cuenta con mínimo tres commits descriptivos en modo imperativo para evidenciar el proceso de construcción y optimización.

Los commits realizados fueron:

- `feat: agrega pantalla base con RecyclerView de productos`
- `feat: implementa actualización frecuente de stock para profiling`
- `feat: optimiza RecyclerView con DiffUtil y limpieza de recursos`
- `docs: actualiza README con evidencias y análisis de profiler`

## Instrucciones para Ejecutar el Proyecto

Para ejecutar el proyecto se deben seguir estos pasos:

1. Clonar el repositorio desde GitHub.
2. Abrir el proyecto en Android Studio.
3. Esperar la sincronización de Gradle.
4. Seleccionar un emulador o dispositivo físico con API 29 o superior.
5. Ejecutar la aplicación en modo debug.
6. Verificar que se muestre la lista de productos.
7. Confirmar que el stock del primer producto cambia automáticamente.
8. Abrir Android Profiler para analizar CPU y memoria.

## Instrucciones para Realizar el Profiling

Para repetir las mediciones de rendimiento se deben seguir estos pasos:

1. Ejecutar la aplicación en modo debug.
2. Abrir Android Studio.
3. Ir a `View > Tool Windows > Profiler`.
4. Seleccionar el proceso de la aplicación.
5. Entrar al CPU Profiler.
6. Grabar una sesión de aproximadamente 10 segundos.
7. Observar los picos de CPU durante las actualizaciones.
8. Comparar el comportamiento antes y después de aplicar DiffUtil.
9. Entrar al Memory Profiler.
10. Navegar hacia la pantalla del RecyclerView.
11. Salir de la pantalla.
12. Forzar garbage collection.
13. Confirmar que no existan instancias retenidas.

## Validación de la Rúbrica

### Implementación

El proyecto cumple con los siguientes puntos:

- Implementa DiffUtil correctamente.
- Usa ListAdapter para actualizar la lista de forma eficiente.
- Aplica optimización de tamaño fijo en RecyclerView.
- Libera ViewBinding en el ciclo de vida correcto.
- Libera el adaptador al destruir la vista.
- Agrega trazas personalizadas para Android Profiler.
- Mantiene una estructura de paquetes limpia.
- Usa Kotlin de forma clara y organizada.

### Funcionalidad

El proyecto cumple con los siguientes puntos:

- La aplicación ejecuta sin crashes.
- El RecyclerView muestra 500 productos.
- El stock del primer producto se actualiza cada 500 milisegundos.
- Después de la optimización solo se actualiza el producto modificado.
- El CPU Profiler evidencia mejora frente al baseline.
- El Memory Profiler no muestra instancias retenidas del Fragment.
- El heap se estabiliza después de forzar garbage collection.

### Documentación

Este README cumple con los siguientes puntos:

- Describe el objetivo del proyecto.
- Explica el escenario inicial ineficiente.
- Explica la optimización con DiffUtil y ListAdapter.
- Describe el uso de Android Profiler.
- Incluye capturas comparativas antes y después.
- Incluye evidencia de Memory Profiler.
- Presenta análisis de métricas mejoradas.
- Documenta la estructura del proyecto.
- Incluye los commits descriptivos solicitados.

### Estilo y Convenciones

El proyecto cumple con los siguientes puntos:

- Código escrito en Kotlin.
- Nombres de clases claros y descriptivos.
- Separación por paquetes.
- Uso correcto de RecyclerView.
- Uso correcto de ViewModel y LiveData.
- Limpieza de recursos en el ciclo de vida del Fragment.
- Mínimo tres commits descriptivos.
- Commits escritos con convención clara.

## Capturas de pantalla

as siguientes evidencias se encuentran en la carpeta `/evidencias/`:

## Cpu after

![Captura after](evidencias/captura_cpu_after.png)

## Cpu before

![Captura before](evidencias/captura_cpu_before.png)

## Memory profiler

![Captura memory profiler](evidencias/captura_memory_profiler.png)
