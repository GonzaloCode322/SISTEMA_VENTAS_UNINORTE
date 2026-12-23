# SISTEMA_VENTAS_UNINORTE
Sistema de punto de venta construido con HTML, CSS, JS, PHP, MySQL (PDO) y arquitectura MVC, utilizando el template administrativo **BRACKET**.

## Módulos
| Módulo | Ruta | Descripción |
|---|---|---|
| Login | `view/login/` | Inicio de sesión con `password_verify()` y `session_start()` |
| Dashboard | `view/HOME/` | Tarjetas con productos activos, inactivos y totales (consultas SQL) |
| Productos | `view/MntProducto/` | CRUD de productos con eliminación lógica |
| Usuarios | `view/MntUsuario/` | CRUD de usuarios, búsqueda, contraseñas con `password_hash()` |
| Cerrar sesión | `controller/usuario.php?op=logout` | Destruye la sesión |

## Estructura MVC
```
config/       conexion.php (PDO), seguridad.php (control de sesión), config.example.php
model/        Producto.php, Usuario.php            -> consultas SQL
controller/   producto.php, usuario.php            -> reciben peticiones AJAX
view/         html/ (layout BRACKET compartido), login/, HOME/, MntProducto/, MntUsuario/
public/       CSS, JS y librerías del template BRACKET
database/     ventas.sql (tablas tm_producto y tm_usuario)
docs/         DESPLIEGUE.md, hoja_entrega.html
```

## Instalación local (XAMPP)
1. Copiar la carpeta en `htdocs/`.
2. En phpMyAdmin, crear y seleccionar la base de datos `ventas`, e importar `database/ventas.sql`.
3. Copiar `config/config.example.php` como `config/config.php` y ajustar credenciales.
4. Abrir `http://localhost/SISTEMA_VENTAS_UNINORTE/`.
5. La primera vez no hay usuarios: en el Login aparece **"Registrar el primer usuario"**, que abre el módulo de usuarios para crearlo (no se precargan usuarios por SQL). Luego se inicia sesión con ese usuario.

## Despliegue
Ver [`docs/DESPLIEGUE.md`](docs/DESPLIEGUE.md).

## Subir a GitHub

El repositorio local utiliza la rama `main` y el remoto `origin`:

```
https://github.com/GonzaloCode322/SISTEMA_VENTAS_UNINORTE.git
```

Abrir Git Bash dentro de esta carpeta y ejecutar:

```bash
git remote -v
git status
git add .
git commit -m "Preparar sistema de ventas para GitHub"
git push -u origin main
```

Git debe tener configurado tu nombre y correo de GitHub. Si no es así,
configuralos con `git config user.name "GonzaloCode322"` y
`git config user.email "TU_CORREO_DE_GITHUB"` (reemplazar por tu correo real o privado de GitHub).

Si GitHub solicita autenticación, iniciar sesión con la cuenta que tiene permiso de escritura.
Si rechaza el push porque el remoto contiene cambios, ejecutar `git fetch origin`
y revisar `git log --oneline --all --graph` antes de integrar los cambios.
No usar `git push --force`: podría sobrescribir trabajo remoto.

Los archivos `config/config.php` y `template/` permanecen fuera del repositorio.
El historial y los avisos de autoría originales se conservan.
