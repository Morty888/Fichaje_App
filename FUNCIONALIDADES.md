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

> Nota de estado: a fecha de este documento, la migración a flavors está en fase de planificación/implementación — el código todavía vive en un único flavor implícito (el de Trébol). Las secciones siguientes describen la lógica compartida (válida para todos los clientes) y señalan qué es específico de cada marca.

## 3. Stack técnico

| Componente | Tecnología |
|---|---|
| Framework | Flutter (Dart), SDK ^3.9.2 |
| Backend | Firebase (sin servidor propio) |
| Autenticación | Firebase Auth (email/password) |
| Base de datos | Cloud Firestore (NoSQL) |
| Geolocalización | paquete `geolocator` |
| Notificaciones | `flutter_local_notifications` + `timezone` |
| Exportación | `pdf` + `printing` (PDF), `excel` (Excel), `csv` (sin uso activo actualmente) |
| Compartir | `share_plus` (Email, WhatsApp, etc. vía hoja de compartir del sistema) |
| Estado | `provider` (declarado, uso mínimo actual) |
| Persistencia local | `shared_preferences` (declarado) |
| Iconos de la app | `flutter_launcher_icons` |

Plataformas con carpeta generada: Android, iOS, web, Windows, Linux, macOS — pero el foco real de uso es **Android e iOS**.

## 4. Estructura de carpetas

**Estado actual** (antes de migrar a flavors — un único flavor implícito de Trébol):

```
lib/
  main.dart                          Punto de entrada: init Firebase, notificaciones, tema global, rutas
  src/
    pages/
      login_page.dart                Pantalla de login
      home_page.dart                 Pantalla principal (fichar entrada/salida)
      history_page.dart              Historial de fichajes del usuario (mes actual)
      admin_page.dart                Panel de administración (todos los empleados + export)
    services/
      auth_service.dart              Login/registro/roles contra Firebase Auth + Firestore
      fichaje_service.dart           Lógica de fichar, GPS, consulta y limpieza de fichajes
      notification_service.dart      Notificaciones locales diarias

assets/images/
  LOGO.jpeg, logo2.png                Logo actual (Trébol) y logo para el icono de la app

brand_Grupo Albán/
  logo.png, logo_G-Alban.png          Logos de Grupo Albán entregados por el cliente (almacenamiento
                                       temporal, pendientes de mover a la estructura de assets por flavor)
```

**Estructura planificada** (tras migrar a flavors):

```
lib/
  main.dart                          Bootstrap compartido (recibe un AppConfig)
  main_trebol.dart                   Entry point del flavor Trébol
  main_grupoalban.dart               Entry point del flavor Grupo Albán
  src/
    config/
      app_config.dart                Clase AppConfig: nombre, colores, rutas de logo por cliente
    pages/ ...                       (sin cambios de lógica, leen de AppConfig en vez de hardcodear)
    services/ ...                    (sin cambios)

assets/flavors/
  trebol/        ...
  grupoalban/    ...

android/app/src/
  trebol/google-services.json
  grupoalban/google-services.json
```

No existe archivo `firestore.rules` ni `firebase.json` versionado en el repo: las reglas de seguridad de Firestore se gestionan solo desde la consola de Firebase, y serán independientes por cada proyecto Firebase de cliente.

## 5. Módulos / Pantallas

Comunes a todos los clientes/flavors — solo cambia la marca (logo, colores, nombre), no el comportamiento.

### 5.1. Login (`login_page.dart`)
- Campos: **Nombre** y **Contraseña** (no email).
- Formato de usuario esperado: inicial del nombre + apellido (ej. `jgarcia`).
- Formato de contraseña esperado: DNI + letra + `!` (ej. `12345678X!`).
- El registro de nuevos usuarios lo gestiona el administrador (no hay auto-registro visible en la UI actual, aunque `AuthService.registerUser` existe).
- Tras login correcto, navega a `/home`.
- Botón de salir de la app con diálogo de confirmación.

### 5.2. Home / Panel de fichaje (`home_page.dart`)
- Saludo personalizado con el nombre del usuario (leído de Firestore).
- Muestra el estado del día: hora de **Entrada** y hora de **Salida** (o "Sin fichar").
- Botón **Registrar entrada** (deshabilitado si ya hay salida registrada) y **Registrar salida**.
- Si ya existe un fichaje del mismo tipo ese día, pide confirmación antes de sobrescribirlo.
- Al fichar, valida que el GPS esté activo y con permisos concedidos; si no, bloquea el fichaje con un mensaje.
- Guarda cada fichaje en Firestore con: `userId`, `name`, `type` (`entrada`/`salida`), `timestamp` (server timestamp), `lat`, `lon`.
- Programa una notificación local diaria a las **9:00** recordando fichar.
- Accesos directos en la barra superior: Historial, y Admin (solo visible si el usuario es administrador).

