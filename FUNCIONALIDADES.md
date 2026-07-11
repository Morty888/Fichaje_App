# Fichaje App — Funcionalidades y Estructura

Documento de referencia técnico-funcional del proyecto. **Este es un proyecto multi-cliente ("marca blanca"): una única app de fichajes que se reutiliza y personaliza para varias empresas distintas**, cada una con su propia identidad visual y sus propios datos, pero compartiendo toda la lógica de negocio.
VIDEO DE DEMOSTRACIÓN DE LA APLICACIÓN:
https://www.youtube.com/watch?v=EVT25DAYsqg&t=1s

Clientes actuales:
- **Mecánicas Trébol S.L.** ("My Trébol") — cliente original, ya en producción (APK instalada y en uso).
- **Grupo Albán** — segundo cliente, en proceso de incorporación.


## 1. Qué es la app

App móvil multiplataforma (Android e iOS) para el registro de jornada laboral ("fichaje") de empleados, con validación por geolocalización y un panel de administración para exportar y auditar los registros. Construida en **Flutter**, con **Firebase** (Authentication + Firestore) como único backend — no hay servidor propio.


## 2. Arquitectura multi-cliente: Flutter Flavors

Con 3 o más clientes previstos a medio plazo, se descartó duplicar el proyecto en una carpeta por cliente (mantenimiento inviable a partir del 2º/3er cliente: cualquier bugfix habría que replicarlo a mano en cada copia). En su lugar, el proyecto usa **un único código fuente con un "flavor" (sabor) de compilación por cliente**:

- Cada flavor tiene su propio `applicationId`/bundle id, su propio proyecto Firebase (Auth + Firestore separados, sin mezclar datos entre empresas), y su propia identidad visual (logo, colores, nombre de app).
- Toda la lógica de negocio (login, fichar con GPS, historial, panel de admin, exportación PDF/Excel) es **compartida**: se escribe una vez y sirve para todos los clientes.
- La marca de cada cliente se centraliza en una clase de configuración (`AppConfig`), en vez de estar repartida y hardcodeada por archivo como ocurre hoy.
- Puntos de entrada separados por cliente (`lib/main_trebol.dart`, `lib/main_grupoalban.dart`, ...) que arrancan la misma app compartida con la configuración de marca correspondiente.
- **Restricción importante**: el flavor `trebol` debe mantener el mismo `applicationId` (`com.example.fichaje_app2`) y la misma firma que la APK ya instalada en los móviles de los empleados de Mecánicas Trébol, para que las futuras actualizaciones se instalen como actualización y no como app nueva.

> Nota de estado: la migración a flavors está completada para ambos clientes — Trébol en producción, Grupo Albán con su propio proyecto Firebase real y en pruebas activas (build de release aún sin verificar, ver sección 9). Las secciones siguientes describen la lógica compartida (válida para todos los clientes) y señalan qué es específico de cada marca.


## 3. Stack técnico

| Componente | Tecnología |
|---|---|
| Framework | Flutter (Dart), SDK ^3.9.2 |
| Backend | Firebase (sin servidor propio) |
| Autenticación | Firebase Auth (email/password) |
| Base de datos | Cloud Firestore (NoSQL) |
| Almacenamiento de archivos | Firebase Storage (`firebase_storage`), selector de archivos `file_picker` |
| Geolocalización | paquete `geolocator` |
| Exportación | `pdf` + `printing` (PDF), `excel` (Excel), `csv` (sin uso activo actualmente) |
| Compartir | `share_plus` (Email, WhatsApp, etc. vía hoja de compartir del sistema) |
| Estado | `provider` (declarado, uso mínimo actual) |
| Persistencia local | `shared_preferences` (declarado) |
| Iconos de la app | `flutter_launcher_icons` |

Plataformas con carpeta generada: Android, iOS, web, Windows, Linux, macOS — pero el foco real de uso es **Android e iOS**.


## 4. Estructura de carpetas

