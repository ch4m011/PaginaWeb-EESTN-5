# Web Escolar — EEST N°5

Sitio web dinámico para la Escuela Técnica EEST N°5. Permite publicar noticias, mostrar un calendario de eventos, gestionar usuarios y recibir mensajes de contacto, todo administrable desde un panel de edición.

> **Nota:** el proyecto usa PHP y MySQL. **No funciona en GitHub Pages** ni en ningún hosting estático. Necesita un servidor como XAMPP (Apache + PHP + MySQL).

## Características

- Noticias con imagen (almacenada como BLOB en la base de datos)
- Calendario de eventos
- Registro e inicio de sesión con contraseña o con Google
- Perfil de usuario
- Recuperación de contraseña por mail
- Formulario de contacto (los mensajes llegan por mail y se guardan en la base)
- Panel de edición para administradores

## Tecnologías

| Capa | Tecnología | Versión |
|---|---|---|
| Frontend | HTML | HTML5 
| Frontend | JavaScript | ECMAScript 2026 (ES2026), con peticiones vía `fetch()` |
| Backend | PHP | 8.2.12 (incluido en XAMPP 8.2.12) |
| Base de datos | MySQL / MariaDB | MariaDB 10.4.32 (incluido en XAMPP 8.2.12) |
| Servidor | Apache | 2.4.58 (incluido en XAMPP 8.2.12) |

Los endpoints PHP responden en JSON. Las versiones de PHP, MariaDB y Apache son las que trae XAMPP 8.2.12.

## Requisitos

- [XAMPP 8.2.12](https://www.apachefriends.org/es/index.html)
- Navegador moderno: Chrome, Firefox, Edge, Safari o Brave
- Una cuenta de Gmail con **contraseña de aplicación** (para enviar mails)
- Opcional: un Client ID de Google para el inicio de sesión con Google

## Instalación

1. **Copiar el proyecto.** Colocar la carpeta dentro de `C:\xampp\htdocs\` y llamarla `web-escolar`. Si se descargó el ZIP de GitHub, renombrar la carpeta (por ejemplo, de `web-escolar-main` a `web-escolar`).
2. **Iniciar los servicios.** Abrir el Panel de Control de XAMPP y presionar **Start** en **Apache** y en **MySQL**. Ambos deben quedar en verde.
3. **Crear la base de datos.**
   - Al cargar el sitio por primera vez, `php/config.php` crea la base `web-escolar` si no existe.
   - En <http://localhost/phpmyadmin/>, seleccionar la base `web-escolar` e importar los archivos de `sql/` **en orden numérico (01 a 06)**.
4. **Configurar el entorno.** Crear `php/.env` a partir de `php/.env.example` y completar los valores (ver [Configuración](#configuración)).
5. **Abrir el sitio:** <http://localhost/web-escolar/html/index.html>

> `php/bd/instalar.php` recorre los `.sql` de `sql/`, pero usa la variable `$mysqli` que define `php/config.php`. No se puede ejecutar directamente, así que para las tablas conviene usar phpMyAdmin como se indica arriba.

## Configuración

Copiar `php/.env.example` como `php/.env` y completar. Ejemplo con valores ficticios:

```env
# Cuenta que ENVÍA los mails
GMAIL_USER=cuenta@gmail.com
# Contraseña de aplicación de 16 caracteres (no es la contraseña normal de la cuenta)
GMAIL_PASS=xxxxxxxxxxxxxxxx
GMAIL_NAME=Web Escuela Técnica

# Quién RECIBE los mensajes del formulario de contacto
ADMIN_EMAIL=administrador@ejemplo.com
ADMIN_NAME=Administrador

# Opcionales
# APP_URL=https://tu-dominio       # base del link del mail de recuperación de contraseña
# DB_HOST=localhost
# DB_USER=root
# DB_PASS=
# DB_NAME=web-escolar
```

| Variable | Descripción | Obligatoria |
|---|---|---|
| `GMAIL_USER` | Cuenta de Gmail que envía los mails | Sí |
| `GMAIL_PASS` | Contraseña de aplicación de 16 caracteres | Sí |
| `GMAIL_NAME` | Nombre del remitente | Sí |
| `ADMIN_EMAIL` | Destinatario de los mensajes de contacto | Sí |
| `ADMIN_NAME` | Nombre del destinatario | Sí |
| `APP_URL` | Base del link del mail de recuperación de contraseña | No |
| `DB_HOST` / `DB_USER` / `DB_PASS` / `DB_NAME` | Conexión a MySQL | No |

Notas:

- Para cambiar el destinatario de los mensajes de contacto, editar `ADMIN_EMAIL` en `php/.env`. No hace falta tocar el código.
- Si se cambia `GMAIL_USER`, hay que generar una nueva contraseña de aplicación desde la configuración de seguridad de esa cuenta de Google.
- Si no se definen `DB_*`, se usan los valores por defecto: `localhost`, `root`, sin contraseña y base `web-escolar`.

## Seguridad

- `php/.env` **no debe subirse al repositorio**. Contiene credenciales reales.
- `php/config.php` deja `display_errors` activado y tiene un `GOOGLE_CLIENT_SECRET` de ejemplo en el código. Para producción: apagar los errores en pantalla, mover el secret a `.env` y restringir el CORS de `.htaccess`.
- No usar `root` sin contraseña en producción.

## Cuenta de administrador principal

- Nombre: "Admin"
- Contraseña: "Admin123-" (Cambiar contraseña al usar)

## Documentación adicional

- [`CAMBIOS.md`](CAMBIOS.md): qué se eliminó o unificó en la refactorización, y pendientes detectados (sección 8).
- [`RECUPERAR_CONTRASENA.md`](RECUPERAR_CONTRASENA.md): archivos y pasos del flujo de recuperación de contraseña.