### 5.3. Historial (`history_page.dart`)
- Lista los fichajes del propio usuario (filtrado por `userId`).
- Solo muestra los del **mes en curso** (desde el día 1), máximo 50 registros.
- Ordenado del más reciente al más antiguo.
- El histórico completo (meses anteriores) no se borra de Firestore, solo deja de mostrarse en esta pantalla por rendimiento.

### 5.4. Panel de Administración (`admin_page.dart`)
- Solo accesible a usuarios con `isAdmin: true` en Firestore.
- Lista en tiempo real de fichajes de **todos** los empleados.
- Filtro por empleado (dropdown con todos los usuarios).
- **Exportar a PDF**: informe con tabla (usuario, tipo, fecha, hora, coordenadas), cabecera/pie con fecha de generación y filtro aplicado; se comparte vía hoja de compartir del sistema (Email, WhatsApp, etc.).
- **Exportar a Excel**: mismo contenido en `.xlsx` con estilos (cabecera coloreada), también compartible.
- Al entrar en esta pantalla se ejecuta en segundo plano una limpieza automática: se **borran de Firestore** los fichajes anteriores al mes pasado (se conservan el mes actual y el anterior).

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
| `createdAt` | timestamp | Fecha de alta |

### Colección `fichajes`
| Campo | Tipo | Descripción |
|---|---|---|
| `userId` | string | UID del empleado que fichó |
| `name` | string | Nombre del empleado (redundante, para reportes rápidos) |
| `type` | string | `entrada` o `salida` |
| `timestamp` | timestamp (server) | Momento del fichaje |
| `lat` / `lon` | number | Coordenadas GPS del fichaje |

ID de documento generado como `YYYYMMDD_HHmmss_<primeros 5 chars del UID>` para mantener orden visual y evitar colisiones.

## 7. Lógica de negocio destacable

- **Login sin email real**: el usuario solo escribe un "nombre"; la app construye internamente `nombreNormalizado@fichaje.local` y usa eso contra Firebase Auth. El usuario nunca ve ni necesita un email real.
- **Un fichaje de entrada y uno de salida por día**: si se repite, se pide confirmación explícita para sobrescribir.
- **Bloqueo por GPS**: no se puede fichar si el GPS está desactivado o sin permisos concedidos.
- **Cálculo de estado del día "en memoria"**: se traen todos los fichajes del usuario y se filtra/ordena en el cliente (evita necesitar índices compuestos en Firestore).
- **Purga automática**: los fichajes de hace más de un mes se eliminan de Firestore automáticamente al abrir el panel de Admin (no hay backup aparte; una vez borrado, se pierde salvo que se haya exportado antes).

## 8. Branding por cliente

Hoy repetido como constantes locales en **5 archivos distintos** (`main.dart`, `login_page.dart`, `home_page.dart`, `admin_page.dart`, `history_page.dart`), sin un `AppTheme`/`AppConfig` único. Con la migración a flavors, esto se centraliza en `lib/src/config/app_config.dart` y cada cliente define un único bloque de valores:

| | Mecánicas Trébol ("My Trébol") | Grupo Albán |
|---|---|---|
| Color primario | `#01BFA6` (teal) | `#004CAA` (azul oscuro) |
| Color secundario | `#024941` (verde oscuro) | Blanco |
| Color de acento | — | `#FFDE59` (amarillo, uso muy puntual como 3er color — el peso visual principal debe ir en azul y blanco) |
| Nombre mostrado | "My Trébol" | Grupo Albán |
| Logo | `assets/images/logo.jpeg` | `brand_Grupo Albán/logo.png` (solo icono) y `logo_G-Alban.png` (icono + texto) — pendiente de mover a `assets/flavors/grupoalban/` |

## 9. Estado de la migración y puntos pendientes

- Migración a flavors: **en curso** — ver plan de implementación asociado a este documento.
- `applicationId` (Android) y bundle id (iOS) del flavor Trébol siguen siendo el placeholder `com.example.fichaje_app2` / `com.example.fichajeApp2` — se mantienen tal cual (no se pueden cambiar sin romper la app ya instalada). El flavor Grupo Albán necesita un id propio nuevo, aún por confirmar.
- No existe `GoogleService-Info.plist` (Firebase para iOS) en el repo — iOS no está conectado a Firebase todavía para ningún cliente.
- El asset real se llama `LOGO.jpeg` (mayúsculas) pero el código pide `logo.jpeg`; funciona por casualidad en sistemas de archivos insensibles a mayúsculas (Windows) pero es frágil para builds reales (Android/iOS son sensibles a mayúsculas). Se corrige al reorganizar los assets por flavor.
- No hay `firestore.rules` versionado; las reglas de seguridad viven solo en la consola de Firebase de cada proyecto. Grupo Albán tendrá su propio proyecto Firebase independiente del de Trébol (aislamiento total de datos entre empresas).
