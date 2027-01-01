# Inventario UA

Aplicación Android para consultar y registrar los equipos de cómputo del almacén de la **Universidad Autónoma del Perú (UAP)**. Reemplaza el control manual en hojas de cálculo con una app que escanea códigos de barras y códigos patrimoniales con OCR, indica si un equipo está operativo o dado de baja (RAE) y registra altas en un Kardex.

![Kotlin](https://img.shields.io/badge/Kotlin-2.2-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%2B%20Edge%20Functions-3ECF8E?logo=supabase&logoColor=white)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)

## Funcionalidades

- **Acceso institucional:** inicio de sesión con Google Workspace o correo `@autonoma.pe` y contraseña mediante Supabase Auth. La sesión se restaura al abrir la app.
- **Escaneo híbrido con la cámara:** lee códigos de barras (ML Kit Barcode) y, en paralelo, código patrimonial o número de serie por OCR (ML Kit Text Recognition) sobre fotogramas a 1080p. Linterna, vibración y botón para forzar una lectura OCR.
- **Cola de búsquedas:** una consulta a la vez, sin cancelar detecciones previas, con anti-rebote por código repetido y memoria de resultados para evitar consultas duplicadas.
- **Resultado inmediato:** tarjetas compactas con badge **OPERATIVO** o **RAE** (RAE siempre tiene prioridad) y hoja de detalle con serie completa, categoría, ubicación y datos propios de cada tipo de equipo.
- **Alta de equipos:** formulario único con validaciones en cliente y servidor, normalización de datos, detección de duplicados (HTTP 409) y registro del movimiento `ALTA_REGULARIZACION` en el Kardex.
- **Manejo seguro de errores:** los mensajes de servidor se traducen a avisos claros sin exponer tokens ni cabeceras de la petición.

## Arquitectura

```text
app/src/main/java/pe/edu/uap/inventario/
├── MainActivity.kt              # Navegación y pantalla principal
├── data/
│   ├── model/                   # Equipo, detalle y RegistroEquipo
│   ├── remote/                  # SupabaseClientProvider (Auth + Functions)
│   └── repository/              # AuthRepository y AssetRepository
└── ui/
    ├── login/                   # LoginScreen, LoginViewModel y estado
    ├── escaneo/                 # CameraX + barcode + OCR (CamaraPreview)
    ├── busqueda/                # Cola de búsquedas y estado de resultados
    ├── alta/                    # Formulario de alta de equipos
    └── theme/                   # Tema Material 3
supabase/functions/
├── buscar-equipo/               # Consulta de equipos (JWT + dominio)
└── registrar-equipo/            # Alta de equipos + escritura en Kardex
```

- **App:** Kotlin 2.2, Jetpack Compose (Material 3), MVVM con `ViewModel` + `StateFlow`, CameraX, ML Kit y `supabase-kt` (Auth y Functions) sobre Ktor.
- **Backend:** Supabase Edge Functions (Deno) protegen el acceso con JWT y validan que el correo pertenezca al dominio institucional. Las funciones leen y escriben en las hojas de inventario y Kardex mediante una cuenta de servicio de Google Sheets API.
- **Fuentes de datos intercambiables:** la interfaz de usuario solo depende de `AssetRepository` y `AuthRepository`; la fuente actual (Google Sheets) puede migrarse a PostgreSQL/Supabase sin reescribir las pantallas.

## Stack

- **Lenguaje:** Kotlin 2.2
- **UI:** Jetpack Compose + Material 3
- **Cámara y visión:** CameraX, ML Kit Barcode Scanning, ML Kit Text Recognition
- **Backend:** Supabase Auth + Edge Functions (Deno), Google Sheets API
- **SDK:** `minSdk 26`, `compileSdk` / `targetSdk 37`, Gradle Kotlin DSL

## Configuración local

1. Clona el repositorio y abre el proyecto en Android Studio (o crea `local.properties` en la raíz):

   ```properties
   sdk.dir=C:\\ruta\\a\\Android\\Sdk
   SUPABASE_URL=https://<tu-proyecto>.supabase.co
   SUPABASE_ANON_KEY=<anon-key>
   GOOGLE_WEB_CLIENT_ID=<client-id-de-oauth-web>
   ```

   `local.properties` está ignorado por Git: nunca subas estas credenciales.

2. Compila la app en depuración:

   ```bash
   ./gradlew :app:assembleDebug
   ```

3. Para desplegar las funciones (requiere Supabase CLI y credenciales del proyecto; no se incluyen en el repositorio):

   ```bash
   supabase functions deploy buscar-equipo
   supabase functions deploy registrar-equipo
   ```

## Estado del proyecto

- **Implementado y probado en dispositivo real:** login institucional, búsqueda manual y por cámara (código de barras + OCR), detalle de equipo con estado OPERATIVO/RAE y alta de equipos con registro en Kardex.
- **En hoja de ruta:** ampliar el Kardex (ingreso, entrega, cambio, repotenciación, baja a RAE y reactivación), roles y permisos (RBAC), caché offline con Room + WorkManager, migración de la fuente de datos a PostgreSQL/Supabase e indicadores para reportes.

## Seguridad

- Las Edge Functions exigen un usuario autenticado con correo `@autonoma.pe`; las peticiones anónimas se rechazan con `401`.
- Los datos del usuario que firma un movimiento se toman del token en el servidor, nunca del formulario.
- Las claves de servicio y las credenciales de Google quedan fuera del repositorio.