```
lib/
  main.dart                          Bootstrap compartido (init Firebase, tema global, rutas; recibe un AppConfig)
  main_trebol.dart                   Entry point del flavor Trébol
  main_grupoalban.dart               Entry point del flavor Grupo Albán
  src/
    config/
      app_config.dart                Clase AppConfig: nombre, colores, rutas de logo por cliente
      flavors/
        trebol_config.dart           Valores de AppConfig para el flavor Trébol
        grupoalban_config.dart       Valores de AppConfig para el flavor Grupo Albán
    pages/
      login_page.dart                Pantalla de login
      home_page.dart                 Pantalla principal (fichar entrada/salida)
      history_page.dart              Historial de fichajes del usuario (mes actual + anterior)
      admin_page.dart                Administración de Fichajes (todos los empleados + export)
      administracion_usuarios_page.dart  Alta y edición de usuarios (solo admin)
      mensajes_page.dart / mensajes_admin_page.dart  Observaciones y avisos (empleado / admin)
      nuevo_aviso_page.dart          Redactar un aviso nuevo (admin)
      hilo_conversacion_page.dart    Hilo de una conversación (observación o aviso)
      archivos_page.dart / archivos_admin_page.dart  Nóminas y Otros Archivos (empleado / admin)
    services/
      auth_service.dart              Login/registro/roles contra Firebase Auth + Firestore
      fichaje_service.dart           Lógica de fichar, GPS, consulta y limpieza de fichajes
      mensaje_service.dart           Observaciones y avisos (colección `conversaciones`)
      archivo_service.dart           Otros Archivos (Storage + colección `archivos`)
      nomina_service.dart            Nóminas (Storage `nominas/`)
      centro_trabajo_service.dart    Centros de trabajo y verificación de ubicación (solo Grupo Albán)
    widgets/
      app_drawer_menu.dart           Menú lateral de Home
      tab_con_badge.dart             Pestaña con contador de no-leídos
      selector_centro_trabajo.dart   Desplegable de centro de trabajo (solo Grupo Albán)

assets/flavors/
  trebol/
    logo.jpeg                        Logo de Mecánicas Trébol
  grupoalban/
    logo.png                         Logo de Grupo Albán (solo icono)
    logo_texto.png                   Logo de Grupo Albán (icono + texto), disponible para uso futuro

android/app/src/
  trebol/google-services.json        Config Firebase del proyecto de Trébol
  grupoalban/google-services.json    Config Firebase del proyecto de Grupo Albán
```

Existe un `firestore.rules` versionado en la raíz del repo (mismo contenido para todos los clientes), publicado manualmente en la consola de Firebase de cada proyecto: `users` es de solo lectura propia (alta/edición solo admin, sin autoregistro), `fichajes` solo se puede crear (nunca editar) por su propio dueño, y solo el admin puede leer todos o borrar. Ver `docs/superpowers/specs/2026-07-07-firestore-security-rules-design.md` (diseño original) y `docs/security-review-2026-07-10.md` (endurecimiento posterior: validación de rango en `lat`/`lon`, `hasOnly` en varias colecciones). No hay `firebase.json`/`.firebaserc`: el despliegue es manual (copiar/pegar en la consola), independiente por cada proyecto Firebase de cliente.


## 5. Módulos / Pantallas

Comunes a todos los clientes/flavors — solo cambia la marca (logo, colores, nombre), no el comportamiento.

### 5.1. Login (`login_page.dart`)
- Campos: **Nombre** y **Contraseña** (no email).
- Formato de usuario esperado: inicial del nombre + apellido (ej. `jgarcia`).
- Formato de contraseña esperado: DNI + letra + `!` (ej. `12345678X!`).
- El registro de nuevos usuarios lo hace el administrador desde la app (ver Administración de Usuarios, sección 5.7) — nunca el propio empleado: `firestore.rules` bloquea explícitamente que un usuario cree su propio documento.
- Tras login correcto, navega a `/home`.
- Botón de salir de la app con diálogo de confirmación.

