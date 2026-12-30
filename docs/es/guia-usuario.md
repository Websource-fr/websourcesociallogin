# Websource Social Login: guía de usuario

Versión 1.0.0: módulo PrestaShop gratuito, licencia AFL-3.0, por [Websource](https://websource.fr).

## 1. Descripción general

**Websource Social Login** permite a tus clientes iniciar sesión y crear su cuenta con un solo clic usando **Google, Facebook, X (Twitter), LinkedIn, Microsoft, Apple y GitHub**.

- Inicio de sesión **y registro automático**: la cuenta de cliente se crea a partir del perfil de la red (ID, nombre, apellidos, correo electrónico).
- Sin librería externa: cURL y PHP nativo (OAuth 2.0 / OpenID Connect, PKCE, validación del id_token).
- **Protección contra el robo de cuenta**: las cuentas nunca se fusionan automáticamente; un correo que la red no ha verificado se confirma mediante un enlace.
- Una tarjeta de configuración por red con una **guía paso a paso** integrada (inglés y francés), la URL de retorno para copiar y una prueba de configuración.
- Botones personalizables (3 estilos, cuadrícula de iconos, colores, formas) que se muestran donde quieras: inicio de sesión, registro, pago, cabecera, lista de deseos.
- RGPD: datos mínimos, exportados y borrados junto con la cuenta del cliente.

![Pantalla de configuración: redes y URL de retorno](../img/bo-en-overview.png)

### Cómo funciona un inicio de sesión

1. El cliente hace clic en «Continuar con Google» (u otra red).
2. Al regresar de la red:
    - cuenta social ya vinculada: el cliente **inicia sesión**;
    - correo **verificado** y cliente existente: el cliente **introduce su contraseña** para vincular ambas cuentas (nunca se fusionan automáticamente);
    - correo verificado y desconocido: **se crea el cliente** (contraseña aleatoria robusta, grupo predeterminado, newsletter y ofertas de socios desmarcadas) y se inicia sesión;
    - correo **sin verificar** (p. ej. Microsoft) o **ausente** (p. ej. X): el cliente introduce un correo y recibe un **enlace de confirmación** (válido 1 hora, para abrir en el mismo navegador).
3. En «Mi cuenta > Conexiones sociales» el cliente vincula o desvincula una red.

## 2. Requisitos

| Elemento | Requisito |
|---|---|
| PrestaShop | 8.x (compatible desde 1.7.7) |
| PHP | 7.3 o superior (extensiones `curl`, `json`, `openssl`) |
| HTTPS | **obligatorio**: las redes rechazan una URL de retorno `http://` (Parámetros de la tienda > Tráfico y SEO > Activar SSL en todas las páginas) |
| Cuentas de desarrollador | una cuenta gratuita en cada red que actives |
| Cortafuegos | tu servidor debe poder alcanzar las redes por HTTPS saliente (cURL) |

No tienes que activar las siete redes: activa las que usen tus clientes.

## 3. Instalación

### Desde el zip (recomendado)

1. Descarga `websourcesociallogin-1.0.0.zip` (página del módulo en [websource.fr](https://websource.fr) o «Releases» del repositorio). Para comprobarlo, compara con el SHA-256 publicado: `sha256sum websourcesociallogin-1.0.0.zip`.
2. Panel de administración > **Módulos > Gestor de módulos > Subir un módulo**, elige el zip.
3. Haz clic en **Configurar** cuando termine la instalación.

### Desde GitHub

```bash
cd modules/
git clone https://github.com/Websource-fr/websourcesociallogin.git
cd ..
php bin/console prestashop:module install websourcesociallogin
```

El repositorio también contiene `docs/` y `tests/` (no necesarios en producción). La carpeta `vendor/` viene incluida: no hace falta ningún comando de Composer.

### Actualización

Sustituye la carpeta del módulo (o sube el nuevo zip): PrestaShop ejecuta los scripts de actualización. Tus ajustes se conservan.

## 4. Configuración general

Panel de administración > Módulos > Websource Social Login > **Configurar**. La pantalla tiene cuatro partes: **Redes**, **Aspecto y ubicaciones**, **Textos y RGPD**, **Ayuda**. Los ajustes son **por tienda** (multitienda: elige el contexto de tienda).

Por cada red (ver la sección 5):

| Campo | Función |
|---|---|
| Activar | interruptor de la red |
| Client ID / Client Secret | los facilita la red; el secreto se **cifra** en la base de datos y nunca se reenvía a la página («•••• guardado»); si se deja vacío, se conserva |
| Ámbitos solicitados | permisos solicitados; el valor predeterminado vale para casi todos los casos |
| Posición | orden de visualización (1 = primero) |
| URL de retorno | dirección exacta que pegar en la red, con botón **Copiar** |
| Probar la configuración | comprueba los campos rellenados, la URL de retorno https, los ámbitos y la activación |
| Estado | *Activa*, *Configurada*, *Incompleta*, *Sin configurar* |

**Una red solo se muestra en la tienda cuando está activada Y completa.**

![Tarjeta de red y guía paso a paso de Google](../img/bo-en-google-guide.png)

## 5. Guías por red

Principio común: (1) crea una aplicación en la red, (2) registra allí la **URL de retorno** que muestra el módulo (es específica de tu tienda; en los ejemplos siguientes: `https://your-shop.example/en/module/websourcesociallogin/callback`), (3) copia el ID y el secreto en el módulo, (4) activa, guarda, prueba, (5) **publica la aplicación** en la red: mientras esté en modo de prueba o desarrollo, solo podrán iniciar sesión tus cuentas de prueba.

Estas guías son las de la pantalla de configuración (pestaña Redes, «Guía paso a paso»), que muestran tu propia URL de retorno con un botón Copiar. Las interfaces de las redes cambian: si algo no coincide, guíate por los títulos de los pasos y por los enlaces oficiales.


### 1. Google

Google usa OpenID Connect: el módulo valida la firma del id_token y solo acepta el correo si Google lo ha verificado. Calcula unos 10 minutos. Sin coste.

- **Consola** : [Google Cloud Console](https://console.cloud.google.com/apis/credentials)
- **URL de retorno a registrar** : `https://your-shop.example/en/module/websourcesociallogin/callback`

#### Paso 1. Crea (o selecciona) un proyecto de Google Cloud

*Dónde : console.cloud.google.com > selector de proyectos (barra superior) > Nuevo proyecto*

Inicia sesión con la cuenta de Google de tu empresa. Haz clic en el selector de proyectos y luego en **Nuevo proyecto**. Ponle el nombre de tu tienda y confirma.

#### Paso 2. Configura la pantalla de consentimiento de OAuth

*Dónde : Menú ☰ > APIs y servicios > Pantalla de consentimiento de OAuth (o «Google Auth Platform > Branding»)*

Es la ventana que ven tus clientes al iniciar sesión. Elige el tipo de usuario **Externo**.

| Campos a rellenar | |
|---|---|
| Nombre de la aplicación | el nombre de tu tienda |
| Correo de asistencia al usuario | una dirección que leas de verdad |
| Dominios autorizados | your-shop.example |
| Enlace a la política de privacidad | https://your-shop.example/ (tu página de «política de privacidad») |
| Datos de contacto del desarrollador | tu correo electrónico |

#### Paso 3. Declara los permisos (ámbitos)

*Dónde : Pantalla de consentimiento > Acceso a datos (Ámbitos) > Añadir o eliminar ámbitos*

Añade solo los tres ámbitos «no sensibles»: `openid`, `.../auth/userinfo.email` y `.../auth/userinfo.profile`. No activan una revisión exhaustiva por parte de Google.

#### Paso 4. Crea el ID de cliente de OAuth

*Dónde : Menú ☰ > APIs y servicios > Credenciales > + Crear credenciales > ID de cliente de OAuth*

Tipo de aplicación: **Aplicación web**. En **URIs de redireccionamiento autorizados**, pega la dirección de abajo exactamente (https, sin espacios, sin «/» final de más).

| Campos a rellenar | |
|---|---|
| Tipo de aplicación | Aplicación web |
| Nombre | Inicio de sesión de la tienda |
| Orígenes de JavaScript autorizados | déjalo vacío (no es necesario) |
| URIs de redireccionamiento autorizados | `https://your-shop.example/en/module/websourcesociallogin/callback` |

#### Paso 5. Copia el ID de cliente y el secreto de cliente en el módulo

*Dónde : cuadro «Cliente de OAuth creado» > ID de cliente + Secreto de cliente*

Copia el **ID de cliente** (termina en `.apps.googleusercontent.com`) y el **Secreto de cliente**, pégalos en los campos de este módulo, activa Google y guarda. Después, el secreto ya no se muestra en claro.

#### Paso 6. Pasa a producción

*Dónde : Pantalla de consentimiento > Estado de publicación > Publicar aplicación*

Mientras la aplicación esté en **Prueba**, solo pueden iniciar sesión los «usuarios de prueba» que indiques (100 como máximo) y su autorización caduca a los 7 días. Haz clic en **Publicar aplicación** (estado «En producción»). Con solo los ámbitos no sensibles anteriores, no se exige verificación por parte de Google.

**Permisos (ámbitos)** : Ámbitos solicitados: `. El módulo recibe: identificador de Google (sub), correo electrónico, estado de verificación del correo, nombre y apellidos. Nada más.

**Errores frecuentes**

- **Error 400: redirect_uri_mismatch** : La URI de redireccionamiento introducida en Google no es estrictamente idéntica a `https://your-shop.example/en/module/websourcesociallogin/callback`. Comprueba el https, el nombre de dominio (con o sin www) y cualquier «/» final de más. Los cambios pueden tardar unos minutos en surtir efecto.
- **Error 403: access_denied / «App has not completed the Google verification process»** : La aplicación sigue en modo Prueba y tu cuenta no está entre los usuarios de prueba: añádela o publica la aplicación (paso 6).
- **Error 401: invalid_client** : El ID de cliente o el secreto de cliente son incorrectos o se han regenerado. Vuelve a pegarlos desde la página Credenciales.
- **«Google hasn't verified this app»** : Es de esperar si solicitas ámbitos sensibles. Quédate con los tres ámbitos del paso 3.
- **Error 400: invalid_request («Google policies prohibit...»)** : Una URI de redireccionamiento no es https, o el dominio no está declarado en la pantalla de consentimiento.

**Enlaces oficiales** : [Consola de credenciales de Google](https://console.cloud.google.com/apis/credentials) · [Documentación de Google OpenID Connect](https://developers.google.com/identity/openid-connect/openid-connect)


### 2. Facebook

Facebook Login (Meta). Los permisos `public_profile` y `email` se conceden de forma predeterminada, sin revisión de la aplicación. Calcula unos 15 minutos. Gratis.

- **Consola** : [Meta for Developers](https://developers.facebook.com/apps/)
- **URL de retorno a registrar** : `https://your-shop.example/en/module/websourcesociallogin/callback`

#### Paso 1. Crea una aplicación de Meta

*Dónde : developers.facebook.com > Mis apps > Crear app*

Inicia sesión con una cuenta de Facebook (que pasa a ser «cuenta de desarrollador»). Haz clic en **Crear app**, introduce el nombre de tu tienda y tu correo electrónico. Para el caso de uso, elige **Autenticar y solicitar datos de usuarios con Facebook Login**. Tipo de app: «Consumidor» u «Otro», según el asistente.

#### Paso 2. Rellena la información básica

*Dónde : Configuración de la app > Básica*

Rellena lo necesario para pasar a Live y luego copia el **ID de la app** y el **Secreto de la app** (botón «Mostrar», te pedirá tu contraseña de Facebook).

| Campos a rellenar | |
|---|---|
| Dominios de la app | your-shop.example |
| URL de la política de privacidad | tu página de política de privacidad (obligatoria) |
| URL de los términos del servicio | tu página de términos y condiciones (recomendada) |
| Icono de la app (1024 x 1024) | tu logotipo |
| Categoría | Compras / Comercio |

#### Paso 3. Configura Facebook Login

*Dónde : Panel > Casos de uso > Facebook Login > Personalizar > Configuración (o Productos > Facebook Login > Configuración)*

Activa **Client OAuth login** y **Web OAuth login**, **Enforce HTTPS** y **Strict Mode** para las URIs de redireccionamiento, y pega la dirección de abajo.

| Campos a rellenar | |
|---|---|
| URIs de redireccionamiento de OAuth válidas | `https://your-shop.example/en/module/websourcesociallogin/callback` |

#### Paso 4. Comprueba los permisos

*Dónde : Casos de uso > Facebook Login > Permisos y funciones*

Asegúrate de que `public_profile` y `email` están en «Acceso estándar» (lo están de forma predeterminada). Para estos dos no se necesita revisión de la aplicación.

#### Paso 5. Pega el ID y el secreto en el módulo

*Dónde : Este módulo > Facebook*

ID de la app = «Client ID», Secreto de la app = «Client Secret». Activa Facebook y guarda.

#### Paso 6. Pon la aplicación en modo Live

*Dónde : Franja superior del panel > «Modo de la app»: Desarrollo → Live*

En modo **Desarrollo**, solo pueden iniciar sesión los administradores, desarrolladores y probadores de la app. Pasa a **Live** una vez rellenadas la política de privacidad y la categoría. La «verificación de empresa» solo es necesaria para acceso avanzado, no para public_profile + email.

**Permisos (ámbitos)** : Permisos solicitados: `. El módulo recibe: identificador de Facebook (id), nombre, apellidos y correo electrónico si existe. Facebook solo devuelve correos confirmados.

**Errores frecuentes**

- **«URL Blocked: This redirect failed» / redirect_uri is not whitelisted** : La URI introducida en «URIs de redireccionamiento de OAuth válidas» difiere de `https://your-shop.example/en/module/websourcesociallogin/callback`. Cópiala con el botón, activa Strict Mode y vuelve a intentarlo.
- **«Feature Unavailable» / «App not active»** : La aplicación está en modo Desarrollo y tu cuenta no tiene ningún rol en ella. Añádela en Roles de la app o pasa a Live (paso 6).
- **«Can't load URL: The domain of this URL isn't included in the app's domains»** : Añade your-shop.example en Configuración > Básica > Dominios de la app.
- **No se recibe ningún correo electrónico** : El cliente no tiene un correo confirmado en Facebook o ha desmarcado el permiso. Entonces el módulo le pide que introduzca su correo, que confirma mediante un enlace.
- **Invalid client_secret / Error validating client secret** : El secreto de la app se ha regenerado o se ha copiado mal: vuelve a pegarlo.

**Enlaces oficiales** : [Mis apps de Meta](https://developers.facebook.com/apps/) · [Documentación de Facebook Login](https://developers.facebook.com/docs/facebook-login/web)


### 3. X (Twitter)

X (antes Twitter): OAuth 2.0 con PKCE, tipo de aplicación «cliente confidencial». El correo electrónico solo se facilita si tu aplicación tiene permiso para acceder a él (ámbito `users.email`); de lo contrario, el módulo se lo pedirá al cliente. Los planes y cuotas de la API de X cambian con el tiempo: consúltalos en el portal.

- **Consola** : [Portal para desarrolladores de X](https://developer.x.com/en/portal/dashboard)
- **URL de retorno a registrar** : `https://your-shop.example/en/module/websourcesociallogin/callback`

#### Paso 1. Abre una cuenta de desarrollador de X

*Dónde : developer.x.com > Portal para desarrolladores*

Inicia sesión con la cuenta de X de tu empresa y acepta el acuerdo de desarrollador (describe el uso: «iniciar sesión de los clientes de mi tienda con su cuenta de X»).

#### Paso 2. Crea un Proyecto y una App

*Dónde : Portal para desarrolladores > Proyectos y apps > + Añadir proyecto (luego Añadir app)*

La app debe estar asociada a un **Proyecto** (de lo contrario la API responde «client-not-enrolled»).

#### Paso 3. Activa la autenticación de usuarios (OAuth 2.0)

*Dónde : Tu app > Configuración > Configuración de autenticación de usuario > Configurar*

Aquí es donde se configura el inicio de sesión.

| Campos a rellenar | |
|---|---|
| Permisos de la app | Lectura (solo lectura es suficiente) |
| Solicitar correo electrónico a los usuarios | marca si está disponible (requiere las dos URL siguientes) |
| Tipo de app | Web App, Automated App or Bot (= Cliente confidencial) |
| Callback URI / URL de redireccionamiento | `https://your-shop.example/en/module/websourcesociallogin/callback` |
| URL del sitio web | https://your-shop.example |
| Términos de servicio / Política de privacidad | URL de tus términos y condiciones y de tu política de privacidad |

#### Paso 4. Obtén el Client ID y el Client Secret

*Dónde : Tu app > Claves y tokens > Client ID y Client Secret de OAuth 2.0*

Haz clic en **Generate** (o Regenerate). El **Client Secret solo se muestra una vez**: cópialo de inmediato. No uses «API Key / API Secret» ni el «Bearer Token»: son otros mecanismos (OAuth 1.0a).

#### Paso 5. Elige los ámbitos

*Dónde : Este módulo > X > Ámbitos*

Predeterminado: `users.read tweet.read users.email`. Si X responde «invalid_scope», elimina `users.email`: el inicio de sesión funcionará y el módulo pedirá el correo al cliente.

#### Paso 6. Pega las credenciales en el módulo

*Dónde : Este módulo > X*

Client ID, Client Secret, activa X y guarda.

#### Paso 7. Pasar a producción

*Dónde : Portal para desarrolladores > tu app > Configuración*

X no tiene modo «desarrollo / producción»: la app es utilizable en cuanto se crea. Eso sí, comprueba el nivel de acceso (Free, Basic...) y sus cuotas de peticiones: una tienda con mucho tráfico puede superar los límites de un plan gratuito.

**Permisos (ámbitos)** : Ámbitos solicitados: `. El módulo recibe: identificador de X (id), nombre visible y, si está permitido, el correo confirmado (confirmed_email).

**Errores frecuentes**

- **«Something went wrong. You weren't able to give access to the App»** : La URL de retorno registrada en X difiere de `https://your-shop.example/en/module/websourcesociallogin/callback` (https, dominio, «/» final). Corrígela en Configuración de autenticación de usuario.
- **invalid_scope** : El ámbito `users.email` no está permitido para tu app: elimínalo de los ámbitos del módulo.
- **client-not-enrolled / 403** : La app no está en un Proyecto, o tu nivel de acceso no incluye el endpoint /2/users/me.
- **429 Too Many Requests** : Cuota del plan de X superada: espera o cambia de plan.
- **No se recibe ningún correo electrónico** : Es de esperar si el correo no está permitido o no está confirmado en X: el cliente introduce su correo y lo confirma mediante un enlace.

**Enlaces oficiales** : [Portal para desarrolladores de X](https://developer.x.com/en/portal/dashboard) · [Documentación de OAuth 2.0 (X)](https://docs.x.com/resources/fundamentals/authentication/oauth-2-0/authorization-code)


### 4. LinkedIn

LinkedIn mediante el producto «Sign In with LinkedIn using OpenID Connect» (OpenID Connect estándar). Para crear la app se requiere una página de empresa de LinkedIn. Calcula unos 10 minutos. Gratis.

- **Consola** : [Portal para desarrolladores de LinkedIn](https://www.linkedin.com/developers/apps)
- **URL de retorno a registrar** : `https://your-shop.example/en/module/websourcesociallogin/callback`

#### Paso 1. Crea la app

*Dónde : linkedin.com/developers/apps > Create app*

Rellena los campos; la página de LinkedIn debe pertenecer a tu empresa (debes ser administrador de ella).

| Campos a rellenar | |
|---|---|
| Nombre de la app | el nombre de tu tienda |
| Página de LinkedIn | la página de LinkedIn de tu empresa |
| URL de la política de privacidad | tu política de privacidad |
| Logotipo de la app | tu logotipo (mínimo 100×100 px) |

#### Paso 2. Añade el producto «Sign In with LinkedIn using OpenID Connect»

*Dónde : Tu app > pestaña Productos*

Haz clic en **Request access** junto a «Sign In with LinkedIn using OpenID Connect» (el acceso se concede de inmediato). Sin este producto, LinkedIn responde «unauthorized_scope_error».

#### Paso 3. Declara la URL de redireccionamiento

*Dónde : Tu app > pestaña Auth > Configuración de OAuth 2.0 > Authorized redirect URLs for your app*

Haz clic en el lápiz, **Add redirect URL**, pega la dirección de abajo y pulsa Update.

| Campos a rellenar | |
|---|---|
| Authorized redirect URLs | `https://your-shop.example/en/module/websourcesociallogin/callback` |

#### Paso 4. Copia el Client ID y el Client Secret

*Dónde : Tu app > pestaña Auth > Application credentials*

Copia el **Client ID** y el **Primary Client Secret**, pégalos en este módulo, activa LinkedIn y guarda.

#### Paso 5. Verifica la app

*Dónde : Tu app > pestaña Settings > Verify*

Haz clic en **Verify**: LinkedIn genera un enlace que debe aprobar el administrador de la página. Una app sin verificar puede mostrar un aviso a los clientes. No hay un modo «live» aparte: la app funciona en cuanto se añade el producto.

**Permisos (ámbitos)** : Ámbitos solicitados: ` (openid, profile, email). El módulo recibe: identificador de LinkedIn (sub), nombre, apellidos, correo electrónico y su estado de verificación.

**Errores frecuentes**

- **redirect_uri doesn't match / Bummer, something went wrong** : La URL registrada en la pestaña Auth difiere de `https://your-shop.example/en/module/websourcesociallogin/callback`. Debe ser idéntica carácter a carácter.
- **unauthorized_scope_error / scope not authorized** : No se ha añadido el producto «Sign In with LinkedIn using OpenID Connect» (pestaña Productos): añádelo.
- **invalid_client_id / invalid_client_secret** : Vuelve a copiar el Client ID y el Primary Client Secret desde la pestaña Auth (no el identificador de la página).
- **No hay correo electrónico (o sin verificar)** : El miembro no tiene un correo confirmado: el módulo pide su correo y lo confirma mediante un enlace.

**Enlaces oficiales** : [Mis apps de LinkedIn](https://www.linkedin.com/developers/apps) · [Documentación de Sign In with LinkedIn (OpenID Connect)](https://learn.microsoft.com/linkedin/consumer/integrations/self-serve/sign-in-with-linkedin-v2)


### 5. Microsoft

Microsoft Entra ID (cuentas profesionales o educativas, y cuentas personales de Outlook, Hotmail y Xbox). Importante: Microsoft no garantiza que el correo de una cuenta profesional pertenezca a su titular; por eso el módulo solo lo trata como verificado si Microsoft lo certifica (claim `xms_edov`) y, en caso contrario, pide una confirmación del correo.

- **Consola** : [Centro de administración de Microsoft Entra](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade/quickStartType~/null/sourceType/Microsoft_AAD_IAM)
- **URL de retorno a registrar** : `https://your-shop.example/en/module/websourcesociallogin/callback`

#### Paso 1. Registra una aplicación

*Dónde : entra.microsoft.com > Identidad > Aplicaciones > Registros de aplicaciones > + Nuevo registro*

Necesitas una cuenta de Azure/Entra (una cuenta de Microsoft gratuita basta para crear el inquilino).

| Campos a rellenar | |
|---|---|
| Nombre | el nombre de tu tienda |
| Tipos de cuenta admitidos | Cuentas en cualquier directorio organizativo (cualquier inquilino de Microsoft Entra ID - Multinquilino) y cuentas personales de Microsoft (p. ej. Skype, Xbox) |
| URI de redireccionamiento - plataforma | Web |
| URI de redireccionamiento | `https://your-shop.example/en/module/websourcesociallogin/callback` |

#### Paso 2. Anota el ID de aplicación (cliente)

*Dónde : Tu registro > Información general*

Copia el **ID de aplicación (cliente)**: es el Client ID. El campo «Tenant» del módulo se queda en `common` (cuentas profesionales y personales). Usa `consumers` para solo cuentas personales, `organizations` para solo cuentas profesionales, o el ID de directorio (inquilino) para un único directorio.

#### Paso 3. Crea un secreto de cliente

*Dónde : Certificados y secretos > Secretos de cliente > + Nuevo secreto de cliente*

Elige una duración (24 meses como máximo) y copia de inmediato la columna **Valor** (no el «Secret ID»). No se volverá a mostrar. **Anota la fecha de caducidad**: cuando caduque, el inicio de sesión dejará de funcionar hasta que crees un nuevo secreto.

#### Paso 4. Comprueba los permisos

*Dónde : Permisos de API*

Microsoft Graph, permisos delegados: `openid`, `profile`, `email` (y User.Read de forma predeterminada). Estos permisos no requieren consentimiento de administrador.

#### Paso 5. Añade claims opcionales (recomendado)

*Dónde : Configuración de tokens > + Agregar claim opcional > ID*

Añade `email`, `given_name`, `family_name` y, si se ofrece, `xms_edov` (dominio de correo verificado). Acepta activar el permiso «email» de Graph si Entra lo propone.

#### Paso 6. Personalización y paso a producción

*Dónde : Personalización y propiedades*

Rellena el logotipo, las URL de los términos del servicio y de la declaración de privacidad y, si es posible, la **verificación del publicador** (elimina la etiqueta «sin verificar» en la pantalla de consentimiento). No hay un modo «prueba» que abandonar: la app es utilizable en cuanto se registra. En algunas organizaciones, un administrador debe aprobar la app para sus usuarios.

**Permisos (ámbitos)** : Ámbitos solicitados: `. El módulo recibe: identificador (inquilino + objeto), nombre y correo electrónico (preferiblemente el claim email).

**Errores frecuentes**

- **AADSTS50011: The reply URL does not match** : La URI de redireccionamiento del registro (plataforma «Web») difiere de `https://your-shop.example/en/module/websourcesociallogin/callback`. Corrígela en Autenticación.
- **AADSTS7000215: Invalid client secret** : Has copiado el «Secret ID» en lugar del **Valor**, o el secreto ha caducado: crea uno nuevo.
- **AADSTS700016 / AADSTS50020: Application not found in the tenant** : El tipo de cuenta del registro o el campo «Tenant» del módulo no coinciden (p. ej. cuenta personal con el inquilino «organizations»).
- **AADSTS65001: Consent required** : Un administrador de la organización del cliente debe aprobar la app, o el cliente debe aceptar la solicitud.
- **Se vuelve a pedir el correo electrónico al cliente** : Es de esperar: Microsoft no certifica la propiedad del correo (protección contra el ataque nOAuth). Añadir el claim `xms_edov` (paso 5) evita este paso cuando Microsoft lo facilita.

**Enlaces oficiales** : [Registros de aplicaciones de Entra](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade/quickStartType~/null/sourceType/Microsoft_AAD_IAM) · [Documentación del flujo de código de autorización](https://learn.microsoft.com/entra/identity-platform/v2-oauth2-auth-code-flow)


### 6. Apple

Sign in with Apple: la más técnica de las redes. Requiere el Apple Developer Program (99 USD/año), un Services ID, una clave privada `.p8` y una dirección HTTPS. El módulo genera él mismo el «client secret» (un JWT firmado con ES256) en cada inicio de sesión a partir de tu clave: no tienes que renovarlo cada 6 meses. Apple puede ocultar el correo del cliente (dirección de retransmisión @privaterelay.appleid.com).

- **Consola** : [Apple Developer](https://developer.apple.com/account/resources/identifiers/list/serviceId)
- **URL de retorno a registrar** : `https://your-shop.example/en/module/websourcesociallogin/callback`

#### Paso 1. Únete al Apple Developer Program

*Dónde : developer.apple.com/programs > Enroll*

La membresía es de pago (99 USD/año) y puede tardar de 1 a 2 días para una empresa (número D-U-N-S).

#### Paso 2. Crea un App ID con «Sign in with Apple»

*Dónde : Certificates, Identifiers & Profiles > Identifiers > + > App IDs > App*

Descripción y Bundle ID (p. ej. `com.yourstore.web`). En Capabilities, marca **Sign in with Apple** y luego Continue > Register. Este App ID sirve como «Primary App ID».

#### Paso 3. Crea un Services ID (= Client ID)

*Dónde : Identifiers > + > Services IDs*

Descripción e Identifier (p. ej. `com.yourstore.signin`): este **Identifier es el Client ID**. Marca **Sign in with Apple** y haz clic en **Configure**.

| Campos a rellenar | |
|---|---|
| Primary App ID | el App ID creado en el paso 2 |
| Domains and Subdomains | your-shop.example (sin https://) |
| Return URLs | `https://your-shop.example/en/module/websourcesociallogin/callback` |

#### Paso 4. Crea una clave privada

*Dónde : Keys > + > Key Name > Sign in with Apple > Configure*

Elige el Primary App ID, confirma y **descarga el archivo `AuthKey_XXXXXXXXXX.p8`**: Apple solo lo ofrece una vez, guárdalo en un lugar seguro. Anota el **Key ID** (10 caracteres).

#### Paso 5. Localiza el Team ID

*Dónde : developer.apple.com/account > Membership details > Team ID*

Identificador de 10 caracteres.

#### Paso 6. Rellena el módulo

*Dónde : Este módulo > Apple*

Services ID, Team ID, Key ID y luego pega el **contenido completo** del archivo .p8 (desde `-----BEGIN PRIVATE KEY-----` hasta `-----END PRIVATE KEY-----`) en el campo «Clave privada». Se cifra en la base de datos y nunca se reenvía al navegador. Activa Apple y guarda.

#### Paso 7. Pasar a producción y correos de retransmisión

*Dónde : Certificates, Identifiers & Profiles > More > Configure Sign in with Apple for Email Communication*

Apple no tiene modo «prueba»: todo funciona en cuanto se configura. Si un cliente elige «Hide My Email», tus correos transaccionales pasan por una retransmisión de Apple: registra allí tu dominio de envío y tus direcciones de remitente (SPF y DKIM válidos), o no se entregarán. Apple también puede pedirte que verifiques el dominio colocando un archivo en `/.well-known/`.

**Permisos (ámbitos)** : Ámbitos solicitados: `. El módulo recibe: identificador de Apple (sub), correo electrónico (real o de retransmisión), estado de verificación y el nombre solo en la primera autorización.

**Errores frecuentes**

- **invalid_client** : El Services ID, el Team ID, el Key ID o la clave .p8 no coinciden, o la clave no está asociada al Primary App ID correcto. Vuelve a crear la clave si es necesario.
- **invalid_request: Invalid web redirect url / redirect_uri mismatch** : Las «Return URLs» del Services ID difieren de `https://your-shop.example/en/module/websourcesociallogin/callback`, o el dominio no está en «Domains and Subdomains».
- **Al volver al sitio aparece «sesión caducada» tras Apple** : Apple responde con un POST desde otro dominio: el sitio debe estar en HTTPS (cookie SameSite=None; Secure). Comprueba el certificado y que la cookie de vinculación no esté bloqueada.
- **El nombre y los apellidos están vacíos** : Apple solo envía el nombre en la primera autorización. El cliente puede revocar el acceso en appleid.apple.com > Sign-In and Security > Sign in with Apple y volver a intentarlo.
- **Los correos no se entregan a @privaterelay.appleid.com** : Registra tu dominio de envío en «Configure Sign in with Apple for Email Communication» (paso 7).

**Enlaces oficiales** : [Apple Developer Services IDs](https://developer.apple.com/account/resources/identifiers/list/serviceId) · [Documentación de Sign in with Apple (web)](https://developer.apple.com/documentation/signinwithapple/configuring-your-webpage-for-sign-in-with-apple)


### 7. GitHub

GitHub (OAuth App). Ideal para un público de desarrolladores. El módulo solo utiliza los correos marcados como «verified» por GitHub. Calcula 5 minutos. Gratis.

- **Consola** : [Configuración de desarrollador de GitHub](https://github.com/settings/developers)
- **URL de retorno a registrar** : `https://your-shop.example/en/module/websourcesociallogin/callback`

#### Paso 1. Abre la configuración de desarrollador

*Dónde : github.com > tu avatar > Settings > Developer settings > OAuth Apps > New OAuth App*

Para una app propiedad de una organización: Organization > Settings > Developer settings > OAuth Apps.

#### Paso 2. Rellena el formulario

*Dónde : Register a new OAuth application*

GitHub admite **una sola** URL de retorno por OAuth App: crea una app por dominio de tienda.

| Campos a rellenar | |
|---|---|
| Application name | el nombre de tu tienda |
| Homepage URL | https://your-shop.example |
| Authorization callback URL | `https://your-shop.example/en/module/websourcesociallogin/callback` |
| Enable Device Flow | déjalo sin marcar |

#### Paso 3. Obtén el Client ID y genera el secreto

*Dónde : Tras «Register application» > Client ID, luego «Generate a new client secret»*

Copia el **Client ID** y haz clic en **Generate a new client secret**: solo se muestra una vez, cópialo en este módulo de inmediato.

#### Paso 4. Ámbitos

*Dónde : Este módulo > GitHub > Ámbitos*

Predeterminado `read:user user:email`: `user:email` permite leer los correos de la cuenta, incluido el principal verificado.

#### Paso 5. Pasar a producción

*Dónde : Application > Advanced / logotipo*

Las OAuth Apps no tienen revisión ni modo de prueba: son utilizables de inmediato por todas las cuentas de GitHub. Añade un logotipo (Upload new logo). Si la organización de un cliente restringe el acceso a aplicaciones de terceros, verá «Request»: el administrador de su organización tendrá que aprobarlo.

**Permisos (ámbitos)** : Ámbitos solicitados: `. El módulo recibe: identificador de GitHub (id), nombre y correo principal verificado.

**Errores frecuentes**

- **redirect_uri_mismatch** : La URL de retorno de la OAuth App difiere de `https://your-shop.example/en/module/websourcesociallogin/callback` (solo se admite una URL por app y su ruta debe empezar por la registrada).
- **incorrect_client_credentials** : Client ID o secreto incorrectos: vuelve a generar un secreto.
- **bad_verification_code** : El código ya se ha usado o ha caducado (10 minutos): vuelve a empezar el inicio de sesión.
- **No se recibe ningún correo electrónico** : La cuenta no tiene dirección verificada (o se ha eliminado el ámbito user:email): el cliente introduce su correo y lo confirma mediante un enlace.

**Enlaces oficiales** : [GitHub OAuth Apps](https://github.com/settings/developers) · [Documentación de OAuth de GitHub](https://docs.github.com/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps)


### Problemas comunes (todas las redes)

- **No aparece ningún botón** : Una red solo es visible si está **activada Y completa** (todos los campos obligatorios rellenos) y la ubicación está marcada en «Dónde mostrar los botones». Las redes incompletas permanecen invisibles para tus clientes.
- **«Sesión caducada» al volver de la red** : La cookie de vinculación se ha bloqueado (navegador en modo privado estricto, dominio distinto entre www y sin www) o la petición ha tardado más de 10 minutos. Vuelve a intentarlo; usa siempre la misma dirección (la URL de retorno de arriba es la de la tienda).
- **La red rechaza una URL «http://»** : Pasa la tienda a HTTPS (Parámetros de la tienda > Tráfico y SEO > Activar SSL en todas las páginas). La URL de retorno se muestra en https.
- **Tienda multilingüe o varios dominios** : La URL de retorno es la misma para todos los idiomas de un dominio (usa el idioma predeterminado). Con varios dominios/tiendas, registra la URL de cada tienda en la red (se muestra en cada tienda).

## 6. Personalización de los botones

Pestaña **Aspecto y ubicaciones**: la vista previa se actualiza en directo.

| Ajuste | Opciones |
|---|---|
| Estilo | *Contorno* (fondo blanco, borde del tema), *Sólido* (color de marca de la red), *Neutro* (colores del tema) |
| Disposición | columna a ancho completo, o cuadrícula de iconos |
| Forma | cuadrada, redondeada (tema), pastilla |
| Solo icono | oculta el texto (conservado para lectores de pantalla) |
| Radio, borde | en píxeles (0 a 32 y 0 a 4) |
| Colores | fondo, texto, borde: `#rgb`, `#rrggbb`, `rgb()`, `rgba()`, `transparent` o `var(--variable-del-tema)`; cualquier otro valor se rechaza |
| Separador «o» | mostrado o no |
| Última red utilizada | se pone primero (cookie local, sin datos personales) |

Los logotipos de Google y Microsoft conservan sus colores oficiales, como exigen sus guías de marca.

| Contorno | Sólido | Neutro |
|---|---|---|
| ![](../img/buttons-en-outline.png) | ![](../img/buttons-en-brand.png) | ![](../img/buttons-en-neutral.png) |

### Ubicaciones

Marca dónde mostrar los botones: **página de inicio de sesión**, **página de registro**, **pago** (información personal), **cabecera** (menú «Mi cuenta», visitantes), **ventana de inicio de sesión de la lista de deseos**. Los botones nunca se muestran a un cliente ya conectado.

![Aspecto y ubicaciones](../img/bo-en-appearance.png)

### Textos y RGPD

Pestaña **Textos y RGPD**: texto del botón (por idioma), separador y aviso informativo mostrado bajo los botones (adáptalo a tu política de privacidad).

![Textos y RGPD](../img/bo-en-texts-gdpr.png)

## 7. Compatibilidad con el tema

El módulo se apoya en dos hooks:

- `displayCustomerLoginFormAfter`: hook nativo del formulario de inicio de sesión (Classic, Hummingbird y la mayoría de temas de terceros). No hay nada que hacer: los botones se muestran en la página de inicio de sesión.
- `displayWebsourceSocialLogin`: hook propio del módulo, que hay que añadir en tu tema para las demás ubicaciones, con el parámetro `place`: `register`, `checkout`, `header`, `wishlist`.

Si una ubicación no se muestra, añade la llamada a la plantilla del tema (cópiala en tu tema hijo si es necesario) y luego vacía la caché de Smarty:

```smarty
{* Página de registro: themes/<theme>/templates/customer/registration.tpl, tras el formulario *}
{hook h='displayWebsourceSocialLogin' place='register'}

{* Pago: templates/checkout/_partials/steps/personal-information.tpl *}
{hook h='displayWebsourceSocialLogin' place='checkout'}

{* Cabecera menú «Mi cuenta» (visitante), en la plantilla de tu bloque de cuenta *}
{hook h='displayWebsourceSocialLogin' place='header'}

{* Ventana de la lista de deseos (modals/login.tpl del módulo blockwishlist, override del tema) *}
{hook h='displayWebsourceSocialLogin' place='wishlist'}

{* Página de inicio de sesión si tu tema no llama al hook nativo: templates/customer/authentication.tpl *}
{hook h='displayCustomerLoginFormAfter'}
```

La página «Mi cuenta» recibe una tarjeta de **Conexiones sociales** a través del hook nativo `displayCustomerAccount`.

**Estilos**: `views/css/front.css` usa las variables CSS del tema (`--color-brand-*`, `--color-line`, `--radius-xl`...) con valores de reserva. Para un tema de terceros, ajusta estilo, colores y radio en la pestaña Aspecto, o sobrescribe `.wssl`, `.wssl-btn`, `.wssl__sep` en el CSS de tu tema.

Tras un cambio de plantilla: Parámetros avanzados > Rendimiento > Vaciar caché.

## 8. RGPD y seguridad

### Datos almacenados

Tabla `ps_websourcesociallogin_link` (una fila por red vinculada): cliente, red, el ID del cliente en la red, correo recibido, fecha de consentimiento, fecha de creación, fecha del último inicio de sesión. Tabla `ps_websourcesociallogin_flow`: estados temporales de inicio de sesión (hasheados, se borran al caducar, de 10 minutos a 1 hora). **No se almacena ni se registra ningún token de acceso.** El log de PrestaShop solo guarda la red, el evento y un código corto (sin correo, token ni secreto); la dirección IP solo se conserva como hash para la limitación de tasa.

Informa a tus clientes en tu política de privacidad: el módulo recibe de la red el ID, el nombre, los apellidos y el correo electrónico (no se publica nada en la red). Bajo los botones se muestra un aviso configurable.

### Exportación y borrado

Los vínculos se incluyen en la exportación de RGPD del cliente (`actionExportGDPRData`) y se borran con la cuenta (`actionDeleteGDPRCustomer`, borrado del cliente). Los clientes pueden desvincular una red ellos mismos en Mi cuenta > Conexiones sociales.

### Protecciones

- **Protección contra el robo de cuenta**: nunca se fusionan automáticamente. Correo verificado que coincide con un cliente existente: se exige contraseña (5 intentos como máximo). Correo sin verificar o ausente: enlace de confirmación, mismo navegador. Microsoft: el correo se trata como no verificado salvo que esté presente el claim `xms_edov` (protección nOAuth).
- `state` aleatorio de 256 bits, de un solo uso, 10 minutos, vinculado al navegador mediante una cookie `HttpOnly`; `nonce` de OpenID Connect; PKCE S256 donde la red lo admite.
- id_token: solo RS256 (se rechazan `none` y HS256), firma comprobada mediante JWKS, `iss`, `aud`, `exp`, `iat`, `nbf` verificados.
- Redirecciones restringidas a una lista blanca (sin redirección abierta).
- Secretos cifrados en reposo (cifrado de PrestaShop), nunca en el HTML ni en JavaScript.
- Limitación de tasa: 30 inicios por cada 10 minutos por IP.
- Vincular y desvincular usan POST con un token CSRF.

## 9. Resolución de problemas y preguntas frecuentes

**No se muestra ningún botón.** La red debe estar activada y completa, y la ubicación marcada. Comprueba el hook del tema (sección 7), vacía la caché. Un cliente ya conectado nunca ve los botones.

**«redirect_uri_mismatch» o similar.** La URL registrada en la red difiere de la del módulo: cópiala con el botón Copiar (https, mismo dominio con o sin www, sin «/» final). Un cambio puede tardar unos minutos en aplicarse.

**Solo pueden iniciar sesión mis propias cuentas.** La aplicación está en modo de prueba/desarrollo en la red: publícala (ver el final de cada guía).

**«Sesión caducada» al regresar.** Cookie bloqueada, dominio distinto (www o no) o más de 10 minutos transcurridos: vuelve a intentarlo, usando siempre la misma dirección.

**El cliente no tiene correo electrónico.** Introduce uno y lo confirma por enlace (X, Microsoft, retransmisión de Apple...).

**¿Dónde están los errores?** Parámetros avanzados > Información > Logs: filtra por `[websourcesociallogin]`.

**¿Tienda multilingüe o multitienda?** La URL de retorno es la misma para todos los idiomas de un dominio. Con varios dominios o tiendas, registra la URL de cada tienda en la red (se muestra en cada contexto).

**Mi tema es de terceros y falta una ubicación.** Ver la sección 7.

**¿Tiene coste?** El módulo es gratuito; las redes listadas no cobran por el inicio de sesión.

## 10. Desinstalación

Módulos > Websource Social Login > Desinstalar: elimina las dos tablas del módulo (vínculos y estados temporales) y todos sus ajustes. **Los vínculos red-cliente se pierden entonces**: los clientes creados a través de una red conservan su cuenta pero no tienen contraseña conocida y tendrán que usar «¿Has olvidado tu contraseña?». Exporta antes lo que necesites.

## 11. Preguntas frecuentes para desarrolladores: añadir una red

Las redes son clases `Websource\SocialLogin\Provider\ProviderInterface` (carpeta `src/Provider/`). Para un proveedor OpenID Connect, extiende `OidcProvider`; si no, `AbstractProvider`.

1. Crea `src/Provider/MyNetworkProvider.php` implementando: `id()`, `label()`, `fields()` (campos de configuración: `client_id`, `client_secret`...), `defaultScopes()`, `usesPkce()`, `usesFormPost()`, `buildAuthorizationUrl(...)` y `fetchProfile(...)` que devuelve un objeto `Profile` (ID, correo, correo verificado, nombre, apellidos).
2. Regístralo en `ProviderRegistry::default()`.
3. Añade su guía en `src/Guide/data_fr.php`, `data_en.php` (y `data_es.php`) (claves `intro`, `console`, `steps`, `scopes`, `errors`, `links`) y su logotipo en `src/Render/IconLibrary.php`.
4. Ejecuta las pruebas: `php tests/run.php` (no requieren PrestaShop ni red; los proveedores se prueban con un cliente HTTP ficticio).

La protección contra el robo de cuenta y el flujo de vinculación viven en el núcleo (`Linking\LinkingService`, `Flow\FlowService`): un proveedor solo tiene que devolver un `Profile` fiable, indicando con honestidad si el correo está verificado.

## 12. Historial de cambios

Ver [CHANGELOG.md](../../CHANGELOG.md). Versión 1.0.0: primera publicación pública.

## 13. Licencia y soporte

Academic Free License 3.0 (AFL-3.0), ver `LICENSE.md`. Bibliotecas de terceros: ver `THIRD_PARTY.md`. Informa de un problema en [GitHub](https://github.com/Websource-fr/websourcesociallogin/issues) o a través de [websource.fr](https://websource.fr).
