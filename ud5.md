---
title: UD5. Patrones de diseño
description: "<strong>Módulo:</strong> Programación Multimedia y Dispositivos Móviles <br> <strong>Profesor:</strong> Matías Montávez Sánchez"
---
[⌂ Volver al inicio](index.md)

**[<span style="color: purple;">Simulador componentes</span>](jetpack_compose_studio.html)**

## Índice

0. [Resumen de términos](#0-resumen-de-términos)
1. [Objetivos](#1-objetivos)
2. [Dos listas: elementos propios y elementos comunes](#2-dos-listas-elementos-propios-y-elementos-comunes)
3. [Patrones de arquitectura: MVC, MVP y MVVM](#3-patrones-de-arquitectura-mvc-mvp-y-mvvm)
4. [Corrutinas](#4-corrutinas)
5. [El estado como flujo: StateFlow](#5-el-estado-como-flujo-stateflow)
6. [Clean Architecture](#6-clean-architecture)
7. [Inyección de dependencias con Hilt](#7-inyección-de-dependencias-con-hilt)
8. [La aplicación completa](#8-la-aplicación-completa)
9. [Actividades](#9-actividades)
    - [9.1 Mis libros y Biblioteca](#91-actividad-1-mis-libros-y-biblioteca)
    - [9.2 Resumen de los patrones de arquitectura](#92-actividad-2-resumen-de-los-patrones-de-arquitectura)
    - [9.3 Corrutinas, StateFlow y Hilt](#93-actividad-3-corrutinas-stateflow-y-hilt)
    - [9.4 Películas con MVVM, StateFlow y Hilt](#94-actividad-4-películas-con-mvvm-stateflow-y-hilt)

---

## 0. Resumen de términos

| Término | Qué significa |
|---|---|
| [Patrón de arquitectura](#31-por-qué-hace-falta-un-patrón) | Forma de repartir el código de una aplicación en piezas con una responsabilidad cada una. |
| [MVC](#32-mvc-modelo-vista-controlador) | Modelo, Vista, Controlador. El controlador recibe los eventos y modifica la vista directamente. |
| [MVP](#33-mvp-modelo-vista-presentador) | Modelo, Vista, Presentador. El presentador llama a la vista a través de una interfaz. |
| [MVVM](#34-mvvm-modelo-vista-viewmodel) | Modelo, Vista, ViewModel. La vista observa el estado del ViewModel; el ViewModel no conoce la vista. |
| [Elementos comunes](#2-dos-listas-elementos-propios-y-elementos-comunes) | Datos iguales para todos los usuarios, que solo se pueden consultar. |
| [Corrutina](#qué-es-una-corrutina) | Bloque de código que puede pausarse mientras espera, sin bloquear el hilo, y continuar después por donde iba. |
| [`suspend`](#funciones-suspend) | Marca una función que puede esperar. Solo se puede llamar desde una corrutina o desde otra función `suspend`. |
| [`viewModelScope`](#lanzar-corrutinas-desde-el-viewmodel) | Ámbito de corrutinas del ViewModel. Sus corrutinas se cancelan cuando el ViewModel se destruye. |
| [`launch`](#qué-es-una-corrutina) | Empieza una corrutina dentro de un ámbito y vuelve enseguida, sin esperar a que termine. |
| [`runBlocking`](#qué-es-una-corrutina) | Crea una corrutina y bloquea el hilo hasta que termina. Solo se usa en ejemplos y pruebas, nunca en una aplicación Android. |
| [`async` y `await()`](#hacer-dos-cosas-a-la-vez-async-y-await) | `async` empieza una corrutina que calcula un resultado; `await()` espera ese resultado. Sirven para hacer varias tareas a la vez. |
| [`Dispatchers`](#cambiar-de-hilo-con-withcontext) | Indican en qué hilo se ejecuta una corrutina: `Main`, `IO` o `Default`. |
| [`withContext`](#cambiar-de-hilo-con-withcontext) | Ejecuta un bloque en otro hilo y devuelve su resultado. |
| [`StateFlow`](#51-mutablestateflow-y-stateflow) | Contenedor de un valor que avisa a quien lo observa cada vez que cambia. Es de solo lectura. |
| [`MutableStateFlow`](#51-mutablestateflow-y-stateflow) | Versión modificable de `StateFlow`. Se guarda como privada dentro del ViewModel. |
| [`update { }`](#52-cambiar-el-estado-con-update) | Cambia el valor de un `MutableStateFlow` a partir del valor actual. |
| [`collectAsStateWithLifecycle()`](#53-leer-el-estado-desde-compose) | Convierte un `StateFlow` en estado de Compose y deja de observarlo cuando la aplicación no se ve. |
| [Clean Architecture](#6-clean-architecture) | Organización del código en tres capas (presentación, dominio y datos) en la que el dominio no depende de las otras dos. |
| [Capa de dominio](#62-el-contrato-una-interfaz-en-el-dominio) | Modelos y contratos (interfaces) de los repositorios. Describe qué hace la aplicación sin depender de las otras capas. |
| [Capa de datos](#63-la-implementación-en-la-capa-de-datos) | Implementación de los repositorios y fuentes de datos. Decide dónde y cómo se guardan los datos. |
| [Caso de uso](#65-ampliación-casos-de-uso) | Clase con una sola acción de la aplicación, que se ejecuta con `invoke`. |
| [`operator fun invoke`](#65-ampliación-casos-de-uso) | Permite llamar a un objeto como si fuera una función: `obtenerMisColores()`. |
| [Dependencia](#64-inyección-de-dependencias-el-viewmodel-recibe-el-repositorio) | Objeto que otra clase necesita para funcionar. |
| [Inyección de dependencias](#64-inyección-de-dependencias-el-viewmodel-recibe-el-repositorio) | La clase recibe sus dependencias por el constructor en lugar de crearlas ella. |
| [Hilt](#71-añadir-hilt-al-proyecto) | Librería que crea las dependencias y las entrega a las clases que las piden. |
| [`@HiltAndroidApp`](#72-la-aplicación-y-la-activity) | Marca la clase `Application` donde Hilt guarda las dependencias de toda la aplicación. |
| [`@AndroidEntryPoint`](#72-la-aplicación-y-la-activity) | Permite que Hilt entregue dependencias a una `Activity`. |
| [`@Inject constructor`](#73-clases-que-hilt-sabe-crear-inject-y-singleton) | Indica a Hilt que puede crear la clase con ese constructor. |
| [`@Module` y `@Binds`](#74-interfaces-un-módulo-con-binds) | Módulo que indica a Hilt qué clase usar cuando se pide una interfaz. |
| [`@Provides`](#75-objetos-de-librerías-provides) | Función de un módulo que crea un objeto que Hilt no puede crear con `@Inject`. |
| [`@Singleton`](#73-clases-que-hilt-sabe-crear-inject-y-singleton) | Hilt crea un único objeto de esa clase para toda la aplicación. |
| [`@HiltViewModel` y `hiltViewModel()`](#76-el-viewmodel-con-hilt) | ViewModel cuyas dependencias entrega Hilt, y función de Compose que lo obtiene. |

---

## 1. Objetivos

Al terminar esta unidad, podrás:

1. Guardar en un repositorio dos listas, una modificable y otra de solo lectura, y ofrecerlas desde un único ViewModel compartido por todas las pantallas.
2. Mostrar dos listas distintas con un mismo composable que recibe las diferencias como parámetros, y abrir un mismo detalle con o sin opciones de edición según desde dónde se llegue.
3. Distinguir los patrones MVC, MVP y MVVM, y explicar por qué Compose usa MVVM.
4. Ejecutar operaciones que tardan con corrutinas, sin bloquear la pantalla, y mostrar que se está cargando.
5. Exponer el estado del ViewModel con `StateFlow` y leerlo desde Compose.
6. Organizar el proyecto en capas de presentación, dominio y datos, con el repositorio definido por una interfaz.
7. Entregar las dependencias a las clases con Hilt: `Application`, `Activity`, constructores, módulos y ViewModel.

Esta unidad continúa la app de colores de la UD4 (apartado 8.5). En el apartado 2 se le añaden dos secciones, «Mis colores» y «Paleta», con el ViewModel de la UD3: una lista de elementos propios y otra de elementos comunes. A partir del apartado 3, el código se reorganiza por etapas, sin cambiar lo que se ve en pantalla, con corrutinas, `StateFlow`, un repositorio definido por una interfaz e inyección de dependencias con Hilt.

> **Antes de empezar.** Esta unidad usa la arquitectura MVVM de la UD3 (apartado 6: repositorio, `UiState` y ViewModel) y la navegación de la UD4 (apartados 4.3, 7 y 8: argumentos, menú lateral y barra inferior). Si algo no te suena, repasa esos apartados.

> **Imports.** En los códigos de esta unidad no se muestran las líneas `import`, salvo cuando la clase está en un paquete poco evidente. Cuando Android Studio marque un nombre en rojo, sitúa el cursor encima y pulsa **Alt + Intro** → **Import**.

---

## 2. Dos listas: elementos propios y elementos comunes

**Qué se quiere conseguir.** La app de colores de la UD4 tiene secciones (Inicio, A, B, Acerca de) pero ningún dato que gestionar. Se le añaden dos secciones con listas de colores:

| Sección | Qué muestra | Qué se puede hacer |
|---|---|---|
| Mis colores | Los colores propios del usuario | Ver el detalle, añadir con el botón «+» y eliminar desde el detalle |
| Paleta | Colores comunes, iguales para todos los usuarios | Solo ver el detalle |

<img src="./assets/img/ud5_mis_colores.png" alt="Sección Mis colores: tarjetas Naranja, Morado y Color 3, botón «+» abajo a la derecha y barra inferior con un 3 sobre el icono de Mis colores" style="width: 180px; max-width: 48%; height: auto; border: 1px solid #CFD8DC;"> <img src="./assets/img/ud5_paleta.png" alt="Sección Paleta: texto «Colores comunes para todos los usuarios. Solo se pueden consultar.» y tarjetas Amarillo, Verde, Azul, Rojo y Gris, sin botón «+»" style="width: 180px; max-width: 48%; height: auto; border: 1px solid #CFD8DC;">

*Izquierda: «Mis colores», con el botón «+» para añadir. Derecha: «Paleta», con el aviso y sin botón «+».*

**Cómo se consigue.** Se parte del proyecto tal como quedó en el apartado 8.5 de la UD4 y se modifica en cinco etapas.

> **Proyecto de partida.** [Descarga aquí la app de colores](assets/proyectos/Navegacion-UD4.zip) tal como queda al terminar la UD4: pantallas Inicio, A, B, C y Acerca de, barra superior con menú de opciones, menú lateral y barra inferior. Descomprime el archivo y ábrelo en Android Studio con **File → Open**, eligiendo la carpeta `Navegacion-UD4`.

Al final de las etapas 2.4, 2.5 y 2.6, la aplicación compila y se puede ejecutar para ver el avance:

| Apartado | Qué se consigue | Archivos que se tocan |
|---|---|---|
| 2.2 | El modelo de un color y el repositorio con las dos listas | `ColorItem.kt` (nuevo), `ColorRepository.kt` (nuevo) |
| 2.3 | El estado y un único ViewModel con las dos listas | `build.gradle.kts`, `ColoresUiState.kt` (nuevo), `ColoresViewModel.kt` (nuevo), `AppNavegacion.kt` |
| 2.4 | Las secciones «Mis colores» y «Paleta», con la misma lista para las dos | `ListaColores.kt` (nuevo), `Rutas.kt`, `Secciones.kt`, `AppNavegacion.kt` |
| 2.5 | El detalle de un color, con «Eliminar» solo para los propios | `Rutas.kt`, `PantallaDetalleColor.kt` (nuevo), `AppNavegacion.kt` |
| 2.6 | El botón «+» para añadir y el contador de la barra inferior | `BarraInferior.kt`, `AppNavegacion.kt` |

El apartado 2.1 presenta antes las ideas que se usan, y el apartado 2.7 reúne el código completo de todos los archivos.

### 2.1 Las ideas

Las dos secciones se parecen mucho: las dos muestran una lista de colores en tarjetas y las dos abren el mismo detalle. Lo que cambia es qué datos tienen y qué se puede hacer con ellos. La forma de construirlas se apoya en cuatro ideas:

| Idea | Cómo se aplica | Apartado |
|---|---|---|
| Los datos comunes no se pueden modificar | El repositorio guarda los comunes en una `List` (de solo lectura) y los propios en una `MutableList`, y solo ofrece funciones para cambiar los propios | 2.2 |
| Un único estado para toda la aplicación | Un solo ViewModel con las dos listas, obtenido una vez en `AppNavegacion`, fuera del `NavHost` | 2.3 |
| Una pantalla, distintos datos | Un composable `ListaColores` que recibe la lista y el aviso como parámetros, y se usa en las dos secciones | 2.4 |
| Quien abre el detalle decide si se puede editar | La ruta del detalle lleva un argumento `editable`: `true` desde «Mis colores» y `false` desde la Paleta | 2.5 |

### 2.2 El modelo y el repositorio

#### El modelo de un color

Cada color tiene un identificador, un nombre y su valor. Crea el archivo **`ColorItem.kt`** en el mismo paquete que los demás (**New → Kotlin Class/File → File**):

```kotlin
package com.ejemplo.navegacion

data class ColorItem(
    val id: String = UUID.randomUUID().toString(),
    val nombre: String,
    val valor: Long   // 0xFFRRGGBB
)

fun ColorItem.hex(): String = "#%06X".format(valor and 0xFFFFFF)
```

- **`id`** identifica cada color. Su valor por defecto es un identificador aleatorio único (`UUID`), como el de `Hotel` en la UD3; el `import` es `java.util.UUID`.
- **`valor`** es el mismo número que se escribe en `Color(0xFFFFEB3B)` (UD2): `FF` es la opacidad y el resto, el color. Es de tipo `Long` porque `0xFFFFEB3B` no cabe en un `Int`.
- **`hex()`** es una función de extensión (UD1) que convierte el valor en el texto que se muestra en pantalla, por ejemplo `"#FFEB3B"`. `valor and 0xFFFFFF` quita la opacidad y `"%06X"` escribe el número en hexadecimal con seis cifras.

#### El repositorio con las dos listas

Crea el archivo **`ColorRepository.kt`**:

```kotlin
package com.ejemplo.navegacion

object ColorRepository {

    // Colores comunes: los mismos para todos los usuarios, solo de consulta
    private val coloresComunes = listOf(
        ColorItem(id = "amarillo", nombre = "Amarillo", valor = 0xFFFFEB3B),
        ColorItem(id = "verde", nombre = "Verde", valor = 0xFF4CAF50),
        ColorItem(id = "azul", nombre = "Azul", valor = 0xFF3F51B5),
        ColorItem(id = "rojo", nombre = "Rojo", valor = 0xFFF44336),
        ColorItem(id = "gris", nombre = "Gris", valor = 0xFF9E9E9E)
    )

    // Colores propios del usuario: se pueden añadir y borrar
    private val misColores = mutableListOf(
        ColorItem(id = "naranja", nombre = "Naranja", valor = 0xFFFF9800),
        ColorItem(id = "morado", nombre = "Morado", valor = 0xFF9C27B0)
    )

    fun getColoresComunes(): List<ColorItem> = coloresComunes

    fun getMisColores(): List<ColorItem> = misColores.toList()

    fun addColor(color: ColorItem) {
        misColores.add(color)
    }

    fun deleteColor(id: String) {
        misColores.removeAll { it.id == id }
    }
}
```

Es un repositorio como `HotelRepository` (UD3, apartado 6.2), con una diferencia: guarda dos listas y no de la misma forma.

`coloresComunes` es una `List` creada con `listOf`, que no tiene funciones para añadir ni borrar. `misColores` es una `MutableList`. Así, la regla «los colores comunes no se pueden modificar» no depende de que nadie se acuerde de cumplirla: no hay ninguna función del repositorio que los cambie, y aunque alguien la escribiera, `coloresComunes.add(...)` no compilaría.

`addColor` y `deleteColor` solo actúan sobre `misColores`. Si se llama a `deleteColor` con el `id` de un color común, `removeAll` no encuentra nada que borrar en esa lista y no hace nada.

`getMisColores()` devuelve `misColores.toList()`, una copia, por el mismo motivo que en la UD3: cada llamada devuelve una lista nueva y así Compose nota los cambios.

Todavía no se ve nada nuevo en pantalla: el repositorio se usa en el apartado siguiente.

### 2.3 El estado y el ViewModel

#### La dependencia del ViewModel

El proyecto de colores no tenía ViewModel. Para usar `viewModel()` en Compose hace falta la librería `lifecycle-viewmodel-compose` (UD3). Abre `build.gradle.kts (Module :app)` y añade esta línea dentro del bloque `dependencies`:

```kotlin
dependencies {
    // ... las dependencias que ya había
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.11.0")
}
```

Pulsa **Sync Now**.

#### El estado

El estado de la aplicación tiene las dos listas. Crea el archivo **`ColoresUiState.kt`**:

```kotlin
package com.ejemplo.navegacion

data class ColoresUiState(
    val misColores: List<ColorItem> = emptyList(),
    val coloresComunes: List<ColorItem> = emptyList()
)
```

#### El ViewModel

Crea el archivo **`ColoresViewModel.kt`**. Sigue el esquema de la UD3 (apartado 6.4): carga los datos en `init` y tiene una función por cada acción del usuario.

```kotlin
package com.ejemplo.navegacion

class ColoresViewModel : ViewModel() {

    var uiState by mutableStateOf(ColoresUiState())
        private set

    init {
        uiState = ColoresUiState(
            misColores = ColorRepository.getMisColores(),
            coloresComunes = ColorRepository.getColoresComunes()
        )
    }

    fun onAnadirColor() {
        val nuevo = ColorItem(
            nombre = "Color ${uiState.misColores.size + 1}",
            valor = 0xFF000000 or Random.nextLong(0x1000000)
        )
        ColorRepository.addColor(nuevo)
        uiState = uiState.copy(misColores = ColorRepository.getMisColores())
    }

    fun onBorrarColor(id: String) {
        ColorRepository.deleteColor(id)
        uiState = uiState.copy(misColores = ColorRepository.getMisColores())
    }
}
```

- **`init`** carga las dos listas del repositorio al crear el ViewModel.
- **`onAnadirColor`** crea un color nuevo que se llama «Color 3», «Color 4»... según cuántos haya, con un valor al azar: `Random.nextLong(0x1000000)` da un número entre 0 y `0xFFFFFF` (un color cualquiera), y `0xFF000000 or ...` le añade la opacidad completa. El `import` de `Random` es `kotlin.random.Random`.
- **`onBorrarColor`** borra el color con ese `id` y recarga la lista.
- **No hay funciones que cambien `coloresComunes`**: el ViewModel tampoco ofrece ninguna acción sobre ellos.

En las dos funciones se sigue el patrón de la UD3: pedir la operación al repositorio y después recargar la lista en el estado.

#### Un solo ViewModel en AppNavegacion

Las dos listas están en el mismo ViewModel, y el ViewModel se obtiene una sola vez. En **`AppNavegacion.kt`**, al principio de la función, debajo de `context`, añade estas dos líneas:

```kotlin
@Composable
fun AppNavegacion() {
    val navController = rememberNavController()
    val drawerState = rememberDrawerState(initialValue = DrawerValue.Closed)
    val scope = rememberCoroutineScope()
    val context = LocalContext.current

    val viewModel: ColoresViewModel = viewModel()   // nuevo
    val uiState = viewModel.uiState                 // nuevo

    // Pantalla actual (UD4, apartado 6.1)
    val entrada by navController.currentBackStackEntryAsState()
    // ... el resto, sin cambios
```

El sitio importa. Si `viewModel()` se llamara dentro de un `composable(...)` del `NavHost`, Android crearía un ViewModel distinto para cada destino: «Mis colores» tendría el suyo y el detalle otro. Al eliminar un color desde el detalle, se borraría del repositorio, pero el ViewModel de «Mis colores» no se enteraría y la lista seguiría mostrándolo. Con un único ViewModel en `AppNavegacion`, fuera del `NavHost`, todas las pantallas leen el mismo estado.

El contador de la barra inferior (apartado 2.6) es otro motivo para tenerlo ahí: la barra está fuera del `NavHost` y necesita saber cuántos colores propios hay.

### 2.4 Las dos secciones con una lista para las dos

#### Una lista reutilizable

Las dos secciones muestran lo mismo, una lista de colores en tarjetas, con dos diferencias: los datos y un texto explicativo que solo tiene la Paleta. En lugar de escribir dos pantallas, se escribe una que recibe esas diferencias como parámetros. Crea el archivo **`ListaColores.kt`**:

```kotlin
package com.ejemplo.navegacion

@Composable
fun ListaColores(
    colores: List<ColorItem>,
    aviso: String?,
    onColorClick: (ColorItem) -> Unit
) {
    LazyColumn(
        modifier = Modifier.fillMaxSize(),
        contentPadding = PaddingValues(16.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        if (aviso != null) {
            item {
                Text(
                    text = aviso,
                    style = MaterialTheme.typography.bodyMedium,
                    color = MaterialTheme.colorScheme.onSurfaceVariant
                )
            }
        }
        items(colores, key = { it.id }) { color ->
            TarjetaColor(color = color, onClick = { onColorClick(color) })
        }
    }
}

@Composable
fun TarjetaColor(color: ColorItem, onClick: () -> Unit) {
    Card(onClick = onClick, modifier = Modifier.fillMaxWidth()) {
        Row(
            modifier = Modifier.padding(16.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Box(
                modifier = Modifier
                    .size(40.dp)
                    .clip(CircleShape)
                    .background(Color(color.valor))
            )
            Spacer(Modifier.width(16.dp))
            Column {
                Text(color.nombre, style = MaterialTheme.typography.titleMedium)
                Text(color.hex(), style = MaterialTheme.typography.bodySmall)
            }
        }
    }
}
```

- **`aviso: String?`**: «Mis colores» pasa `null` y la lista empieza directamente por las tarjetas; la Paleta pasa el texto y aparece como primer elemento de la `LazyColumn`, con `item { }`.
- **`items(colores, key = { it.id })`** dibuja una tarjeta por color con una clave estable (UD3, apartado 3.4).
- **`Card(onClick = ...)`** hace que toda la tarjeta se pueda pulsar, con el efecto visual de pulsación de Material.
- **`Color(color.valor)`** convierte el número guardado en un color de Compose; `clip(CircleShape)` recorta el `Box` en círculo.
- **`onColorClick`**: la lista no navega; avisa de qué color se ha pulsado y quien la usa decide qué hacer.

#### Las rutas de las secciones

En **`Rutas.kt`** se añaden las dos rutas nuevas. El archivo queda así:

```kotlin
package com.ejemplo.navegacion

object Rutas {
    const val INICIO = "inicio"
    const val A = "a"
    const val B = "b"
    const val C = "c"
    const val ACERCA_DE = "acerca_de"
    const val MIS_COLORES = "mis_colores"   // nuevo
    const val PALETA = "paleta"             // nuevo
}
```

#### Las secciones en el menú y en la barra inferior

En **`Secciones.kt`**, la lista `seccionesMenu` se sustituye por esta, con las dos secciones nuevas justo después de Inicio:

```kotlin
val seccionesMenu = listOf(
    Seccion(Rutas.INICIO, "Inicio", Icons.Default.Home),
    Seccion(Rutas.MIS_COLORES, "Mis colores", Icons.Default.Person),          // nuevo
    Seccion(Rutas.PALETA, "Paleta", Icons.AutoMirrored.Filled.List),          // nuevo
    Seccion(Rutas.A, "Pantalla A", Icons.Default.Favorite),
    Seccion(Rutas.B, "Pantalla B", Icons.Default.Star),
    Seccion(Rutas.ACERCA_DE, "Acerca de", Icons.Default.Info)
)
```

El resto de `Secciones.kt` (`Seccion`, `esSeccion`, `esNivelSuperior` e `irASeccion`) no cambia.

El orden importa por `seccionesBarra = seccionesMenu.take(3)` (UD4, apartado 8.1): la barra inferior pasa a tener Inicio, Mis colores y Paleta, que son las secciones más usadas. Las pantallas A y B quedan solo en el menú lateral. Y como las dos secciones nuevas están en `seccionesMenu`, son de nivel superior: muestran ≡, tienen barra inferior y se marcan en el menú lateral sin escribir nada más.

#### Los destinos en AppNavegacion

En **`AppNavegacion.kt`** se añaden los dos destinos dentro del `NavHost`, después del de Acerca de:

```kotlin
                composable(Rutas.ACERCA_DE) {
                    PantallaAcercaDe()
                }
                composable(Rutas.MIS_COLORES) {                     // nuevo
                    ListaColores(
                        colores = uiState.misColores,
                        aviso = null,
                        onColorClick = { /* apartado 2.5 */ }
                    )
                }
                composable(Rutas.PALETA) {                          // nuevo
                    ListaColores(
                        colores = uiState.coloresComunes,
                        aviso = "Colores comunes para todos los usuarios. Solo se pueden consultar.",
                        onColorClick = { /* apartado 2.5 */ }
                    )
                }
            }   // fin del NavHost
```

La diferencia entre las dos secciones está en `AppNavegacion`, no en la pantalla: qué lista se pasa y qué aviso.

Y en el mismo archivo, en el `when` del título, dos líneas antes del `else`:

```kotlin
    val titulo = when (destino?.route) {
        Rutas.A -> "Pantalla A"
        Rutas.B -> "Pantalla B"
        Rutas.C -> "Pantalla C"
        Rutas.ACERCA_DE -> "Acerca de"
        Rutas.MIS_COLORES -> "Mis colores"   // nuevo
        Rutas.PALETA -> "Paleta"             // nuevo
        else -> "Inicio"
    }
```

Ejecuta la app. La barra inferior tiene Inicio, Mis colores y Paleta. «Mis colores» muestra Naranja y Morado; la Paleta, el aviso y los cinco colores comunes. Las tarjetas todavía no hacen nada al pulsarlas.

### 2.5 Un detalle para los dos tipos de color

El detalle es el mismo para los dos tipos de color. Lo único que cambia es si se muestra el botón «Eliminar». Esa información viaja en la ruta como un argumento `Boolean` (UD4, apartado 4.3).

#### La ruta del detalle

En **`Rutas.kt`**, dentro del `object`, debajo de `PALETA`, se añaden la ruta con sus dos huecos y la función que la rellena:

```kotlin
    const val MIS_COLORES = "mis_colores"
    const val PALETA = "paleta"
    const val DETALLE_COLOR = "color/{colorId}/{editable}"                       // nuevo

    fun detalleColor(colorId: String, editable: Boolean) = "color/$colorId/$editable"   // nuevo
}
```

`Rutas.detalleColor("naranja", true)` da `"color/naranja/true"`.

#### La pantalla de detalle

Crea el archivo **`PantallaDetalleColor.kt`**:

```kotlin
package com.ejemplo.navegacion

@Composable
fun PantallaDetalleColor(
    color: ColorItem?,
    editable: Boolean,
    onEliminar: () -> Unit
) {
    if (color == null) {
        Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
            Text("El color no existe")
        }
        return
    }
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Box(
            modifier = Modifier
                .fillMaxWidth()
                .height(200.dp)
                .clip(RoundedCornerShape(16.dp))
                .background(Color(color.valor))
        )
        Text(color.nombre, style = MaterialTheme.typography.headlineMedium)
        Text(color.hex(), style = MaterialTheme.typography.bodyLarge)
        if (editable) {
            Button(onClick = onEliminar) { Text("Eliminar") }
        } else {
            Text(
                text = "Color común: solo se puede consultar",
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
        }
    }
}
```

- **`color: ColorItem?`** puede ser `null` porque el color puede no encontrarse: por ejemplo, durante el instante en que se acaba de borrar y la pantalla todavía se está cerrando. En ese caso se muestra un texto y `return` termina la función sin dibujar el resto.
- **`if (editable)`** decide entre el botón «Eliminar» y un texto que explica que el color es de consulta.

#### Abrir el detalle desde las dos listas

En **`AppNavegacion.kt`**, las dos lambdas `onColorClick` que se dejaron vacías en el apartado 2.4 pasan a navegar al detalle. En «Mis colores» con `editable = true`:

```kotlin
                composable(Rutas.MIS_COLORES) {
                    ListaColores(
                        colores = uiState.misColores,
                        aviso = null,
                        onColorClick = { color ->                                              // cambia
                            navController.navigate(Rutas.detalleColor(color.id, editable = true))
                        }
                    )
                }
```

Y en la Paleta con `editable = false`:

```kotlin
                composable(Rutas.PALETA) {
                    ListaColores(
                        colores = uiState.coloresComunes,
                        aviso = "Colores comunes para todos los usuarios. Solo se pueden consultar.",
                        onColorClick = { color ->                                              // cambia
                            navController.navigate(Rutas.detalleColor(color.id, editable = false))
                        }
                    )
                }
```

#### El destino del detalle

En el mismo archivo se añade el destino dentro del `NavHost`, después del de la Paleta:

```kotlin
                composable(
                    route = Rutas.DETALLE_COLOR,
                    arguments = listOf(
                        navArgument("colorId") { type = NavType.StringType },
                        navArgument("editable") { type = NavType.BoolType }
                    )
                ) { backStackEntry ->
                    val colorId = backStackEntry.arguments?.getString("colorId") ?: ""
                    val editable = backStackEntry.arguments?.getBoolean("editable") ?: false
                    val color = (uiState.misColores + uiState.coloresComunes).find { it.id == colorId }
                    PantallaDetalleColor(
                        color = color,
                        editable = editable,
                        onEliminar = {
                            viewModel.onBorrarColor(colorId)
                            navController.popBackStack()
                        }
                    )
                }
            }   // fin del NavHost
```

- **`NavType.BoolType` y `getBoolean`** son los del apartado 4.3 de la UD4. Si falta el argumento, `editable` vale `false`: ante la duda, el color no se puede borrar.
- **`uiState.misColores + uiState.coloresComunes`** une las dos listas en una para buscar el color esté donde esté.
- **`onEliminar`** borra el color con el ViewModel y vuelve a la lista con `popBackStack()`.

Por último, en el `when` del título, una línea más antes del `else`: `Rutas.DETALLE_COLOR -> "Color"`.

El detalle no está en `seccionesMenu`, así que es de nivel inferior: muestra la flecha ←, no tiene barra inferior y no se puede abrir el menú deslizando el dedo.

> **¿Por qué un argumento y no mirar en qué lista está el color?** El detalle podría averiguarlo buscando el `id` en `misColores`. Con el argumento, la decisión la toma quien abre el detalle, que es quien sabe desde qué sección se llega. Además, en una aplicación real puede ocurrir que un mismo elemento aparezca en las dos listas (un elemento propio que el usuario ha compartido) y solo se pueda editar desde una de ellas.

Ejecuta la app. Al pulsar un color de «Mis colores», el detalle muestra «Eliminar»; al pulsarlo, el color desaparece de la lista. Al pulsar un color de la Paleta, el detalle muestra el texto de consulta.

<img src="./assets/img/ud5_detalle_propio.png" alt="Detalle de Color 3, un color propio: rectángulo verde, nombre, valor #4A7C1C y botón «Eliminar»" style="width: 180px; max-width: 48%; height: auto; border: 1px solid #CFD8DC;"> <img src="./assets/img/ud5_detalle_comun.png" alt="Detalle de Azul, un color común: rectángulo azul, nombre, valor #3F51B5 y el texto «Color común: solo se puede consultar»" style="width: 180px; max-width: 48%; height: auto; border: 1px solid #CFD8DC;">

*Izquierda: detalle abierto desde «Mis colores», con «Eliminar». Derecha: detalle abierto desde la Paleta, solo de consulta.*

### 2.6 El botón «+» y el contador

#### El contador de colores propios

El contador de la barra inferior (UD4, apartado 8.2) estaba fijo en 3 sobre Pantalla B. Ahora pasa a mostrar cuántos colores propios hay, sobre el icono de «Mis colores». En **`BarraInferior.kt`** cambian dos cosas: la función recibe el número como parámetro y el `if` del icono compara con `Rutas.MIS_COLORES`. El archivo queda así:

```kotlin
package com.ejemplo.navegacion

val seccionesBarra = seccionesMenu.take(3)   // Inicio, Mis colores, Paleta

@Composable
fun BarraInferior(
    destino: NavDestination?,
    numMisColores: Int,                                                  // nuevo
    onSeccionClick: (Seccion) -> Unit
) {
    NavigationBar {
        seccionesBarra.forEach { seccion ->
            NavigationBarItem(
                selected = destino.esSeccion(seccion),
                onClick = { onSeccionClick(seccion) },
                icon = {
                    if (seccion.ruta == Rutas.MIS_COLORES) {                  // cambia
                        BadgedBox(badge = { Badge { Text("$numMisColores") } }) {   // cambia
                            Icon(seccion.icono, contentDescription = null)
                        }
                    } else {
                        Icon(seccion.icono, contentDescription = null)
                    }
                },
                label = { Text(seccion.titulo) }
            )
        }
    }
}
```

En **`AppNavegacion.kt`**, la llamada a `BarraInferior`, dentro de `bottomBar`, recibe el número:

```kotlin
            bottomBar = {
                if (esNivelSuperior) {
                    BarraInferior(
                        destino = destino,
                        numMisColores = uiState.misColores.size,   // nuevo
                        onSeccionClick = { seccion -> navController.irASeccion(seccion.ruta) }
                    )
                }
            },
```

Al añadir o eliminar un color, el estado cambia y el número se actualiza solo.

#### El botón «+»

El botón flotante «+» aparece solo en «Mis colores». Como ahora hay dos botones flotantes según la pantalla (el de B que lleva a C y este), el `if` del apartado 8.3 de la UD4 pasa a ser un `when`. En **`AppNavegacion.kt`**, el parámetro `floatingActionButton` del `Scaffold` queda así:

```kotlin
            floatingActionButton = {
                when (destino?.route) {
                    Rutas.B -> FloatingActionButton(onClick = { navController.navigate(Rutas.C) }) {
                        Icon(Icons.AutoMirrored.Filled.ArrowForward, contentDescription = "Ir a la pantalla C")
                    }
                    Rutas.MIS_COLORES -> FloatingActionButton(onClick = { viewModel.onAnadirColor() }) {   // nuevo
                        Icon(Icons.Default.Add, contentDescription = "Añadir color")
                    }
                }
            }
```

`when` sin `else` no dibuja nada en el resto de pantallas, igual que el `if` sin `else`.

Ejecuta la app. En «Mis colores», el botón «+» añade «Color 3», «Color 4»..., cada uno de un color al azar, y el contador de la barra inferior sube. Al eliminar uno desde el detalle, baja.

<img src="./assets/img/ud5_menu_lateral.png" alt="Menú lateral con las opciones Inicio, Mis colores (marcada), Paleta, Pantalla A, Pantalla B y Acerca de, y Cerrar sesión" style="width: 180px; max-width: 48%; height: auto; border: 1px solid #CFD8DC;">

*El menú lateral con las dos secciones nuevas.*

| Acción | Qué ocurre |
|---|---|
| Barra → Mis colores | Se ven Naranja y Morado; el contador marca 2 |
| Pulsa «+» | `viewModel.onAnadirColor()` añade «Color 3»; la lista y el contador se actualizan |
| Pulsa «Color 3» | Detalle con «Eliminar» (`editable = true`) |
| Pulsa «Eliminar» | `viewModel.onBorrarColor(...)` y `popBackStack()`; vuelve a la lista sin «Color 3» |
| Barra → Paleta | Aviso y cinco colores, sin botón «+» |
| Pulsa «Azul» | Detalle sin «Eliminar» (`editable = false`) |

### 2.7 El código completo

Este apartado reúne el código completo de los archivos nuevos y de los que cambian, tal como quedan al terminar los apartados 2.2 a 2.6. Sirve para comparar con tu proyecto si algo no compila o no funciona. Los archivos de la UD4 que no aparecen aquí (`BarraSuperior.kt`, `MenuLateral.kt`, `Pantallas.kt`, `MainActivity.kt`) no cambian.

```text
app/src/main/java/com/ejemplo/navegacion/
├── ColorItem.kt              ← nuevo
├── ColorRepository.kt        ← nuevo
├── ColoresUiState.kt         ← nuevo
├── ColoresViewModel.kt       ← nuevo
├── ListaColores.kt           ← nuevo: ListaColores y TarjetaColor
├── PantallaDetalleColor.kt   ← nuevo
├── Rutas.kt                  ← cambia
├── Secciones.kt              ← cambia: seccionesMenu
├── BarraInferior.kt          ← cambia: contador de colores propios
├── AppNavegacion.kt          ← cambia
└── ... los demás archivos de la UD4, sin cambios
```

`ColorItem.kt`, `ColorRepository.kt` y `ColoresUiState.kt` son los del apartado 2.2 y 2.3, `ListaColores.kt` el del apartado 2.4, `PantallaDetalleColor.kt` el del apartado 2.5 y `BarraInferior.kt` el del apartado 2.6.

**`ColoresViewModel.kt`**:

```kotlin
package com.ejemplo.navegacion

class ColoresViewModel : ViewModel() {

    var uiState by mutableStateOf(ColoresUiState())
        private set

    init {
        uiState = ColoresUiState(
            misColores = ColorRepository.getMisColores(),
            coloresComunes = ColorRepository.getColoresComunes()
        )
    }

    fun onAnadirColor() {
        val nuevo = ColorItem(
            nombre = "Color ${uiState.misColores.size + 1}",
            valor = 0xFF000000 or Random.nextLong(0x1000000)
        )
        ColorRepository.addColor(nuevo)
        uiState = uiState.copy(misColores = ColorRepository.getMisColores())
    }

    fun onBorrarColor(id: String) {
        ColorRepository.deleteColor(id)
        uiState = uiState.copy(misColores = ColorRepository.getMisColores())
    }
}
```

**`Rutas.kt`**:

```kotlin
package com.ejemplo.navegacion

object Rutas {
    const val INICIO = "inicio"
    const val A = "a"
    const val B = "b"
    const val C = "c"
    const val ACERCA_DE = "acerca_de"
    const val MIS_COLORES = "mis_colores"
    const val PALETA = "paleta"
    const val DETALLE_COLOR = "color/{colorId}/{editable}"

    fun detalleColor(colorId: String, editable: Boolean) = "color/$colorId/$editable"
}
```

**`Secciones.kt`**:

```kotlin
package com.ejemplo.navegacion

data class Seccion(
    val ruta: String,
    val titulo: String,
    val icono: ImageVector
)

val seccionesMenu = listOf(
    Seccion(Rutas.INICIO, "Inicio", Icons.Default.Home),
    Seccion(Rutas.MIS_COLORES, "Mis colores", Icons.Default.Person),
    Seccion(Rutas.PALETA, "Paleta", Icons.AutoMirrored.Filled.List),
    Seccion(Rutas.A, "Pantalla A", Icons.Default.Favorite),
    Seccion(Rutas.B, "Pantalla B", Icons.Default.Star),
    Seccion(Rutas.ACERCA_DE, "Acerca de", Icons.Default.Info)
)

fun NavDestination?.esSeccion(seccion: Seccion): Boolean =
    this?.route == seccion.ruta

fun NavDestination?.esNivelSuperior(): Boolean =
    seccionesMenu.any { this.esSeccion(it) }

fun NavController.irASeccion(ruta: String) {
    navigate(ruta) {
        popUpTo(Rutas.INICIO) { saveState = true }
        launchSingleTop = true
        restoreState = true
    }
}
```

**`AppNavegacion.kt`**:

```kotlin
package com.ejemplo.navegacion

@Composable
fun AppNavegacion() {
    val navController = rememberNavController()
    val drawerState = rememberDrawerState(initialValue = DrawerValue.Closed)
    val scope = rememberCoroutineScope()
    val context = LocalContext.current

    // Un único ViewModel para todas las pantallas (apartado 2.3)
    val viewModel: ColoresViewModel = viewModel()
    val uiState = viewModel.uiState

    val entrada by navController.currentBackStackEntryAsState()
    val destino = entrada?.destination

    val titulo = when (destino?.route) {
        Rutas.A -> "Pantalla A"
        Rutas.B -> "Pantalla B"
        Rutas.C -> "Pantalla C"
        Rutas.ACERCA_DE -> "Acerca de"
        Rutas.MIS_COLORES -> "Mis colores"
        Rutas.PALETA -> "Paleta"
        Rutas.DETALLE_COLOR -> "Color"
        else -> "Inicio"
    }
    val esNivelSuperior = destino.esNivelSuperior()

    ModalNavigationDrawer(
        drawerState = drawerState,
        gesturesEnabled = esNivelSuperior,
        drawerContent = {
            ContenidoMenuLateral(
                usuario = usuarioEjemplo,
                destino = destino,
                onSeccionClick = { seccion ->
                    scope.launch { drawerState.close() }
                    navController.irASeccion(seccion.ruta)
                },
                onCerrarSesion = {
                    scope.launch { drawerState.close() }
                    Toast.makeText(context, "Cerrar sesión: UD4, apartado 9.5", Toast.LENGTH_SHORT).show()
                }
            )
        }
    ) {
        Scaffold(
            topBar = {
                BarraSuperior(
                    titulo = titulo,
                    esNivelSuperior = esNivelSuperior,
                    onAbrirMenu = { scope.launch { drawerState.open() } },
                    onVolver = { navController.navigateUp() },
                    onInicio = { navController.popBackStack(route = Rutas.INICIO, inclusive = false) },
                    onIrA = { navController.irASeccion(Rutas.A) },
                    onIrB = { navController.irASeccion(Rutas.B) }
                )
            },
            bottomBar = {
                if (esNivelSuperior) {
                    BarraInferior(
                        destino = destino,
                        numMisColores = uiState.misColores.size,
                        onSeccionClick = { seccion -> navController.irASeccion(seccion.ruta) }
                    )
                }
            },
            floatingActionButton = {
                when (destino?.route) {
                    Rutas.B -> FloatingActionButton(onClick = { navController.navigate(Rutas.C) }) {
                        Icon(Icons.AutoMirrored.Filled.ArrowForward, contentDescription = "Ir a la pantalla C")
                    }
                    Rutas.MIS_COLORES -> FloatingActionButton(onClick = { viewModel.onAnadirColor() }) {
                        Icon(Icons.Default.Add, contentDescription = "Añadir color")
                    }
                }
            }
        ) { innerPadding ->
            NavHost(
                navController = navController,
                startDestination = Rutas.INICIO,
                modifier = Modifier.padding(innerPadding)
            ) {
                composable(Rutas.INICIO) {
                    PantallaInicio(
                        onIrA = { navController.irASeccion(Rutas.A) },
                        onIrB = { navController.irASeccion(Rutas.B) }
                    )
                }
                composable(Rutas.A) {
                    PantallaA(onAtras = { navController.popBackStack() })
                }
                composable(Rutas.B) {
                    PantallaB(
                        onAtras = { navController.popBackStack() },
                        onSiguiente = { navController.navigate(Rutas.C) }
                    )
                }
                composable(Rutas.C) {
                    PantallaC(
                        onAtras = { navController.popBackStack() },
                        onInicio = { navController.popBackStack(route = Rutas.INICIO, inclusive = false) }
                    )
                }
                composable(Rutas.ACERCA_DE) {
                    PantallaAcercaDe()
                }
                composable(Rutas.MIS_COLORES) {
                    ListaColores(
                        colores = uiState.misColores,
                        aviso = null,
                        onColorClick = { color ->
                            navController.navigate(Rutas.detalleColor(color.id, editable = true))
                        }
                    )
                }
                composable(Rutas.PALETA) {
                    ListaColores(
                        colores = uiState.coloresComunes,
                        aviso = "Colores comunes para todos los usuarios. Solo se pueden consultar.",
                        onColorClick = { color ->
                            navController.navigate(Rutas.detalleColor(color.id, editable = false))
                        }
                    )
                }
                composable(
                    route = Rutas.DETALLE_COLOR,
                    arguments = listOf(
                        navArgument("colorId") { type = NavType.StringType },
                        navArgument("editable") { type = NavType.BoolType }
                    )
                ) { backStackEntry ->
                    val colorId = backStackEntry.arguments?.getString("colorId") ?: ""
                    val editable = backStackEntry.arguments?.getBoolean("editable") ?: false
                    val color = (uiState.misColores + uiState.coloresComunes).find { it.id == colorId }
                    PantallaDetalleColor(
                        color = color,
                        editable = editable,
                        onEliminar = {
                            viewModel.onBorrarColor(colorId)
                            navController.popBackStack()
                        }
                    )
                }
            }

            // Atrás cierra el menú si está abierto (UD4, apartado 7.2)
            BackHandler(enabled = drawerState.isOpen) {
                scope.launch { drawerState.close() }
            }
        }
    }
}
```

---

## 3. Patrones de arquitectura: MVC, MVP y MVVM

> **Trabajo autónomo.** Este apartado no se explica en clase. Lee el apartado y haz la [actividad 9.2](#92-actividad-2-resumen-de-los-patrones-de-arquitectura), que incluye un vídeo y enlaces de consulta.

### 3.1 Por qué hace falta un patrón

Una aplicación tiene tres tipos de código: el que dibuja la pantalla, el que decide qué hacer cuando el usuario pulsa algo y el que guarda los datos. Si se mezclan en el mismo sitio, cualquier cambio obliga a tocarlo todo: cambiar de dónde vienen los datos obliga a cambiar la pantalla, y cambiar la pantalla obliga a revisar la lógica.

Un patrón de arquitectura es una forma acordada de repartir ese código en piezas, cada una con una responsabilidad y con reglas sobre qué pieza puede hablar con cuál. Los tres más usados en Android son MVC, MVP y MVVM. Los tres tienen un Modelo (los datos) y una Vista (la pantalla); se diferencian en la pieza del medio y en cómo actualiza la pantalla.

<img class="diagrama" src="./assets/img/ud5_patrones.svg" alt="Los tres patrones: en MVC el controlador recibe los eventos y cambia los elementos de la vista; en MVP el presentador llama a la vista a través de una interfaz; en MVVM la vista envía eventos al ViewModel y observa su estado, y el ViewModel no conoce la vista" style="width: 100%; height: auto;">

### 3.2 MVC: Modelo, Vista, Controlador

El controlador recibe los eventos y, después de consultar o modificar el modelo, cambia él mismo los elementos de la pantalla: pone un texto nuevo, añade una fila a la lista, oculta una imagen. Para hacerlo necesita una referencia a cada elemento de la vista, así que cualquier cambio en la pantalla obliga a cambiar el controlador. Además, si guarda referencias a elementos de una `Activity`, al girar el móvil la `Activity` se destruye y esas referencias apuntan a una pantalla que ya no existe.

En Compose, MVC no se puede aplicar: las pantallas son funciones, no objetos con elementos que otra clase pueda modificar desde fuera. La pantalla se vuelve a dibujar a partir de los datos.

### 3.3 MVP: Modelo, Vista, Presentador

MVP reduce ese acoplamiento con una interfaz. La vista declara qué puede mostrar, y el presentador solo conoce esa interfaz:

```kotlin
interface ElementosVista {
    fun mostrarElementos(elementos: List<Elemento>)
}

class ElementosPresentador(private val vista: ElementosVista) {

    fun onBorrar(id: String) {
        ElementoRepository.delete(id)
        vista.mostrarElementos(ElementoRepository.getAll())
    }
}
```

El presentador ya no sabe si la pantalla tiene una lista o una cuadrícula, pero tiene que llamar a la vista cada vez que algo cambia (`vista.mostrarElementos(...)`): si se olvida en una de sus funciones, la pantalla no se actualiza. Y sigue guardando una referencia a la vista, con el mismo problema al girar el móvil.

### 3.4 MVVM: Modelo, Vista, ViewModel

MVVM, el patrón de la UD3, elimina esa última dependencia: el ViewModel no conoce la vista ni guarda ninguna referencia a ella. En lugar de llamarla, guarda un estado, y la vista lo observa:

```kotlin
class ElementosViewModel : ViewModel() {

    var uiState by mutableStateOf(ElementosUiState())
        private set

    fun onBorrar(id: String) {
        ElementoRepository.delete(id)
        uiState = uiState.copy(elementos = ElementoRepository.getAll())
    }
}
```

Comparado con el presentador, la última línea ya no llama a nadie: solo cambia el estado, y la pantalla que lo lee se redibuja. Como no guarda referencias a la vista, el ViewModel sobrevive al giro del móvil (UD3, apartado 6.4). Es el patrón que recomienda Google para Compose, porque Compose dibuja las pantallas a partir de un estado, y eso es lo que ofrece el ViewModel.

### 3.5 Comparación

| | MVC | MVP | MVVM |
|---|---|---|---|
| Pieza del medio | Controlador | Presentador | ViewModel |
| Cómo se actualiza la pantalla | El controlador cambia los elementos | El presentador llama a métodos de la interfaz de la vista | La vista observa el estado y se redibuja |
| Qué conoce la pieza del medio de la vista | Todos sus elementos | Solo la interfaz | Nada |
| Encaja con Compose | No | Poco | Sí |

### 3.6 Lo que se mejora del MVVM de la UD3

El `ElementosViewModel` del apartado 3.4 es el esquema de la UD3. Funciona, pero tiene tres limitaciones que se notarán en cuanto los datos pasen a una base de datos (UD6) o a internet (UD7):

- **El repositorio se llama como si respondiera al instante.** `ElementoRepository.delete(id)` se ejecuta en el hilo que dibuja la pantalla. Una base de datos o una conexión tardan, y mientras tanto la aplicación se congela. El apartado 4 lo resuelve con corrutinas.
- **El estado es un `mutableStateOf`.** Es una clase de Compose dentro de una clase que no dibuja nada, y Room y Retrofit entregan los datos como flujos (`Flow`). El apartado 5 lo cambia por un `StateFlow`.
- **El ViewModel usa el repositorio por su nombre.** `ElementoRepository` es un `object` concreto; para guardar los datos en otro sitio habría que cambiar el ViewModel. El apartado 6 pone el repositorio detrás de una interfaz y el apartado 7 usa Hilt para entregarle la implementación.

Los tres cambios mejoran la organización interna. Lo que se ve en pantalla no cambia.

### 3.7 En la app de colores

`ColoresViewModel` (apartado 2.3) sigue el esquema de la UD3 y tiene las tres limitaciones: `uiState` es un `mutableStateOf` y las funciones llaman directamente al `object ColorRepository`. Al final de cada uno de los apartados siguientes hay un subapartado que aplica lo explicado a la app, y al terminarlo la app se ejecuta para comprobar el resultado:

| Apartado | Qué cambia en la app de colores | Qué se comprueba al ejecutar |
|---|---|---|
| 4.3 | `ColorRepository` tarda medio segundo en cada operación | Aparece una barra de carga y la app sigue respondiendo |
| 5.4 | `ColoresViewModel` expone el estado con `StateFlow` | Todo funciona igual que antes |
| 6.6 | Paquetes por capas; `ColorRepository` pasa a interfaz y se implementa en `ColorRepositoryImpl` | La app se cierra al arrancar: nadie crea el repositorio |
| 7.8 | Hilt crea el repositorio y el ViewModel | La app vuelve a funcionar |

---

## 4. Corrutinas

Un programa ejecuta sus instrucciones en un hilo, una detrás de otra. Cuando una instrucción tiene que esperar (leer un archivo, consultar una base de datos, descargar algo de internet), el hilo se queda parado hasta que termina, y mientras tanto no puede hacer nada más. Las corrutinas permiten esperar sin dejar el hilo parado.

El apartado 4.1 explica qué son las corrutinas con programas Kotlin sencillos, sin Android. El apartado 4.2 las aplica a una aplicación Android: el ViewModel y el repositorio.

### 4.1 Corrutinas en Kotlin

Los ejemplos de este apartado son programas con una función `main`, que se ejecutan en IntelliJ IDEA. Las corrutinas no forman parte de la librería estándar de Kotlin: hay que añadir la librería `kotlinx-coroutines-core`. Crea un proyecto con **File → New → Project...**, elige **Kotlin** y, en **Build system**, **Gradle**. En el archivo `build.gradle.kts` del proyecto, añade esta línea dentro del bloque `dependencies`:

```kotlin
dependencies {
    // ... las dependencias que ya había
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2")
}
```

Pulsa el botón **Load Gradle Changes** que aparece sobre el editor (o **Ctrl + Mayús + O**) para que IntelliJ descargue la librería. Todos los programas necesitan la línea `import kotlinx.coroutines.*` al principio del archivo; se muestra en algunos ejemplos y en el resto se omite.

#### Qué es una corrutina

Una corrutina es un bloque de código que se ejecuta de arriba abajo, como cualquier otro, pero que puede pausarse mientras espera y continuar después por donde iba. Mientras está pausada, el hilo queda libre para ejecutar otras cosas, por ejemplo otras corrutinas.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking {
    launch {
        delay(1000)
        println("Mundo")
    }
    println("Hola")
}
```

El programa escribe `Hola` y, un segundo después, `Mundo`:

```text
Hola
Mundo
```

- **`runBlocking { ... }`** crea una corrutina y hace que `main` espere a que terminen todas las corrutinas que hay dentro. Solo se usa en ejemplos y en pruebas, para poder ejecutar corrutinas desde un `main`; en una aplicación Android no se usa nunca, porque bloquea el hilo.
- **`launch { ... }`** empieza una corrutina nueva con el código de las llaves y vuelve enseguida, sin esperar a que termine. Por eso se ejecuta `println("Hola")` antes que `println("Mundo")`.
- **`delay(1000)`** pausa la corrutina durante un segundo sin bloquear el hilo.

#### Esperar sin bloquear el hilo

La diferencia entre `delay` y `Thread.sleep` se ve con dos corrutinas que trabajan a la vez:

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking {
    launch {
        repeat(3) { i ->
            println("Tarea A: $i")
            delay(500)
        }
    }
    launch {
        repeat(3) { i ->
            println("Tarea B: $i")
            delay(500)
        }
    }
}
```

```text
Tarea A: 0
Tarea B: 0
Tarea A: 1
Tarea B: 1
Tarea A: 2
Tarea B: 2
```

Las dos corrutinas se ejecutan en el mismo hilo. Cuando la tarea A llega a `delay(500)`, se pausa y el hilo pasa a ejecutar la tarea B; cuando B se pausa, el hilo vuelve a A. El programa tarda 1,5 segundos en total.

Si se cambia `delay(500)` por `Thread.sleep(500)`, la salida pasa a ser `A: 0`, `A: 1`, `A: 2`, `B: 0`, `B: 1`, `B: 2`, y el programa tarda 3 segundos. `Thread.sleep` no pausa la corrutina: bloquea el hilo entero, y la tarea B no puede empezar hasta que A termina.

<img class="diagrama" src="./assets/img/ud5_delay_sleep.svg" alt="Línea de tiempo de las tareas A y B en un mismo hilo. Con delay(500), cada tarea escribe y se pausa, y el hilo pasa a la otra: las dos se turnan y el programa termina a los 1,5 segundos. Con Thread.sleep(500), la tarea A bloquea el hilo durante 1,5 segundos, la tarea B no empieza hasta entonces y el programa termina a los 3 segundos" style="width: 100%; height: auto;">

#### Funciones suspend

Una función que contiene una espera se marca con `suspend`:

```kotlin
suspend fun descargarPerfil(): String {
    delay(1000)   // simula una descarga de un segundo
    return "Ana"
}

suspend fun descargarFotos(): Int {
    delay(1000)
    return 12
}
```

`suspend` indica que la función puede pausarse. `delay` solo se puede usar dentro de una función `suspend` o de una corrutina, y lo mismo ocurre con cualquier función `suspend`: si se llama desde una función normal, el compilador da el error *«Suspend function 'descargarPerfil' should be called only from a coroutine or another suspend function»*.

Dentro de una corrutina, las funciones `suspend` se llaman como cualquier otra función y se ejecutan en orden:

```kotlin
fun main() = runBlocking {
    val inicio = System.currentTimeMillis()
    val perfil = descargarPerfil()
    val fotos = descargarFotos()
    println("$perfil tiene $fotos fotos")
    println("Tiempo: ${System.currentTimeMillis() - inicio} ms")
}
```

```text
Ana tiene 12 fotos
Tiempo: 2012 ms
```

El código se lee como si no hubiera esperas: `perfil` recibe el resultado de la primera descarga y, cuando termina, empieza la segunda. Por eso tarda dos segundos.

#### Hacer dos cosas a la vez: async y await

Las dos descargas no dependen la una de la otra, así que podrían hacerse a la vez. `launch` no sirve, porque no devuelve ningún resultado. Para eso está `async`:

```kotlin
fun main() = runBlocking {
    val inicio = System.currentTimeMillis()
    val perfil = async { descargarPerfil() }
    val fotos = async { descargarFotos() }
    println("${perfil.await()} tiene ${fotos.await()} fotos")
    println("Tiempo: ${System.currentTimeMillis() - inicio} ms")
}
```

```text
Ana tiene 12 fotos
Tiempo: 1015 ms
```

`async { ... }` empieza una corrutina, como `launch`, pero devuelve un objeto con el que recoger después su resultado. `await()` espera a que esa corrutina termine y devuelve lo que ha calculado. Las dos descargas empiezan a la vez, y el programa tarda un segundo en lugar de dos.

<img class="diagrama" src="./assets/img/ud5_async.svg" alt="Línea de tiempo de las dos descargas. Una detrás de otra, descargarPerfil ocupa de 0 a 1 segundo y descargarFotos de 1 a 2: el total es de 2 segundos. Con async, las dos ocupan de 0 a 1 segundo a la vez y await recoge los dos resultados al cabo de 1 segundo" style="width: 100%; height: auto;">

| | `launch` | `async` |
|---|---|---|
| Qué devuelve | Nada que se pueda esperar con un resultado | Un objeto del que se obtiene el resultado con `await()` |
| Para qué se usa | Tareas que hacen algo y no devuelven nada | Tareas que calculan un resultado, sobre todo varias a la vez |

#### Cambiar de hilo con withContext

Las corrutinas de los ejemplos anteriores se ejecutan todas en el hilo de `main`. Con `delay` da igual, porque no ocupa el hilo; pero leer un archivo o una base de datos sí lo ocupa, y conviene hacerlo en otro hilo. Los `Dispatchers` indican en qué hilos se ejecuta una corrutina, y `withContext` ejecuta un bloque en otro hilo y devuelve su resultado:

```kotlin
import kotlinx.coroutines.*

suspend fun leerArchivo(): String = withContext(Dispatchers.IO) {
    println("Leyendo en ${Thread.currentThread().name}")
    delay(500)
    "contenido del archivo"
}

fun main() = runBlocking {
    println("Empieza en ${Thread.currentThread().name}")
    val texto = leerArchivo()
    println("Sigue en ${Thread.currentThread().name}: $texto")
}
```

```text
Empieza en main
Leyendo en DefaultDispatcher-worker-1
Sigue en main: contenido del archivo
```

`withContext(Dispatchers.IO) { ... }` ejecuta el bloque en un hilo preparado para operaciones de entrada y salida y devuelve lo que devuelve su última línea. Quien lo llama espera el resultado sin bloquearse y, al terminar, continúa en su propio hilo.

<img class="diagrama" src="./assets/img/ud5_withcontext.svg" alt="Dos hilos: main y el hilo de Dispatchers.IO llamado DefaultDispatcher-worker-1. En main se escribe «Empieza en main»; con withContext(Dispatchers.IO) la ejecución pasa al hilo de E/S, que escribe y espera con delay, mientras leerArchivo espera el resultado sin bloquear main; después vuelve a main con «contenido del archivo» y se escribe «Sigue en main»" style="width: 100%; height: auto;">

| Dispatcher | Para qué |
|---|---|
| `Dispatchers.IO` | Base de datos, archivos, internet |
| `Dispatchers.Default` | Cálculos largos, como ordenar listas enormes |
| `Dispatchers.Main` | El hilo principal de una aplicación Android, el que dibuja la pantalla (apartado 4.2) |

#### Ejercicios

Resuelve estos ejercicios en el proyecto de IntelliJ IDEA de este apartado. Empieza cada programa con `import kotlinx.coroutines.*`.

1. Antes de ejecutarlo, escribe qué salida crees que dará este programa y en qué orden. Después ejecútalo y compara.

    ```kotlin
    fun main() = runBlocking {
        println("1")
        launch {
            println("2")
            delay(300)
            println("3")
        }
        launch {
            println("4")
        }
        println("5")
    }
    ```

2. Ejecuta el ejemplo de las tareas A y B. Cambia `delay(500)` por `Thread.sleep(500)` en las dos tareas, mide el tiempo total con `System.currentTimeMillis()` y explica la diferencia.
3. Escribe una función `suspend fun descargar(nombre: String, milisegundos: Long): String` que espere el tiempo indicado con `delay` y devuelva `"$nombre descargado"`. Desde `main`, descarga tres archivos de 1000, 1500 y 500 milisegundos uno detrás de otro y muestra el tiempo total. Después descárgalos a la vez con `async` y compara los tiempos.
4. Intenta llamar a `descargar` desde una función normal (sin `suspend`) y copia el error que da el compilador. Explica qué significa.
5. Haz que `descargar` trabaje en `Dispatchers.IO` con `withContext` y escribe en cada descarga el nombre del hilo con `Thread.currentThread().name`. ¿En qué hilo se escribe el resultado final en `main`?

### 4.2 Corrutinas en aplicaciones Android

#### El hilo principal

Una aplicación Android tiene un hilo principal que dibuja la pantalla y atiende los toques del usuario. Si en ese hilo se hace algo que tarda, la aplicación se queda congelada: no se dibuja nada y los botones no responden. Es lo que ocurriría con un repositorio que tarda en leer los datos:

```kotlin
fun getAll(): List<Elemento> {
    Thread.sleep(2000)   // simula el tiempo de una base de datos
    return elementos.toList()
}
```

Si el ViewModel llama a `getAll()` desde una función normal, se ejecuta en el hilo principal y la pantalla se congela dos segundos. Si la espera pasa de unos cinco segundos, Android muestra el aviso «La aplicación no responde» (ANR, *Application Not Responding*) y ofrece cerrarla.

La solución es la del apartado 4.1: las funciones del repositorio son `suspend`, y el ViewModel las llama desde una corrutina.

#### Lanzar corrutinas desde el ViewModel

En Android no se usa `runBlocking`. El ViewModel lanza sus corrutinas con `viewModelScope.launch`:

```kotlin
fun onBorrar(id: String) {
    viewModelScope.launch {
        ElementoRepository.delete(id)
        val elementos = ElementoRepository.getAll()
        uiState = uiState.copy(elementos = elementos)
    }
}
```

`launch` funciona como en el apartado 4.1: empieza la corrutina y vuelve enseguida, así que `onBorrar` termina sin esperar y el botón que la ha llamado no se queda bloqueado. Dentro de la corrutina, las líneas se ejecutan en orden: se borra, se lee la lista y se actualiza el estado.

Las corrutinas de `viewModelScope` se ejecutan en el hilo principal (`Dispatchers.Main`). Mientras esperan a una función `suspend`, el hilo queda libre para dibujar la pantalla, y al terminar la espera vuelven a él. Por eso el estado se puede cambiar igual que en la UD3, con `uiState = uiState.copy(...)`.

`viewModelScope` es el ámbito de las corrutinas del ViewModel. Un ámbito decide cuánto viven sus corrutinas: las de `viewModelScope` se cancelan solas cuando el ViewModel se destruye, así que ninguna tarea sigue trabajando para una pantalla que ya no existe.

| Ámbito | Dónde se usa | Cuándo se cancelan sus corrutinas |
|---|---|---|
| `viewModelScope` | En el ViewModel: operaciones con datos | Cuando el ViewModel se destruye |
| `rememberCoroutineScope()` | En un composable: animaciones de la interfaz, como abrir el menú lateral (UD4) | Cuando el composable deja de dibujarse |

La carga inicial también necesita una corrutina. Como `init` no es una función `suspend`, lanza una:

```kotlin
init {
    cargar()
}

private fun cargar() {
    viewModelScope.launch {
        val elementos = ElementoRepository.getAll()
        uiState = uiState.copy(elementos = elementos)
    }
}
```

#### El repositorio trabaja en otro hilo

Las funciones del repositorio pasan a ser `suspend`, y el trabajo que ocupa el hilo se hace en `Dispatchers.IO` con `withContext`, como en el apartado 4.1:

```kotlin
suspend fun getAll(): List<Elemento> = withContext(Dispatchers.IO) {
    delay(500)   // simula el tiempo de una base de datos
    elementos.toList()
}
```

En las funciones que no devuelven nada, el `withContext` va dentro de las llaves de la función:

```kotlin
suspend fun add(elemento: Elemento) {
    withContext(Dispatchers.IO) {
        delay(500)
        elementos.add(elemento)
    }
}
```

`withContext` va en el repositorio, no en el ViewModel. Así el repositorio se puede llamar desde el hilo principal sin riesgo: quien lo usa no tiene que acordarse de cambiar de hilo, y si el repositorio pasa a usar otro sistema de datos, sigue decidiendo él en qué hilo trabaja. Es lo que recomienda la guía de arquitectura de Android.

#### Mostrar que se está cargando

Mientras la corrutina espera, conviene que el usuario vea que algo está pasando. El estado incluye un dato para ello:

```kotlin
data class ElementosUiState(
    val elementos: List<Elemento> = emptyList(),
    val cargando: Boolean = false
)
```

El ViewModel lo pone a `true` al empezar cada operación y a `false` al terminar, en la misma asignación en la que guarda el resultado:

```kotlin
fun onBorrar(id: String) {
    viewModelScope.launch {
        uiState = uiState.copy(cargando = true)
        ElementoRepository.delete(id)
        val elementos = ElementoRepository.getAll()
        uiState = uiState.copy(elementos = elementos, cargando = false)
    }
}
```

<img class="diagrama" src="./assets/img/ud5_corrutina.svg" alt="Recorrido de una corrutina: empieza en el hilo principal con launch y cargando = true; con withContext(IO) pasa al hilo de E/S a leer los datos mientras el hilo principal queda libre para dibujar; al terminar vuelve al hilo principal y actualiza el uiState con cargando = false" style="width: 100%; height: auto;">

La pantalla lee `cargando` y muestra un indicador:

```kotlin
Column(modifier = Modifier.fillMaxSize()) {
    if (uiState.cargando) {
        LinearProgressIndicator(modifier = Modifier.fillMaxWidth())
    }
    LazyColumn { /* ... la lista ... */ }
}
```

`LinearProgressIndicator` sin valor de progreso dibuja una barra animada que indica que se está trabajando, sin decir cuánto falta. Se pone encima de la lista y no en su lugar, para que el usuario siga viendo los datos mientras se completa la operación.

### 4.3 En la app de colores

Antes de cambiar nada se puede ver el problema. En **`ColorRepository.kt`**, añade `Thread.sleep(2000)` al principio de `getMisColores()`, ejecuta la app, pulsa «+» e intenta abrir el menú lateral: durante dos segundos no responde. Quita el `Thread.sleep`.

En **`ColorRepository.kt`**, las cuatro funciones pasan a ser `suspend`, con `withContext(Dispatchers.IO)` y una espera de medio segundo que simula una base de datos:

```kotlin
    suspend fun getMisColores(): List<ColorItem> = withContext(Dispatchers.IO) {
        delay(500)
        misColores.toList()
    }

    suspend fun addColor(color: ColorItem) {
        withContext(Dispatchers.IO) {
            delay(500)
            misColores.add(color)
        }
    }
```

`getColoresComunes()` se escribe como `getMisColores()`, y `deleteColor(id)` como `addColor`.

En **`ColoresUiState.kt`** se añade `val cargando: Boolean = false`, y **`ColoresViewModel.kt`** lanza una corrutina en cada operación. Queda así:

```kotlin
class ColoresViewModel : ViewModel() {

    var uiState by mutableStateOf(ColoresUiState())
        private set

    init {
        cargarColores()
    }

    private fun cargarColores() {
        viewModelScope.launch {
            uiState = uiState.copy(cargando = true)
            val misColores = ColorRepository.getMisColores()
            val comunes = ColorRepository.getColoresComunes()
            uiState = uiState.copy(misColores = misColores, coloresComunes = comunes, cargando = false)
        }
    }

    fun onAnadirColor() {
        viewModelScope.launch {
            uiState = uiState.copy(cargando = true)
            val nuevo = ColorItem(
                nombre = "Color ${uiState.misColores.size + 1}",
                valor = 0xFF000000 or Random.nextLong(0x1000000)
            )
            ColorRepository.addColor(nuevo)
            val misColores = ColorRepository.getMisColores()
            uiState = uiState.copy(misColores = misColores, cargando = false)
        }
    }

    fun onBorrarColor(id: String) {
        viewModelScope.launch {
            uiState = uiState.copy(cargando = true)
            ColorRepository.deleteColor(id)
            val misColores = ColorRepository.getMisColores()
            uiState = uiState.copy(misColores = misColores, cargando = false)
        }
    }
}
```

El estado se sigue guardando con `mutableStateOf`, como en la UD3: las corrutinas lanzadas con `viewModelScope.launch` se ejecutan en el hilo principal, así que pueden cambiar `uiState` igual que antes.

En **`ListaColores.kt`**, `ListaColores` recibe un parámetro `cargando: Boolean` y envuelve la `LazyColumn` en una `Column` con el `LinearProgressIndicator` encima, como en el apartado 4.2 (el código completo está en el apartado 8.5). En **`AppNavegacion.kt`**, las dos llamadas a `ListaColores` reciben `cargando = uiState.cargando`.

Ejecuta la app y pulsa «+». La barra de carga aparece durante un segundo (dos esperas de medio segundo: añadir y leer) y después se ve el color nuevo. Mientras tanto, el menú lateral se abre sin problemas.

<img src="./assets/img/ud5_cargando.png" alt="Mis colores justo después de pulsar «+»: barra de progreso bajo la barra superior y la lista con Naranja y Morado" style="width: 180px; max-width: 48%; height: auto; border: 1px solid #CFD8DC;"> <img src="./assets/img/ud5_mis_colores.png" alt="Mis colores un segundo después: sin barra de progreso y con Color 3 añadido" style="width: 180px; max-width: 48%; height: auto; border: 1px solid #CFD8DC;">

*Izquierda: justo después de pulsar «+», con la barra de carga. Derecha: un segundo después, con el color añadido.*

---

## 5. El estado como flujo: StateFlow

En la UD3 (apartados 6.3 y 6.4), el estado de la interfaz es una `data class`, el `UiState`, que reúne todo lo que la pantalla necesita para dibujarse. El ViewModel guarda el valor actual de esa `data class` en una propiedad hecha con `mutableStateOf`:

```kotlin
data class ElementosUiState(
    val elementos: List<Elemento> = emptyList(),
    val cargando: Boolean = false
)

class ElementosViewModel : ViewModel() {

    var uiState by mutableStateOf(ElementosUiState())
        private set
}
```

En este apartado, el `UiState` no cambia: sigue siendo la misma `data class`, se crea igual y se modifica igual, con `copy`. Lo que cambia es la clase en la que el ViewModel lo guarda: en lugar de `mutableStateOf` se usa un `StateFlow`.

Un `StateFlow` es un contenedor que siempre tiene un valor y que avisa a quien lo observa cada vez que ese valor cambia, igual que `mutableStateOf`. La diferencia es que pertenece a la librería de corrutinas de Kotlin, no a Compose. Eso tiene dos ventajas: el ViewModel deja de depender de Compose, y su estado pasa a ser de la misma familia de clases que los flujos (`Flow`) con los que entregan los datos Room (UD6) y Retrofit (UD7). Es la forma que recomienda Google para que un ViewModel exponga su estado.

### 5.1 MutableStateFlow y StateFlow

Un `StateFlow` tiene dos versiones:

| Clase | Leer el valor | Cambiar el valor |
|---|---|---|
| `MutableStateFlow` | Sí | Sí |
| `StateFlow` | Sí | No |

En la UD3 bastaba una propiedad: `private set` hace que `uiState` se pueda leer desde fuera, pero solo se pueda asignar desde dentro del ViewModel. Con un `MutableStateFlow` eso no basta. El valor no se cambia asignando la propiedad, sino escribiendo en su `.value`, y `private set` no impide eso: cualquier pantalla podría escribir `viewModel.uiState.value = ...`.

Por eso el ViewModel guarda el estado en dos propiedades que apuntan al mismo contenedor:

```kotlin
class ElementosViewModel : ViewModel() {

    private val _uiState = MutableStateFlow(ElementosUiState())
    val uiState: StateFlow<ElementosUiState> = _uiState.asStateFlow()
}
```

`_uiState` es el `MutableStateFlow`, privado: solo el ViewModel puede cambiar el estado. `uiState` es la versión de solo lectura que `asStateFlow()` obtiene del mismo contenedor, y es pública: las pantallas la observan, pero no pueden cambiarla. Las dos muestran siempre el mismo `ElementosUiState`. El guion bajo de `_uiState` es el convenio de Kotlin para la versión privada de una propiedad que también se ofrece en versión pública.

Dentro del ViewModel, el `UiState` actual se lee con `.value`:

```kotlin
val cuantos = _uiState.value.elementos.size
```

### 5.2 Cambiar el estado con update

Para cambiar el estado se usa `update`, que recibe el estado actual y devuelve el nuevo:

```kotlin
_uiState.update { it.copy(elementos = nuevaLista) }
```

Dentro de las llaves, `it` es el `UiState` actual. `it.copy(...)` crea una copia cambiando solo `elementos`, exactamente igual que `uiState = uiState.copy(...)` en la UD3, y esa copia pasa a ser el nuevo valor del `StateFlow`.

También se podría escribir `_uiState.value = _uiState.value.copy(...)`, pero `update` lee el valor y escribe el nuevo como una sola operación. Si dos corrutinas (apartado 4) cambian el estado a la vez, ningún cambio se pierde entre la lectura y la escritura.

### 5.3 Leer el estado desde Compose

Un `StateFlow` no es estado de Compose: si una pantalla leyera `viewModel.uiState.value`, obtendría el valor de ese momento, pero no se redibujaría cuando cambiara. Hay que convertirlo:

```kotlin
val viewModel: ElementosViewModel = viewModel()
val uiState by viewModel.uiState.collectAsStateWithLifecycle()
```

`collectAsStateWithLifecycle()` observa el `StateFlow` y devuelve un estado de Compose con su valor: cada vez que el ViewModel cambia `_uiState`, Compose redibuja lo que lo lee. Gracias a `by`, la variable `uiState` de la pantalla es directamente el `ElementosUiState`, como el `val uiState = viewModel.uiState` de la UD3, así que el resto de la pantalla sigue leyendo `uiState.elementos` sin cambios. La parte `WithLifecycle` del nombre indica que deja de observar cuando la aplicación pasa a segundo plano y vuelve a hacerlo al volver, de forma que no se gasta trabajo en redibujar una pantalla que nadie ve.

Está en la librería `lifecycle-runtime-compose`, que se añade en `build.gradle.kts (Module :app)`:

```kotlin
dependencies {
    // ... las dependencias que ya había
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.11.0")
}
```

El `import` es `androidx.lifecycle.compose.collectAsStateWithLifecycle`.

| | `mutableStateOf` (UD3) | `StateFlow` (UD5) |
|---|---|---|
| El `UiState` | `data class` con valores por defecto | La misma `data class`, sin cambios |
| Declaración | `var uiState by mutableStateOf(...)` con `private set` | `private val _uiState = MutableStateFlow(...)` y `val uiState = _uiState.asStateFlow()` |
| Cambiar el estado | `uiState = uiState.copy(...)` | `_uiState.update { it.copy(...) }` |
| Leer desde Compose | `val uiState = viewModel.uiState` | `viewModel.uiState.collectAsStateWithLifecycle()` |
| Librería | Compose | Corrutinas de Kotlin |

> **LiveData.** En documentación y ejemplos antiguos verás `MutableLiveData`, `LiveData` y `observe(this) { ... }`. Es la clase que se usaba con las pantallas en XML para lo mismo que `StateFlow`. En Compose se usa `StateFlow`.

### 5.4 En la app de colores

`ColoresUiState`, con el `cargando` del apartado 4.3, no cambia. En **`ColoresViewModel.kt`**, las dos líneas de `uiState` con `mutableStateOf` se sustituyen por la pareja de propiedades, y en las tres funciones cada `uiState = uiState.copy(...)` pasa a ser `_uiState.update { it.copy(...) }`. Donde se leía `uiState.misColores`, dentro del ViewModel se lee `_uiState.value.misColores`. Así queda el ViewModel completo:

```kotlin
class ColoresViewModel : ViewModel() {

    private val _uiState = MutableStateFlow(ColoresUiState())
    val uiState: StateFlow<ColoresUiState> = _uiState.asStateFlow()

    init {
        cargarColores()
    }

    private fun cargarColores() {
        viewModelScope.launch {
            uiState = uiState.copy(cargando = true)
            val misColores = ColorRepository.getMisColores()
            val comunes = ColorRepository.getColoresComunes()
            _uiState.update {
                it.copy(misColores = misColores, coloresComunes = comunes, cargando = false)
            }
        }
    }

    fun onAnadirColor() {
        viewModelScope.launch {
            uiState = uiState.copy(cargando = true)
            val nuevo = ColorItem(
                nombre = "Color ${_uiState.value.misColores.size + 1}",
                valor = 0xFF000000 or Random.nextLong(0x1000000)
            )
            ColorRepository.addColor(nuevo)
            val misColores = ColorRepository.getMisColores()
            _uiState.update { it.copy(misColores = misColores, cargando = false) }
        }
    }

    fun onBorrarColor(id: String) {
        viewModelScope.launch {
            uiState = uiState.copy(cargando = true)
            ColorRepository.deleteColor(id)
            val misColores = ColorRepository.getMisColores()
            _uiState.update { it.copy(misColores = misColores, cargando = false) }
        }
    }
}
```

La lógica, las corrutinas y las llamadas al repositorio son las del apartado 4.3: solo cambia dónde se guarda el estado y cómo se lee y se escribe.

Después de añadir la dependencia `lifecycle-runtime-compose`, en **`AppNavegacion.kt`** cambia la línea que lee el estado:

```kotlin
    val viewModel: ColoresViewModel = viewModel()
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()   // cambia
```

El resto de `AppNavegacion` sigue leyendo `uiState.misColores` y `uiState.coloresComunes` sin cambios.

Ejecuta la app. Todo funciona igual. Para comprobar que las pantallas no pueden cambiar el estado, escribe en `AppNavegacion` la línea `viewModel.uiState.value = ColoresUiState()`: Android Studio la marca en rojo, porque el `value` de un `StateFlow` es de solo lectura. Borra la línea.

---

## 6. Clean Architecture

Clean Architecture es una forma de organizar el código que separa qué hace la aplicación de cómo se dibuja y de dónde se guardan los datos, de manera que cambiar una de esas partes no obligue a cambiar las demás. Su utilidad se ve en este módulo: en la UD6 los datos pasarán de la memoria a Room, y en la UD7 a una API. Con el código organizado en capas, ese cambio afecta a una sola clase.

### 6.1 Las tres capas

El código se reparte en tres capas, cada una en su paquete:

| Capa | Paquete | Qué contiene | Qué puede usar |
|---|---|---|---|
| Presentación | `ui` | Pantallas, navegación, `UiState` y ViewModels | Clases de `domain` |
| Dominio | `domain` | Los modelos y las interfaces de los repositorios | Nada de `ui` ni de `data` |
| Datos | `data` | Las clases que implementan los repositorios y guardan los datos | Clases de `domain` |

La regla de dependencias es lo que da sentido a las capas: el dominio está en el centro y no depende de nadie. La presentación y los datos dependen del dominio, nunca al revés, y la presentación tampoco conoce la capa de datos: un ViewModel no sabe si los datos están en memoria, en Room o en internet. Por eso, cambiar la capa de datos no obliga a cambiar ni el dominio ni la presentación.

Las capas se reflejan en paquetes, con uno más, `di`, para la inyección de dependencias del apartado 7:

```text
app/src/main/java/com/ejemplo/app/
├── MiAplicacion.kt                 ← apartado 7.2
├── MainActivity.kt
├── data/
│   └── repository/                 ← implementaciones de los repositorios
├── di/                             ← módulos de Hilt (apartado 7)
├── domain/
│   ├── model/                      ← modelos
│   └── repository/                 ← interfaces de los repositorios
└── ui/                             ← pantallas y navegación
    └── viewmodel/                  ← UiState y ViewModels
```

Para crear un paquete: clic derecho sobre el paquete principal → **New → Package**, y escribe el nombre después del punto (`domain.model`, `data.repository`...). Para mover archivos, selecciónalos, clic derecho → **Refactor → Move...** y elige el paquete. Android Studio cambia la línea `package` de cada archivo y los `import` de los archivos que los usan.

Con esta estructura, la regla de dependencias se puede comprobar mirando los `import`: ningún archivo de `domain` debe importar nada de `ui` ni de `data`.

### 6.2 El contrato: una interfaz en el dominio

El repositorio se divide en dos partes. En el dominio queda solo qué operaciones ofrece, como una interfaz:

```kotlin
interface ElementoRepository {
    suspend fun getAll(): List<Elemento>
    suspend fun add(elemento: Elemento)
    suspend fun delete(id: String)
}
```

Una interfaz declara funciones sin escribir su código (UD1). Es un contrato: cualquier clase que implemente `ElementoRepository` se compromete a tener esas funciones, y el resto de la aplicación trabaja con `ElementoRepository` sin saber qué clase hay detrás. Las funciones son `suspend` porque cualquier implementación real (Room, una API) tardará.

### 6.3 La implementación en la capa de datos

En la capa de datos, una clase implementa la interfaz y escribe el código de cada función. Es la única que sabe dónde están los datos y en qué hilo leerlos:

```kotlin
class ElementoRepositoryImpl : ElementoRepository {

    private val elementos = mutableListOf<Elemento>()

    override suspend fun getAll(): List<Elemento> = withContext(Dispatchers.IO) {
        delay(500)   // simula el tiempo de una base de datos
        elementos.toList()
    }

    override suspend fun add(elemento: Elemento) {
        withContext(Dispatchers.IO) {
            delay(500)
            elementos.add(elemento)
        }
    }

    override suspend fun delete(id: String) {
        withContext(Dispatchers.IO) {
            delay(500)
            elementos.removeAll { it.id == id }
        }
    }
}
```

`: ElementoRepository` indica que la clase implementa la interfaz, y cada función lleva `override` porque escribe el código de una función declarada en ella. El nombre termina en `Impl` (implementación) por convenio. En la UD6 se escribirá otra implementación que guarde los elementos en Room, y el resto de la aplicación no lo notará.

### 6.4 Inyección de dependencias: el ViewModel recibe el repositorio

El ViewModel ya no puede escribir `ElementoRepository.getAll()`, porque `ElementoRepository` es una interfaz y no tiene datos. Necesita un objeto que la implemente. Podría crearlo él:

```kotlin
class ElementosViewModel : ViewModel() {
    private val repositorio = ElementoRepositoryImpl()
}
```

Pero entonces el ViewModel vuelve a estar atado a una implementación concreta: al llegar Room, habría que cambiarlo. La alternativa es recibirlo por el constructor:

```kotlin
class ElementosViewModel(
    private val repositorio: ElementoRepository
) : ViewModel() {
```

El tipo del parámetro es la interfaz, no `ElementoRepositoryImpl`: el ViewModel no sabe qué clase le van a entregar. El repositorio es una dependencia del ViewModel, un objeto que necesita para funcionar, y entregar las dependencias desde fuera en lugar de que la clase las cree se llama inyección de dependencias. Tiene tres ventajas:

- **La clase no está atada a una implementación.** Cambiar de memoria a Room no obliga a cambiar el ViewModel.
- **Se puede probar por separado.** En un test se le puede pasar un repositorio falso que devuelva siempre los mismos datos.
- **Varias clases pueden compartir el mismo objeto.** Si dos ViewModels reciben el mismo repositorio, ven los mismos datos.

El inconveniente es que alguien tiene que crear el repositorio y pasárselo al ViewModel. Además, el ViewModel no se crea con su constructor, sino con `viewModel()`, para que Android lo conserve al girar el móvil, y `viewModel()` solo sabe crear ViewModels sin parámetros. Si se intenta, la aplicación se cierra con un error que empieza por *Cannot create an instance of class*. Hilt resuelve las dos cosas (apartado 7).

### 6.5 Ampliación: casos de uso

> Este subapartado es una ampliación.

Clean Architecture añade al dominio otra pieza: los casos de uso. Un caso de uso es una clase que representa una sola acción de la aplicación, y sirve para sacar del ViewModel las reglas que no tienen que ver con la pantalla, como validar un dato antes de guardarlo:

```kotlin
class AnadirElementoUseCase @Inject constructor(
    private val repositorio: ElementoRepository
) {
    suspend operator fun invoke(nombre: String): Boolean {
        if (nombre.isBlank()) return false
        repositorio.add(Elemento(nombre = nombre))
        return true
    }
}
```

Recibe el repositorio por el constructor; `@Inject constructor` permite que Hilt lo cree (apartado 7.3). Su única función se llama `invoke` y está marcada como `operator`, lo que permite llamar al objeto como si fuera una función: el ViewModel lo recibe por su constructor y escribe `anadirElemento(nombre)`. Si la regla cambia, se cambia en un único sitio, y todas las pantallas que añaden elementos la cumplen.

### 6.6 En la app de colores

<img class="diagrama" src="./assets/img/ud5_capas.svg" alt="Las tres capas de la app de colores: ui con las pantallas y el ViewModel; domain con el modelo ColorItem y la interfaz ColorRepository; data con ColorRepositoryImpl. Las flechas van de ui a domain y de data a domain" style="width: 100%; height: auto;">

Así quedan los paquetes al terminar este apartado y el siguiente:

```text
app/src/main/java/com/ejemplo/navegacion/
├── ColoresApp.kt                     ← apartado 7.8
├── MainActivity.kt
├── data/
│   └── repository/
│       └── ColorRepositoryImpl.kt    ← nuevo: las dos listas
├── di/
│   └── AppModule.kt                  ← apartado 7.8
├── domain/
│   ├── model/
│   │   └── ColorItem.kt
│   └── repository/
│       └── ColorRepository.kt        ← pasa a ser una interfaz
└── ui/
    ├── AppNavegacion.kt
    ├── BarraInferior.kt
    ├── BarraSuperior.kt
    ├── ListaColores.kt
    ├── MenuLateral.kt
    ├── PantallaDetalleColor.kt
    ├── Pantallas.kt
    ├── Rutas.kt
    ├── Secciones.kt
    ├── theme/                        ← lo crea Android Studio con el proyecto
    └── viewmodel/
        ├── ColoresUiState.kt
        └── ColoresViewModel.kt
```

`ColorItem.kt` se mueve a `domain.model`, `ColorRepository.kt` a `domain.repository`, `ColoresUiState.kt` y `ColoresViewModel.kt` a `ui.viewmodel`, y el resto de pantallas y navegación a `ui`. La función `hex()` está en el mismo archivo que `ColorItem`: si aparece en rojo en algún archivo, **Alt + Intro** importa `com.ejemplo.navegacion.domain.model.hex`.

**`ColorRepository.kt`** deja de ser un `object` y pasa a ser la interfaz con las cuatro operaciones de la app:

```kotlin
interface ColorRepository {
    suspend fun getMisColores(): List<ColorItem>
    suspend fun getColoresComunes(): List<ColorItem>
    suspend fun addColor(color: ColorItem)
    suspend fun deleteColor(id: String)
}
```

El contenido del antiguo `object` pasa a la clase nueva **`data/repository/ColorRepositoryImpl.kt`**: las dos listas del apartado 2.2 y las cuatro funciones del apartado 4.3, cada una con `override`:

```kotlin
class ColorRepositoryImpl : ColorRepository {

    private val coloresComunes = listOf( /* ... los cinco colores comunes ... */ )
    private val misColores = mutableListOf( /* ... Naranja y Morado ... */ )

    override suspend fun getMisColores(): List<ColorItem> = withContext(Dispatchers.IO) {
        delay(500)
        misColores.toList()
    }

    // ... getColoresComunes, addColor y deleteColor, con override
}
```

La lista de comunes sigue siendo una `List` sin ninguna función que la cambie, como en el apartado 2.2. El código completo está en el apartado 8.3.

En **`ColoresViewModel.kt`**, el repositorio pasa al constructor, y cada `ColorRepository.` del archivo pasa a ser `repositorio.` (**Ctrl + R** reemplaza todos a la vez):

```kotlin
class ColoresViewModel(
    private val repositorio: ColorRepository
) : ViewModel() {
```

Ejecuta la app. Compila, pero se cierra al arrancar, y en Logcat aparece *Cannot create an instance of class ...ColoresViewModel*: es el inconveniente del apartado 6.4. Lo resuelve Hilt en el apartado 7.8.

---

## 7. Inyección de dependencias con Hilt

Hilt es una librería de Google que crea los objetos que necesitan las clases y se los entrega. Se le indica con anotaciones qué clases sabe crear y qué necesita cada una, y al compilar escribe el código que los crea en el orden correcto. Cuando una pantalla pide un ViewModel, Hilt mira qué necesita su constructor, crea esas dependencias (y las dependencias de esas dependencias) y construye el ViewModel con ellas, conservándolo además al girar el móvil.

### 7.1 Añadir Hilt al proyecto

Hilt genera código al compilar: lee las anotaciones (`@Inject`, `@Module`...) y escribe las clases que crean los objetos. Ese trabajo lo hace KSP (*Kotlin Symbol Processing*), una herramienta que procesa el código Kotlin durante la compilación. Por eso hay que añadir dos *plugins* además de las librerías.

En `build.gradle.kts (Project: ...)`, el del proyecto, se declaran los dos *plugins* con su versión:

```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.compose) apply false
    id("com.google.devtools.ksp") version "2.3.13" apply false
    id("com.google.dagger.hilt.android") version "2.59.2" apply false
}
```

En `build.gradle.kts (Module :app)`, el del módulo, se aplican los *plugins* y se añaden las librerías:

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.compose)
    id("com.google.devtools.ksp")
    id("com.google.dagger.hilt.android")
}

// ...

dependencies {
    // ... las dependencias que ya había
    implementation("com.google.dagger:hilt-android:2.59.2")
    ksp("com.google.dagger:hilt-compiler:2.59.2")
    implementation("androidx.hilt:hilt-lifecycle-viewmodel-compose:1.3.0")
}
```

- **`hilt-android`** es la librería con las anotaciones y el código de Hilt.
- **`ksp("...hilt-compiler...")`** es el generador de código. Va con `ksp` en lugar de `implementation` porque no forma parte de la aplicación: solo se usa al compilar.
- **`hilt-lifecycle-viewmodel-compose`** trae `hiltViewModel()`, la función de Compose que obtiene un ViewModel creado por Hilt (apartado 7.6).

Pulsa **Sync Now**. La versión de `hilt-android`, la de `hilt-compiler` y la del *plugin* deben ser la misma.

> **Versiones.** Estas versiones se han probado con Android Gradle Plugin 9.4 y Kotlin 2.2.10. Si tu proyecto usa otras, busca las más recientes en la [documentación de Hilt](https://developer.android.com/training/dependency-injection/hilt-android) y en la [página de KSP](https://github.com/google/ksp/releases). Si al sincronizar aparece un error con `ksp`, lo más habitual es que su versión no sea compatible con la de Android Gradle Plugin.

### 7.2 La aplicación y la Activity

Hilt necesita un lugar donde guardar los objetos que comparte toda la aplicación, y ese lugar es la clase `Application`: un objeto que Android crea al arrancar la aplicación, antes que cualquier `Activity`, y que dura mientras la aplicación esté abierta. Por defecto no hace falta escribirla, pero para Hilt hay que crear una propia, en el paquete principal:

```kotlin
@HiltAndroidApp
class MiAplicacion : Application()
```

`@HiltAndroidApp` hace que Hilt genere, a partir de esta clase, el contenedor con las dependencias de toda la aplicación. Android tiene que saber que debe usarla: en `AndroidManifest.xml` se añade el atributo `android:name` a la etiqueta `<application>`:

```xml
<application
    android:name=".MiAplicacion"
    android:allowBackup="true"
    ... >
```

El punto delante del nombre indica que la clase está en el paquete de la aplicación.

Además, cada `Activity` en la que se dibujen composables que pidan objetos a Hilt se marca con `@AndroidEntryPoint`:

```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    // ... sin cambios
}
```

`@AndroidEntryPoint` conecta la `Activity` con el contenedor de Hilt, y es lo que permite que `hiltViewModel()` funcione en los composables que se dibujan dentro de ella.

### 7.3 Clases que Hilt sabe crear: Inject y Singleton

Para que Hilt sepa crear una clase propia, se marca su constructor con `@Inject`. Para poner la anotación hay que escribir la palabra `constructor`, aunque el constructor esté vacío:

```kotlin
class ElementoRepositoryImpl @Inject constructor() : ElementoRepository {
    // ...
}
```

`@Inject constructor(...)` le dice dos cosas a Hilt: que puede crear la clase con ese constructor, y qué necesita para hacerlo, que son sus parámetros. Si el constructor tuviera parámetros, Hilt los crearía antes y se los pasaría. El `import` de `@Inject` es `javax.inject.Inject`.

Por defecto, Hilt crea un objeto nuevo cada vez que alguien lo pide. Para un repositorio que guarda los datos en memoria eso es un problema: cada ViewModel que lo pidiera recibiría su propio repositorio, con su propia lista, y un elemento añadido desde una pantalla no aparecería en otra. Se evita con `@Singleton`:

```kotlin
@Singleton
class ElementoRepositoryImpl @Inject constructor() : ElementoRepository {
    // ...
}
```

`@Singleton` hace que Hilt cree un solo objeto de esa clase para toda la aplicación y entregue siempre ese mismo a quien lo pida. El objeto vive en el contenedor de la clase `Application`, mientras la aplicación esté abierta. Es el mismo efecto que tenía un `object` en la UD3, pero ahora lo controla Hilt.

> **La regla.** Lleva `@Singleton` todo objeto que guarde datos que deban compartirse (un repositorio con datos en memoria, y en la UD6 la base de datos) o que sea costoso de crear.

### 7.4 Interfaces: un módulo con Binds

Cuando un ViewModel pide un `ElementoRepository`, Hilt no puede crearlo: es una interfaz, no tiene constructor, y Hilt no puede adivinar qué clase la implementa. Se le explica en un módulo, una clase del paquete `di` (*dependency injection*) donde se indica cómo obtener lo que Hilt no puede crear solo:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositorioModule {

    @Binds
    abstract fun bindElementoRepository(impl: ElementoRepositoryImpl): ElementoRepository
}
```

- **`@Module`** marca la clase como módulo de Hilt.
- **`@InstallIn(SingletonComponent::class)`** indica que lo que ofrece el módulo está disponible en toda la aplicación, en el contenedor de la clase `Application`.
- **`@Binds`** asocia una interfaz con su implementación. La función se lee así: cuando alguien pida el tipo que devuelvo (`ElementoRepository`), entrégale el que recibo (`ElementoRepositoryImpl`). No tiene código: es `abstract` y Hilt escribe lo necesario. Por eso la clase también es `abstract`.

Hilt sabe crear `ElementoRepositoryImpl` porque tiene `@Inject constructor`; con `@Binds` sabe además que es lo que hay que entregar cuando se pide la interfaz. Este es el único sitio de la aplicación donde aparece la relación entre las dos. Cuando en la UD6 exista una implementación con Room, bastará con cambiar aquí el parámetro. Cada interfaz de repositorio necesita su función `@Binds`.

### 7.5 Objetos de librerías: Provides

`@Inject constructor` solo se puede poner en clases propias. Para un objeto de una librería, que no se puede anotar, se usa `@Provides`: una función de un módulo que crea el objeto y lo devuelve.

Un caso habitual es `FirebaseAuth`. Un repositorio de autenticación la recibe por el constructor, como cualquier dependencia:

```kotlin
@Singleton
class AuthRepositoryImpl @Inject constructor(
    private val auth: FirebaseAuth
) : AuthRepository {
    // ... iniciar sesión, registrar y cerrar sesión con auth
}
```

Hilt no sabe crear un `FirebaseAuth`, porque esa clase es de Firebase y no tiene `@Inject constructor`. Se le explica con un módulo:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object FirebaseModule {

    @Provides
    @Singleton
    fun provideFirebaseAuth(): FirebaseAuth = FirebaseAuth.getInstance()
}
```

Cuando alguien pida un `FirebaseAuth`, Hilt llamará a `provideFirebaseAuth()` y entregará lo que devuelva; con `@Singleton`, solo la primera vez. Este módulo es un `object` y no una clase abstracta, porque su función sí tiene código.

En la UD6 se usará `@Provides` para crear la base de datos de Room (`Room.databaseBuilder(...)`), y en la UD7 para crear el cliente de Retrofit.

### 7.6 El ViewModel con Hilt

Para que Hilt cree un ViewModel, se marca con `@HiltViewModel` y su constructor con `@Inject`:

```kotlin
@HiltViewModel
class ElementosViewModel @Inject constructor(
    private val repositorio: ElementoRepository
) : ViewModel() {
    // ...
}
```

`@HiltViewModel` indica que es un ViewModel creado por Hilt, y `@Inject constructor` qué necesita. El `import` de `@HiltViewModel` es `dagger.hilt.android.lifecycle.HiltViewModel`.

En Compose, el ViewModel se obtiene con `hiltViewModel()` en lugar de `viewModel()`:

```kotlin
val viewModel: ElementosViewModel = hiltViewModel()
val uiState by viewModel.uiState.collectAsStateWithLifecycle()
```

`hiltViewModel()` pide el ViewModel a Hilt, que sabe crearlo con sus parámetros y lo conserva al girar el móvil, igual que `viewModel()`. El `import` es `androidx.hilt.lifecycle.viewmodel.compose.hiltViewModel`.

Dónde se llama importa, como con `viewModel()` (apartado 2.3): fuera del `NavHost`, todas las pantallas comparten el mismo ViewModel; dentro de un `composable(...)` del `NavHost`, cada destino tiene el suyo. Lo primero se usa para los datos que comparten varias pantallas; lo segundo, para pantallas con estado propio, como un formulario de inicio de sesión.

### 7.7 Resumen y errores frecuentes

| Anotación | Dónde va | Qué hace |
|---|---|---|
| `@HiltAndroidApp` | La clase que hereda de `Application` | Crea el contenedor de dependencias de toda la aplicación |
| `@AndroidEntryPoint` | Cada `Activity` que use Hilt | Conecta la `Activity` con el contenedor |
| `@Inject constructor(...)` | Clases propias | Hilt puede crear la clase; los parámetros son sus dependencias |
| `@Singleton` | Clase con `@Inject constructor`, o función `@Provides` | Hilt crea un único objeto para toda la aplicación |
| `@Module` + `@InstallIn(SingletonComponent::class)` | Clase u `object` del paquete `di` | Explica cómo obtener objetos que Hilt no puede crear solo |
| `@Binds` | Función abstracta de un módulo | Asocia una interfaz con su implementación |
| `@Provides` | Función de un módulo `object` | Crea un objeto de una librería |
| `@HiltViewModel` | Un ViewModel con `@Inject constructor` | Hilt crea el ViewModel; se obtiene con `hiltViewModel()` |

Muchos errores de Hilt aparecen al compilar, antes de probar la aplicación. Los mensajes son largos; lo importante suele estar en la primera línea que empieza por `[Dagger/...]`.

| Síntoma | Causa |
|---|---|
| Al compilar: `[Dagger/MissingBinding] ElementoRepository cannot be provided without an @Provides-annotated method` | Falta el `@Binds` de la interfaz, o el módulo no tiene `@Module` e `@InstallIn` |
| Al compilar: `[Dagger/MissingBinding] ... cannot be provided without an @Inject constructor` | A una clase propia le falta `@Inject constructor` |
| Al arrancar, se cierra: *Hilt Activity must be attached to an @HiltAndroidApp Application* | Falta `@HiltAndroidApp` en la clase `Application` o el atributo `android:name` en el manifiesto |
| Al arrancar, se cierra al obtener el ViewModel | Falta `@AndroidEntryPoint` en la `Activity` |
| Se cierra con *Cannot create an instance of class ...ViewModel* | Se ha usado `viewModel()` en lugar de `hiltViewModel()`, o al ViewModel le falta `@HiltViewModel` |
| Un elemento añadido desde una pantalla no aparece en otra que usa otro ViewModel | El repositorio no tiene `@Singleton`: cada ViewModel tiene su propio repositorio con su propia lista |
| Al sincronizar: error en el *plugin* `com.google.devtools.ksp` | La versión de KSP no es compatible con la de Android Gradle Plugin |

### 7.8 En la app de colores

Hilt tiene que resolver en la app de colores esta cadena:

<img class="diagrama" src="./assets/img/ud5_hilt.svg" alt="Cadena de Hilt dentro del contenedor ColoresApp con @HiltAndroidApp: AppNavegacion, dentro de MainActivity con @AndroidEntryPoint, pide el ViewModel con hiltViewModel(); ColoresViewModel, con @HiltViewModel e @Inject constructor, necesita un ColorRepository; ColorRepository es una interfaz, y el @Binds de AppModule indica que se entregue ColorRepositoryImpl, que tiene @Singleton e @Inject constructor()" style="width: 100%; height: auto;">

Después de añadir los *plugins* y las dependencias del apartado 7.1, cada pieza del diagrama recibe su anotación.

La clase `Application` se llama **`ColoresApp.kt`** y va en el paquete principal, junto a `MainActivity.kt`:

```kotlin
package com.ejemplo.navegacion

@HiltAndroidApp
class ColoresApp : Application()
```

En `AndroidManifest.xml`, la etiqueta `<application>` recibe `android:name=".ColoresApp"`, y en **`MainActivity.kt`** se añade `@AndroidEntryPoint` encima de la clase.

**`ColorRepositoryImpl.kt`** lleva `@Inject constructor()` y `@Singleton`. En la app de colores solo hay un ViewModel y no se notaría la falta de `@Singleton`, pero las listas de colores están dentro de este objeto y deben ser únicas:

```kotlin
@Singleton
class ColorRepositoryImpl @Inject constructor() : ColorRepository {
    // ... sin cambios
}
```

En el paquete `di`, el archivo **`AppModule.kt`** asocia la interfaz con su implementación:

```kotlin
package com.ejemplo.navegacion.di

@Module
@InstallIn(SingletonComponent::class)
abstract class RepositorioModule {

    @Binds
    abstract fun bindColorRepository(impl: ColorRepositoryImpl): ColorRepository
}
```

La app de colores no usa ninguna librería que necesite `@Provides`.

**`ColoresViewModel.kt`** recibe las dos anotaciones:

```kotlin
@HiltViewModel
class ColoresViewModel @Inject constructor(
    private val repositorio: ColorRepository
) : ViewModel() {
    // ... sin cambios
}
```

Y en **`AppNavegacion.kt`**, `viewModel()` se cambia por `hiltViewModel()`, en el mismo sitio: al principio de la función, fuera del `NavHost`, para que las listas, el detalle y el contador de la barra inferior compartan el mismo estado.

```kotlin
    val viewModel: ColoresViewModel = hiltViewModel()                // cambia
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
```

Ejecuta la app. Vuelve a arrancar y funciona como al final del apartado 5.4. En ningún archivo aparece `ColorRepositoryImpl()` ni `ColoresViewModel(...)`: al llamar a `hiltViewModel()`, Hilt ha seguido la cadena del diagrama, ha encontrado por el `@Binds` qué clase entregar como `ColorRepository`, ha creado el `ColorRepositoryImpl` y, con él, el ViewModel.

---

## 8. La aplicación completa

Este apartado reúne el código final de la app de colores, para comparar con tu proyecto si algo no compila o no funciona. Los archivos de la UD4 que no aparecen aquí (`BarraSuperior.kt`, `MenuLateral.kt`, `Pantallas.kt`) no cambian, salvo la línea `package`, que pasa a ser `com.ejemplo.navegacion.ui` al moverlos (apartado 6.6).

### 8.1 Gradle y manifiesto

**`build.gradle.kts (Project: ...)`**:

```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.compose) apply false
    id("com.google.devtools.ksp") version "2.3.13" apply false
    id("com.google.dagger.hilt.android") version "2.59.2" apply false
}
```

**`build.gradle.kts (Module :app)`**: los dos *plugins* y estas dependencias, además de las que ya tenía el proyecto de la UD4 (Navigation Compose e iconos):

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.compose)
    id("com.google.devtools.ksp")
    id("com.google.dagger.hilt.android")
}

dependencies {
    // ... las dependencias de la UD4
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.11.0")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.11.0")
    implementation("com.google.dagger:hilt-android:2.59.2")
    ksp("com.google.dagger:hilt-compiler:2.59.2")
    implementation("androidx.hilt:hilt-lifecycle-viewmodel-compose:1.3.0")
}
```

**`AndroidManifest.xml`**: el atributo `android:name=".ColoresApp"` en `<application>` (apartado 7.8).

### 8.2 Capa de dominio

**`domain/model/ColorItem.kt`**:

```kotlin
package com.ejemplo.navegacion.domain.model

data class ColorItem(
    val id: String = UUID.randomUUID().toString(),
    val nombre: String,
    val valor: Long   // 0xFFRRGGBB
)

fun ColorItem.hex(): String = "#%06X".format(valor and 0xFFFFFF)
```

**`domain/repository/ColorRepository.kt`**:

```kotlin
package com.ejemplo.navegacion.domain.repository

interface ColorRepository {
    suspend fun getMisColores(): List<ColorItem>
    suspend fun getColoresComunes(): List<ColorItem>
    suspend fun addColor(color: ColorItem)
    suspend fun deleteColor(id: String)
}
```

### 8.3 Capa de datos

**`data/repository/ColorRepositoryImpl.kt`**:

```kotlin
package com.ejemplo.navegacion.data.repository

@Singleton
class ColorRepositoryImpl @Inject constructor() : ColorRepository {

    // Colores comunes: los mismos para todos los usuarios, solo de consulta
    private val coloresComunes = listOf(
        ColorItem(id = "amarillo", nombre = "Amarillo", valor = 0xFFFFEB3B),
        ColorItem(id = "verde", nombre = "Verde", valor = 0xFF4CAF50),
        ColorItem(id = "azul", nombre = "Azul", valor = 0xFF3F51B5),
        ColorItem(id = "rojo", nombre = "Rojo", valor = 0xFFF44336),
        ColorItem(id = "gris", nombre = "Gris", valor = 0xFF9E9E9E)
    )

    // Colores propios del usuario: se pueden añadir y borrar
    private val misColores = mutableListOf(
        ColorItem(id = "naranja", nombre = "Naranja", valor = 0xFFFF9800),
        ColorItem(id = "morado", nombre = "Morado", valor = 0xFF9C27B0)
    )

    override suspend fun getMisColores(): List<ColorItem> = withContext(Dispatchers.IO) {
        delay(500)   // simula el tiempo de una base de datos o de internet
        misColores.toList()
    }

    override suspend fun getColoresComunes(): List<ColorItem> = withContext(Dispatchers.IO) {
        delay(500)
        coloresComunes
    }

    override suspend fun addColor(color: ColorItem) {
        withContext(Dispatchers.IO) {
            delay(500)
            misColores.add(color)
        }
    }

    override suspend fun deleteColor(id: String) {
        withContext(Dispatchers.IO) {
            delay(500)
            misColores.removeAll { it.id == id }
        }
    }
}
```

### 8.4 Inyección de dependencias

**`ColoresApp.kt`**:

```kotlin
package com.ejemplo.navegacion

@HiltAndroidApp
class ColoresApp : Application()
```

**`di/AppModule.kt`**:

```kotlin
package com.ejemplo.navegacion.di

@Module
@InstallIn(SingletonComponent::class)
abstract class RepositorioModule {

    @Binds
    abstract fun bindColorRepository(impl: ColorRepositoryImpl): ColorRepository
}
```

**`MainActivity.kt`**:

```kotlin
package com.ejemplo.navegacion

@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            NavegacionTheme {
                AppNavegacion()
            }
        }
    }
}
```

### 8.5 Capa de presentación

**`ui/viewmodel/ColoresUiState.kt`**:

```kotlin
package com.ejemplo.navegacion.ui.viewmodel

data class ColoresUiState(
    val misColores: List<ColorItem> = emptyList(),
    val coloresComunes: List<ColorItem> = emptyList(),
    val cargando: Boolean = false
)
```

**`ui/viewmodel/ColoresViewModel.kt`**:

```kotlin
package com.ejemplo.navegacion.ui.viewmodel

@HiltViewModel
class ColoresViewModel @Inject constructor(
    private val repositorio: ColorRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow(ColoresUiState())
    val uiState: StateFlow<ColoresUiState> = _uiState.asStateFlow()

    init {
        cargarColores()
    }

    private fun cargarColores() {
        viewModelScope.launch {
            _uiState.update { it.copy(cargando = true) }
            val misColores = repositorio.getMisColores()
            val comunes = repositorio.getColoresComunes()
            _uiState.update {
                it.copy(misColores = misColores, coloresComunes = comunes, cargando = false)
            }
        }
    }

    fun onAnadirColor() {
        viewModelScope.launch {
            _uiState.update { it.copy(cargando = true) }
            val nuevo = ColorItem(
                nombre = "Color ${_uiState.value.misColores.size + 1}",
                valor = 0xFF000000 or Random.nextLong(0x1000000)
            )
            repositorio.addColor(nuevo)
            val misColores = repositorio.getMisColores()
            _uiState.update { it.copy(misColores = misColores, cargando = false) }
        }
    }

    fun onBorrarColor(id: String) {
        viewModelScope.launch {
            _uiState.update { it.copy(cargando = true) }
            repositorio.deleteColor(id)
            val misColores = repositorio.getMisColores()
            _uiState.update { it.copy(misColores = misColores, cargando = false) }
        }
    }
}
```

**`ui/ListaColores.kt`**:

```kotlin
package com.ejemplo.navegacion.ui

@Composable
fun ListaColores(
    colores: List<ColorItem>,
    cargando: Boolean,
    aviso: String?,
    onColorClick: (ColorItem) -> Unit
) {
    Column(modifier = Modifier.fillMaxSize()) {
        if (cargando) {
            LinearProgressIndicator(modifier = Modifier.fillMaxWidth())
        }
        LazyColumn(
            contentPadding = PaddingValues(16.dp),
            verticalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            if (aviso != null) {
                item {
                    Text(
                        text = aviso,
                        style = MaterialTheme.typography.bodyMedium,
                        color = MaterialTheme.colorScheme.onSurfaceVariant
                    )
                }
            }
            items(colores, key = { it.id }) { color ->
                TarjetaColor(color = color, onClick = { onColorClick(color) })
            }
        }
    }
}

@Composable
fun TarjetaColor(color: ColorItem, onClick: () -> Unit) {
    Card(onClick = onClick, modifier = Modifier.fillMaxWidth()) {
        Row(
            modifier = Modifier.padding(16.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Box(
                modifier = Modifier
                    .size(40.dp)
                    .clip(CircleShape)
                    .background(Color(color.valor))
            )
            Spacer(Modifier.width(16.dp))
            Column {
                Text(color.nombre, style = MaterialTheme.typography.titleMedium)
                Text(color.hex(), style = MaterialTheme.typography.bodySmall)
            }
        }
    }
}
```

**`ui/PantallaDetalleColor.kt`**: el código del apartado 2.5, con `package com.ejemplo.navegacion.ui`.

**`ui/Rutas.kt`**:

```kotlin
package com.ejemplo.navegacion.ui

object Rutas {
    const val INICIO = "inicio"
    const val A = "a"
    const val B = "b"
    const val C = "c"
    const val ACERCA_DE = "acerca_de"
    const val MIS_COLORES = "mis_colores"
    const val PALETA = "paleta"
    const val DETALLE_COLOR = "color/{colorId}/{editable}"

    fun detalleColor(colorId: String, editable: Boolean) = "color/$colorId/$editable"
}
```

**`ui/Secciones.kt`**: la lista `seccionesMenu` del apartado 2.4; `Seccion`, `esSeccion`, `esNivelSuperior` e `irASeccion` no cambian respecto a la UD4.

**`ui/BarraInferior.kt`**: el código del apartado 2.6, con `seccionesBarra = seccionesMenu.take(3)` al principio del archivo.

**`ui/AppNavegacion.kt`**:

```kotlin
package com.ejemplo.navegacion.ui

@Composable
fun AppNavegacion() {
    val navController = rememberNavController()
    val drawerState = rememberDrawerState(initialValue = DrawerValue.Closed)
    val scope = rememberCoroutineScope()
    val context = LocalContext.current

    // Un único ViewModel para todas las pantallas (apartados 2.3 y 7.6)
    val viewModel: ColoresViewModel = hiltViewModel()
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    val entrada by navController.currentBackStackEntryAsState()
    val destino = entrada?.destination

    val titulo = when (destino?.route) {
        Rutas.A -> "Pantalla A"
        Rutas.B -> "Pantalla B"
        Rutas.C -> "Pantalla C"
        Rutas.ACERCA_DE -> "Acerca de"
        Rutas.MIS_COLORES -> "Mis colores"
        Rutas.PALETA -> "Paleta"
        Rutas.DETALLE_COLOR -> "Color"
        else -> "Inicio"
    }
    val esNivelSuperior = destino.esNivelSuperior()

    ModalNavigationDrawer(
        drawerState = drawerState,
        gesturesEnabled = esNivelSuperior,
        drawerContent = {
            ContenidoMenuLateral(
                usuario = usuarioEjemplo,
                destino = destino,
                onSeccionClick = { seccion ->
                    scope.launch { drawerState.close() }
                    navController.irASeccion(seccion.ruta)
                },
                onCerrarSesion = {
                    scope.launch { drawerState.close() }
                    Toast.makeText(context, "Cerrar sesión: UD4, apartado 9.5", Toast.LENGTH_SHORT).show()
                }
            )
        }
    ) {
        Scaffold(
            topBar = {
                BarraSuperior(
                    titulo = titulo,
                    esNivelSuperior = esNivelSuperior,
                    onAbrirMenu = { scope.launch { drawerState.open() } },
                    onVolver = { navController.navigateUp() },
                    onInicio = { navController.popBackStack(route = Rutas.INICIO, inclusive = false) },
                    onIrA = { navController.irASeccion(Rutas.A) },
                    onIrB = { navController.irASeccion(Rutas.B) }
                )
            },
            bottomBar = {
                if (esNivelSuperior) {
                    BarraInferior(
                        destino = destino,
                        numMisColores = uiState.misColores.size,
                        onSeccionClick = { seccion -> navController.irASeccion(seccion.ruta) }
                    )
                }
            },
            floatingActionButton = {
                when (destino?.route) {
                    Rutas.B -> FloatingActionButton(onClick = { navController.navigate(Rutas.C) }) {
                        Icon(Icons.AutoMirrored.Filled.ArrowForward, contentDescription = "Ir a la pantalla C")
                    }
                    Rutas.MIS_COLORES -> FloatingActionButton(onClick = { viewModel.onAnadirColor() }) {
                        Icon(Icons.Default.Add, contentDescription = "Añadir color")
                    }
                }
            }
        ) { innerPadding ->
            NavHost(
                navController = navController,
                startDestination = Rutas.INICIO,
                modifier = Modifier.padding(innerPadding)
            ) {
                composable(Rutas.INICIO) {
                    PantallaInicio(
                        onIrA = { navController.irASeccion(Rutas.A) },
                        onIrB = { navController.irASeccion(Rutas.B) }
                    )
                }
                composable(Rutas.A) {
                    PantallaA(onAtras = { navController.popBackStack() })
                }
                composable(Rutas.B) {
                    PantallaB(
                        onAtras = { navController.popBackStack() },
                        onSiguiente = { navController.navigate(Rutas.C) }
                    )
                }
                composable(Rutas.C) {
                    PantallaC(
                        onAtras = { navController.popBackStack() },
                        onInicio = { navController.popBackStack(route = Rutas.INICIO, inclusive = false) }
                    )
                }
                composable(Rutas.ACERCA_DE) {
                    PantallaAcercaDe()
                }
                composable(Rutas.MIS_COLORES) {
                    ListaColores(
                        colores = uiState.misColores,
                        cargando = uiState.cargando,
                        aviso = null,
                        onColorClick = { color ->
                            navController.navigate(Rutas.detalleColor(color.id, editable = true))
                        }
                    )
                }
                composable(Rutas.PALETA) {
                    ListaColores(
                        colores = uiState.coloresComunes,
                        cargando = uiState.cargando,
                        aviso = "Colores comunes para todos los usuarios. Solo se pueden consultar.",
                        onColorClick = { color ->
                            navController.navigate(Rutas.detalleColor(color.id, editable = false))
                        }
                    )
                }
                composable(
                    route = Rutas.DETALLE_COLOR,
                    arguments = listOf(
                        navArgument("colorId") { type = NavType.StringType },
                        navArgument("editable") { type = NavType.BoolType }
                    )
                ) { backStackEntry ->
                    val colorId = backStackEntry.arguments?.getString("colorId") ?: ""
                    val editable = backStackEntry.arguments?.getBoolean("editable") ?: false
                    val color = (uiState.misColores + uiState.coloresComunes).find { it.id == colorId }
                    PantallaDetalleColor(
                        color = color,
                        editable = editable,
                        onEliminar = {
                            viewModel.onBorrarColor(colorId)
                            navController.popBackStack()
                        }
                    )
                }
            }

            BackHandler(enabled = drawerState.isOpen) {
                scope.launch { drawerState.close() }
            }
        }
    }
}
```

---

## 9. Actividades

### 9.1 Actividad 1: Mis libros y Biblioteca

Continúa el proyecto `NavegacionBasica` de la actividad 2 de la UD4 (app de colores con barra superior, menú lateral y barra inferior). Se le añaden dos secciones con libros, como en el apartado 2: «Mis libros», con los libros del usuario, que se pueden añadir y eliminar, y «Biblioteca», con libros comunes que solo se consultan.

**El modelo y el repositorio**

1. Crea la `data class Libro` con `id` (con un `UUID` por defecto), `titulo` y `autor`.
2. Crea el `object LibroRepository` con una lista de libros de la biblioteca (`listOf`, al menos cinco) y otra de libros propios (`mutableListOf`, al menos dos), y las funciones para leer las dos, añadir un libro y borrarlo.

**El estado y el ViewModel**

3. Añade la dependencia `lifecycle-viewmodel-compose`. Crea `LibrosUiState` con las dos listas y `LibrosViewModel` con `mutableStateOf`, que las cargue en `init` y tenga las funciones `onAnadirLibro(titulo, autor)` y `onBorrarLibro(id)`.
4. Obtén el ViewModel en `AppNavegacion`, fuera del `NavHost`.

**Las dos secciones**

5. Crea `ListaLibros` y `TarjetaLibro`. La tarjeta muestra el título en negrita y el autor debajo. `ListaLibros` recibe la lista, un aviso opcional y la lambda `onLibroClick`.
6. Añade las rutas `MIS_LIBROS` y `BIBLIOTECA`, y pon las dos secciones en `seccionesMenu` de forma que aparezcan en la barra inferior. Elige un icono para cada una.
7. Añade los dos destinos al `NavHost` y sus títulos al `when`. La Biblioteca muestra un aviso al principio de la lista.

**El detalle**

8. Añade la ruta `"libro/{libroId}/{editable}"` con su función, y crea `PantallaDetalleLibro`, que muestra el título y el autor. El botón «Eliminar» solo aparece cuando `editable` es `true`.
9. Haz que las tarjetas abran el detalle: con `editable = true` desde «Mis libros» y con `false` desde la Biblioteca.

**Añadir libros**

10. Añade un botón «+» que solo aparezca en «Mis libros». Al pulsarlo, se abre un `AlertDialog` (UD3, apartado 7) con dos `OutlinedTextField`, título y autor, y los botones «Cancelar» y «Añadir». El diálogo se muestra mientras una variable de estado `mostrarDialogo` de `AppNavegacion` vale `true`.
11. Al pulsar «Añadir», si los dos campos tienen texto, llama a `viewModel.onAnadirLibro(...)` y cierra el diálogo. Si alguno está vacío, márcalo con `isError` y no lo cierres.
12. Pon sobre el icono de «Mis libros» de la barra inferior un contador con el número de libros propios.

**Comprobaciones**

13. Añade dos libros, elimina uno y comprueba que la lista y el contador se actualizan.
14. Comprueba que un libro de la Biblioteca no se puede eliminar. Después, cambia temporalmente la navegación de la Biblioteca a `editable = true`, pulsa «Eliminar» en un libro común y explica por qué no desaparece de la lista. Deja el código como estaba.


### 9.2 Actividad 2: Resumen de los patrones de arquitectura

Esta actividad corresponde al apartado 3, que no se explica en clase. Lee el apartado 3, mira el vídeo, consulta los enlaces y escribe un resumen con tus propias palabras, de dos folios como máximo.

**Recursos**

- Vídeo: [Clase 14 - MVC, MVP y MVVM](https://www.youtube.com/watch?v=LiudFkofPfw)
- MVC: [Información general de ASP.NET Core MVC](https://learn.microsoft.com/es-es/aspnet/core/mvc/overview)
- MVP: [MVP para Android](https://devexpert.io/blog/mvp-android)
- MVVM: [Model-View-ViewModel](https://learn.microsoft.com/es-es/dotnet/architecture/maui/mvvm)
- [Guía de arquitectura de apps de Android](https://developer.android.com/topic/architecture?hl=es-419)

**Qué debe incluir el resumen**

1. Qué es un patrón de arquitectura y qué problema resuelve.
2. Para cada patrón (MVC, MVP y MVVM): qué piezas tiene, cuál recibe los eventos del usuario, cómo se actualiza la pantalla y qué conoce la pieza del medio de la vista.
3. Una tabla comparativa de los tres patrones, hecha por ti, con al menos estas filas: pieza del medio, cómo se actualiza la pantalla, acoplamiento con la vista y si encaja con Compose.
4. Por qué Google recomienda MVVM para las aplicaciones Android con Compose.
5. MVVM en la app de colores del apartado 2: qué clases forman el modelo, cuáles la vista y cuál es el ViewModel, y cómo viaja la acción de borrar un color desde la pantalla hasta el repositorio y de vuelta.

**Esquema hecho a mano**

Al terminar el resumen, dibuja a mano, en papel, un esquema de los tres patrones: sus piezas y las flechas que indican quién se comunica con quién en cada uno. Hazle una fotografía en la que se lea bien e insértala al final del documento, después del resumen. No se admiten esquemas hechos con el ordenador ni copiados del vídeo o de los apuntes.

**Formato y entrega**

- El resumen ocupa dos folios como máximo, incluida la tabla; la fotografía del esquema va aparte, al final. Lo que pase de los dos folios no se corrige.
- No se admite texto copiado del vídeo, de los apuntes ni de otras fuentes, ni generado con herramientas de IA.
- Entrégalo en PDF en la tarea de Moodle correspondiente.

### 9.3 Actividad 3: corrutinas, StateFlow y Hilt

Continúa el proyecto de la actividad 1. Aplica cada ejercicio a las secciones de libros; si también hiciste las de colores, aplícalo a las dos.

**Parte A. Corrutinas (apartado 4)**

1. Añade `Thread.sleep(2000)` a la función del repositorio que lee los libros propios, ejecuta la app y pulsa «+». Intenta abrir el menú lateral mientras tanto. Anota qué ocurre.
2. Cambia las funciones del repositorio a `suspend`, con `withContext(Dispatchers.IO)` y `delay(500)` en lugar de `Thread.sleep`. Lanza las llamadas del ViewModel con `viewModelScope.launch` y repite la prueba anterior.
3. Añade `cargando` al estado y muestra un `LinearProgressIndicator` encima de las listas mientras vale `true`.

**Parte B. StateFlow (apartado 5)**

4. Cambia el ViewModel para que use `MutableStateFlow` privado, `StateFlow` público y `update`, y lee el estado en `AppNavegacion` con `collectAsStateWithLifecycle()`.
5. Intenta escribir `viewModel.uiState.value = LibrosUiState()` en `AppNavegacion`. ¿Compila? Explica por qué y quita esa línea.

**Parte C. Capas y Hilt (apartados 6 y 7)**

6. Crea los paquetes `domain`, `data`, `di` y `ui` y mueve los archivos como en el apartado 6.6.
7. Convierte el repositorio en la interfaz `LibroRepository` y crea `LibroRepositoryImpl` en `data`. Haz que el ViewModel reciba el repositorio por el constructor, ejecuta y copia la primera línea del error que aparece en Logcat.
8. Configura Hilt: *plugins* y dependencias, `Application` con `@HiltAndroidApp` registrada en el manifiesto, `@AndroidEntryPoint` en `MainActivity`, `@Inject constructor` y `@Singleton` en el repositorio, el `@Binds` en `AppModule.kt`, `@HiltViewModel` en el ViewModel y `hiltViewModel()` en `AppNavegacion`.
9. Quita el `@Binds` y compila. Copia la primera línea del error y explica qué significa. Vuelve a ponerlo.
10. Revisa los `import` de los archivos de `domain` y comprueba que ninguno importa nada de `ui` ni de `data`.
11. Gira el móvil en «Mis libros» después de añadir dos libros. ¿Se conservan? ¿Por qué?

### 9.4 Actividad 4: Películas con MVVM, StateFlow y Hilt

Continúa el proyecto `Peliculas` de las actividades 2 y 3 de la UD3 (lista, detalle y CRUD con diálogos y `Snackbar`).

**Parte A. Navegación y dos listas (UD4 y apartado 2)**

1. Cambia la navegación con estado por un `NavHost`, como en el apartado 4.6 de la UD4, con las rutas `MIS_PELICULAS`, `CARTELERA` y `DETALLE` (`"detalle/{peliculaId}/{editable}"`).
2. Añade al repositorio una lista fija de películas comunes («Cartelera») con `listOf`, y al `UiState` una segunda lista para ellas. Obtén el ViewModel una sola vez, fuera del `NavHost`.
3. Crea un composable `ListaPeliculas` reutilizable y úsalo en «Mis películas» y en «Cartelera». La cartelera muestra un aviso al principio de la lista.
4. El detalle recibe `editable` en la ruta: desde «Mis películas» se abre con `true` y muestra Editar y Eliminar; desde «Cartelera», con `false`, y no los muestra.
5. Añade una barra inferior (UD4, apartado 8) con las dos secciones y el botón «+» solo en «Mis películas».

**Parte B. Corrutinas y StateFlow (apartados 4 y 5)**

6. Cambia las funciones del repositorio a `suspend`, con `withContext(Dispatchers.IO)` y un `delay` que simule el acceso a los datos. Llama a todas desde el ViewModel con `viewModelScope.launch`.
7. Añade `cargando` al estado y muestra un indicador de progreso mientras vale `true`.
8. Cambia el ViewModel para que exponga el estado con `StateFlow` y léelo con `collectAsStateWithLifecycle()`.
9. Comprueba que los diálogos de alta, edición y borrado de la UD3 y el `Snackbar` siguen funcionando.

**Parte C. Capas y Hilt (apartados 6 y 7)**

10. Organiza el proyecto en los paquetes `data`, `domain`, `di` y `ui`.
11. Crea la interfaz `PeliculaRepository` en el dominio y su implementación en datos, con `@Singleton`.
12. Configura Hilt en el proyecto (`Application`, `Activity`, `@Inject constructor`, el módulo con `@Binds` y `@HiltViewModel`).
13. Escribe en el `README.md` del repositorio un esquema de las tres capas del proyecto con las clases de cada una.
14. Ampliación (apartado 6.5): crea un caso de uso para el alta de películas con una regla de la aplicación (por ejemplo, que el título no esté vacío ni repetido) y haz que el ViewModel muestre un mensaje si no se cumple.
