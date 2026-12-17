---
title: UD6. Almacenamiento local con Room
description: "<strong>Módulo:</strong> Programación Multimedia y Dispositivos Móviles <br> <strong>Profesor:</strong> Matías Montávez Sánchez"
---
[⌂ Volver al inicio](index.md)

## Índice

1. [Persistencia local](#1-persistencia-local)
2. [SharedPreferences](#2-sharedpreferences)
3. [Room](#3-room)
4. [Room dentro de Clean Architecture](#4-room-dentro-de-clean-architecture)
5. [Dos fuentes de datos](#5-dos-fuentes-de-datos)
6. [Listas que se actualizan solas: Room con Flow](#6-listas-que-se-actualizan-solas-room-con-flow)
7. [Cambios en la base de datos: versiones y migraciones](#7-cambios-en-la-base-de-datos-versiones-y-migraciones)
8. [Otras alternativas](#8-otras-alternativas)
9. [Actividades](#9-actividades)
    - [9.1 Mis libros con Room](#91-actividad-1-mis-libros-con-room)
    - [9.2 Recordar la sesión con SharedPreferences](#92-actividad-2-recordar-la-sesión-con-sharedpreferences)
    - [9.3 Películas con Room](#93-actividad-3-películas-con-room)

---

> **Antes de empezar.** Esta unidad usa las corrutinas y `suspend` (UD5, apartado 4), `StateFlow` (UD5, apartado 5), las capas y la interfaz del repositorio (UD5, apartado 6) y los módulos de Hilt con `@Binds` y `@Provides` (UD5, apartados 7.4 y 7.5).

> **Imports.** En los códigos de esta unidad no se muestran las líneas `import`. Cuando Android Studio marque un nombre en rojo, sitúa el cursor encima y pulsa **Alt + Intro** → **Import**. Las anotaciones de Room están en el paquete `androidx.room`.

---

## 1. Persistencia local

### 1.1 Qué se pierde al cerrar la aplicación

Todo lo que una aplicación guarda en variables (las listas de un repositorio, el estado de un ViewModel) vive en la memoria RAM, y Android reserva esa memoria solo mientras el proceso de la aplicación está en marcha. Un ViewModel sobrevive al giro del móvil y un repositorio con `@Singleton` vive mientras la aplicación esté abierta, pero cuando el usuario la cierra desde la lista de recientes, o cuando el sistema la termina porque necesita memoria, el proceso desaparece y con él todos los objetos. Al volver a abrirla, el repositorio se crea de nuevo con su lista inicial y lo que el usuario había añadido se ha perdido.

Para que los datos sobrevivan hay que escribirlos en el almacenamiento del dispositivo, que no se borra al cerrar la aplicación ni al apagar el móvil. Eso es la **persistencia**. Se llama persistencia **local** porque los datos se guardan en el propio dispositivo; en la UD7 se guardarán en un servidor.

### 1.2 Dónde se pueden guardar los datos

Android ofrece varias formas de guardar datos, y cada una encaja con un tipo de dato:

| Opción | Qué guarda | Ejemplo |
|---|---|---|
| SharedPreferences | Pocos valores sueltos, cada uno con un nombre (clave) | La sesión iniciada, un ajuste de la app |
| Preferences DataStore | Lo mismo, con corrutinas y `Flow` | El token de la sesión (UD7) |
| Archivos | Bytes: imágenes, audio, texto | Las fotos de la cámara (UD8) |
| SQLite con Room | Muchos datos con la misma estructura, en tablas | Los elementos de un CRUD |

Si el dato es uno solo, o unos pocos, y se lee por su nombre («¿hay sesión?», «¿modo oscuro?»), va a las preferencias. Si son muchos datos con la misma forma, que se listan, se filtran o se ordenan («todas mis tareas», «los libros de un autor»), van a una base de datos.

**SQLite** es la base de datos que viene dentro de Android. Es relacional, como las del módulo de Bases de Datos: tablas con columnas que se consultan con SQL. A diferencia de MariaDB o MySQL no es un servidor: cada base de datos es un único archivo en la carpeta privada de la aplicación (`/data/data/<paquete>/databases/`).

Todos estos datos son privados de la aplicación. Se borran al desinstalarla o al pulsar **Borrar almacenamiento** en los ajustes del móvil, pero no al cerrarla ni al actualizarla.

### 1.3 Actualizar la aplicación sin perder los datos

Si en una versión nueva de la aplicación una tabla tiene una columna más, la base de datos que el usuario tiene en su móvil sigue teniendo la estructura antigua. Al actualizar hay dos opciones:

- **Borrar los datos locales y empezar de nuevo** con la estructura nueva. Es lo más sencillo y sirve cuando los datos se pueden recuperar de otro sitio, como un servidor, pero el usuario pierde lo que solo estaba en su móvil.
- **Migrar los datos**: transformar la base de datos antigua en la nueva conservando su contenido.

Room permite las dos (apartado 7).

---

## 2. SharedPreferences

No todos los datos necesitan una base de datos. Si hay una sesión iniciada, el correo del usuario o si es la primera vez que se abre la aplicación son valores sueltos que se leen por su nombre, y crear una tabla para guardar una sola fila sería desproporcionado.

**SharedPreferences** guarda pares clave-valor: cada valor tiene un nombre, la clave, con el que se guarda y se recupera. Los pares se escriben en un archivo XML pequeño en la carpeta privada de la aplicación (`/data/data/<paquete>/shared_prefs/`), así que sobreviven al cierre y se borran al desinstalar. Solo admite tipos sencillos: `String`, `Int`, `Long`, `Float`, `Boolean` y `Set<String>`.

### 2.1 Trabajar con preferencias

Trabajar con SharedPreferences consiste en cuatro operaciones: obtener el objeto de preferencias, leer valores, escribirlos y borrarlos. Cada una se explica primero por sí misma y después dentro de un composable, que es donde se usan en las primeras pantallas. Los ejemplos usan un archivo `"ajustes"` con dos valores: si está activado el modo oscuro y el nombre del usuario.

#### Creación

Para leer o escribir preferencias hace falta un objeto `SharedPreferences`, y ese objeto no se crea con un constructor: se le pide a Android a través de un contexto.

`Context` es la clase de Android que da acceso a lo que pertenece a la aplicación: sus recursos (`strings.xml`, imágenes), sus carpetas privadas, sus bases de datos y sus preferencias. No hace falta crearlo, porque varias clases de Android ya son un contexto: `Activity` hereda de `Context`, y también `Application`. Con el contexto se llama a `getSharedPreferences`:

```kotlin
val prefs = context.getSharedPreferences("ajustes", Context.MODE_PRIVATE)
```

`"ajustes"` es el nombre del archivo, sin extensión; Android le añade `.xml`. Una aplicación puede tener varios archivos de preferencias, cada uno con su nombre, por ejemplo uno para los ajustes y otro para la sesión. `Context.MODE_PRIVATE` indica que solo esta aplicación puede leerlo; los demás modos están obsoletos y no se usan.

La primera vez que se llama a `getSharedPreferences` con un nombre, Android lee el archivo y carga todos sus valores en memoria. Las llamadas siguientes con el mismo nombre devuelven ese mismo objeto, sin volver a leer el archivo, así que las lecturas posteriores son inmediatas: se hacen sobre la copia en memoria. Si el archivo todavía no existe, devuelve unas preferencias vacías; el archivo no se crea hasta que se escribe algo en él.

Da igual qué contexto se use: el archivo de preferencias pertenece a la aplicación, no a la `Activity` ni a la pantalla, y todos los contextos de la misma aplicación abren el mismo archivo. Lo que cambia es cómo se consigue el contexto según dónde esté el código. Dentro de una `Activity`, la propia `Activity` es el contexto y la función se llama directamente. En una clase que no es de interfaz, como un repositorio, el contexto se recibe en el constructor; con Hilt se pide con la anotación `@ApplicationContext`, que se ve en el apartado 2.3.

En un composable no hay `this` que sea un contexto. Compose lo ofrece con `LocalContext.current`, que devuelve la `Activity` en la que se está dibujando la pantalla:

```kotlin
@Composable
fun PantallaAjustes() {
    val context = LocalContext.current
    val prefs = remember { context.getSharedPreferences("ajustes", Context.MODE_PRIVATE) }
    // ...
}
```

Un composable se ejecuta de nuevo cada vez que la pantalla se redibuja. `remember` guarda el resultado del bloque entre llaves la primera vez y lo devuelve en los redibujados siguientes, así que las preferencias se piden una sola vez.

#### Lectura

Para leer se usa la función `get` del tipo, con la clave y un valor por defecto:

```kotlin
val oscuro = prefs.getBoolean("modo_oscuro", false)
val tamano = prefs.getInt("tamano_texto", 16)
val nombre = prefs.getString("nombre", null)   // String?
```

El valor por defecto es lo que se devuelve si la clave no existe, por ejemplo la primera vez que se abre la aplicación. No hace falta comprobar antes si la clave existe. `getString` devuelve un `String?`, porque el valor por defecto puede ser `null`; así se distingue entre «no hay nombre guardado» y un nombre vacío.

En un composable, lo leído no se guarda en una variable normal, sino en un estado de Compose:

```kotlin
var oscuro by remember { mutableStateOf(prefs.getBoolean("modo_oscuro", false)) }
var nombre by remember { mutableStateOf(prefs.getString("nombre", null)) }
```

Cada línea se lee de dentro hacia fuera. En el centro está la lectura de las preferencias, y el valor leído se usa como valor inicial de un estado. `mutableStateOf` crea un estado que guarda un valor de cualquier tipo; aquí, un `Boolean` y un `String?`. Para los números existen versiones propias, `mutableIntStateOf`, `mutableLongStateOf` y `mutableFloatStateOf`, que guardan el número sin convertirlo en objeto cada vez que cambia:

```kotlin
var tamano by remember { mutableIntStateOf(prefs.getInt("tamano_texto", 16)) }
```

Hace falta el estado porque Compose solo vuelve a dibujar la pantalla cuando cambia un estado que ella usa. Las preferencias no avisan a nadie cuando se escribe en ellas: si un botón guarda un valor nuevo en las preferencias y la pantalla lo muestra leyendo directamente con `getBoolean`, la pantalla no se entera del cambio y sigue mostrando el valor antiguo.

`remember` hace que el bloque se ejecute una sola vez, al aparecer la pantalla. Sin él, cada redibujado volvería a leer las preferencias y crearía un estado nuevo, perdiendo el valor actual. `by` permite usar el estado como una variable normal, sin escribir `.value`: `oscuro` se lee y se asigna directamente. Por eso se declara con `var`, ya que al escribir habrá que asignarle el valor nuevo.

#### Escritura

Para escribir se abre un bloque `edit { }`, se ponen los valores con la función `put` de su tipo y, al cerrar el bloque, se guardan:

```kotlin
prefs.edit {
    putBoolean("modo_oscuro", true)
    putInt("tamano_texto", 18)
    putString("nombre", "Ana")
}
```

Si la clave ya existía, su valor se sustituye; si no, se añade. `edit { }` es una función de extensión de `core-ktx`, que ya está en los proyectos de Compose (`import androidx.core.content.edit`). Por dentro obtiene el editor, ejecuta el bloque y llama a `apply()`, que guarda los cambios en memoria al momento y los escribe en el archivo en segundo plano. Existe también `commit()`, que espera a que el archivo esté escrito y devuelve `true` o `false`; se pide con `edit(commit = true) { ... }`, pero bloquea el hilo y casi nunca hace falta.

En un composable, la escritura se hace en respuesta a una acción del usuario, dentro del `onClick` de un botón o del `onCheckedChange` de un interruptor:

```kotlin
Switch(
    checked = oscuro,
    onCheckedChange = { activado ->
        prefs.edit { putBoolean("modo_oscuro", activado) }
        oscuro = activado
    }
)
```

El valor está en dos sitios, las preferencias y el estado, así que la acción actualiza los dos. Escribir en las preferencias hace que el dato sobreviva al cierre de la aplicación; asignar el estado hace que la pantalla se redibuje y lo muestre al momento. Si solo se escribiera en las preferencias, el interruptor no cambiaría hasta volver a abrir la pantalla; si solo se asignara el estado, el cambio se perdería al cerrar la aplicación.

#### Borrado

Borrar también se hace dentro de `edit { }`, con `remove` para una clave o `clear` para todas las del archivo:

```kotlin
prefs.edit { remove("nombre") }
prefs.edit { clear() }
```

Después de borrar una clave, leerla devuelve otra vez el valor por defecto, como si nunca se hubiera escrito. `clear` vacía el archivo, pero no lo elimina.

En un composable, igual que al escribir, se borra en las preferencias y se devuelve el estado a su valor por defecto:

```kotlin
Button(onClick = {
    prefs.edit { clear() }
    oscuro = false
    nombre = null
}) { Text("Restablecer") }
```

El valor que se asigna al estado es el mismo valor por defecto que se usa al leer. Así la pantalla muestra justo lo que se leería al volver a abrirla.

> **Las claves, en constantes.** Una errata en una clave (`"modo_oscuro"` en un sitio y `"modoOscuro"` en otro) no da ningún error: simplemente se lee una clave que nunca se ha escrito y se obtiene el valor por defecto. Por eso las claves se guardan en constantes, en un único sitio.

#### Dónde está el archivo

El archivo se crea la primera vez que se escribe algo con `edit { }`, en la carpeta privada de la aplicación, dentro de `shared_prefs`:

```
/data/data/com.ejemplo.ajustes/shared_prefs/ajustes.xml
```

`com.ejemplo.ajustes` es el paquete de la aplicación (el `applicationId` de `build.gradle.kts`) y `ajustes.xml` es el nombre indicado en `getSharedPreferences`. Después de la escritura del apartado anterior, el archivo contiene esto:

```xml
<?xml version='1.0' encoding='utf-8' standalone='yes' ?>
<map>
    <boolean name="modo_oscuro" value="true" />
    <int name="tamano_texto" value="18" />
    <string name="nombre">Ana</string>
</map>
```

Cada valor es una etiqueta con su tipo, su clave en `name` y su valor. Es texto sin cifrar.

El archivo dura lo mismo que los datos de la aplicación: sobrevive al cierre, al reinicio del móvil y a las actualizaciones, y se borra al desinstalar la aplicación o al pulsar **Borrar datos** en sus ajustes del sistema.

#### Ver el archivo en Android Studio

El archivo se puede abrir desde Android Studio en **View → Tool Windows → Device Explorer**. Con el dispositivo elegido en el desplegable de arriba, se navega hasta `data/data/<paquete>/shared_prefs` y se hace doble clic en el archivo, que se abre en el editor como un XML de solo lectura.

<img class="diagrama" src="./assets/img/ud6_device_explorer.svg" alt="Android Studio con el panel Device Explorer: el árbol de carpetas está desplegado hasta data/data/com.ejemplo.saludo/shared_prefs y el archivo saludo.xml está seleccionado; a la derecha, el archivo abierto en el editor, de solo lectura, con un map que contiene la cadena nombre con valor Ana y el entero aperturas con valor 3" style="width: 100%; height: auto;">

La carpeta `shared_prefs` solo aparece cuando la aplicación ya ha escrito algo con `edit { }`; si nunca ha escrito, no existe o está vacía. Además, la aplicación tiene que ser una compilación de depuración, que es lo que se instala al ejecutarla desde Android Studio. Así se puede ver tanto en el emulador como en un móvil físico, pero no la carpeta de una aplicación instalada desde Play Store.

El Device Explorer no se actualiza solo. Para ver los cambios después de una escritura, se pulsa **Synchronize** en el menú contextual de la carpeta. El App Inspection, donde está el Database Inspector de Room (apartado 4.4), no muestra las preferencias; para verlas solo sirve el Device Explorer.

Tampoco sirve para cambiar valores a mano mientras la aplicación está abierta. La aplicación trabaja con la copia en memoria y, en la siguiente escritura, vuelve a escribir el archivo entero, así que lo que se haya cambiado a mano se pierde.

### 2.2 Práctica: un saludo que se recuerda

Antes de usar las preferencias dentro de las capas de un proyecto, conviene probarlas solas en una pantalla muy sencilla. Esta práctica guarda el nombre del usuario y cuenta cuántas veces se ha abierto la aplicación. Al cerrarla y volver a abrirla, la aplicación saluda por el nombre y el contador ha subido uno.

Crea un proyecto nuevo con la plantilla **Empty Activity** llamado `Saludo`. No hace falta añadir ninguna dependencia: `getSharedPreferences` es de Android y `edit { }` viene en `core-ktx`, que ya está en el proyecto.

Toda la práctica cabe en un composable. Crea el archivo **`PantallaSaludo.kt`**:

```kotlin
package com.ejemplo.saludo

private const val CLAVE_NOMBRE = "nombre"
private const val CLAVE_APERTURAS = "aperturas"

@Composable
fun PantallaSaludo(modifier: Modifier = Modifier) {
    val context = LocalContext.current
    val prefs = remember { context.getSharedPreferences("saludo", Context.MODE_PRIVATE) }

    // Se lee lo guardado una sola vez, al aparecer la pantalla
    var nombreGuardado by remember { mutableStateOf(prefs.getString(CLAVE_NOMBRE, null)) }
    var aperturas by remember { mutableIntStateOf(prefs.getInt(CLAVE_APERTURAS, 0)) }
    var texto by rememberSaveable { mutableStateOf("") }

    // Cada vez que se abre la aplicación, el contador sube uno y se guarda
    LaunchedEffect(Unit) {
        aperturas++
        prefs.edit { putInt(CLAVE_APERTURAS, aperturas) }
    }

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text(
            text = if (nombreGuardado != null) "Hola, $nombreGuardado" else "Hola, ¿cómo te llamas?",
            style = MaterialTheme.typography.headlineMedium
        )
        Text("Has abierto la aplicación $aperturas veces")

        OutlinedTextField(
            value = texto,
            onValueChange = { texto = it },
            label = { Text("Tu nombre") },
            singleLine = true,
            modifier = Modifier.fillMaxWidth()
        )
        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Button(onClick = {
                val nombre = texto.trim()
                if (nombre.isNotEmpty()) {
                    prefs.edit { putString(CLAVE_NOMBRE, nombre) }
                    nombreGuardado = nombre
                    texto = ""
                }
            }) { Text("Guardar") }

            OutlinedButton(onClick = {
                prefs.edit { clear() }
                nombreGuardado = null
                aperturas = 0
            }) { Text("Borrar todo") }
        }
    }
}
```

Y en **`MainActivity.kt`**, dentro del `Scaffold` que crea la plantilla, se cambia el `Greeting` por la pantalla:

```kotlin
Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
    PantallaSaludo(modifier = Modifier.padding(innerPadding))
}
```

El código usa las cuatro operaciones del apartado 2.1 dentro de un composable. Las preferencias del archivo `"saludo"` se obtienen con `LocalContext.current` y `remember`. El nombre y el contador se leen al aparecer la pantalla y se copian en dos estados, con `mutableStateOf` para el `String?` y `mutableIntStateOf` para el `Int`. El botón «Guardar» escribe el nombre en las preferencias y en el estado, y «Borrar todo» vacía el archivo y devuelve los estados a sus valores por defecto. Las claves están en constantes al principio del archivo.

El campo de texto usa `rememberSaveable` en lugar de `remember`, porque lo que el usuario está escribiendo debe conservarse si se gira el móvil. No viene de las preferencias: solo se guarda en ellas al pulsar «Guardar».

`LaunchedEffect(Unit)` ejecuta su bloque una vez, al aparecer la pantalla. Ahí el contador sube uno y se guarda, de modo que cada vez que se abre la aplicación queda contada.

**Pruébalo.** Ejecuta la aplicación: saluda sin nombre y dice que la has abierto 1 vez. Escribe tu nombre y pulsa «Guardar». Cierra la aplicación desde la lista de recientes y vuelve a abrirla: te saluda por tu nombre y el contador marca 2. Pulsa «Borrar todo», cierra y vuelve a abrir: has vuelto al principio.

> **Girar el móvil.** Si giras el móvil, la `Activity` se crea de nuevo, `LaunchedEffect` vuelve a ejecutarse y el contador sube aunque no hayas cerrado la aplicación. Para esta práctica no importa; en un proyecto real, este tipo de lógica va en un ViewModel, que sobrevive al giro.

#### Ejercicios

Cada ejercicio consiste en hacer un cambio en la práctica para que guarde algo más en las preferencias. Después de cada uno, cierra la aplicación desde la lista de recientes y vuelve a abrirla para comprobar que el dato se ha conservado.

1. Pide también la edad del usuario, guárdala y muéstrala en el saludo.
2. Añade un botón para olvidar el nombre sin perder el contador.
3. Guarda cuándo fue la última vez que se abrió la aplicación y muestra cuánto tiempo ha pasado desde entonces.
4. Deja que el usuario elija un color favorito y muestra el saludo con ese color.
5. Añade una opción de modo oscuro que se recuerde.

### 2.3 Recordar la sesión

Un uso habitual es recordar la sesión: tras iniciar sesión, la aplicación no vuelve a pedir el login al abrirla, y al cerrar sesión lo olvida. Siguiendo las capas de la UD5, el contrato va en el dominio:

```kotlin
interface SesionRepository {
    fun usuarioGuardado(): Usuario?
    fun guardarSesion(usuario: Usuario)
    fun cerrarSesion()
}
```

Y la implementación, la única que sabe que la sesión está en SharedPreferences, en la capa de datos:

```kotlin
@Singleton
class SesionRepositoryImpl @Inject constructor(
    @ApplicationContext context: Context
) : SesionRepository {

    private val prefs = context.getSharedPreferences("sesion", Context.MODE_PRIVATE)

    override fun usuarioGuardado(): Usuario? {
        val email = prefs.getString(CLAVE_EMAIL, null) ?: return null
        val nombre = prefs.getString(CLAVE_NOMBRE, "") ?: ""
        return Usuario(nombre = nombre, email = email)
    }

    override fun guardarSesion(usuario: Usuario) {
        prefs.edit {
            putString(CLAVE_NOMBRE, usuario.nombre)
            putString(CLAVE_EMAIL, usuario.email)
        }
    }

    override fun cerrarSesion() {
        prefs.edit { clear() }
    }

    companion object {
        private const val CLAVE_NOMBRE = "nombre"
        private const val CLAVE_EMAIL = "email"
    }
}
```

- `getSharedPreferences` necesita un contexto, y el repositorio, que está en la capa de datos, no tiene ninguno. `@ApplicationContext` es una anotación de Hilt que entrega el contexto de la aplicación, que existe mientras la aplicación esté abierta; se usa ese y no el de una `Activity`, que se destruye al girar el móvil. Con Room se hará lo mismo para crear la base de datos (apartado 3.7). Con su `@Binds` en el módulo de repositorios, Hilt la entrega cuando se pide un `SesionRepository`.
- `usuarioGuardado` decide si hay sesión mirando si hay un correo guardado: si no lo hay, `?: return null` devuelve `null`. No hace falta una clave aparte del tipo `isLogin`.
- **La contraseña nunca se guarda**: el archivo es texto sin cifrar.

Un ViewModel lee el usuario guardado al crearse y guarda o borra la sesión:

```kotlin
@HiltViewModel
class SesionViewModel @Inject constructor(
    private val sesion: SesionRepository
) : ViewModel() {

    private val _usuario = MutableStateFlow(sesion.usuarioGuardado())
    val usuario: StateFlow<Usuario?> = _usuario.asStateFlow()

    fun iniciarSesion(usuario: Usuario) {
        sesion.guardarSesion(usuario)
        _usuario.value = usuario
    }

    fun cerrarSesion() {
        sesion.cerrarSesion()
        _usuario.value = null
    }
}
```

Al arrancar, el destino inicial del `NavHost` se elige con el usuario guardado, como en el apartado 9.6 de la UD4:

```kotlin
val sesionViewModel: SesionViewModel = hiltViewModel()
val usuario by sesionViewModel.usuario.collectAsStateWithLifecycle()

val destinoInicial = remember {
    if (usuario != null) Rutas.PRINCIPAL else Rutas.AUTH
}
```

El login llama a `iniciarSesion` antes de navegar al área principal, y la opción «Cerrar sesión» llama a `cerrarSesion` antes de volver al acceso (UD4, apartados 9.4 y 9.5).

> **Con Firebase.** Firebase Authentication ya recuerda la sesión por su cuenta (`FirebaseAuth.getInstance().currentUser`). SharedPreferences sigue siendo útil para lo que Firebase no guarda: ajustes de la aplicación, datos del perfil para usarlos sin conexión o si ya se ha visto la pantalla de bienvenida.

### 2.4 Ampliación: Preferences DataStore

> Este subapartado es una ampliación.

Google recomienda hoy **Preferences DataStore** en lugar de SharedPreferences. Guarda lo mismo, pero lee con un `Flow` (un flujo de valores que avisa de los cambios, apartado 6.1) y escribe con una función `suspend`, así que nunca bloquea el hilo principal y avisa de los cambios. Se añade la dependencia `implementation("androidx.datastore:datastore-preferences:1.2.0")` y se declara el archivo una sola vez, fuera de cualquier clase:

```kotlin
private val Context.dataStore by preferencesDataStore(name = "sesion")

@Singleton
class SesionDataStore @Inject constructor(
    @ApplicationContext private val context: Context
) {
    private val claveEmail = stringPreferencesKey("email")

    val email: Flow<String?> = context.dataStore.data.map { prefs -> prefs[claveEmail] }

    suspend fun guardarEmail(email: String) {
        context.dataStore.edit { prefs -> prefs[claveEmail] = email }
    }

    suspend fun borrar() {
        context.dataStore.edit { prefs -> prefs.clear() }
    }
}
```

- Cada clave se crea con la función de su tipo (`stringPreferencesKey`, `booleanPreferencesKey`, `intPreferencesKey`...).
- `data` es un `Flow` que entrega las preferencias al empezar a recogerlo y cada vez que cambian. Se recoge con `collect`, como los flujos de Room del apartado 6.
- `edit` es `suspend`: termina cuando el cambio está guardado.

| | SharedPreferences | Preferences DataStore |
|---|---|---|
| Leer | Función normal, en el hilo que la llama | `Flow`, en segundo plano |
| Escribir | `apply()` sin aviso de error, o `commit()` bloqueante | Función `suspend` |
| Avisa de los cambios | No | Sí, por el `Flow` |

---

## 3. Room

Trabajar directamente con SQLite obliga a escribir mucho código repetitivo: crear las tablas con `CREATE TABLE`, montar cada `INSERT` con los valores de un objeto y recorrer fila a fila el resultado de un `SELECT` para convertir cada fila en un objeto. Además, un error en el SQL, como una columna mal escrita, no se descubre hasta que la aplicación se cierra al ejecutar esa consulta.

**Room** es una librería de Android Jetpack (la familia de Compose, Navigation y ViewModel) que hace ese trabajo. Funciona como un **ORM** (*Object-Relational Mapping*): una capa entre el programa y la base de datos que traduce entre tablas y objetos. Las tablas se describen con clases de Kotlin y las operaciones con funciones, y Room genera al compilar el código que habla con SQLite. Como lo genera al compilar, también comprueba las consultas: si una consulta nombra una tabla o una columna que no existe, el proyecto no compila.

### 3.1 Las tres piezas de Room

Room se organiza en tres piezas, cada una marcada con una anotación:

<img class="diagrama" src="./assets/img/ud6_room.svg" alt="Piezas de Room: la clase ElementosDatabase con @Database crea el DAO; el resto de la aplicación, ElementoRepositoryImpl, llama a las funciones del DAO ElementoDao, que es una interfaz con @Query, @Insert, @Update y @Delete; el DAO habla en SQL con el archivo elementos.db de SQLite, donde está la tabla elementos, y devuelve y recibe objetos ElementoEntity, cada uno una fila" style="width: 100%; height: auto;">

| Pieza | Anotación | Qué es | Qué representa |
|---|---|---|---|
| Entidad | `@Entity` | Una `data class` | Una tabla; cada objeto es una fila |
| DAO | `@Dao` | Una interfaz | Las operaciones que se pueden hacer con la tabla |
| Base de datos | `@Database` | Una clase abstracta que hereda de `RoomDatabase` | El archivo de la base de datos, con sus tablas y sus DAO |

El resto de la aplicación solo usa el DAO: no escribe SQL ni recorre filas, sino que llama a funciones como `dao.insert(elemento)` y recibe objetos. Y el DAO es una interfaz: solo se declaran las funciones, y Room crea al compilar la clase que las implementa.

### 3.2 Añadir Room al proyecto

Room, como Hilt, genera código al compilar a partir de las anotaciones, y ese trabajo lo hace KSP. Con el *plugin* de KSP ya en el proyecto (UD5, apartado 7.1), solo hay que añadir las librerías en `build.gradle.kts (Module :app)`:

```kotlin
dependencies {
    // ... las dependencias que ya había
    implementation("androidx.room:room-runtime:2.8.4")
    implementation("androidx.room:room-ktx:2.8.4")
    ksp("androidx.room:room-compiler:2.8.4")
}
```

- **`room-runtime`** es la librería de Room: las anotaciones, `RoomDatabase` y `Room.databaseBuilder`.
- **`room-ktx`** permite usar Room con corrutinas: funciones `suspend` y `Flow` en los DAO.
- **`ksp("...room-compiler...")`** es el generador de código. Va con `ksp` porque solo se usa al compilar.

Pulsa **Sync Now**. Las tres librerías deben tener la misma versión.

> **kapt y annotationProcessor.** En documentación antigua aparece `kapt(...)` o `annotationProcessor(...)` en lugar de `ksp(...)`. `kapt` es la herramienta anterior a KSP, más lenta y en desuso, y `annotationProcessor` es la de los proyectos en Java. Se usa solo una de las tres; en este módulo, `ksp`.

> **Versiones.** Si tu proyecto usa otras versiones de Kotlin o de KSP, busca la versión de Room más reciente en su [página de versiones](https://developer.android.com/jetpack/androidx/releases/room).

### 3.3 La entidad: una tabla

Una entidad es una `data class` marcada con `@Entity`. Room crea a partir de ella una tabla con una columna por cada propiedad:

```kotlin
@Entity(tableName = "elementos")
data class ElementoEntity(
    @PrimaryKey(autoGenerate = true)
    @ColumnInfo(name = "id") val id: Int = 0,
    @ColumnInfo(name = "nombre") val nombre: String,
    @ColumnInfo(name = "descripcion") val descripcion: String?,
    @ColumnInfo(name = "comun") val comun: Boolean = false
)
```

- **`@Entity(tableName = "elementos")`** convierte la clase en una tabla. El nombre es opcional (sin él, la tabla se llama como la clase), pero conviene ponerlo, porque es el que se escribe en las consultas.
- **`@PrimaryKey`** marca la clave primaria, la columna que identifica cada fila. Toda entidad necesita una. Con `autoGenerate = true`, Room asigna un número al insertar, como el `AUTO_INCREMENT` de MySQL. Por eso `id` vale `0` por defecto: un `0` al insertar significa «asígname uno».
- **`@ColumnInfo(name = "...")`** da nombre a la columna. También es opcional (sin ella, la columna se llama como la propiedad); sirve para seguir el convenio de SQL de minúsculas con guiones bajos (`fecha_alta` para `fechaAlta`).
- **`String?`** permite que la columna quede vacía (`NULL`). Las propiedades que no admiten `null` se crean con `NOT NULL`.

Room guarda directamente los tipos básicos de Kotlin:

| Tipo de Kotlin | Tipo de la columna en SQLite |
|---|---|
| `Int`, `Long` | `INTEGER` |
| `Boolean` | `INTEGER` (`0` es `false` y `1` es `true`) |
| `Double`, `Float` | `REAL` |
| `String` | `TEXT` |
| `ByteArray` | `BLOB` |

Cualquier otro tipo, como una fecha (`LocalDate`) o una lista, necesita un `TypeConverter` (apartado 7.4).

La clave primaria no tiene por qué ser un número. Si los objetos ya traen un identificador propio, como un `UUID`, se usa ese, sin `autoGenerate`:

```kotlin
@PrimaryKey val id: String
```

### 3.4 El DAO: las operaciones

El DAO (*Data Access Object*, objeto de acceso a datos) es una interfaz marcada con `@Dao`. Cada función lleva una anotación que dice a Room qué hacer:

```kotlin
@Dao
interface ElementoDao {

    @Query("SELECT * FROM elementos")
    suspend fun getAll(): List<ElementoEntity>

    @Query("SELECT * FROM elementos WHERE id = :id")
    suspend fun getById(id: Int): ElementoEntity?

    @Query("SELECT * FROM elementos WHERE comun = 0 ORDER BY nombre")
    suspend fun getPropios(): List<ElementoEntity>

    @Query("SELECT * FROM elementos WHERE nombre LIKE '%' || :texto || '%'")
    suspend fun buscar(texto: String): List<ElementoEntity>

    @Query("SELECT COUNT(*) FROM elementos")
    suspend fun contar(): Int

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(elemento: ElementoEntity): Long

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertAll(elementos: List<ElementoEntity>)

    @Update
    suspend fun update(elemento: ElementoEntity)

    @Delete
    suspend fun delete(elemento: ElementoEntity)

    @Query("DELETE FROM elementos WHERE id = :id")
    suspend fun deleteById(id: Int)

    @Query("DELETE FROM elementos")
    suspend fun deleteAll()
}
```

#### @Query

`@Query("...")` ejecuta la sentencia SQL que se le escribe. Sirve para cualquier `SELECT` y también para `DELETE` o `UPDATE` con condiciones. El tipo que devuelve la función indica cómo entregar el resultado:

| La función devuelve | Room entrega |
|---|---|
| `List<ElementoEntity>` | Todas las filas del resultado (una lista vacía si no hay ninguna) |
| `ElementoEntity?` | La primera fila, o `null` si no hay ninguna |
| `Int` | El número de un `COUNT(*)` |
| Nada | Nada; se usa con `DELETE` o `UPDATE` |

Los parámetros de la función se usan en la consulta con dos puntos delante de su nombre: en `getById`, `:id` se sustituye por el valor del parámetro `id`. En `buscar`, `||` es el operador de SQLite que une textos, así que la condición queda `LIKE '%texto%'`: los elementos cuyo nombre contiene el texto.

#### @Insert, @Update y @Delete

`@Insert` inserta la entidad o la lista de entidades que recibe, sin escribir SQL. Si devuelve `Long`, Room entrega el `id` de la fila insertada, útil con `autoGenerate`. El parámetro `onConflict` decide qué hacer si ya existe una fila con la misma clave primaria:

| `OnConflictStrategy` | Qué hace si la clave ya existe |
|---|---|
| `ABORT` (por defecto) | Lanza un error y no inserta nada |
| `REPLACE` | Borra la fila antigua y guarda la nueva |
| `IGNORE` | Deja la fila antigua y descarta la nueva |

`@Update` y `@Delete` reciben una entidad, buscan la fila con la misma clave primaria y la actualizan o la borran. En `@Update`, el resto de propiedades del objeto son los valores nuevos. Cuando solo se tiene el identificador, y no la entidad completa, se borra con una `@Query` como `deleteById`.

Para insertar uno o varios elementos con la misma función también se puede usar `vararg`:

```kotlin
@Insert
suspend fun insertVarios(vararg elementos: ElementoEntity)

// dao.insertVarios(e1)            uno
// dao.insertVarios(e1, e2, e3)    varios
// dao.insertVarios(*array)        un array, con * delante
```

#### Funciones suspend

Leer o escribir en la base de datos es lento comparado con la memoria, y Room no permite hacerlo desde el hilo principal. Si una función del DAO sin `suspend` se llama desde el hilo principal, la aplicación se cierra con el error *Cannot access database on the main thread since it may potentially lock the UI for a long period of time*. Con `suspend`, Room ejecuta la operación en un hilo propio y la corrutina que la llama espera sin bloquear la pantalla. Por eso, al usar Room, no hace falta `withContext(Dispatchers.IO)`.

#### Comprobación al compilar

Al compilar, Room comprueba cada `@Query`. Si se escribe `SELECT * FROM elemento`, sin la `s`, el proyecto no compila y el error lo explica: *There is a problem with the query: [SQLITE_ERROR] SQL error or missing database (no such table: elemento)*.

### 3.5 La base de datos

La tercera pieza une las otras dos. Es una clase abstracta que hereda de `RoomDatabase`, marcada con `@Database`:

```kotlin
@Database(entities = [ElementoEntity::class], version = 1, exportSchema = false)
abstract class ElementosDatabase : RoomDatabase() {
    abstract fun elementoDao(): ElementoDao
}
```

- **`entities = [...]`** enumera las entidades: Room crea una tabla por cada una. Si hay más, se separan por comas: `[ElementoEntity::class, CategoriaEntity::class]`.
- **`version = 1`** es la versión de la estructura. Hay que subirla cada vez que cambie una entidad (apartado 7).
- **`exportSchema = false`** indica que no se guarde en el proyecto un archivo JSON con la estructura de cada versión. Solo hace falta para las migraciones automáticas; sin esta línea, Room avisa al compilar de que no sabe dónde guardarlo.
- **`abstract fun elementoDao(): ElementoDao`** entrega el DAO. Es abstracta, y la clase también, porque el código lo escribe Room: al compilar genera `ElementosDatabase_Impl`, que hereda de esta clase, y `ElementoDao_Impl`, que implementa la interfaz. Hay una función por cada DAO.

La clase describe la base de datos, pero no la crea. Se crea con `Room.databaseBuilder`:

```kotlin
val db = Room.databaseBuilder(
    context,
    ElementosDatabase::class.java,
    "elementos.db"
).build()

val dao = db.elementoDao()
val elementos = dao.getAll()   // desde una corrutina
```

- **`context`** es el contexto de Android. Room lo necesita para saber en qué carpeta crear el archivo.
- **`ElementosDatabase::class.java`** es la clase de la base de datos. Room busca a partir de ella la clase `_Impl` que generó al compilar.
- **`"elementos.db"`** es el nombre del archivo.

La primera vez, Room crea el archivo y sus tablas; las siguientes, abre el que ya existe con sus datos.

### 3.6 Práctica guiada: una lista de tareas con Room

Esta práctica junta en un proyecto pequeño todo lo visto hasta aquí: las dependencias, una entidad, un DAO con las cuatro operaciones y la base de datos. El resultado es una lista de tareas en la que se pueden añadir tareas, marcarlas como hechas y borrarlas, y que conserva todo al cerrar la aplicación.

<img src="./assets/img/ud6_tareas.svg" alt="Pantalla de la práctica: barra superior «Mis tareas», un campo de texto «Nueva tarea» con el botón «Añadir» y debajo tres tarjetas, cada una con una casilla, el título de la tarea y una papelera; la última, ya hecha, tiene la casilla marcada y el título tachado" style="width: 220px; max-width: 60%; height: auto; border: 1px solid #CFD8DC;">

Para que la práctica se centre en Room, todo va en el paquete principal, sin capas ni Hilt, y la base de datos se crea directamente en la `Activity`. En el apartado 3.7 se verá cómo se hace bien en un proyecto con Hilt, y en el apartado 4 cómo encaja en las capas.

| Archivo | Qué contiene |
|---|---|
| `build.gradle.kts` (los dos) | El *plugin* de KSP y las librerías de Room |
| `TareaEntity.kt` | La tabla `tareas` |
| `TareaDao.kt` | Las operaciones con la tabla |
| `TareasDatabase.kt` | La base de datos |
| `MainActivity.kt` | La creación de la base de datos |
| `PantallaTareas.kt` | La pantalla, que usa el DAO |

#### El proyecto y las dependencias

Crea un proyecto nuevo con la plantilla **Empty Activity** y llámalo `Tareas`; el paquete será `com.ejemplo.tareas`. Un proyecto nuevo todavía no tiene KSP, así que hay que añadir el *plugin*, como se hizo con Hilt en la UD5 (apartado 7.1).

En **`build.gradle.kts (Project: Tareas)`** se declara el *plugin* con su versión:

```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.compose) apply false
    id("com.google.devtools.ksp") version "2.3.13" apply false            // nuevo
}
```

En **`build.gradle.kts (Module :app)`** se aplica y se añaden las tres librerías de Room del apartado 3.2:

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.compose)
    id("com.google.devtools.ksp")                                         // nuevo
}

// ...

dependencies {
    // ... las dependencias que ya había
    implementation("androidx.room:room-runtime:2.8.4")                    // nuevo
    implementation("androidx.room:room-ktx:2.8.4")                        // nuevo
    ksp("androidx.room:room-compiler:2.8.4")                              // nuevo
}
```

Pulsa **Sync Now** y espera a que termine sin errores antes de seguir.

#### La entidad

Cada tarea tiene un identificador que pone Room, un título y si está hecha o no. Crea el archivo **`TareaEntity.kt`** (**New → Kotlin Class/File → File**):

```kotlin
package com.ejemplo.tareas

@Entity(tableName = "tareas")
data class TareaEntity(
    @PrimaryKey(autoGenerate = true)
    @ColumnInfo(name = "id") val id: Int = 0,
    @ColumnInfo(name = "titulo") val titulo: String,
    @ColumnInfo(name = "hecha") val hecha: Boolean = false
)
```

Al crear una tarea nueva solo hará falta el título: `TareaEntity(titulo = "Comprar pan")`. El `id` vale `0`, y Room le asignará uno al insertarla; `hecha` empieza en `false`.

#### El DAO

La pantalla necesita leer todas las tareas, añadir una, cambiar si está hecha y borrar una. Crea **`TareaDao.kt`** con una función para cada cosa:

```kotlin
package com.ejemplo.tareas

@Dao
interface TareaDao {

    @Query("SELECT * FROM tareas ORDER BY hecha, id DESC")
    suspend fun getAll(): List<TareaEntity>

    @Insert
    suspend fun insert(tarea: TareaEntity)

    @Update
    suspend fun update(tarea: TareaEntity)

    @Delete
    suspend fun delete(tarea: TareaEntity)
}
```

`ORDER BY hecha, id DESC` ordena primero por `hecha`, así que las pendientes (`0`) salen antes que las hechas (`1`), y dentro de cada grupo pone las más nuevas arriba, porque tienen el `id` más alto. `@Insert` no necesita `onConflict`: el `id` lo genera Room y nunca se repetirá. `@Update` y `@Delete` reciben la tarea completa y buscan la fila por su `id`.

#### La base de datos

Con la entidad y el DAO ya se puede escribir la base de datos. Crea **`TareasDatabase.kt`**:

```kotlin
package com.ejemplo.tareas

@Database(entities = [TareaEntity::class], version = 1, exportSchema = false)
abstract class TareasDatabase : RoomDatabase() {
    abstract fun tareaDao(): TareaDao
}
```

Antes de seguir, compila con **Build → Make Project**. En este momento Room revisa la consulta del DAO y genera `TareasDatabase_Impl` y `TareaDao_Impl`. Si hay una errata en el SQL o falta una anotación, el error aparece ahora y no al ejecutar.

#### Crear la base de datos en la Activity

La base de datos se crea con `Room.databaseBuilder`, que necesita un contexto. La `Activity` es un contexto, así que en **`MainActivity.kt`** se crea allí y se pasa el DAO a la pantalla:

```kotlin
package com.ejemplo.tareas

class MainActivity : ComponentActivity() {

    private val db by lazy {
        Room.databaseBuilder(applicationContext, TareasDatabase::class.java, "tareas.db")
            .build()
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            TareasTheme {
                PantallaTareas(dao = db.tareaDao())
            }
        }
    }
}
```

`by lazy` hace que la base de datos se cree la primera vez que se usa `db`, y no antes. Se pasa `applicationContext` y no la propia `Activity` porque, como se explica en el apartado 3.7, la base de datos no debe quedarse con un contexto que se destruye al girar el móvil.

> **Solo para practicar.** Con este código, al girar el móvil la `Activity` se crea de nuevo y abre otra conexión con la base de datos. En una práctica tan pequeña no se nota, pero en un proyecto real la base de datos se crea una sola vez para toda la aplicación, con Hilt (apartado 3.7).

#### La pantalla

La pantalla guarda la lista de tareas en un estado y la rellena con lo que devuelve el DAO. Como las funciones del DAO son `suspend`, se llaman desde corrutinas: al aparecer la pantalla, desde `LaunchedEffect`, y al pulsar un botón, con un `scope` de `rememberCoroutineScope()`. Crea **`PantallaTareas.kt`**:

```kotlin
package com.ejemplo.tareas

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun PantallaTareas(dao: TareaDao) {
    var tareas by remember { mutableStateOf(emptyList<TareaEntity>()) }
    var nuevoTitulo by rememberSaveable { mutableStateOf("") }
    val scope = rememberCoroutineScope()

    // Al aparecer la pantalla, se leen las tareas guardadas
    LaunchedEffect(Unit) {
        tareas = dao.getAll()
    }

    Scaffold(
        topBar = { TopAppBar(title = { Text("Mis tareas") }) }
    ) { innerPadding ->
        Column(
            modifier = Modifier
                .padding(innerPadding)
                .padding(16.dp)
        ) {
            Row(verticalAlignment = Alignment.CenterVertically) {
                OutlinedTextField(
                    value = nuevoTitulo,
                    onValueChange = { nuevoTitulo = it },
                    label = { Text("Nueva tarea") },
                    singleLine = true,
                    modifier = Modifier.weight(1f)
                )
                Spacer(Modifier.width(8.dp))
                Button(
                    onClick = {
                        val titulo = nuevoTitulo.trim()
                        if (titulo.isNotEmpty()) {
                            scope.launch {
                                dao.insert(TareaEntity(titulo = titulo))
                                tareas = dao.getAll()
                            }
                            nuevoTitulo = ""
                        }
                    }
                ) { Text("Añadir") }
            }

            Spacer(Modifier.height(16.dp))

            LazyColumn(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                items(tareas, key = { it.id }) { tarea ->
                    FilaTarea(
                        tarea = tarea,
                        onCambiarHecha = { hecha ->
                            scope.launch {
                                dao.update(tarea.copy(hecha = hecha))
                                tareas = dao.getAll()
                            }
                        },
                        onBorrar = {
                            scope.launch {
                                dao.delete(tarea)
                                tareas = dao.getAll()
                            }
                        }
                    )
                }
            }
        }
    }
}

@Composable
fun FilaTarea(
    tarea: TareaEntity,
    onCambiarHecha: (Boolean) -> Unit,
    onBorrar: () -> Unit
) {
    Card(modifier = Modifier.fillMaxWidth()) {
        Row(
            modifier = Modifier.padding(horizontal = 8.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Checkbox(checked = tarea.hecha, onCheckedChange = onCambiarHecha)
            Text(
                text = tarea.titulo,
                modifier = Modifier.weight(1f),
                textDecoration = if (tarea.hecha) TextDecoration.LineThrough else null
            )
            IconButton(onClick = onBorrar) {
                Icon(Icons.Default.Delete, contentDescription = "Borrar tarea")
            }
        }
    }
}
```

Las tres acciones siguen el mismo esquema: lanzan una corrutina, llaman a la función del DAO que cambia la tabla y vuelven a leer la lista con `getAll()` para que la pantalla muestre el resultado. Hay que volver a leerla porque `getAll()` devuelve la tabla tal como está en ese momento, y Room no avisa de los cambios posteriores; en el apartado 6 se verá cómo hacer que la lista se actualice sola.

- **Añadir** crea una `TareaEntity` solo con el título y la inserta. El campo de texto se vacía enseguida, sin esperar a la corrutina.
- **Marcar como hecha** usa `copy` (UD1) para crear una copia de la tarea con `hecha` cambiado. La copia conserva el `id`, y por eso `@Update` sabe qué fila modificar.
- **Borrar** pasa la tarea completa a `@Delete`, que busca la fila por su `id`.
- `key = { it.id }` identifica cada fila de la `LazyColumn` por su `id`, para que Compose no confunda unas tareas con otras al reordenarse la lista.

#### Probar la práctica

Ejecuta la aplicación y añade tres o cuatro tareas. Marca una como hecha: pasa al final de la lista y su título aparece tachado. Borra otra.

Después comprueba que los datos persisten. Cierra la aplicación desde la lista de recientes, o con el botón **Stop** de Android Studio, y vuelve a abrirla: las tareas siguen ahí, en el mismo estado.

Por último, mira la tabla por dentro. Con la aplicación abierta, ve a **View → Tool Windows → App Inspection → Database Inspector**, abre `tareas.db` y haz doble clic en la tabla `tareas`. Verás una fila por tarea, con la columna `hecha` a `0` o `1`. Abre una pestaña de consulta y ejecuta `SELECT COUNT(*) FROM tareas WHERE hecha = 0` para contar las pendientes.

#### Para seguir practicando

1. Añade al DAO una función `borrarHechas()` con `@Query("DELETE FROM tareas WHERE hecha = 1")` y un botón «Borrar hechas» encima de la lista.
2. Muestra debajo del campo de texto cuántas tareas quedan pendientes, con una consulta `COUNT(*)` en el DAO.
3. Cambia desde el Database Inspector el título de una tarea. ¿Lo muestra la aplicación? ¿Y después de añadir otra tarea? Explica por qué.
4. Quita `suspend` de `getAll()` y ejecuta. Copia la primera línea del error de Logcat y vuelve a ponerlo.
5. Añade a la entidad una propiedad `prioridad: Int = 0` sin cambiar la versión de la base de datos y ejecuta. Copia el error, que se explica en el apartado 7.

### 3.7 Crear la base de datos con Hilt

Crear la base de datos es costoso, y dos objetos abiertos sobre el mismo archivo podrían pisarse los cambios. Por eso toda la aplicación debe compartir una sola, creada una vez: un `@Singleton` de Hilt (UD5, apartado 7.3).

Queda el contexto. El repositorio, que es quien usa el DAO, está en la capa de datos y no tiene ningún contexto. Podría recibirlo del ViewModel, y este de la pantalla, pero entonces una pieza de Android viajaría desde la presentación hasta los datos, y el ViewModel sabría que los datos están en Room, que es lo que Clean Architecture quiere evitar. Además, el contexto de una `Activity` se destruye al girar el móvil, y una base de datos que lo guardara mantendría en memoria una `Activity` que ya no existe.

La solución es el contexto de la **aplicación**, que dura lo mismo que ella. Hilt lo tiene, porque vive en la clase `Application`, y lo entrega con la anotación `@ApplicationContext`. Como la base de datos la crea `Room.databaseBuilder` y no un constructor con `@Inject`, se le explica a Hilt con un módulo con `@Provides`:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {

    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext context: Context): ElementosDatabase =
        Room.databaseBuilder(context, ElementosDatabase::class.java, "elementos.db")
            .build()

    @Provides
    fun provideElementoDao(db: ElementosDatabase): ElementoDao = db.elementoDao()
}
```

- **`provideDatabase`** crea la base de datos. Con `@Singleton`, Hilt la llama una sola vez y guarda el resultado. El `import` de `@ApplicationContext` es `dagger.hilt.android.qualifiers.ApplicationContext`.
- **`provideElementoDao`** entrega el DAO. Pide la base de datos como parámetro, y Hilt la obtiene de la función anterior.
- El módulo es un `object`, porque sus funciones tienen código. Va aparte del módulo de los repositorios, que es una clase abstracta con `@Binds`.

Con este módulo, cualquier clase que pida un `ElementoDao` en su constructor lo recibe:

```kotlin
@Singleton
class ElementoRepositoryImpl @Inject constructor(
    private val dao: ElementoDao
) : ElementoRepository {
    // ... usa el dao
}
```

#### Ampliación: la base de datos sin Hilt

> Este subapartado es una ampliación.

Sin Hilt, el patrón habitual es que la propia clase de la base de datos guarde la única instancia en un `companion object`:

```kotlin
@Database(entities = [ElementoEntity::class], version = 1, exportSchema = false)
abstract class ElementosDatabase : RoomDatabase() {
    abstract fun elementoDao(): ElementoDao

    companion object {
        @Volatile
        private var instancia: ElementosDatabase? = null

        fun getDatabase(context: Context): ElementosDatabase =
            instancia ?: synchronized(this) {
                instancia ?: Room.databaseBuilder(
                    context.applicationContext,
                    ElementosDatabase::class.java,
                    "elementos.db"
                ).build().also { instancia = it }
            }
    }
}
```

La primera llamada a `getDatabase` crea la base de datos y la guarda en `instancia`; las siguientes devuelven la guardada. `synchronized(this)` impide que dos hilos que llamen a la vez creen dos bases de datos: el segundo espera y, al entrar, ya encuentra `instancia` rellena. `@Volatile` asegura que todos los hilos ven enseguida el valor guardado, y `context.applicationContext` toma el contexto de la aplicación aunque se reciba el de una `Activity`. El inconveniente es que hay que llamar a `getDatabase(context)` desde algún sitio con contexto y repartir el DAO a mano, que es lo que Hilt hace por nosotros.

### 3.8 Ejercicios

Escribe en el DAO de `ElementoEntity` las funciones que se piden y compila después de cada una para que Room compruebe la consulta.

1. `getByNombre(nombre)`, que devuelve el elemento con ese nombre exacto, o `null` si no existe.
2. `getSinDescripcion()`, que devuelve los elementos cuya descripción es `NULL`, ordenados por nombre.
3. `contarComunes()`, que devuelve cuántos elementos comunes hay.
4. `cambiarNombre(id, nombre)`, una `@Query` con `UPDATE` que cambia solo el nombre de un elemento.
5. `borrarPropios()`, que borra todos los elementos que no son comunes.
6. Escribe mal a propósito el nombre de una columna, compila y copia la primera línea del error.

---

## 4. Room dentro de Clean Architecture

### 4.1 Un modelo para cada capa: los mappers

Con Room aparece en la capa de datos un modelo nuevo, la entidad. El ViewModel podría trabajar directamente con `ElementoEntity`, pero tendría tres problemas:

- **Rompe la regla de dependencias** (UD5, apartado 6.1). Si la interfaz del repositorio devolviera `ElementoEntity`, el dominio importaría una clase de `data` llena de anotaciones de Room, y cambiar Room por otra cosa obligaría a cambiar el dominio y las pantallas.
- **La tabla tiene columnas que solo le interesan a la base de datos**, como un `id` numérico interno o una columna `comun` para distinguir dos tipos de filas en la misma tabla.
- **La entidad no será el único modelo de datos.** En la UD7, la API devolverá los datos con su propia forma, y el dominio no debería conocer las dos.

La solución es que cada capa tenga su modelo y que, en la frontera, una función convierta uno en otro. Esas funciones se llaman **mappers** y se escriben como funciones de extensión (UD1):

```kotlin
// Modelo del dominio
data class Elemento(
    val id: Int = 0,
    val nombre: String,
    val descripcion: String
)
```

```kotlin
// Room → dominio: al leer
fun ElementoEntity.toDomain(): Elemento =
    Elemento(id = id, nombre = nombre, descripcion = descripcion ?: "")

// Dominio → Room: al guardar
fun Elemento.toEntity(comun: Boolean = false): ElementoEntity =
    ElementoEntity(id = id, nombre = nombre, descripcion = descripcion, comun = comun)
```

Dentro de una función de extensión, las propiedades del objeto sobre el que se llama se usan directamente: en `toDomain`, `id` y `nombre` son los de la entidad. `toDomain` descarta la columna `comun`, que el dominio no necesita, y `toEntity` la recibe como parámetro, porque quien guarda el elemento sabe de qué tipo es.

Para una lista se combina con `map` (UD1), que aplica la función a cada elemento:

```kotlin
val elementos: List<Elemento> = dao.getAll().map { it.toDomain() }
```

Los mappers van en la capa de datos, porque conocen la entidad, y `data` puede usar el dominio pero no al revés. Desde fuera de `data`, nadie sabe que existe `ElementoEntity`:

```text
Al leer:    Room → ElementoEntity → toDomain() → Elemento → ViewModel → pantalla
Al guardar: pantalla → ViewModel → Elemento → toEntity() → ElementoEntity → Room
```

### 4.2 El repositorio con Room

En la UD5 (apartado 6.3), el repositorio guardaba los elementos en una lista en memoria:

```kotlin
class ElementoRepositoryImpl : ElementoRepository {

    private val elementos = mutableListOf<Elemento>()

    override suspend fun getAll(): List<Elemento> = withContext(Dispatchers.IO) {
        delay(500)
        elementos.toList()
    }
    // ...
}
```

Con Room, el repositorio deja de guardar datos. Recibe el DAO por el constructor y cada función llama al DAO y convierte el resultado:

```kotlin
@Singleton
class ElementoRepositoryImpl @Inject constructor(
    private val dao: ElementoDao
) : ElementoRepository {

    override suspend fun getAll(): List<Elemento> =
        dao.getPropios().map { it.toDomain() }

    override suspend fun add(elemento: Elemento) {
        dao.insert(elemento.toEntity())
    }

    override suspend fun update(elemento: Elemento) {
        dao.update(elemento.toEntity())
    }

    override suspend fun delete(id: Int) {
        dao.deleteById(id)
    }
}
```

- Desaparecen `withContext(Dispatchers.IO)` y `delay`: Room ya ejecuta las funciones `suspend` en otro hilo, y el tiempo de espera ahora es real.
- Para Hilt no cambia nada más: el `@Binds` del módulo de repositorios sigue asociando la interfaz con `ElementoRepositoryImpl`. Hilt crea el repositorio con el DAO que obtiene de `DatabaseModule`, y el DAO con la base de datos.

### 4.3 Lo que no cambia

La interfaz `ElementoRepository` del dominio sigue declarando las mismas funciones, así que el ViewModel y las pantallas no se tocan:

```kotlin
interface ElementoRepository {
    suspend fun getAll(): List<Elemento>
    suspend fun add(elemento: Elemento)
    suspend fun update(elemento: Elemento)
    suspend fun delete(id: Int)
}
```

Este es el sentido de Clean Architecture: el cambio de dónde se guardan los datos queda dentro de `data` y `di`. La estructura de paquetes queda así:

```text
data/
├── local/                        ← Room
│   ├── ElementoDao.kt
│   ├── ElementoEntity.kt
│   ├── ElementoMapper.kt
│   └── ElementosDatabase.kt
└── repository/
    └── ElementoRepositoryImpl.kt ← usa el DAO
di/
├── AppModule.kt                  ← @Binds, sin cambios
└── DatabaseModule.kt             ← @Provides de la base de datos y el DAO
domain/                           ← sin cambios
ui/                               ← sin cambios
```

### 4.4 Ver la base de datos: Database Inspector

Android Studio permite ver el contenido de la base de datos mientras la aplicación se ejecuta. Con la aplicación en marcha, abre **View → Tool Windows → App Inspection** y elige la pestaña **Database Inspector**. En el panel de la izquierda aparecen las bases de datos de la aplicación con sus tablas.

| Qué permite | Cómo |
|---|---|
| Ver el contenido de una tabla | Doble clic sobre la tabla |
| Ver los cambios mientras se usa la app | Marcar **Live updates** |
| Ejecutar una consulta SQL | Botón **Open New Query Tab**, escribir la consulta y **Run** |
| Modificar un valor | Doble clic sobre la celda (con **Live updates** desmarcado) |

Es la forma más rápida de comprobar que los datos se guardan y de probar una consulta antes de escribirla en el DAO.

Si se cambia un valor desde el inspector con el repositorio del apartado 4.2, la pantalla no se entera: sigue mostrando el valor antiguo hasta que algo vuelve a llamar a `getAll()`. Lo mismo ocurre si el cambio lo hace otra pantalla con su propio ViewModel. Es el problema que resuelve el apartado 6.

> **El archivo.** En **View → Tool Windows → Device Explorer**, la base de datos está en `/data/data/<paquete>/databases/`. Junto a `elementos.db` aparecen `elementos.db-wal` y `elementos.db-shm`, que SQLite usa para escribir los cambios de forma segura.

---

## 5. Dos fuentes de datos

Un repositorio no tiene por qué sacar todos los datos del mismo sitio. Un caso habitual en el proyecto son los elementos comunes, que no los crea el usuario: vienen de fuera (en la UD7, de una API) y la aplicación guarda una copia en Room. Así la fuente externa solo se consulta cuando hace falta, y la aplicación funciona aunque no esté disponible.

La fuente externa se representa con una clase propia, una **fuente de datos** (*data source*). Mientras no haya API, devuelve una lista fija con un `delay` que simula el tiempo de descarga:

```kotlin
class ElementosComunesDataSource @Inject constructor() {

    suspend fun getElementos(): List<Elemento> {
        delay(1000)   // simula el tiempo de descargarlos de internet
        return listOf(
            Elemento(nombre = "Mesa", descripcion = "Mueble común"),
            Elemento(nombre = "Silla", descripcion = "Mueble común"),
            Elemento(nombre = "Armario", descripcion = "Mueble común")
        )
    }
}
```

El repositorio recibe las dos fuentes y decide de cuál leer. La regla es la siguiente: si Room no tiene elementos comunes, que solo pasa la primera vez, se piden a la fuente externa y se guardan; después, en todos los casos, se leen de Room:

```kotlin
@Singleton
class ElementoRepositoryImpl @Inject constructor(
    private val dao: ElementoDao,
    private val fuenteComunes: ElementosComunesDataSource
) : ElementoRepository {

    override suspend fun getComunes(): List<Elemento> {
        if (dao.contarComunes() == 0) {
            val comunes = fuenteComunes.getElementos()
            dao.insertAll(comunes.map { it.toEntity(comun = true) })
        }
        return dao.getComunes().map { it.toDomain() }
    }

    // ... getAll, add, update y delete como en el apartado 4.2
}
```

Las funciones `contarComunes()` y `getComunes()` del DAO son como las de los ejercicios del apartado 3.8, con la condición `WHERE comun = 1`. Los elementos comunes y los propios comparten tabla y se distinguen por esa columna; la alternativa, igual de válida, es una entidad y una tabla para cada tipo.

Con este esquema, borrar la tabla equivale a volver a empezar: la próxima vez que se pidan los comunes, la tabla estará vacía y se volverán a descargar. Una opción «Restablecer datos» solo necesita llamar a `dao.deleteAll()` y volver a pedir los comunes.

La regla de cuándo consultar la fuente externa es una regla de la aplicación. En un proyecto con casos de uso (UD5, apartado 6.5) se puede sacar del repositorio a un caso de uso.

---

## 6. Listas que se actualizan solas: Room con Flow

Con funciones `suspend`, el ViewModel pide la lista y Room se la da tal como está en ese momento. Si después la tabla cambia, nadie avisa al ViewModel, y por eso tiene que volver a pedir la lista después de cada alta o cada borrado:

```kotlin
fun onAnadir(elemento: Elemento) {
    viewModelScope.launch {
        repositorio.add(elemento)
        val lista = repositorio.getAll()          // hay que volver a pedirla
        _uiState.update { it.copy(elementos = lista) }
    }
}
```

Funciona mientras todos los cambios pasen por ese ViewModel, pero falla si la tabla cambia por otro camino. Room ofrece una alternativa: el DAO puede devolver un flujo que entrega la lista de nuevo cada vez que la tabla cambia.

### 6.1 Flow: un flujo de valores

Un **`Flow`** es una secuencia de valores que llegan a lo largo del tiempo. `StateFlow` (UD5, apartado 5) es un tipo de `Flow` que siempre tiene un valor actual; un `Flow` en general va entregando valores cuando los tiene.

Cuando una función del DAO devuelve `Flow<List<...>>`, Room ejecuta la consulta en cuanto alguien empieza a recoger el flujo y entrega el resultado. Después sigue vigilando las tablas de la consulta y, cada vez que cambian, vuelve a ejecutarla y entrega el resultado nuevo:

```kotlin
@Query("SELECT * FROM elementos WHERE comun = 0 ORDER BY nombre")
fun observarPropios(): Flow<List<ElementoEntity>>
```

La función no es `suspend`: devuelve el flujo enseguida, sin consultar nada todavía. La consulta se hace cuando alguien recoge sus valores con **`collect`**, desde una corrutina:

```kotlin
viewModelScope.launch {
    dao.observarPropios().collect { lista ->
        println("Hay ${lista.size} elementos")
    }
}
```

El bloque de `collect` se ejecuta una vez con el contenido inicial y otra cada vez que la tabla cambia. `collect` no termina por sí solo: la corrutina se queda esperando el siguiente valor, sin bloquear ningún hilo, hasta que se cancela. Si se lanza con `viewModelScope`, se cancela al destruirse el ViewModel, y Room deja de vigilar la tabla.

Un `Flow` se puede transformar con `map`, que aplica una función a cada valor que pasa y devuelve otro flujo. Así se convierten las entidades en modelos del dominio:

```kotlin
dao.observarPropios().map { lista -> lista.map { it.toDomain() } }
```

Hay dos `map` distintos. El de fuera es el de `Flow`: se aplica cada vez que llega una lista. El de dentro es el de `List`: recorre esa lista y convierte cada entidad. El `import` del primero es `kotlinx.coroutines.flow.map`.

### 6.2 El repositorio devuelve Flow

En el dominio, las funciones de lectura de la interfaz pasan a devolver `Flow` y dejan de ser `suspend`. Las de escritura no cambian, porque hacen una operación y terminan:

```kotlin
interface ElementoRepository {
    fun observarPropios(): Flow<List<Elemento>>
    suspend fun add(elemento: Elemento)
    suspend fun update(elemento: Elemento)
    suspend fun delete(id: Int)
}
```

`Flow` es de la librería de corrutinas de Kotlin, no de Android ni de Room, así que el dominio puede usarlo sin romper la regla de dependencias. La implementación aplica el mapper dentro del flujo:

```kotlin
override fun observarPropios(): Flow<List<Elemento>> =
    dao.observarPropios().map { lista -> lista.map { it.toDomain() } }
```

### 6.3 El ViewModel recoge el flujo

El ViewModel se suscribe al flujo una vez, al crearse, y copia en el estado cada lista que llega. Las funciones que modifican datos ya no vuelven a pedir la lista:

```kotlin
@HiltViewModel
class ElementosViewModel @Inject constructor(
    private val repositorio: ElementoRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow(ElementosUiState())
    val uiState: StateFlow<ElementosUiState> = _uiState.asStateFlow()

    init {
        viewModelScope.launch {
            repositorio.observarPropios().collect { lista ->
                _uiState.update { it.copy(elementos = lista) }
            }
        }
    }

    fun onAnadir(elemento: Elemento) {
        viewModelScope.launch { repositorio.add(elemento) }
    }

    fun onBorrar(id: Int) {
        viewModelScope.launch { repositorio.delete(id) }
    }
}
```

`onAnadir` y `onBorrar` guardan el cambio y terminan. El cambio en la tabla hace que Room vuelva a ejecutar la consulta, el flujo entregue la lista nueva y el `collect` la copie en el estado:

<img class="diagrama" src="./assets/img/ud6_flow.svg" alt="Recorrido de un cambio con Flow. Ida: la pantalla pulsa «+», el ViewModel llama a onAnadir, el repositorio a add y Room hace el INSERT. Vuelta: como la tabla ha cambiado, Room repite el SELECT y el Flow emite la lista nueva; el repositorio la convierte con map y toDomain; el ViewModel la recibe en collect y hace _uiState.update; la pantalla se redibuja. La vuelta ocurre igual si el cambio lo hace otra pantalla, otro ViewModel o el Database Inspector" style="width: 100%; height: auto;">

La pantalla no cambia: sigue leyendo `uiState` con `collectAsStateWithLifecycle()`. Y ahora, si se modifica una fila desde el Database Inspector, la lista se actualiza sola.

#### Varios flujos, varias corrutinas

Si el ViewModel observa dos listas (por ejemplo, los elementos propios y los comunes), cada `collect` necesita su propio `launch`:

```kotlin
init {
    viewModelScope.launch {
        repositorio.observarPropios().collect { lista ->
            _uiState.update { it.copy(propios = lista) }
        }
    }
    viewModelScope.launch {
        repositorio.observarComunes().collect { lista ->
            _uiState.update { it.copy(comunes = lista) }
        }
    }
}
```

Como `collect` no termina mientras el ViewModel exista, cualquier línea escrita después de un `collect` dentro de la misma corrutina no se ejecutaría nunca. Con los dos `collect` en el mismo `launch`, el segundo no empezaría y la lista de comunes se quedaría vacía.

---

## 7. Cambios en la base de datos: versiones y migraciones

La primera vez que se abre la aplicación, Room crea las tablas según las entidades y guarda en el archivo el número de versión de `@Database`. Las veces siguientes, antes de usar la base de datos, comprueba que la estructura guardada coincide con la de las entidades.

### 7.1 La versión de la base de datos

Si se añade una propiedad a una entidad:

```kotlin
@Entity(tableName = "elementos")
data class ElementoEntity(
    // ... las propiedades que había
    @ColumnInfo(name = "favorito") val favorito: Boolean = false          // nueva
)
```

el proyecto compila, pero en un móvil donde ya existe la base de datos sin esa columna la aplicación se cierra con el error *Room cannot verify the data integrity. Looks like you've changed schema but forgot to update the version number*. Room ha visto que las entidades no coinciden con la tabla guardada, y la versión es la misma.

Cada vez que cambia la estructura (una entidad nueva, una propiedad nueva, una propiedad que cambia de tipo o de nombre) hay que subir la versión:

```kotlin
@Database(entities = [ElementoEntity::class], version = 2, exportSchema = false)
```

Con eso el error cambia a *A migration from 1 to 2 was required but not found*. Room sabe que la base de datos del móvil es de la versión 1 y la aplicación espera la 2, pero no sabe cómo pasar de una a otra. Hay dos formas de decírselo.

> **Durante el desarrollo.** Mientras se programa, la forma más rápida de salir de estos errores es desinstalar la aplicación del emulador: se borra la base de datos y Room la crea de nuevo. Pero una aplicación publicada necesita una de las dos formas siguientes.

### 7.2 Migración destructiva

La forma más sencilla es indicar a Room que, si no sabe migrar, borre todas las tablas y las cree de nuevo:

```kotlin
Room.databaseBuilder(context, ElementosDatabase::class.java, "elementos.db")
    .fallbackToDestructiveMigration(dropAllTables = true)
    .build()
```

Al abrir la aplicación con la versión 2, Room borra las tablas con todos sus datos y las crea con la estructura nueva. Es razonable mientras se desarrolla, y en aplicaciones en las que la base de datos es solo una copia de datos que están en un servidor. Si la base de datos guarda datos que solo existen en el móvil, el usuario los pierde en cada actualización.

### 7.3 Ampliación: migraciones que conservan los datos

> Este subapartado es una ampliación.

Para conservar los datos se escribe una migración: un objeto que transforma la base de datos de una versión a la siguiente con SQL:

```kotlin
val MIGRACION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE elementos ADD COLUMN favorito INTEGER NOT NULL DEFAULT 0")
    }
}
```

`Migration(1, 2)` indica de qué versión a qué versión pasa, y `migrate` recibe la base de datos abierta. Aquí basta con añadir la columna con `ALTER TABLE`: las filas que ya existían quedan con `favorito = 0`. La migración se registra al crear la base de datos:

```kotlin
Room.databaseBuilder(context, ElementosDatabase::class.java, "elementos.db")
    .addMigrations(MIGRACION_1_2)
    .build()
```

Después de migrar, Room comprueba que la tabla coincide exactamente con la entidad, incluido el valor por defecto. Como la columna se ha creado con `DEFAULT 0`, la entidad tiene que indicarlo con `defaultValue`; si no, la aplicación se cierra con el error *Migration didn't properly handle: elementos*:

```kotlin
@ColumnInfo(name = "favorito", defaultValue = "0") val favorito: Boolean = false
```

Si un usuario salta varias versiones, Room encadena las migraciones necesarias (de 1 a 2 y de 2 a 3). Room también puede escribir algunas migraciones sencillas por su cuenta (*AutoMigrations*), pero necesita los archivos de esquema que se desactivan con `exportSchema = false`.

### 7.4 Ampliación: tipos que Room no sabe guardar

> Este subapartado es una ampliación.

Si una entidad tiene una propiedad de un tipo que Room no conoce, como `LocalDate`, el proyecto no compila: *Cannot figure out how to save this field into database*. Se le enseña con dos funciones marcadas con `@TypeConverter`, que convierten ese tipo en uno que sí sabe guardar, y al revés:

```kotlin
class Convertidores {

    @TypeConverter
    fun fechaATexto(fecha: LocalDate?): String? = fecha?.toString()          // "2026-12-16"

    @TypeConverter
    fun textoAFecha(texto: String?): LocalDate? = texto?.let { LocalDate.parse(it) }
}
```

Y se registran en la base de datos con `@TypeConverters`:

```kotlin
@Database(entities = [EventoEntity::class], version = 1, exportSchema = false)
@TypeConverters(Convertidores::class)
abstract class EventosDatabase : RoomDatabase() {
    abstract fun eventoDao(): EventoDao
}
```

Una propiedad `val fecha: LocalDate` se guarda entonces en una columna `TEXT` con el formato `"2026-12-16"`, que además se ordena bien con `ORDER BY`.

---

## 8. Otras alternativas

| Alternativa | Qué es | Cuándo tiene sentido |
|---|---|---|
| SQLite directo (`SQLiteOpenHelper`) | La API de Android sobre la que está construido Room. Se escribe el SQL y se recorren las filas a mano | Proyectos antiguos; Room hace lo mismo con menos código y más comprobaciones |
| Realm | Base de datos local orientada a objetos, no relacional. Se guardan objetos sin tablas ni SQL, y los cambios se hacen dentro de transacciones | Datos con muchos objetos anidados. MongoDB, su empresa, dejó en 2024 de dar soporte a su servicio de sincronización, aunque la base de datos local sigue siendo de código abierto |
| ObjectBox | Base de datos local de objetos, muy rápida, sin SQL | Muchos datos y operaciones muy frecuentes |
| Archivos internos (`context.filesDir`) | Archivos en la carpeta privada de la aplicación | Imágenes, audio, documentos (UD8) |

Para listas de elementos con la misma estructura, la opción recomendada por Google es Room: es relacional, se integra con corrutinas, `Flow` y Hilt, y comprueba las consultas al compilar.

---

## 9. Actividades

### 9.1 Actividad 1: Mis libros con Room

Continúa el proyecto de la actividad 3 de la UD5 (secciones «Mis libros» y «Biblioteca» con capas, `StateFlow` y Hilt). Los libros propios pasan a guardarse en Room, y los de la Biblioteca se copian en Room la primera vez.

**Parte A. Room con funciones suspend (apartados 3 y 4)**

1. Añade las dependencias de Room.
2. Crea en `data.local` la entidad `LibroEntity` (tabla `libros`) con `id` de texto como clave primaria, `titulo`, `autor` y `comun`.
3. Crea `LibroDao` con funciones `suspend` para leer los libros propios ordenados por título, leer los de la Biblioteca, contar los de la Biblioteca, insertar uno, insertar una lista, borrar por `id` y vaciar la tabla.
4. Crea `LibrosDatabase` con la versión 1 y `exportSchema = false`, y `DatabaseModule` con los `@Provides` de la base de datos y del DAO.
5. Crea los mappers `toDomain()` y `toEntity(comun)` en `data.local`.
6. Reescribe `LibroRepositoryImpl` para que use el DAO, sin cambiar la interfaz `LibroRepository`. Comprueba que no has tenido que modificar nada de `ui` ni de `domain`.
7. Añade tres libros, cierra la aplicación desde la lista de recientes y vuelve a abrirla. Haz una captura de la lista antes y después.
8. Abre el Database Inspector, haz una captura de la tabla `libros` y ejecuta una consulta que cuente cuántos libros propios hay.

**Parte B. Dos fuentes y Flow (apartados 5 y 6)**

9. Saca la lista de la Biblioteca a una clase `BibliotecaDataSource` con un `delay(1000)`, y haz que el repositorio la copie en Room solo cuando la tabla no tenga libros de la Biblioteca.
10. Cambia las dos lecturas del DAO para que devuelvan `Flow`, adapta la interfaz del repositorio y haz que el ViewModel recoja los flujos en `init`. Quita de `onAnadirLibro` y `onBorrarLibro` todo lo que vuelva a pedir la lista.
11. Cambia el título de un libro desde el Database Inspector y comprueba que la pantalla se actualiza sola. Explica con tus palabras el recorrido que hace el cambio hasta la pantalla.
12. Pon temporalmente los dos `collect` dentro del mismo `launch`. Ejecuta, describe qué ocurre y explica por qué. Deja el código como estaba.
13. Añade al menú ⋮ la opción «Restablecer datos», que vacía la tabla y vuelve a cargar la Biblioteca. Antes de borrar, muestra un `AlertDialog` que pida confirmación.

**Parte C. Errores frecuentes (apartados 3.4 y 7)**

14. Escribe mal el nombre de la tabla en una `@Query` y compila. Copia la primera línea del error y corrígelo.
15. Quita `suspend` de una función del DAO que se llame desde el ViewModel y ejecuta. Copia la primera línea del error de Logcat, explica qué significa y vuelve a ponerlo.
16. Añade a `LibroEntity` la propiedad `leido: Boolean = false` sin cambiar la versión. Ejecuta y copia el error. Sube la versión a 2 y añade `fallbackToDestructiveMigration(dropAllTables = true)`. ¿Qué ha pasado con los libros guardados? ¿Sería aceptable en una aplicación publicada?

### 9.2 Actividad 2: Recordar la sesión con SharedPreferences

Continúa el proyecto `MiPortal` de la actividad 3 de la UD4 (bienvenida y pantalla principal con barra superior, menú lateral y barra inferior). Las opciones «Iniciar sesión» y «Registrarse» del menú ⋮ no hacían nada; ahora la primera funcionará, y la aplicación recordará la sesión y si ya se ha visto la bienvenida.

**Las preferencias**

1. Crea en el dominio la interfaz `PreferenciasRepository` con estas funciones: `bienvenidaVista(): Boolean`, `marcarBienvenidaVista()`, `nombreUsuario(): String?`, `guardarNombre(nombre: String)` y `cerrarSesion()`.
2. Impleméntala en `PreferenciasRepositoryImpl` con un archivo de preferencias llamado `"portal"` y las claves en constantes de un `companion object`. `cerrarSesion` borra solo el nombre, no la marca de la bienvenida.
3. Configura Hilt en el proyecto, si no lo tiene (UD5, apartado 7), y añade el `@Binds` de la interfaz.

**La bienvenida, solo la primera vez**

4. Crea un `PortalViewModel` que reciba el repositorio y exponga el nombre del usuario con un `StateFlow<String?>`.
5. En `AppNavegacion`, elige el destino inicial con `remember`: `BIENVENIDA` si no se ha visto y `PRINCIPAL` si ya se vio. Al pulsar «Inicio» en la bienvenida, márcala como vista.
6. Comprueba que, tras pulsar «Inicio» una vez, al cerrar y volver a abrir la aplicación se empieza en la pantalla principal.

**La sesión**

7. Al pulsar «Iniciar sesión» en el menú ⋮, abre un `AlertDialog` con un `OutlinedTextField` para el nombre y los botones «Cancelar» y «Entrar». «Entrar» guarda el nombre si no está vacío.
8. Muestra en la cabecera del menú lateral «Hola, *nombre*» si hay sesión, o «Invitado» si no la hay.
9. Cuando haya sesión, el menú ⋮ muestra «Cerrar sesión» en lugar de «Iniciar sesión» y «Registrarse». Al pulsarla se borra el nombre.
10. Comprueba que la sesión se conserva al cerrar la aplicación y que desaparece al cerrar sesión.
11. Abre **Device Explorer**, busca el archivo `portal.xml` en la carpeta `shared_prefs` de la aplicación y haz una captura de su contenido con la sesión iniciada.

### 9.3 Actividad 3: Películas con Room

Continúa el proyecto `Peliculas` de la actividad 4 de la UD5 («Mis películas» con CRUD y «Cartelera» de consulta, con capas, `StateFlow` y Hilt).

**Parte A. Room (apartados 3 a 6)**

1. Crea la entidad `PeliculaEntity` con todos los datos de tu modelo `Pelicula` y la columna que distingue las de la cartelera, el DAO, la base de datos y el módulo de Hilt.
2. Usa `@Update` para la edición: el formulario de edición de la UD3 debe guardar los cambios en la base de datos.
3. Crea los mappers en la capa de datos. Comprueba que ningún archivo de `domain` ni de `ui` importa `PeliculaEntity`.
4. Las lecturas del DAO devuelven `Flow`, y el ViewModel las recoge en `init`. Comprueba que los diálogos de alta, edición y borrado y el `Snackbar` siguen funcionando, y que la lista se actualiza sin volver a pedirla.
5. Mueve la cartelera a una fuente de datos aparte, con un `delay`, y haz que se copie en Room solo cuando la tabla no tenga películas de cartelera.
6. Añade una búsqueda por título en «Mis películas»: un `OutlinedTextField` encima de la lista y una consulta del DAO con `LIKE` que devuelva un `Flow`.

**Parte B. Versiones (apartado 7)**

7. Añade a la entidad la propiedad `vista: Boolean` y muéstrala en el detalle con un `Switch` que la cambie. Sube la versión de la base de datos y usa la migración destructiva.
8. Ampliación (apartado 7.3): sustituye la migración destructiva por una `Migration(1, 2)` con `ALTER TABLE` y comprueba que las películas guardadas se conservan. Para probarlo, instala primero la versión 1, añade películas y ejecuta después la versión 2 sin desinstalar.
9. Ampliación (apartado 7.4): añade la fecha de estreno como `LocalDate` con un `TypeConverter` y ordena la cartelera por fecha.

**Parte C. Documentación**

10. Actualiza el esquema de capas del `README.md` con las clases nuevas de `data` y `di`.
11. Incluye en la memoria una captura del Database Inspector con la tabla de películas y una consulta SQL escrita por ti.