### 5.2. Home / Panel de fichaje (`home_page.dart`)
- Saludo personalizado con el nombre del usuario (leído de Firestore).
- Muestra si hay un turno abierto ahora mismo (hora de **Entrada**, de cualquier fecha) o "Sin fichar"; la fila de **Salida** siempre muestra "Sin fichar" (un turno cerrado no deja salida pendiente que mostrar) — la confirmación de las horas trabajadas se ve en el diálogo emergente al fichar la salida, no en esta pantalla.
- Botón **Registrar entrada**, siempre activo (permite sobrescribir en cualquier momento), y **Registrar salida**, solo activo si hay un turno abierto (última acción = entrada); ambos se deshabilitan también mientras se está procesando un fichaje.
- Si ya existe una entrada sin fichar salida (turno abierto), pide confirmación antes de sobrescribirla — ya no depende del día de calendario, así que funciona igual en turnos que cruzan la medianoche.
- Al fichar, valida que el GPS esté activo y con permisos concedidos; si no, bloquea el fichaje con un mensaje.
- Guarda cada fichaje en Firestore con: `userId`, `name`, `type` (`entrada`/`salida`), `timestamp` (server timestamp), `lat`, `lon`. Los fichajes de tipo `salida` guardan además `minutosTrabajados` (int) y `horasTrabajadas` (string "Xh Ym"), calculados contra la última entrada (de cualquier fecha, soporta turnos nocturnos) — si la duración es negativa o supera 16h (turno olvidado), no se guarda ninguna cifra.
- Si falla el fichaje por falta de cobertura/conexión (timeout al consultar o guardar en Firestore, o error `unavailable`), lo detecta y muestra un aviso claro ("No hay conexión a internet. El fichaje no se ha guardado...") en vez del mensaje técnico crudo; el botón nunca se queda bloqueado indefinidamente, como mucho unos segundos (timeouts de 10-15s por cada llamada a Firestore en `FichajeService.fichar()`) antes de mostrar el error.
- Menú lateral (icono hamburguesa en el AppBar, se abre deslizando o pulsando desde el borde derecho): Historial de fichajes, Mensajes y Nóminas para todos; si el usuario es administrador, tras un separador se añaden Administración de Fichajes (antes "Panel Admin", ver sección 5.4) y Administración de Usuarios (antes "Alta Usuario", ver sección 5.7) — cada opción con su icono y el color de marca del flavor activo (`AppDrawerMenu`, `lib/src/widgets/app_drawer_menu.dart`).
- Si el usuario logueado es admin, se dispara en segundo plano (fire-and-forget) la limpieza automática de fichajes antiguos — ver `FichajeService.borrarFichajesAntiguos()` en la sección 7.

### 5.3. Historial (`history_page.dart`)
- Lista los fichajes del propio usuario (filtrado por `userId`).
- Muestra los del **mes en curso y el anterior** (2 meses), máximo 50 registros.
- Ordenado del más reciente al más antiguo.
- El resto del histórico no se borra de Firestore al momento: sigue existiendo un mes más (ver limpieza automática, sección 5.4) antes de eliminarse definitivamente; simplemente deja de mostrarse aquí por rendimiento.

### 5.4. Administración de Fichajes (`admin_page.dart`, antes "Panel Admin")
- Solo accesible a usuarios con `isAdmin: true` en Firestore.
- Lista en tiempo real de fichajes de **todos** los empleados.
- Filtro por empleado (dropdown con todos los usuarios).
- Filtro por mes (dropdown con "Todos los meses" + los 3 meses que se conservan en Firestore: actual y los 2 anteriores). Se aplica tanto a la lista en pantalla como a las exportaciones. Filtrado en memoria sobre los documentos ya descargados, para no necesitar un índice compuesto nuevo en Firestore.
- **Exportar a PDF**: informe con tabla (usuario, tipo, fecha, hora, coordenadas, horas trabajadas), cabecera/pie con fecha de generación y filtros aplicados (usuario + mes); se comparte vía hoja de compartir del sistema (Email, WhatsApp, etc.).
- **Exportar a Excel**: mismo contenido en `.xlsx` (incluida la columna de horas trabajadas) con estilos (cabecera coloreada), también compartible.
- La limpieza automática de fichajes antiguos ya **no** se dispara al entrar aquí: se dispara desde `home_page.dart` en cuanto se detecta que el usuario logueado es admin (ver sección 5.2 y 7), para que se ejecute con más frecuencia y no dependa de que alguien abra este panel en concreto.
- **Solo Grupo Albán**: cada fichaje de la lista muestra un icono de verificación de ubicación (✅ dentro del radio del centro de trabajo asignado / ⚠️ fuera, con la distancia / ➖ sin centro asignado), y PDF/Excel añaden una columna "Verificación" con el mismo criterio (ver sección 5.8). En Mecánicas Trébol no se muestra nada de esto.

