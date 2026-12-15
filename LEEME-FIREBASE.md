# Masajes CDMX · Cómo conectar Firebase (paso a paso)

Mientras no hagas esto, la app funciona en **modo demostración** (se ve todo, pero nada se guarda de verdad).
Son unos 15 minutos. Hazlo desde la **computadora**, con la misma cuenta de Google que usas para Firebase.

> **Consejo importante:** crea un proyecto Firebase **NUEVO** solo para esta app. Así no tocas las fotos y videos
> de tus menús digitales ni de Tecno Avanz, y no se mezclan las reglas.

## 1. Crear el proyecto
1. Entra a https://console.firebase.google.com
2. **Agregar proyecto** → nombre: `masajes-cdmx` → Continuar.
3. Desactiva Google Analytics (no lo necesitas) → **Crear proyecto**.

## 2. Activar las cuentas (Authentication)
1. Menú izquierdo → **Compilación → Authentication** → **Comenzar**.
2. Pestaña **Sign-in method** → **Correo electrónico/contraseña** → activa la primera opción → **Guardar**.

## 3. Crear la base de datos (Firestore)
1. **Compilación → Firestore Database** → **Crear base de datos**.
2. Ubicación: la que sugiera (por ejemplo `nam5`) → **Siguiente**.
3. Elige **Iniciar en modo de producción** → **Crear**.
4. Pestaña **Reglas** → borra todo lo que hay → pega **todo** el contenido del archivo `firestore.rules` → **Publicar**.

## 4. Activar el almacenamiento de fotos (Storage)
1. **Compilación → Storage** → **Comenzar**. Es posible que te pida pasar al plan **Blaze** (pago por uso).
   Tiene cuota gratis; para una app pequeña el costo suele ser cero o muy bajo. Si lo activas, en
   *Uso y facturación* pon una **alerta de presupuesto** (por ejemplo, $5 USD) para estar tranquilo.
2. Ubicación: la misma que en Firestore → **Listo**.
3. Pestaña **Reglas** → borra todo → pega el contenido de `storage.rules` → **Publicar**.

## 5. Copiar los datos de conexión
1. Rueda de engranaje (arriba a la izquierda) → **Configuración del proyecto**.
2. Baja a **Tus apps** → botón **</>** (web) → nombre `masajes-cdmx-web` → **Registrar app**
   (NO marques "Firebase Hosting").
3. Te muestra un bloque `const firebaseConfig = { ... }`. Copia los 6 valores
   (`apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`).
4. Abre el archivo **`firebase-config.js`** y pégalos en su lugar (entre comillas). Guarda.

> Esos datos **no son secretos**: cualquiera puede verlos en una página web. Lo que protege tu información
> son las reglas del paso 3 y 4.

## 6. Permitir tu dirección de internet
1. **Authentication → Configuración → Dominios autorizados** → **Agregar dominio**.
2. Escribe tu dirección de Vercel, por ejemplo `masajes-cdmx.vercel.app` (sin https://).

## 7. Subir a GitHub / Vercel
Sube **todos** los archivos de la carpeta a un repositorio (`index.html`, `app.js`, `firebase-config.js`, `sw.js`,
`manifest.webmanifest`, `privacidad.html` y la carpeta `icons`). Los archivos `.rules` y este `.md` no hacen falta en el repositorio.
Conéctalo a Vercel y te dará la dirección.

## 8. Crear tu cuenta y tu perfil
1. Abre tu página → **Soy Masajista** → **Crear cuenta** con tu correo.
2. Llena tu perfil (nombre, WhatsApp, alcaldía, descripción, servicios, foto de perfil y foto de cuerpo completo) → **Guardar y enviar a revisión**.

## 9. Hacerte administrador (solo una vez)
1. En Firebase: **Authentication → Usuarios**. Copia tu **UID** (el código largo junto a tu correo).
2. **Firestore Database → Datos → Iniciar colección**: ID de la colección: `admins`.
3. ID del documento: pega tu **UID**. Campo: `activo` · Tipo: `boolean` · Valor: `true` → **Guardar**.
4. Vuelve a la app, cierra sesión y entra otra vez. En **Soy Masajista** verás **Abrir panel de administrador**.

## 10. Aprobar tu perfil
Panel de administrador → **Pendientes** → tu perfil → **Aprobar** → y si quieres que salga arriba, **Destacar**.
Ya aparece en el catálogo.

---

### Cómo funciona el día a día
- Cada masajista nuevo crea su cuenta y su perfil. Te aparece en **Pendientes**.
- Tú revisas fotos y datos y tocas **Aprobar** o **Rechazar**. Si edita su perfil, vuelve a **Pendientes**.
- Puedes **Bloquear** una cuenta, **Editar** o **Eliminar** un perfil desde el mismo panel.

### Si algo falla
- *"Sin permiso para esta acción"*: revisa que pegaste bien las reglas (pasos 3 y 4) y que tu documento `admins` tiene tu UID.
- *No sube la foto*: revisa que Storage esté activado y con las reglas publicadas.
- *Sigue diciendo "Modo demostración"*: `firebase-config.js` todavía tiene "PEGA_AQUI" o no se subió a GitHub.
- Manda una captura del error y lo resolvemos.
