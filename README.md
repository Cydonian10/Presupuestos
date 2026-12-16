# Presupuestos

Este repositorio reúne dos proyectos como submódulos de Git:

- `ApiPresupuestos`: API de presupuestos.
- `WebPresupuestos`: aplicación web de presupuestos.

El repositorio principal guarda una referencia al commit de cada submódulo. Cada proyecto mantiene su propio historial y repositorio remoto.

## Clonar el proyecto

Para clonar el repositorio principal junto con sus submódulos:

```bash
git clone --recurse-submodules URL_DEL_REPOSITORIO_PRINCIPAL
```

Si ya lo clonaste sin los submódulos, ejecuta desde la carpeta principal:

```bash
git submodule update --init --recursive
```

## Guardar cambios en un proyecto

Primero, entra al proyecto modificado, selecciona la rama en la que vas a trabajar y sube sus cambios. Por ejemplo, para la API:

```bash
cd ApiPresupuestos
git switch main
git status
git add .
git commit -m "Describir el cambio en la API"
git push
```

Luego vuelve a la carpeta principal y guarda la referencia a la nueva versión:

```bash
cd ..
git add ApiPresupuestos
git commit -m "Actualizar versión de la API"
git push
```

Para la web, sigue los mismos pasos usando `WebPresupuestos`. Si cambias ambos proyectos, haz primero el commit y el push dentro de cada uno; después puedes registrar las dos referencias juntas desde la carpeta principal:

```bash
git add ApiPresupuestos WebPresupuestos
git commit -m "Actualizar API y web"
git push
```

Sube los commits de cada submódulo antes del commit principal para que otras personas puedan descargar las versiones referenciadas. Al clonar o actualizar submódulos, Git puede dejarlos sin una rama seleccionada; usa `git switch main` o la rama de trabajo correspondiente antes de editar.

## Recibir cambios

Desde la carpeta principal, descarga los cambios y actualiza los submódulos a las versiones registradas:

```bash
git pull
git submodule update --init --recursive
```

Antes de actualizar, guarda o confirma cualquier cambio local que tengas en los submódulos.