### 5.5. Mensajes (`mensajes_page.dart`, `mensajes_admin_page.dart`, `nuevo_aviso_page.dart`, `hilo_conversacion_page.dart`)
- Empleados: dos pestañas, mismo patrón que el admin. **Observaciones**: las propias, iniciadas por el empleado (solo puede escribir dentro de una mientras esté abierta). **Avisos**: los recibidos del admin, solo lectura.
- Admin: dos pestañas. **Observaciones**: bandeja compartida con todas las de todos los empleados (cualquier admin puede responder o cerrar cualquiera). **Avisos**: registro de todos los avisos ya enviados (por cualquier admin), con icono naranja y "Aviso del administrador", igual que lo ve el empleado — solo lectura, sin responder ni cerrar. Botón "Nuevo aviso" para mandar un mensaje de solo lectura a uno, varios o todos los empleados (checkboxes; los propios admins quedan excluidos de la lista de destinatarios). Un aviso a varios empleados crea un documento por destinatario, así que aparece una fila por cada uno en la pestaña de Avisos.
- Cerrar una conversación añade un mensaje de sistema visible para ambas partes y bloquea nuevas respuestas hasta que el empleado abra una observación nueva.
- Sin notificaciones push (no hay Firebase Cloud Messaging en el proyecto): el aviso/respuesta se ve al abrir la pantalla de Mensajes, no antes.
- No leídos: cada conversación lleva `noLeidoEmpleado`/`noLeidoAdmin` (todos los admins comparten un único estado, no hay tracking por admin individual). Las filas sin leer salen en negrita; el icono de Mensajes en el menú lateral lleva un badge con el total, y en la bandeja del admin cada pestaña (Observaciones/Avisos) lleva su propio badge. Se marca como leída al abrir el hilo concreto (`HiloConversacionPage`).
- Cada lista (propias del empleado o bandeja del admin, Observaciones y Avisos por separado) muestra como máximo las **50 conversaciones más recientes**; el resto sigue existiendo en Firestore, solo deja de listarse — si hace falta recuperar algo más antiguo hay que ir a la consola de Firebase.

### 5.6. Archivos (`archivos_page.dart`, `archivos_admin_page.dart`, `archivo_service.dart`, antes "Nóminas")
- Dos pestañas, con badge de no-leídos en cada una (contador combinado en el icono del menú lateral): **Nóminas** (como antes) y **Otros Archivos** (nueva).
- **Nóminas**: cada nómina es un PDF en **Firebase Storage** (`nominas/{empleadoId}/{periodo}.pdf`, periodo = "YYYY-MM"), gestionado por `NominaService` sin cambios — solo admin sube (mes/año + PDF, máx. 5 MB, avisa antes de sobrescribir un periodo ya existente) o borra; el empleado solo descarga. Cada subida crea además un documento-metadato en la colección Firestore `archivos` (tipo `nomina`) para poder marcarla en negrita hasta que el empleado la vea; nóminas subidas antes de esta funcionalidad no tienen ese documento y se siguen viendo igual, sin negrita.
- **Otros Archivos** (nueva, Firestore-first): tanto el empleado como el admin pueden subir un archivo (PDF, Word o imagen — `pdf`, `doc`, `docx`, `jpg`, `jpeg`, `png` —, máx. 15 MB) con una descripción corta obligatoria (ej. "Petición vacaciones julio"), en `otros_archivos/{empleadoId}/{docId}.{extension}`. El empleado puede borrar solo lo que subió él mismo; el admin puede borrar cualquiera.
- Admin: elige un empleado de una lista (los propios admins quedan excluidos, igual criterio que en Mensajes/Nóminas) y ve/gestiona sus dos pestañas.
- Ninguna nómina ni "otro archivo" se purga nunca automáticamente (a diferencia de los fichajes).
- Reglas de seguridad en `firestore.rules` (colección `archivos`) y `storage.rules` (ruta `otros_archivos/`, además de la ya existente `nominas/`) — el borrado por parte del propio empleado en Storage se valida contra `metadata.subidoPor`, fijado al subir, para distinguir un archivo subido por el empleado de uno subido por un admin en su misma carpeta.

