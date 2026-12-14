---
title: Versión 1.6
description: "<strong>Módulo:</strong> Programación Multimedia y Dispositivos Móviles <br> <strong>Profesor:</strong> Matías Montávez Sánchez"
---
[⌂ Volver al enunciado del proyecto](../enunciado_proyecto.md)

# **FECHA DE ENTREGA:** 17/01/2027

# Versión 1.6 — Arquitectura MVVM + Hilt

<span class="etiqueta-investigacion">Investigación</span>

## Objetivo

Reorganizar el código de la aplicación con la arquitectura MVVM y una organización en capas (presentación, dominio y datos). Los ViewModels exponen el estado de cada pantalla con `StateFlow` y un `UiState`, las operaciones con los datos se ejecutan con corrutinas y las dependencias se entregan con Hilt. Lo que se ve en pantalla no cambia: la mejora es interna.

## Versión de investigación

Los contenidos de esta versión no se explican en clase. Cada estudiante debe investigar cómo funcionan a partir de la UD5 y de la documentación oficial, y aplicarlos a su proyecto. En clase se resolverán dudas concretas, pero no se proporcionará el código.

Punto de partida:

- El [apartado 3 de la UD5](../ud5.md#3-patrones-de-arquitectura-mvc-mvp-y-mvvm) compara los patrones MVC, MVP y MVVM, y el apartado 3.6 resume qué se mejora respecto al MVVM de la UD3: el repositorio responde como si fuera instantáneo, el estado es un `mutableStateOf` y el ViewModel usa el repositorio por su nombre.
- El [apartado 4](../ud5.md#4-corrutinas) explica las corrutinas, las funciones `suspend`, `viewModelScope` y cómo mostrar que una operación se está cargando.
- El [apartado 5](../ud5.md#5-el-estado-como-flujo-stateflow) explica `MutableStateFlow`, `StateFlow`, `update { }` y `collectAsStateWithLifecycle()`.
- El [apartado 6](../ud5.md#6-clean-architecture) explica las tres capas, los paquetes de cada una y cómo separar el repositorio en una interfaz en el dominio y una implementación en la capa de datos. Los casos de uso (6.5) son una ampliación y no son obligatorios.
- El [apartado 7](../ud5.md#7-inyección-de-dependencias-con-hilt) explica cómo añadir Hilt al proyecto y el uso de `@HiltAndroidApp`, `@AndroidEntryPoint`, `@Inject`, `@Singleton`, `@Binds`, `@Provides`, `@HiltViewModel` y `hiltViewModel()`. El apartado 7.7 recoge los errores más frecuentes y su causa.
- El [apartado 8](../ud5.md#8-la-aplicación-completa) muestra la app de colores con todos estos cambios aplicados.

Documentación oficial recomendada:

- [Guía de arquitectura de apps](https://developer.android.com/topic/architecture)
- [Descripción general de ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel)
- [Corrutinas de Kotlin en Android](https://developer.android.com/kotlin/coroutines)
- [StateFlow y SharedFlow](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow)
- [Inyección de dependencias con Hilt](https://developer.android.com/training/dependency-injection/hilt-android)
- [Hilt y otras bibliotecas de Jetpack (`hiltViewModel()` en Compose)](https://developer.android.com/training/dependency-injection/hilt-jetpack)

## Enunciado

Partiendo de la Versión 1.5, reorganizad el proyecto en los paquetes `ui`, `domain`, `data` y `di`. Los repositorios de la aplicación (elementos propios, elementos comunes y autenticación) se definen como interfaces en el dominio y se implementan en la capa de datos. Cada ViewModel expone su estado con `StateFlow` y recibe los repositorios por el constructor; Hilt se encarga de crearlos y entregarlos. Al terminar, la aplicación debe funcionar exactamente igual que en la versión anterior.

## Requisitos

- Organizad el código en los paquetes de presentación (`ui`), dominio (`domain`), datos (`data`) e inyección de dependencias (`di`). Ningún archivo de `domain` puede importar clases de `ui` ni de `data`.
- Definid cada repositorio como una interfaz en `domain` y cread su implementación en `data`. Las funciones que acceden a los datos deben ser `suspend`.
- Mantened el almacenamiento en memoria para los elementos. La autenticación con Firebase de la Versión 1.3 pasa a estar detrás de su propia interfaz de repositorio.
- Cada ViewModel guarda su estado en un `MutableStateFlow` privado y lo expone como `StateFlow` de un `UiState`. Las pantallas lo leen con `collectAsStateWithLifecycle()`.
- Las pantallas no acceden a los repositorios: reciben el estado y avisan al ViewModel mediante eventos.
- Las operaciones con los repositorios se lanzan desde el ViewModel con `viewModelScope`. Mientras una operación está en curso, la pantalla muestra que se está cargando y sigue respondiendo.
- Configurad Hilt en el proyecto: clase `Application` con `@HiltAndroidApp`, `Activity` con `@AndroidEntryPoint`, ViewModels con `@HiltViewModel` obtenidos con `hiltViewModel()`, y un módulo en `di` que asocie cada interfaz con su implementación.
- Los repositorios deben ser únicos para toda la aplicación (`@Singleton`), de forma que un cambio hecho desde una pantalla se vea en las demás.
- Conservad el CRUD, las dos listas, la autenticación y la navegación de las versiones anteriores.
- No incluyáis claves privadas, contraseñas ni otros secretos en el repositorio.

## Criterios de finalización

- El proyecto está organizado en los paquetes `ui`, `domain`, `data` y `di`, y se respeta la regla de dependencias entre capas.
- Ningún ViewModel ni ninguna pantalla crea o nombra directamente una implementación de un repositorio.
- El estado de cada pantalla se expone con `StateFlow` y un `UiState`, y no queda ningún `mutableStateOf` dentro de los ViewModels.
- La aplicación arranca y se usa con Hilt sin errores, y las operaciones muestran el estado de carga.
- El registro, el inicio de sesión, el CRUD de elementos propios, la lista de elementos comunes y la navegación funcionan igual que en la Versión 1.5.
- El PDF incluye la sección de investigación descrita en el apartado Entrega.

## Entrega

Entregad el código actualizado en el repositorio Git del proyecto. Añadid un PDF con capturas de la estructura de paquetes del proyecto y de la aplicación en funcionamiento (incluido el estado de carga), y adjuntadlo a la actividad correspondiente de Moodle. Incluid también la URL del repositorio y un vídeo breve que demuestre que la aplicación funciona igual que en la versión anterior. Consultad los requisitos comunes de entrega en el [enunciado general](../enunciado_proyecto.md).

Por ser una versión de investigación, el PDF debe incluir además una sección de investigación con:

- Qué es el patrón MVVM, en qué se diferencia de MVC y MVP, y qué aporta organizar el proyecto en capas.
- Qué son las corrutinas y `StateFlow`, y qué problema resuelven en la aplicación.
- Qué es la inyección de dependencias y qué hace Hilt en el proyecto.
- Una tabla con las clases de cada capa (interfaces de repositorio, implementaciones, ViewModels, `UiState` y módulos de Hilt) y el archivo en que se encuentran.
- Las anotaciones de Hilt utilizadas y en qué archivo del proyecto se aplica cada una.
- Los problemas encontrados y cómo se han resuelto.
- Las fuentes consultadas (documentación, artículos, vídeos), con su enlace.

> **Recordatorio:** a partir de la Versión 1.6 no se corregirán, y contarán como no entregadas, las entregas fuera de plazo sin autorización previa, las que no estén en Moodle, las que no incluyan el vídeo de la app funcionando, el PDF con las capturas o la URL del repositorio, y aquellas cuyo repositorio no tenga los commits de la versión dentro del plazo. La memoria en PDF debe estar redactada por el propio alumno: cualquier memoria generada con IA contará también como no entregada. Consultad el detalle en las [entregas que no se corregirán](../enunciado_proyecto.md#entregas-que-no-se-corregirán-a-partir-de-la-versión-16).
