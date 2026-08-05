# App de Fichajes. —

App móvil multiplataforma (Android / iOS) de fichaje laboral con validación por geolocalización, construida en **Flutter** con **Firebase** (Authentication + Firestore + Storage) como único backend.

- Fichajes en tiempo real, personalizada para el cliente.
- Con Página Web de enlace-descarga de la APP, con seguridad y LOGIN.
- Colores coorporativos de la empresa, saludo personalizado por nombre de usuario.
- Menú con las funciones: Historial de fichajes, Mensajes y Archivos.
- Panel de administración con las funciones: Admin de Fichajes y Admin de Usuarios.
- Sitema de fichaje legal. Cumpliendo con la normativa (Art 34.9) del Estatuto de los trabajadores y la Inspección de trabajo.

Vídeos de demostración: 
- https://www.youtube.com/watch?v=EVT25DAYsqg&t=1s
- https://youtu.be/IXYKKnnJwiU

Actualmente en uso por dos empresas: **Mecánicas Trébol S.L.** y **Grupo Albán**.

## Arquitectura: una app, varios clientes (multi-tenant)

En vez de mantener una copia del proyecto por cliente, la app usa **Flutter Flavors**: un único código fuente compartido, con un punto de entrada por cliente que arranca la misma app con su propia identidad visual (logo, colores, nombre) y su propio proyecto Firebase — datos completamente aislados entre empresas, aunque compartan toda la lógica de negocio. Un bugfix o una funcionalidad nueva se escribe una vez y llega a todos los clientes.

## Stack técnico

- **Flutter / Dart** — Android e iOS desde una única base de código.
- **Firebase Authentication** — login por credenciales propias de cada empleado.
- **Cloud Firestore** — base de datos en tiempo real, con reglas de seguridad del lado del servidor que controlan qué puede leer/escribir cada rol.
- **Firebase Storage** — documentos y nóminas en PDF.
- **Geolocalización** (`geolocator`) — validación de ubicación al fichar.
- Exportación de informes a **PDF** y **Excel**.

## Funcionalidades principales

**Empleado**
- Fichar entrada y salida, con la hora registrada automáticamente y validación de ubicación.
- Consultar su propio historial de fichajes.
- Descargar sus nóminas desde el móvil.
- Enviar observaciones al administrador y recibir avisos, dentro de la propia app (mensajería interna con estado de leído/no leído).

**Administrador**
- Panel en tiempo real con los fichajes de toda la plantilla, filtrable por empleado y por mes.
- Exportación de informes a PDF/Excel para nóminas o auditorías.
- Alta y edición de empleados desde la propia app.
- Envío de avisos a uno, varios o todos los empleados; gestión de las observaciones recibidas.
- Subida de nóminas y otros documentos.

**Diseño técnico destacable**
- Estado del turno (entrada/salida) calculado a partir del último fichaje real, no del día de calendario — soporta turnos que cruzan la medianoche.
- Purga automática de fichajes antiguos para mantener la base de datos ligera, con margen de un mes extra para poder exportarlos antes de que se borren.
- Manejo explícito de errores de conexión: si falla el fichaje por falta de cobertura, la app lo detecta y avisa en vez de dejar la acción colgada o fallar en silencio.
- Reglas de seguridad de Firestore evaluadas en el servidor en cada operación (no solo validación en el cliente), con aislamiento total de datos entre clientes.