### 5.7. Administración de Usuarios (`administracion_usuarios_page.dart`, antes "Alta de usuario")
- Solo accesible para admin, desde el menú lateral de Home. Dos pestañas: **Alta de Usuario** y **Editar Usuario**.
- **Alta de Usuario**: formulario con 3 campos: Nombre y apellido, Usuario (login), Contraseña — con pistas (`hintText`) del patrón esperado (usuario: inicial+apellido; contraseña: DNI+letra+!), sin forzarlo por código. El usuario nuevo se crea siempre como `isAdmin: false`; promocionar a admin se sigue haciendo desde la consola de Firebase.
- **Editar Usuario** (nueva): lista de empleados; al tocar uno se abre un formulario para corregir su nombre (usuario y contraseña de login no se tocan aquí).
- **Solo Grupo Albán**: ambas pestañas incluyen un desplegable "Centro de trabajo" (ver sección 5.8), con una opción para asignar uno ya existente, dejarlo sin asignar, o crear uno nuevo al vuelo. En Mecánicas Trébol este desplegable no aparece.
- `AuthService.registerUser()` crea el usuario en Firebase Auth usando una instancia de `FirebaseApp` secundaria y temporal, para que la sesión del admin que da de alta no se sustituya por la del empleado recién creado (Firebase inicia sesión automáticamente como cualquier usuario que acabas de crear con `createUserWithEmailAndPassword`).

### 5.8. Centros de Trabajo y verificación de ubicación — solo Grupo Albán (`centro_trabajo_service.dart`, `selector_centro_trabajo.dart`)
- Controlado por el flag `AppConfig.current.verificacionCentroTrabajo` (`true` solo en Grupo Albán). En Mecánicas Trébol esta funcionalidad no existe (empleados que trabajan cada día en un sitio distinto, sin centro fijo).
- Un centro de trabajo es `{nombre, direccion, lat, lon}`. Al crearlo desde el desplegable de Administración de Usuarios, la dirección se geocodifica automáticamente a coordenadas usando OpenStreetMap Nominatim (gratuito, sin API key) — solo se llama al crear un centro, nunca en cada fichaje.
- Cada empleado tiene un `centroTrabajoId` opcional (`users`). Al fichar, si tiene uno asignado, se calcula la distancia (`Geolocator.distanceBetween`) contra las coordenadas del centro y se guarda en el propio fichaje: `centroTrabajoId`, `dentroDelRadio` (bool), `distanciaMetros`. El radio de tolerancia es fijo, `200` metros para toda la app (constante `kRadioToleranciaMetros`).
- Si el empleado no tiene centro asignado (o el centro fue borrado), los tres campos quedan `null` — se interpreta como "➖ Sin verificar", nunca como "fuera de rango".
- La verificación es silenciosa: el empleado no ve nada especial al fichar. Solo el admin ve el resultado, en la lista de Administración de Fichajes y en las exportaciones PDF/Excel (sección 5.4).


## 6. Modelo de datos (Firestore)

### Colección `users`
| Campo | Tipo | Descripción |
|---|---|---|
| `uid` | string | UID de Firebase Auth (= id del documento) |
| `name` | string | Nombre para mostrar en la UI |
| `username` | string | Nombre técnico usado para reconstruir el email de login |
| `email` | string | Email ficticio interno (`usuario@fichaje.local`) |
| `isAdmin` | bool | Determina acceso al panel de administración |
| `apellido` | string (opcional) | Usado en Admin para mostrar nombre completo y en exportaciones |
| `centroTrabajoId` | string (opcional) | Solo Grupo Albán: referencia a `centros_trabajo/{id}`, o ausente si no asignado |
| `createdAt` | timestamp | Fecha de alta |

### Colección `fichajes`
| Campo | Tipo | Descripción |
|---|---|---|
| `userId` | string | UID del empleado que fichó |
| `name` | string | Nombre del empleado (redundante, para reportes rápidos) |
| `type` | string | `entrada` o `salida` |
| `timestamp` | timestamp (server) | Momento del fichaje |
| `lat` / `lon` | number | Coordenadas GPS del fichaje |
| `minutosTrabajados` | int (opcional) | Solo en `type: 'salida'`: minutos trabajados en ese turno (contra la última entrada, de cualquier fecha) |
| `horasTrabajadas` | string (opcional) | Solo en `type: 'salida'`: mismo valor en formato legible "Xh Ym" |
| `centroTrabajoId` | string (opcional) | Solo Grupo Albán: centro contra el que se verificó este fichaje |
| `dentroDelRadio` | bool (opcional) | Solo Grupo Albán: `true`/`false` si se pudo verificar, ausente/null si el empleado no tenía centro asignado |
| `distanciaMetros` | number (opcional) | Solo Grupo Albán: distancia calculada al centro asignado, en metros |

