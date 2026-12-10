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
3. [Qué se reorganiza y por qué](#3-qué-se-reorganiza-y-por-qué)
4. [El estado como flujo: StateFlow](#4-el-estado-como-flujo-stateflow)
5. [Corrutinas](#5-corrutinas)
6. [Clean Architecture](#6-clean-architecture)
7. [Inyección de dependencias con Hilt](#7-inyección-de-dependencias-con-hilt)
8. [La aplicación completa](#8-la-aplicación-completa)
9. [Actividades](#9-actividades)
    - [9.1 Mis libros y Biblioteca](#91-actividad-1-mis-libros-y-biblioteca)
    - [9.2 StateFlow, corrutinas y Hilt](#92-actividad-2-stateflow-corrutinas-y-hilt)
    - [9.3 Películas con MVVM, StateFlow y Hilt](#93-actividad-3-películas-con-mvvm-stateflow-y-hilt)

---

## 0. Resumen de términos

| Término | Qué significa |
|---|---|
| [Patrón de arquitectura](#31-mvvm-frente-a-mvc-y-mvp) | Forma de repartir el código de una aplicación en piezas con una responsabilidad cada una. |
| [MVC](#31-mvvm-frente-a-mvc-y-mvp) | Modelo, Vista, Controlador. El controlador recibe los eventos y modifica la vista directamente. |
| [MVP](#31-mvvm-frente-a-mvc-y-mvp) | Modelo, Vista, Presentador. El presentador llama a la vista a través de una interfaz. |
| [MVVM](#31-mvvm-frente-a-mvc-y-mvp) | Modelo, Vista, ViewModel. La vista observa el estado del ViewModel; el ViewModel no conoce la vista. |
| [Elementos comunes](#2-dos-listas-elementos-propios-y-elementos-comunes) | Datos iguales para todos los usuarios, que solo se pueden consultar. |
| [`StateFlow`](#41-dos-propiedades-para-un-mismo-estado) | Contenedor de un valor que avisa a quien lo observa cada vez que cambia. Es de solo lectura. |
| [`MutableStateFlow`](#41-dos-propiedades-para-un-mismo-estado) | Versión modificable de `StateFlow`. Se guarda como privada dentro del ViewModel. |
| [`update { }`](#42-cambiar-el-estado-con-update) | Cambia el valor de un `MutableStateFlow` a partir del valor actual. |
| [`collectAsStateWithLifecycle()`](#43-leer-el-estado-desde-compose) | Convierte un `StateFlow` en estado de Compose y deja de observarlo cuando la aplicación no se ve. |
| [Corrutina](#5-corrutinas) | Tarea que puede esperar sin bloquear el hilo en el que se ejecuta. |
| [`suspend`](#51-funciones-suspend) | Marca una función que puede esperar. Solo se puede llamar desde una corrutina o desde otra función `suspend`. |
| [`viewModelScope`](#52-lanzar-una-corrutina-desde-el-viewmodel) | Ámbito de corrutinas del ViewModel. Sus corrutinas se cancelan cuando el ViewModel se destruye. |
| [`launch`](#52-lanzar-una-corrutina-desde-el-viewmodel) | Empieza una corrutina dentro de un ámbito. |
| [`Dispatchers`](#53-en-qué-hilo-se-ejecuta) | Indican en qué hilo se ejecuta una corrutina: `Main`, `IO` o `Default`. |
| [`withContext`](#53-en-qué-hilo-se-ejecuta) | Ejecuta un bloque en otro hilo y devuelve su resultado. |
| [Clean Architecture](#6-clean-architecture) | Organización del código en tres capas (presentación, dominio y datos) en la que el dominio no depende de las otras dos. |
| [Capa de dominio](#62-el-contrato-una-interfaz-en-el-dominio) | Modelos y contratos (interfaces) de los repositorios. Describe qué hace la aplicación sin depender de las otras capas. |
| [Capa de datos](#63-la-implementación-en-la-capa-de-datos) | Implementación de los repositorios y fuentes de datos. Decide dónde y cómo se guardan los datos. |
| [Caso de uso](#65-ampliación-casos-de-uso) | Clase con una sola acción de la aplicación, que se ejecuta con `invoke`. Es una ampliación: no la pide la versión 1.6. |
| [`operator fun invoke`](#65-ampliación-casos-de-uso) | Permite llamar a un objeto como si fuera una función: `obtenerMisColores()`. |
| [Dependencia](#64-el-viewmodel-recibe-el-repositorio) | Objeto que otra clase necesita para funcionar. |
| [Inyección de dependencias](#64-el-viewmodel-recibe-el-repositorio) | La clase recibe sus dependencias por el constructor en lugar de crearlas ella. |
| [Hilt](#71-añadir-hilt-al-proyecto) | Librería que crea las dependencias y las entrega a las clases que las piden. |
| [`@HiltAndroidApp`](#72-la-aplicación-y-la-activity) | Marca la clase `Application` donde Hilt guarda las dependencias de toda la aplicación. |
| [`@AndroidEntryPoint`](#72-la-aplicación-y-la-activity) | Permite que Hilt entregue dependencias a una `Activity`. |
| [`@Inject constructor`](#73-el-repositorio-que-hilt-sabe-crear) | Indica a Hilt que puede crear la clase con ese constructor. |
| [`@Module` y `@Binds`](#74-la-interfaz-un-módulo-con-binds) | Módulo que indica a Hilt qué clase usar cuando se pide una interfaz. |
| [`@Provides`](#76-objetos-de-librerías-provides) | Función de un módulo que crea un objeto que Hilt no puede crear con `@Inject`. |
| [`@Singleton`](#73-el-repositorio-que-hilt-sabe-crear) | Hilt crea un único objeto de esa clase para toda la aplicación. |
| [`@HiltViewModel` y `hiltViewModel()`](#75-el-viewmodel-con-hilt) | ViewModel cuyas dependencias entrega Hilt, y función de Compose que lo obtiene. |

---

## 1. Objetivos

Al terminar esta unidad, podrás:

1. Guardar en un repositorio dos listas, una modificable y otra de solo lectura, y ofrecerlas desde un único ViewModel compartido por todas las pantallas.
2. Mostrar dos listas distintas con un mismo composable que recibe las diferencias como parámetros, y abrir un mismo detalle con o sin opciones de edición según desde dónde se llegue.
3. Distinguir los patrones MVC, MVP y MVVM, y explicar por qué Compose usa MVVM.
4. Exponer el estado del ViewModel con `StateFlow` y leerlo desde Compose.
5. Ejecutar operaciones que tardan con corrutinas, sin bloquear la pantalla, y mostrar que se está cargando.
6. Organizar el proyecto en capas de presentación, dominio y datos, con el repositorio definido por una interfaz.
7. Entregar las dependencias a las clases con Hilt: `Application`, `Activity`, constructores, módulos y ViewModel.
8. Aplicar esa organización al proyecto en la versión 1.6.

Esta unidad continúa la app de colores de la UD4 (apartado 8.5). En el apartado 2 se le añaden dos secciones, «Mis colores» y «Paleta», con el ViewModel de la UD3: una lista de elementos propios y otra de elementos comunes. A partir del apartado 3, el código se reorganiza por etapas, sin cambiar lo que se ve en pantalla, con `StateFlow`, corrutinas, un repositorio definido por una interfaz e inyección de dependencias con Hilt.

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

## 3. Qué se reorganiza y por qué

**Qué se quiere conseguir.** La app del apartado 2 funciona, y en lo que queda de unidad se va a ver exactamente igual. Lo que cambia es cómo está escrito el código por dentro, para que en la UD6 los colores puedan pasar a una base de datos Room cambiando un solo archivo, y para que la aplicación no se congele cuando los datos tarden en llegar.

En el código actual hay tres cosas que lo impiden, y las tres se ven en `ColoresViewModel`:

```kotlin
class ColoresViewModel : ViewModel() {

    var uiState by mutableStateOf(ColoresUiState())
        private set

    fun onBorrarColor(id: String) {
        ColorRepository.deleteColor(id)
        uiState = uiState.copy(misColores = ColorRepository.getMisColores())
    }
}
```

- **El estado es un `mutableStateOf`.** Es una clase de Compose dentro de una clase que no dibuja nada. Room y Retrofit entregan los datos como flujos (`Flow`), y conviene que el estado del ViewModel sea de la misma familia. El apartado 4 lo cambia por un `StateFlow`.
- **El repositorio responde al instante.** `ColorRepository.deleteColor(id)` se ejecuta en el hilo que dibuja la pantalla. Con datos en memoria no se nota; con una base de datos o con internet, la aplicación se queda congelada mientras espera. El apartado 5 lo resuelve con corrutinas.
- **El ViewModel usa el repositorio por su nombre.** `ColorRepository` es un `object` concreto con los datos en memoria. Para pasar a Room habría que cambiar el ViewModel. El apartado 6 pone el repositorio detrás de una interfaz, y el apartado 7 usa Hilt para entregarle al ViewModel la implementación.

Como en el apartado 2, el proyecto se modifica en etapas, y al final de cada una se ejecuta para comprobar el resultado:

| Apartado | Qué se consigue | Archivos que se tocan | Qué se comprueba al ejecutar |
|---|---|---|---|
| 4 | El estado como `StateFlow` | `build.gradle.kts`, `ColoresViewModel.kt`, `AppNavegacion.kt` | Todo funciona igual que antes |
| 5 | El repositorio tarda medio segundo y la app no se congela | `ColorRepository.kt`, `ColoresUiState.kt`, `ColoresViewModel.kt`, `ListaColores.kt`, `AppNavegacion.kt` | Aparece una barra de carga al añadir o borrar, y el menú se abre mientras tanto |
| 6 | Paquetes por capas y repositorio definido por una interfaz | Se mueven todos; `ColorRepository.kt` pasa a interfaz, `ColorRepositoryImpl.kt` (nuevo), `ColoresViewModel.kt` | La app se cierra al arrancar: nadie crea el repositorio que pide el ViewModel |
| 7 | Hilt crea el repositorio y el ViewModel | Los dos `build.gradle.kts`, `AndroidManifest.xml`, `ColoresApp.kt` (nuevo), `MainActivity.kt`, `ColorRepositoryImpl.kt`, `AppModule.kt` (nuevo), `ColoresViewModel.kt`, `AppNavegacion.kt` | La app vuelve a funcionar, sin ninguna línea que cree el repositorio ni el ViewModel |

El apartado 8 reúne el código completo y relaciona cada pieza con lo que hay que hacer en la versión 1.6 del proyecto.

### 3.1 MVVM frente a MVC y MVP

Repartir el código entre pantallas, ViewModel y repositorio es seguir un patrón de arquitectura: MVVM, el de la UD3. Los tres patrones más usados en Android tienen un Modelo (los datos) y una Vista (la pantalla); se diferencian en la pieza del medio y en cómo se actualiza la pantalla.

<img class="diagrama" src="./assets/img/ud5_patrones.svg" alt="Los tres patrones: en MVC el controlador recibe los eventos y cambia los elementos de la vista; en MVP el presentador llama a la vista a través de una interfaz; en MVVM la vista envía eventos al ViewModel y observa su estado, y el ViewModel no conoce la vista" style="width: 100%; height: auto;">

- **MVC (Modelo, Vista, Controlador).** El controlador recibe los eventos y cambia él mismo los elementos de la pantalla: pone un texto, añade una fila a la lista. Necesita una referencia a cada elemento, así que cualquier cambio en la pantalla obliga a cambiar el controlador. En Compose no se puede aplicar: no hay elementos que otra clase pueda modificar desde fuera, porque la pantalla se vuelve a dibujar a partir de los datos.
- **MVP (Modelo, Vista, Presentador).** El presentador llama a la vista a través de una interfaz, por ejemplo `vista.mostrarColores(lista)`. Ya no conoce los elementos concretos, pero tiene que acordarse de llamar a la vista cada vez que algo cambia, y guarda una referencia a ella que deja de servir cuando se gira el móvil y la pantalla se vuelve a crear.
- **MVVM (Modelo, Vista, ViewModel).** El ViewModel no llama a la vista: cambia su `uiState`, y la vista, que lo observa, se redibuja. Es lo que hace `onBorrarColor` en el código de arriba: la última línea solo cambia el estado. Como el ViewModel no guarda ninguna referencia a la pantalla, sobrevive al giro del móvil (UD3, apartado 6.4).

| | MVC | MVP | MVVM |
|---|---|---|---|
| Pieza del medio | Controlador | Presentador | ViewModel |
| Cómo se actualiza la pantalla | El controlador cambia los elementos | El presentador llama a métodos de la interfaz de la vista | La vista observa el estado y se redibuja |
| Qué conoce la pieza del medio de la vista | Todos sus elementos | Solo la interfaz | Nada |
| Encaja con Compose | No | Poco | Sí |

Compose dibuja las pantallas a partir de un estado, que es justo lo que ofrece el ViewModel; por eso Google recomienda MVVM. Los apartados siguientes no cambian de patrón: mejoran el MVVM de la UD3.

---

## 4. El estado como flujo: StateFlow

**Qué se quiere conseguir.** Que el ViewModel no use clases de Compose y que su estado sea un flujo, como los datos que entregarán Room y Retrofit. En pantalla no cambia nada. Es la forma de exponer el estado que recomienda Google.

### 4.1 Dos propiedades para un mismo estado

Un `StateFlow` es un contenedor que siempre tiene un valor y que avisa a quien lo observa cada vez que ese valor cambia. Tiene una versión modificable, `MutableStateFlow`, y otra de solo lectura, `StateFlow`.

En **`ColoresViewModel.kt`**, las dos líneas de `uiState` se sustituyen por estas dos:

```kotlin
class ColoresViewModel : ViewModel() {

    private val _uiState = MutableStateFlow(ColoresUiState())
    val uiState: StateFlow<ColoresUiState> = _uiState.asStateFlow()
```

`_uiState` es privado y modificable: solo el ViewModel puede cambiar el estado. `uiState` es público y de solo lectura: las pantallas lo pueden observar, pero no cambiar. `asStateFlow()` da una versión de solo lectura del mismo contenedor, así que los dos nombres muestran siempre el mismo valor. El guion bajo de `_uiState` es un convenio de Kotlin para la versión privada de una propiedad que también se ofrece en versión pública.

Es la misma idea que `private set` en la UD3: leer desde fuera sí, cambiar desde fuera no.

### 4.2 Cambiar el estado con update

Al cambiar la declaración, Android Studio marca en rojo las líneas que leían o cambiaban `uiState`. El valor actual se lee con `.value`, y para cambiarlo se usa `update`:

```kotlin
_uiState.update { it.copy(misColores = ColorRepository.getMisColores()) }
```

Dentro de las llaves, `it` es el estado actual. `it.copy(...)` crea una copia cambiando solo `misColores`, igual que `uiState.copy(...)` en la UD3, y esa copia pasa a ser el nuevo valor. `update` lee el valor y escribe el nuevo como una sola operación, de forma que si dos tareas cambian el estado a la vez (apartado 5), ningún cambio se pierde.

Así quedan `init` y las dos funciones:

```kotlin
    init {
        _uiState.update {
            it.copy(
                misColores = ColorRepository.getMisColores(),
                coloresComunes = ColorRepository.getColoresComunes()
            )
        }
    }

    fun onAnadirColor() {
        val nuevo = ColorItem(
            nombre = "Color ${_uiState.value.misColores.size + 1}",
            valor = 0xFF000000 or Random.nextLong(0x1000000)
        )
        ColorRepository.addColor(nuevo)
        _uiState.update { it.copy(misColores = ColorRepository.getMisColores()) }
    }

    fun onBorrarColor(id: String) {
        ColorRepository.deleteColor(id)
        _uiState.update { it.copy(misColores = ColorRepository.getMisColores()) }
    }
}
```

La lógica es la misma: solo cambia cómo se lee (`_uiState.value`) y cómo se escribe (`_uiState.update`) el estado.

### 4.3 Leer el estado desde Compose

Un `StateFlow` no es estado de Compose: si `AppNavegacion` leyera `viewModel.uiState.value`, obtendría el valor de ese momento, pero no se redibujaría cuando cambiara. Hay que convertirlo con `collectAsStateWithLifecycle()`, que está en la librería `lifecycle-runtime-compose`. Añádela en `build.gradle.kts (Module :app)` y pulsa **Sync Now**:

```kotlin
dependencies {
    // ... las dependencias que ya había
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.11.0")
}
```

En **`AppNavegacion.kt`**, la línea de `uiState` cambia:

```kotlin
    val viewModel: ColoresViewModel = viewModel()
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()   // cambia
```

`collectAsStateWithLifecycle()` observa el `StateFlow` y devuelve un estado de Compose con su valor: cada vez que el ViewModel cambia `_uiState`, Compose redibuja lo que lo lee. Con `by`, el resto de `AppNavegacion` sigue escribiendo `uiState.misColores` y no hay que tocarlo. La parte `WithLifecycle` del nombre indica que deja de observar cuando la aplicación pasa a segundo plano y vuelve a hacerlo al volver. El `import` es `androidx.lifecycle.compose.collectAsStateWithLifecycle`.

Ejecuta la app. Todo se ve y funciona igual. Para comprobar que las pantallas no pueden cambiar el estado, escribe en `AppNavegacion` la línea `viewModel.uiState.value = ColoresUiState()`: Android Studio la marca en rojo, porque el `value` de un `StateFlow` es de solo lectura. Borra la línea.

| | `mutableStateOf` (UD3) | `StateFlow` (UD5) |
|---|---|---|
| Declaración | `var uiState by mutableStateOf(...)` con `private set` | `private val _uiState = MutableStateFlow(...)` y `val uiState = _uiState.asStateFlow()` |
| Cambiar el estado | `uiState = uiState.copy(...)` | `_uiState.update { it.copy(...) }` |
| Leer desde Compose | `viewModel.uiState` | `viewModel.uiState.collectAsStateWithLifecycle()` |
| Librería | Compose | Corrutinas de Kotlin |

> **LiveData.** En documentación y ejemplos antiguos verás `MutableLiveData`, `LiveData` y `observe(this) { ... }`. Es la clase que se usaba con las pantallas en XML para lo mismo que `StateFlow`. En Compose se usa `StateFlow`.

---

## 5. Corrutinas

**Qué se quiere conseguir.** Leer de una base de datos (UD6) o de internet (UD7) tarda, y no se sabe cuánto. Para simular ese tiempo, el repositorio va a esperar medio segundo en cada función, y la aplicación tiene que seguir respondiendo mientras tanto y mostrar una barra de carga.

La forma directa de esperar es `Thread.sleep`. Pruébalo: en **`ColorRepository.kt`**, añade una espera de dos segundos a `getMisColores()`:

```kotlin
fun getMisColores(): List<ColorItem> {
    Thread.sleep(2000)   // simula el tiempo de una base de datos
    return misColores.toList()
}
```

Ejecuta la app, pulsa «+» e intenta abrir el menú lateral. Durante dos segundos no responde nada: el ViewModel llama al repositorio desde el hilo principal, que es el mismo que dibuja la pantalla y atiende los toques, y `Thread.sleep` lo deja bloqueado. Si la espera pasara de unos cinco segundos, Android mostraría el aviso «La aplicación no responde» (ANR, *Application Not Responding*). Quita el `Thread.sleep`.

### 5.1 Funciones suspend

Una función `suspend` puede esperar sin bloquear el hilo en el que se ejecuta. Mientras espera, el hilo queda libre para dibujar la pantalla; cuando la espera termina, la función continúa por donde iba. En lugar de `Thread.sleep` se usa `delay`, que espera el mismo tiempo sin ocupar el hilo y solo se puede usar dentro de una función `suspend`.

En **`ColorRepository.kt`**, las cuatro funciones pasan a ser `suspend`, con medio segundo de espera:

```kotlin
    suspend fun getColoresComunes(): List<ColorItem> {
        delay(500)
        return coloresComunes
    }

    suspend fun getMisColores(): List<ColorItem> {
        delay(500)
        return misColores.toList()
    }

    suspend fun addColor(color: ColorItem) {
        delay(500)
        misColores.add(color)
    }

    suspend fun deleteColor(id: String) {
        delay(500)
        misColores.removeAll { it.id == id }
    }
```

Al hacerlo, el ViewModel se llena de errores: *«Suspend function 'getMisColores' should be called only from a coroutine or another suspend function»*. Una función `suspend` solo se puede llamar desde otra función `suspend` o desde una corrutina.

### 5.2 Lanzar una corrutina desde el ViewModel

Una corrutina es una tarea que puede llamar a funciones `suspend`. Se escribe de arriba abajo, como cualquier código, pero cada vez que llega a una función que espera, se pausa sin bloquear el hilo y continúa cuando la espera termina. En el ViewModel se lanzan con `viewModelScope.launch`:

```kotlin
    fun onBorrarColor(id: String) {
        viewModelScope.launch {
            ColorRepository.deleteColor(id)
            val misColores = ColorRepository.getMisColores()
            _uiState.update { it.copy(misColores = misColores) }
        }
    }
```

`launch { ... }` empieza una corrutina con el código de las llaves y vuelve enseguida: `onBorrarColor` termina sin esperar, así que el botón que la ha llamado no se queda bloqueado. Dentro de la corrutina las líneas se ejecutan en orden: se borra, se leen los colores y se actualiza el estado.

`viewModelScope` es el ámbito de corrutinas del ViewModel: sus corrutinas se cancelan solas cuando el ViewModel se destruye, así que ninguna tarea sigue trabajando para una pantalla que ya no existe. Es el que se usa para las operaciones con datos. El `rememberCoroutineScope()` de la UD4, con el que se abre y se cierra el menú lateral, es el equivalente en un composable, y se usa para lo que pertenece a la interfaz.

La carga inicial también necesita una corrutina. Se saca de `init` a una función propia:

```kotlin
    init {
        cargarColores()
    }

    private fun cargarColores() {
        viewModelScope.launch {
            val misColores = ColorRepository.getMisColores()
            val comunes = ColorRepository.getColoresComunes()
            _uiState.update { it.copy(misColores = misColores, coloresComunes = comunes) }
        }
    }
```

Ejecuta la app. Al abrir «Mis colores», la lista está vacía durante un segundo (dos esperas de medio segundo, una detrás de otra) y después aparecen los colores. Mientras tanto se puede abrir el menú o cambiar de sección.

### 5.3 En qué hilo se ejecuta

Una corrutina lanzada con `viewModelScope.launch` se ejecuta en el hilo principal. Con `delay` no importa, porque no ocupa el hilo; pero una base de datos o una conexión a internet hacen trabajo real que sí lo bloquearía. Ese trabajo se lleva a otro hilo con `withContext`:

```kotlin
    suspend fun getMisColores(): List<ColorItem> = withContext(Dispatchers.IO) {
        delay(500)
        misColores.toList()
    }
```

`withContext(Dispatchers.IO) { ... }` ejecuta el bloque en un hilo preparado para operaciones de entrada y salida y devuelve lo que devuelve su última línea, aquí la lista. Quien llama espera el resultado sin bloquearse y continúa en su hilo. Las otras tres funciones del repositorio se escriben igual; las que no devuelven nada ponen el `withContext` dentro de las llaves de la función:

```kotlin
    suspend fun addColor(color: ColorItem) {
        withContext(Dispatchers.IO) {
            delay(500)
            misColores.add(color)
        }
    }
```

| Dispatcher | Para qué |
|---|---|
| `Dispatchers.Main` | Actualizar el estado y la interfaz. Es el de `viewModelScope` |
| `Dispatchers.IO` | Base de datos, archivos, internet |
| `Dispatchers.Default` | Cálculos largos, como ordenar listas enormes |

`withContext` va en el repositorio, no en el ViewModel: así quien usa el repositorio no tiene que acordarse de cambiar de hilo, y cuando el repositorio pase a Room seguirá decidiendo él dónde trabaja.

### 5.4 Mostrar que se está cargando

El estado necesita un dato más para que la pantalla sepa que hay una operación en marcha. En **`ColoresUiState.kt`**:

```kotlin
data class ColoresUiState(
    val misColores: List<ColorItem> = emptyList(),
    val coloresComunes: List<ColorItem> = emptyList(),
    val cargando: Boolean = false
)
```

El ViewModel pone `cargando` a `true` al empezar cada operación y a `false` al terminar, en el mismo `update` en el que guarda la lista nueva. Así queda **`ColoresViewModel.kt`** completo:

```kotlin
class ColoresViewModel : ViewModel() {

    private val _uiState = MutableStateFlow(ColoresUiState())
    val uiState: StateFlow<ColoresUiState> = _uiState.asStateFlow()

    init {
        cargarColores()
    }

    private fun cargarColores() {
        viewModelScope.launch {
            _uiState.update { it.copy(cargando = true) }
            val misColores = ColorRepository.getMisColores()
            val comunes = ColorRepository.getColoresComunes()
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
            ColorRepository.addColor(nuevo)
            val misColores = ColorRepository.getMisColores()
            _uiState.update { it.copy(misColores = misColores, cargando = false) }
        }
    }

    fun onBorrarColor(id: String) {
        viewModelScope.launch {
            _uiState.update { it.copy(cargando = true) }
            ColorRepository.deleteColor(id)
            val misColores = ColorRepository.getMisColores()
            _uiState.update { it.copy(misColores = misColores, cargando = false) }
        }
    }
}
```

Las tres funciones siguen el mismo esquema: lanzar la corrutina, marcar `cargando`, llamar al repositorio y guardar el resultado quitando `cargando`.

<img class="diagrama" src="./assets/img/ud5_corrutina.svg" alt="Recorrido de una corrutina: empieza en el hilo principal con launch y cargando = true; con withContext(IO) pasa al hilo de E/S a leer los datos mientras el hilo principal queda libre para dibujar; al terminar vuelve al hilo principal y actualiza el uiState con cargando = false" style="width: 100%; height: auto;">

Falta que la pantalla lo muestre. En **`ListaColores.kt`**, `ListaColores` recibe `cargando` y, mientras vale `true`, dibuja una barra de progreso encima de la lista:

```kotlin
@Composable
fun ListaColores(
    colores: List<ColorItem>,
    cargando: Boolean,                                      // nuevo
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
            // ... el aviso y las tarjetas del apartado 2.4
        }
    }
}
```

`LinearProgressIndicator` sin valor de progreso dibuja una barra animada que indica que se está trabajando, sin decir cuánto falta. Va encima de la lista y no en su lugar, para que el usuario siga viendo los colores mientras se añade uno. En **`AppNavegacion.kt`**, las dos llamadas a `ListaColores` reciben `cargando = uiState.cargando`.

Ejecuta la app y pulsa «+». La barra de carga aparece durante un segundo y después se ve el color nuevo; mientras tanto, el menú lateral se abre sin problemas.

<img src="./assets/img/ud5_cargando.png" alt="Mis colores justo después de pulsar «+»: barra de progreso bajo la barra superior y la lista con Naranja y Morado" style="width: 180px; max-width: 48%; height: auto; border: 1px solid #CFD8DC;"> <img src="./assets/img/ud5_mis_colores.png" alt="Mis colores un segundo después: sin barra de progreso y con Color 3 añadido" style="width: 180px; max-width: 48%; height: auto; border: 1px solid #CFD8DC;">

*Izquierda: justo después de pulsar «+», con la barra de carga. Derecha: un segundo después, con el color añadido.*

---

## 6. Clean Architecture

**Qué se quiere conseguir.** En la UD6 los colores pasarán a Room. Ahora el ViewModel escribe `ColorRepository.getMisColores()`: usa ese `object` por su nombre, y cambiarlo obligaría a tocar el ViewModel. Se quiere que el ViewModel solo sepa qué operaciones hay con los colores, no qué clase las hace ni dónde están los datos. Separar así qué hace la aplicación de cómo se dibuja y de dónde se guardan los datos es la idea de Clean Architecture.

### 6.1 Tres paquetes y una regla

El código se reparte en tres paquetes, uno por capa:

<img class="diagrama" src="./assets/img/ud5_capas.svg" alt="Las tres capas: ui con las pantallas y el ViewModel; domain con el modelo ColorItem y la interfaz ColorRepository; data con ColorRepositoryImpl. Las flechas van de ui a domain y de data a domain" style="width: 100%; height: auto;">

| Capa | Paquete | Qué contiene | Qué puede importar |
|---|---|---|---|
| Presentación | `ui` | Pantallas, navegación, `UiState` y ViewModel | Clases de `domain` |
| Dominio | `domain` | El modelo (`ColorItem`) y la interfaz del repositorio | Nada de `ui` ni de `data` |
| Datos | `data` | La clase que implementa el repositorio y guarda los datos | Clases de `domain` |

La regla es que el dominio no depende de nadie: `ui` y `data` usan sus clases, nunca al revés. La presentación tampoco conoce `data`: el ViewModel no sabe si los colores están en memoria, en Room o en internet. Por eso, cuando en la UD6 cambie `data`, ni `domain` ni `ui` tendrán que cambiar.

Para crear los paquetes: clic derecho sobre `com.ejemplo.navegacion` → **New → Package**, y escribe el nombre después del punto (`domain.model`, `domain.repository`, `data.repository`, `ui.viewmodel`). Para mover archivos, selecciónalos, clic derecho → **Refactor → Move...** y elige el paquete. Android Studio cambia la línea `package` de cada archivo y los `import` de los que los usan. Al terminar el apartado 7, el proyecto queda así:

```text
app/src/main/java/com/ejemplo/navegacion/
├── ColoresApp.kt                     ← nuevo en el apartado 7.2
├── MainActivity.kt
├── data/
│   └── repository/
│       └── ColorRepositoryImpl.kt    ← nuevo: las dos listas
├── di/
│   └── AppModule.kt                  ← nuevo en el apartado 7.4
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

Mueve ya `ColorItem.kt` a `domain.model`, `ColorRepository.kt` a `domain.repository`, `ColoresUiState.kt` y `ColoresViewModel.kt` a `ui.viewmodel`, y el resto de archivos de pantallas y navegación a `ui`. `MainActivity.kt` se queda donde está. La función `hex()` está en el mismo archivo que `ColorItem`: en los archivos que la usan, si aparece en rojo, pulsa **Alt + Intro** para importar `com.ejemplo.navegacion.domain.model.hex`.

### 6.2 El contrato: una interfaz en el dominio

En el dominio solo queda qué operaciones ofrece el repositorio. **`domain/repository/ColorRepository.kt`** deja de ser un `object` con datos y pasa a ser una interfaz:

```kotlin
package com.ejemplo.navegacion.domain.repository

interface ColorRepository {
    suspend fun getMisColores(): List<ColorItem>
    suspend fun getColoresComunes(): List<ColorItem>
    suspend fun addColor(color: ColorItem)
    suspend fun deleteColor(id: String)
}
```

Una interfaz declara funciones sin escribir su código (UD1). Cualquier clase que implemente `ColorRepository` se compromete a tener esas cuatro funciones, y el resto de la aplicación trabaja con `ColorRepository` sin saber qué clase hay detrás. En la UD6 la clase que la implemente guardará los colores en Room; en la UD7, en una API.

### 6.3 La implementación en la capa de datos

El código que tenía el `object` del apartado 5 pasa a una clase nueva, **`data/repository/ColorRepositoryImpl.kt`**, que implementa la interfaz:

```kotlin
package com.ejemplo.navegacion.data.repository

class ColorRepositoryImpl : ColorRepository {

    private val coloresComunes = listOf(
        ColorItem(id = "amarillo", nombre = "Amarillo", valor = 0xFFFFEB3B),
        ColorItem(id = "verde", nombre = "Verde", valor = 0xFF4CAF50),
        ColorItem(id = "azul", nombre = "Azul", valor = 0xFF3F51B5),
        ColorItem(id = "rojo", nombre = "Rojo", valor = 0xFFF44336),
        ColorItem(id = "gris", nombre = "Gris", valor = 0xFF9E9E9E)
    )

    private val misColores = mutableListOf(
        ColorItem(id = "naranja", nombre = "Naranja", valor = 0xFFFF9800),
        ColorItem(id = "morado", nombre = "Morado", valor = 0xFF9C27B0)
    )
```

Las dos listas son las del apartado 2.2, con la misma diferencia: la de los comunes es una `List` y no hay ninguna función que la cambie. Debajo van las cuatro funciones del apartado 5, cada una con `override` delante, porque escribe el código de una función declarada en la interfaz:

```kotlin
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

Esta clase es la única que sabe dónde están los datos y en qué hilo leerlos. Es la que se sustituirá en la UD6.

### 6.4 El ViewModel recibe el repositorio

El ViewModel ya no puede escribir `ColorRepository.getMisColores()`, porque `ColorRepository` es ahora una interfaz y no tiene datos. Necesita un objeto que la implemente, y en lugar de crearlo él, lo recibe por el constructor:

```kotlin
class ColoresViewModel(
    private val repositorio: ColorRepository
) : ViewModel() {
```

El tipo del parámetro es `ColorRepository`, la interfaz, no `ColorRepositoryImpl`. El ViewModel no sabe qué clase le van a entregar. En el resto del archivo, cada `ColorRepository.` pasa a ser `repositorio.` (con **Ctrl + R** se pueden reemplazar todas a la vez):

```kotlin
            val misColores = repositorio.getMisColores()
            val comunes = repositorio.getColoresComunes()
```

El repositorio es una dependencia del ViewModel: un objeto que necesita para funcionar. Recibir las dependencias por el constructor, en lugar de crearlas dentro de la clase, se llama inyección de dependencias. Gracias a ella el ViewModel no queda atado a una implementación, y en un test se le podría pasar un repositorio falso con datos fijos.

Ejecuta la app. Compila, pero se cierra al arrancar, y en Logcat aparece un error que empieza por *Cannot create an instance of class ...ColoresViewModel*. `viewModel()` crea el ViewModel con su constructor sin parámetros, y ahora el constructor pide un `ColorRepository`. Alguien tiene que crear el `ColorRepositoryImpl`, crear el ViewModel pasándoselo y conservarlo al girar el móvil. Eso lo hace Hilt, en el apartado 7.

### 6.5 Ampliación: casos de uso

> Este subapartado no es necesario para la versión 1.6 del proyecto.

Clean Architecture añade al dominio otra pieza: los casos de uso. Un caso de uso es una clase con una sola acción de la aplicación, y sirve para sacar del ViewModel las reglas que no son de pantalla. En la app de colores hay una: cómo se crea un color nuevo (nombre «Color N» y valor al azar). Si otra pantalla también permitiera añadir colores, habría que copiarla. Con un caso de uso queda en un único sitio, en `domain/usecase/AnadirColorUseCase.kt`:

```kotlin
class AnadirColorUseCase @Inject constructor(
    private val repositorio: ColorRepository
) {
    suspend operator fun invoke(numero: Int) {
        val color = ColorItem(
            nombre = "Color $numero",
            valor = 0xFF000000 or Random.nextLong(0x1000000)
        )
        repositorio.addColor(color)
    }
}
```

Recibe el repositorio por el constructor, igual que el ViewModel; `@Inject constructor` permite que Hilt lo cree (apartado 7.3). Su única función se llama `invoke` y está marcada como `operator`, lo que permite llamar al objeto como si fuera una función. El ViewModel lo recibe por el constructor en lugar del repositorio, y en `onAnadirColor` escribe solo:

```kotlin
            anadirColor(numero = _uiState.value.misColores.size + 1)
```

El ViewModel ya no sabe cómo se llama un color nuevo ni cómo se elige su valor. Si la regla cambia, se cambia en el caso de uso.

---

## 7. Inyección de dependencias con Hilt

**Qué se quiere conseguir.** Que la app vuelva a arrancar. Hilt es una librería de Google que crea los objetos que necesitan las clases y se los entrega. Se le indica con anotaciones qué clases sabe crear y qué necesita cada una, y al compilar escribe el código que los crea.

En la app de colores, Hilt tiene que resolver esta cadena:

<img class="diagrama" src="./assets/img/ud5_hilt.svg" alt="Cadena de Hilt dentro del contenedor ColoresApp con @HiltAndroidApp: AppNavegacion, dentro de MainActivity con @AndroidEntryPoint, pide el ViewModel con hiltViewModel(); ColoresViewModel, con @HiltViewModel e @Inject constructor, necesita un ColorRepository; ColorRepository es una interfaz, y el @Binds de AppModule indica que se entregue ColorRepositoryImpl, que tiene @Singleton e @Inject constructor()" style="width: 100%; height: auto;">

Cada anotación del diagrama se añade en uno de los subapartados siguientes.

### 7.1 Añadir Hilt al proyecto

Hilt genera código al compilar: lee las anotaciones y escribe las clases que crean los objetos. Ese trabajo lo hace KSP (*Kotlin Symbol Processing*), una herramienta que procesa el código Kotlin durante la compilación. Por eso hay que añadir dos *plugins* además de las librerías.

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

- **`hilt-android`** es la librería con las anotaciones.
- **`ksp("...hilt-compiler...")`** es el generador de código. Va con `ksp` en lugar de `implementation` porque solo se usa al compilar.
- **`hilt-lifecycle-viewmodel-compose`** trae `hiltViewModel()`, la función de Compose que obtiene un ViewModel creado por Hilt.

Pulsa **Sync Now**. La versión de `hilt-android`, la de `hilt-compiler` y la del *plugin* deben ser la misma.

> **Versiones.** Estas versiones se han probado con Android Gradle Plugin 9.4 y Kotlin 2.2.10. Si tu proyecto usa otras, busca las más recientes en la [documentación de Hilt](https://developer.android.com/training/dependency-injection/hilt-android) y en la [página de KSP](https://github.com/google/ksp/releases). Si al sincronizar aparece un error con `ksp`, lo más habitual es que su versión no sea compatible con la de Android Gradle Plugin.

### 7.2 La aplicación y la Activity

Hilt guarda los objetos que comparte toda la aplicación en la clase `Application`, un objeto que Android crea al arrancar, antes que cualquier `Activity`, y que dura mientras la aplicación esté abierta. Normalmente no hace falta escribirla, pero para Hilt hay que crear una. Crea **`ColoresApp.kt`** en el paquete principal, junto a `MainActivity.kt`:

```kotlin
package com.ejemplo.navegacion

@HiltAndroidApp
class ColoresApp : Application()
```

`@HiltAndroidApp` hace que Hilt genere a partir de esta clase el contenedor con los objetos de toda la aplicación. Para que Android use esta clase, en **`AndroidManifest.xml`** se añade el atributo `android:name` a la etiqueta `<application>`:

```xml
<application
    android:name=".ColoresApp"
    android:allowBackup="true"
    ... >
```

El punto delante de `ColoresApp` indica que está en el paquete de la aplicación.

La `Activity` en la que se dibujan los composables que piden objetos a Hilt se marca con `@AndroidEntryPoint`. En **`MainActivity.kt`** solo cambia la anotación:

```kotlin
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

### 7.3 El repositorio que Hilt sabe crear

Para que Hilt sepa crear una clase, se marca su constructor con `@Inject`. Para poner la anotación hay que escribir la palabra `constructor`, aunque esté vacío. En **`ColorRepositoryImpl.kt`**:

```kotlin
@Singleton
class ColorRepositoryImpl @Inject constructor() : ColorRepository {
    // ... las dos listas y las cuatro funciones, sin cambios
}
```

`@Inject constructor()` le dice a Hilt que puede crear un `ColorRepositoryImpl` con ese constructor y que no necesita nada para hacerlo. Si el constructor tuviera parámetros, Hilt los crearía antes y se los pasaría. El `import` de `@Inject` es `javax.inject.Inject`.

`@Singleton` hace que Hilt cree un único `ColorRepositoryImpl` para toda la aplicación y entregue siempre ese a quien lo pida. Es necesario porque las listas de colores están dentro de este objeto: sin `@Singleton`, cada clase que pidiera el repositorio recibiría uno nuevo, con sus propias listas. En la app de colores solo lo pide un ViewModel y no se notaría, pero en un proyecto con varios ViewModels (por ejemplo, uno para la lista y otro para el formulario de alta), un elemento añadido desde el formulario no aparecería en la lista. Es el mismo efecto que tenía `object` en el apartado 2, pero ahora lo controla Hilt.

> **La regla.** Lleva `@Singleton` todo objeto que guarde datos que deban compartirse (este repositorio, y en la UD6 la base de datos) o que sea costoso de crear.

### 7.4 La interfaz: un módulo con Binds

El ViewModel no pide un `ColorRepositoryImpl`, sino un `ColorRepository`. Es una interfaz, no tiene constructor, y Hilt no puede adivinar qué clase la implementa. Se lo explica un módulo. Crea el paquete `di` (*dependency injection*) y dentro el archivo **`AppModule.kt`**:

```kotlin
package com.ejemplo.navegacion.di

@Module
@InstallIn(SingletonComponent::class)
abstract class RepositorioModule {

    @Binds
    abstract fun bindColorRepository(impl: ColorRepositoryImpl): ColorRepository
}
```

- **`@Module`** marca la clase como módulo de Hilt.
- **`@InstallIn(SingletonComponent::class)`** indica que lo que ofrece el módulo está disponible en toda la aplicación, en el contenedor de `ColoresApp`.
- **`@Binds`** asocia una interfaz con su implementación. La función se lee así: cuando alguien pida el tipo que devuelvo (`ColorRepository`), entrégale el que recibo (`ColorRepositoryImpl`). No tiene código: es `abstract` y Hilt escribe lo necesario. Por eso la clase también es `abstract`.

Es el único sitio de la aplicación donde aparece `ColorRepositoryImpl` junto a `ColorRepository`. En la UD6, cuando exista un repositorio con Room, bastará con cambiar aquí el parámetro por la nueva clase.

### 7.5 El ViewModel con Hilt

Falta que Hilt cree el ViewModel. En **`ColoresViewModel.kt`** se añaden dos anotaciones:

```kotlin
@HiltViewModel
class ColoresViewModel @Inject constructor(
    private val repositorio: ColorRepository
) : ViewModel() {
    // ... sin cambios
}
```

`@HiltViewModel` indica que es un ViewModel creado por Hilt, y `@Inject constructor` qué necesita. El `import` de `@HiltViewModel` es `dagger.hilt.android.lifecycle.HiltViewModel`.

En **`AppNavegacion.kt`**, `viewModel()` se cambia por `hiltViewModel()`:

```kotlin
    val viewModel: ColoresViewModel = hiltViewModel()                // cambia
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
```

`hiltViewModel()` pide el ViewModel a Hilt, que sabe crearlo con sus parámetros y lo conserva al girar el móvil, igual que `viewModel()`. El `import` es `androidx.hilt.lifecycle.viewmodel.compose.hiltViewModel`. Se mantiene la regla del apartado 2.3: se llama en `AppNavegacion`, fuera del `NavHost`, para que todas las pantallas compartan el mismo ViewModel.

Ejecuta la app. Vuelve a arrancar y funciona como al final del apartado 5. En ningún archivo aparece `ColorRepositoryImpl()` ni `ColoresViewModel(...)`: al llamar a `hiltViewModel()`, Hilt ha seguido la cadena del diagrama, ha encontrado por el `@Binds` qué clase entregar como `ColorRepository`, ha creado el `ColorRepositoryImpl` y, con él, el ViewModel.

### 7.6 Objetos de librerías: Provides

`@Inject constructor` solo se puede poner en clases propias. Para un objeto de una librería, que no se puede anotar, se usa `@Provides`: una función de un módulo que crea el objeto y lo devuelve.

La app de colores no lo necesita, pero el proyecto sí: el repositorio de autenticación de la versión 1.3 usa `FirebaseAuth`, que es una clase de Firebase. Con Hilt, el repositorio la recibe por el constructor:

```kotlin
@Singleton
class AuthRepositoryImpl @Inject constructor(
    private val auth: FirebaseAuth
) : AuthRepository {
    // ... iniciar sesión, registrar y cerrar sesión con auth
}
```

Hilt no sabe crear un `FirebaseAuth`, porque esa clase no tiene `@Inject constructor`. Se le explica en un módulo, en el mismo `AppModule.kt`:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object FirebaseModule {

    @Provides
    @Singleton
    fun provideFirebaseAuth(): FirebaseAuth = FirebaseAuth.getInstance()
}
```

Cuando alguien pida un `FirebaseAuth`, Hilt llamará a `provideFirebaseAuth()` y entregará lo que devuelva; con `@Singleton`, solo la primera vez. Este módulo es un `object` y no una clase abstracta, porque su función sí tiene código. Para `AuthRepository` hace falta además su `@Binds` en `RepositorioModule`, como el de los colores.

En la UD6 se usará `@Provides` para crear la base de datos de Room, y en la UD7 para el cliente de Retrofit.

### 7.7 Resumen y errores frecuentes

| Anotación | Dónde va | Qué hace |
|---|---|---|
| `@HiltAndroidApp` | La clase que hereda de `Application` | Crea el contenedor de toda la aplicación |
| `@AndroidEntryPoint` | `MainActivity` | Conecta la `Activity` con el contenedor |
| `@Inject constructor(...)` | Clases propias: repositorios, casos de uso | Hilt puede crear la clase; los parámetros son lo que necesita |
| `@Singleton` | Clase con `@Inject constructor`, o función `@Provides` | Hilt crea un único objeto para toda la aplicación |
| `@Module` + `@InstallIn(SingletonComponent::class)` | Clase u `object` del paquete `di` | Explica cómo obtener lo que Hilt no puede crear solo |
| `@Binds` | Función abstracta de un módulo | Asocia una interfaz con su implementación |
| `@Provides` | Función de un módulo `object` | Crea un objeto de una librería |
| `@HiltViewModel` | ViewModel con `@Inject constructor` | Hilt crea el ViewModel; se obtiene con `hiltViewModel()` |

Muchos errores de Hilt aparecen al compilar, antes de probar la aplicación. Los mensajes son largos; lo importante suele estar en la primera línea que empieza por `[Dagger/...]`.

| Síntoma | Causa |
|---|---|
| Al compilar: `[Dagger/MissingBinding] ColorRepository cannot be provided without an @Provides-annotated method` | Falta el `@Binds` de la interfaz, o el módulo no tiene `@Module` e `@InstallIn` |
| Al compilar: `[Dagger/MissingBinding] ... cannot be provided without an @Inject constructor` | A una clase propia le falta `@Inject constructor` |
| Al arrancar, se cierra: *Hilt Activity must be attached to an @HiltAndroidApp Application* | Falta `@HiltAndroidApp` en `ColoresApp` o el atributo `android:name` en el manifiesto |
| Al arrancar, se cierra al obtener el ViewModel | Falta `@AndroidEntryPoint` en `MainActivity` |
| Al arrancar, se cierra: *Cannot create an instance of class ...ViewModel* | Se obtiene con `viewModel()` en lugar de `hiltViewModel()`, o le falta `@HiltViewModel` |
| Un elemento añadido desde una pantalla no aparece en otra que usa otro ViewModel | El repositorio no tiene `@Singleton`: cada ViewModel tiene sus propias listas |
| Al sincronizar: error en el *plugin* `com.google.devtools.ksp` | La versión de KSP no es compatible con la de Android Gradle Plugin |

---

## 8. La aplicación completa

Este apartado reúne el código final de la app de colores, para comparar con tu proyecto si algo no compila o no funciona. Los archivos de la UD4 que no aparecen aquí (`BarraSuperior.kt`, `MenuLateral.kt`, `Pantallas.kt`) no cambian, salvo la línea `package`, que pasa a ser `com.ejemplo.navegacion.ui` al moverlos (apartado 6.1).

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

**`AndroidManifest.xml`**: el atributo `android:name=".ColoresApp"` en `<application>` (apartado 7.2).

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

    // Un único ViewModel para todas las pantallas (apartados 2.3 y 7.5)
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

### 8.6 Del ejemplo al proyecto: versión 1.6

La versión 1.6 del proyecto aplica a vuestra aplicación lo mismo que se ha hecho con la de colores. Esta tabla relaciona cada pieza del ejemplo con lo que le corresponde en el proyecto:

| En la app de colores | En el proyecto |
|---|---|
| `ColorItem` en `domain/model` | El modelo de vuestro elemento |
| Interfaz `ColorRepository` con cuatro funciones `suspend` | Interfaz con las operaciones del CRUD de la versión 1.2 (consultar, crear, editar y borrar) y la consulta de los elementos comunes de la versión 1.5. Editar sigue el mismo esquema que añadir |
| `ColorRepositoryImpl` con `@Singleton`, los datos en memoria y `withContext(Dispatchers.IO)` | La implementación con vuestros datos en memoria. En la versión 2.0 se sustituirá por una con Room |
| No lo tiene | Interfaz `AuthRepository` y `AuthRepositoryImpl`, que recibe `FirebaseAuth` por el `@Provides` del apartado 7.6 |
| `RepositorioModule` con un `@Binds` | Un `@Binds` por cada interfaz de repositorio |
| `ColoresUiState` con `cargando` | El `UiState` de cada ViewModel, con `cargando` y, si lo necesitáis, un mensaje de error |
| `ColoresViewModel` con `StateFlow`, `viewModelScope.launch` y el repositorio en el constructor | Todos vuestros ViewModels, con `@HiltViewModel`. El de los elementos, obtenido una vez fuera del `NavHost`; el de inicio de sesión y registro puede obtenerse con `hiltViewModel()` dentro de su destino |

Antes de entregar, conviene revisar que:

- ningún ViewModel usa `mutableStateOf` para su estado ni crea un repositorio con su constructor;
- todos los ViewModels se obtienen con `hiltViewModel()`;
- ningún archivo de `domain` importa nada de `ui` ni de `data`;
- la aplicación se ve y funciona igual que en la versión 1.5: autenticación, CRUD de los elementos propios y consulta de los comunes.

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


### 9.2 Actividad 2: StateFlow, corrutinas y Hilt

Continúa el proyecto de la actividad 1. Aplica cada ejercicio a las secciones de libros; si también hiciste las de colores, aplícalo a las dos.

**Parte A. StateFlow (apartado 4)**

1. Cambia el ViewModel para que use `MutableStateFlow` privado, `StateFlow` público y `update`, y lee el estado en `AppNavegacion` con `collectAsStateWithLifecycle()`.
2. Intenta escribir `viewModel.uiState.value = LibrosUiState()` en `AppNavegacion`. ¿Compila? Explica por qué y quita esa línea.

**Parte B. Corrutinas (apartado 5)**

3. Añade `Thread.sleep(2000)` a la función del repositorio que lee los libros propios, ejecuta la app y pulsa «+». Intenta abrir el menú lateral mientras tanto. Anota qué ocurre.
4. Cambia las funciones del repositorio a `suspend`, con `withContext(Dispatchers.IO)` y `delay(500)` en lugar de `Thread.sleep`. Lanza las llamadas del ViewModel con `viewModelScope.launch` y repite la prueba anterior.
5. Añade `cargando` al estado y muestra un `LinearProgressIndicator` encima de las listas mientras vale `true`.

**Parte C. Capas y Hilt (apartados 6 y 7)**

6. Crea los paquetes `domain`, `data`, `di` y `ui` y mueve los archivos como en el apartado 6.1.
7. Convierte el repositorio en la interfaz `LibroRepository` y crea `LibroRepositoryImpl` en `data`. Haz que el ViewModel reciba el repositorio por el constructor, ejecuta y copia la primera línea del error que aparece en Logcat.
8. Configura Hilt: *plugins* y dependencias, `Application` con `@HiltAndroidApp` registrada en el manifiesto, `@AndroidEntryPoint` en `MainActivity`, `@Inject constructor` y `@Singleton` en el repositorio, el `@Binds` en `AppModule.kt`, `@HiltViewModel` en el ViewModel y `hiltViewModel()` en `AppNavegacion`.
9. Quita el `@Binds` y compila. Copia la primera línea del error y explica qué significa. Vuelve a ponerlo.
10. Revisa los `import` de los archivos de `domain` y comprueba que ninguno importa nada de `ui` ni de `data`.
11. Gira el móvil en «Mis libros» después de añadir dos libros. ¿Se conservan? ¿Por qué?

### 9.3 Actividad 3: Películas con MVVM, StateFlow y Hilt

Continúa el proyecto `Peliculas` de las actividades 2 y 3 de la UD3 (lista, detalle y CRUD con diálogos y `Snackbar`).

**Parte A. Navegación y dos listas (UD4 y apartado 2)**

1. Cambia la navegación con estado por un `NavHost`, como en el apartado 4.6 de la UD4, con las rutas `MIS_PELICULAS`, `CARTELERA` y `DETALLE` (`"detalle/{peliculaId}/{editable}"`).
2. Añade al repositorio una lista fija de películas comunes («Cartelera») con `listOf`, y al `UiState` una segunda lista para ellas. Obtén el ViewModel una sola vez, fuera del `NavHost`.
3. Crea un composable `ListaPeliculas` reutilizable y úsalo en «Mis películas» y en «Cartelera». La cartelera muestra un aviso al principio de la lista.
4. El detalle recibe `editable` en la ruta: desde «Mis películas» se abre con `true` y muestra Editar y Eliminar; desde «Cartelera», con `false`, y no los muestra.
5. Añade una barra inferior (UD4, apartado 8) con las dos secciones y el botón «+» solo en «Mis películas».

**Parte B. StateFlow y corrutinas (apartados 4 y 5)**

6. Cambia el ViewModel para que exponga el estado con `StateFlow` y léelo con `collectAsStateWithLifecycle()`.
7. Cambia las funciones del repositorio a `suspend`, con `withContext(Dispatchers.IO)` y un `delay` que simule el acceso a los datos. Llama a todas desde el ViewModel con `viewModelScope.launch`.
8. Añade `cargando` al estado y muestra un indicador de progreso mientras vale `true`.
9. Comprueba que los diálogos de alta, edición y borrado de la UD3 y el `Snackbar` siguen funcionando.

**Parte C. Capas y Hilt (apartados 6 y 7)**

10. Organiza el proyecto en los paquetes `data`, `domain`, `di` y `ui`.
11. Crea la interfaz `PeliculaRepository` en el dominio y su implementación en datos, con `@Singleton`.
12. Configura Hilt en el proyecto (`Application`, `Activity`, `@Inject constructor`, el módulo con `@Binds` y `@HiltViewModel`).
13. Escribe en el `README.md` del repositorio un esquema de las tres capas del proyecto con las clases de cada una.
14. Ampliación (apartado 6.5): crea un caso de uso para el alta de películas con una regla de la aplicación (por ejemplo, que el título no esté vacío ni repetido) y haz que el ViewModel muestre un mensaje si no se cumple.
