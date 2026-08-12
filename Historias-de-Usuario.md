# Historias de Usuario

## Propósito

Las Historias de Usuario definen las funcionalidades y reglas de negocio que guían el desarrollo de DibujadorProcesosWeb.

La documentación oficial suministrada para el proyecto constituye la **fuente principal de requisitos**. Los Issues de GitHub se utilizan como herramienta de seguimiento del trabajo, pero deberán mantenerse sincronizados con las Historias de Usuario oficiales.

Por esta razón, los criterios de aceptación no se duplican completamente en esta página. Antes de implementar una funcionalidad se deberá consultar su Historia de Usuario oficial.

## Organización funcional

### Empresas y usuarios

- **HU-01 · Registro de empresa**
- **HU-02 · Registro de usuario en empresa**
- **HU-03 · Inicio de sesión**

### Procesos

- **HU-04 · Crear proceso**
- **HU-05 · Editar proceso**
- **HU-06 · Eliminar proceso**
- **HU-07 · Consultar procesos**

### Actividades

- **HU-08 · Crear actividad**
- **HU-09 · Editar actividad**
- **HU-10 · Eliminar actividad**

### Arcos

- **HU-11 · Crear arco**
- **HU-12 · Editar arco**
- **HU-13 · Eliminar arco**

### Gateways

- **HU-14 · Crear gateway**
- **HU-15 · Editar gateway**
- **HU-16 · Eliminar gateway**

### Roles de proceso

- **HU-17 · Crear rol de proceso**
- **HU-18 · Editar rol de proceso**
- **HU-19 · Eliminar rol de proceso**
- **HU-20 · Consultar roles de proceso**

### Pools, lanes y organización

- **HU-21 · Configurar pool por empresa**
- **HU-22 · Diferenciar pool y lane (swimlane)**
- **HU-23 · Compartir procesos entre pools**
- **HU-24 · Asociar roles y permisos a un pool**

## Seguimiento en GitHub

Las Historias de Usuario se gestionan también mediante los Issues del repositorio:

[Issues de DibujadorProcesosWeb](https://github.com/TorresVides/DibujadorProcesosWeb/issues)

Actualmente los Issues funcionan como una copia de trabajo del backlog y pueden contener información resumida respecto a la documentación oficial.

### Pendiente de sincronización

Se deberá revisar progresivamente cada Issue contra su Historia de Usuario oficial para garantizar que:

- el título corresponda al definido oficialmente;
- la descripción represente correctamente la necesidad del usuario;
- los criterios de aceptación estén completos;
- no se introduzcan funcionalidades fuera del alcance del proyecto;
- exista trazabilidad entre requisito, implementación y pruebas.

La **HU-20 · Consultar roles de proceso** está identificada en la documentación oficial, pero actualmente no cuenta con su Issue correspondiente en el repositorio.

## Historias que requieren validación

Los Issues actualmente identificados como HU-25, HU-26, HU-27 y HU-28 deberán revisarse contra la documentación oficial antes de considerarlos parte del alcance.

Las versiones existentes en GitHub hacen referencia a mensajería, activación o ejecución de procesos, mientras que el alcance general del proyecto establece que DibujadorProcesosWeb está orientado a la **visualización y edición**, no a la ejecución de procesos.

Por lo tanto, estas Historias de Usuario no deberán implementarse hasta confirmar su contenido y alcance con la documentación oficial del proyecto.

## Criterio de implementación

Antes de desarrollar cada Historia de Usuario se realizará el siguiente proceso:

1. Consultar la versión oficial de la Historia de Usuario.
2. Revisar y, si es necesario, sincronizar su Issue en GitHub.
3. Analizar entidades, relaciones y reglas de negocio involucradas.
4. Implementar respetando la arquitectura por capas.
5. Incorporar validaciones y manejo de errores.
6. Añadir las pruebas correspondientes.
7. Verificar el cumplimiento de los criterios de aceptación.