### Colección `centros_trabajo` (solo Grupo Albán)
| Campo | Tipo | Descripción |
|---|---|---|
| `nombre` | string | Nombre del centro (ej. "Oficina Central") |
| `direccion` | string | Dirección tal cual la escribió el admin |
| `lat` / `lon` | number | Coordenadas obtenidas por geocoding (OpenStreetMap Nominatim) a partir de `direccion` |
| `creadoPor` | string | UID del admin que lo creó |
| `creadoEn` | timestamp | Fecha de creación |

### Colección `conversaciones`
| Campo | Tipo | Descripción |
|---|---|---|
| `empleadoId` | string | UID del empleado dueño de la conversación |
| `empleadoNombre` | string | Redundante, para listar sin lookups extra |
| `tipo` | string | `observacion` (la inicia el empleado) o `aviso` (la inicia un admin) |
| `estado` | string | `abierta` o `cerrada` (solo relevante para `observacion`) |
| `ultimoMensajeTexto` / `ultimoMensajeTimestamp` | string / timestamp | Resumen para la lista |
| `creadoPor` | string | UID de quien creó la conversación |
| `noLeidoEmpleado` / `noLeidoAdmin` | bool | Estado de no-leído por rol (todos los admins comparten uno) |

### Subcolección `conversaciones/{id}/mensajes`
| Campo | Tipo | Descripción |
|---|---|---|
| `autorId` | string | UID de quien escribió el mensaje |
| `autorTipo` | string | `empleado` o `admin` |
| `texto` | string | Contenido del mensaje |
| `timestamp` | timestamp (server) | Momento del mensaje |
| `esSistema` | bool (opcional) | `true` para el mensaje automático de cierre |

ID de documento generado como `YYYYMMDD_HHmmss_<primeros 5 chars del UID>` para mantener orden visual y evitar colisiones.


## 7. Lógica de negocio destacable

- **Login sin email real**: el usuario solo escribe un "nombre"; la app construye internamente `nombreNormalizado@fichaje.local` y usa eso contra Firebase Auth. El usuario nunca ve ni necesita un email real.
- **Turno abierto/cerrado basado en el último fichaje, no en el día de calendario**: si el último fichaje es una entrada, el turno está abierto (se puede fichar salida, venga de cuando venga, incluso cruzando la medianoche); si es una salida (o no hay ninguno), está cerrado. Volver a fichar una entrada con el turno abierto, o una salida con el turno recién cerrado, pide confirmación explícita para sobrescribir.
- **Bloqueo por GPS**: no se puede fichar si el GPS está desactivado o sin permisos concedidos.
- **Cálculo de estado del turno**: se pide directamente a Firestore el fichaje más reciente del usuario (`orderBy(timestamp desc).limit(1)`), con índices compuestos creados en ambos proyectos de Firebase para soportarlo.
- **Purga automática**: los fichajes de hace más de 2 meses (se conservan el mes actual y los 2 anteriores, 3 meses en total) se eliminan de Firestore automáticamente. Se dispara desde `home_page.dart` en cuanto se detecta que el usuario logueado es admin (no solo al entrar al Panel de Admin), para que se ejecute con más frecuencia. Ese tercer mes (el que ya no aparece en el Historial del empleado, que solo llega a 2 meses) es a propósito un mes de margen para que el admin pueda exportarlo antes de que se borre — no hay backup aparte; una vez borrado, se pierde salvo que se haya exportado antes.


## 8. Branding por cliente

Centralizado en `lib/src/config/app_config.dart`: cada cliente define un único bloque de valores (`AppConfig`), en vez de repetir constantes por archivo como antes de la migración a flavors.

| | Mecánicas Trébol ("My Trébol") | Grupo Albán |
|---|---|---|
| Color primario | `#01BFA6` (teal) | `#004CAA` (azul oscuro) |
| Color secundario | `#024941` (verde oscuro) | Blanco |
| Color de acento | — | `#FFDE59` (amarillo, uso muy puntual como 3er color — el peso visual principal debe ir en azul y blanco) |
| Nombre mostrado | "My Trébol" | Grupo Albán |
| Logo | `assets/flavors/trebol/logo.jpeg` | `assets/flavors/grupoalban/logo.png` (con `logo_texto.png` disponible para uso futuro, ej. splash screen) |


