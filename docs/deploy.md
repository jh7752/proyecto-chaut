# Deploy EC2

## Estado de contención

El despliegue automático permanece deshabilitado. El repositorio conserva únicamente el CI original; el rol OIDC de despliegue permanece denegado también en la plantilla de infraestructura.

Las instancias anteriores se conservan en cuarentena para investigación. No reiniciarlas, detenerlas ni reactivar sus contenedores mientras se preserve la RAM por decisión del propietario. Los grupos de seguridad sin reglas bloquean conexiones nuevas; no garantizan cerrar conexiones previamente establecidas.

El 2026-12-10 se añadieron ACL de red con denegación total de entrada y salida en las dos subredes de los hosts comprometidos, para cortar también conexiones ya establecidas. Los roles EC2 anteriores tienen denegada la asunción por EC2 y sus sesiones anteriores fueron revocadas. No retirar estos controles para recuperar el servicio.

Se iniciaron instantáneas EBS privadas de los discos originales: `snap-0a2cb5a5e3dce4a6a` en `us-east-1` y `snap-0dc6b35b494fd6583` en `ap-south-1`. Verificar el estado completado antes de depender de ellas como copia. Conservan el estado sin cifrar de los volúmenes originales; no compartirlas ni arrancarlas. Estas copias son de disco: no constituyen una captura de RAM.

El panel administrativo anterior está configurado en `https://liquidator-ex.com/admin`, con acceso por `/login`. Sus credenciales y el secreto de sesión se consideran comprometidos. El bloqueo de red lo mantiene fuera de servicio; no se ha validado todavía la integridad de usuarios, saldos u operaciones almacenados.

## Condiciones antes de reactivar

1. Preparar servidores desde una AMI oficial confiable y construir imágenes nuevas desde el código revisado. No reutilizar los sistemas raíz, imágenes Docker, claves SSH ni scripts de arranque de los hosts comprometidos.
2. Conservar los discos originales. Revisar y migrar únicamente los datos necesarios de la base SQLite del volumen Docker `chaut_data`; comprobar integridad y conciliar órdenes y movimientos con los proveedores.
3. Configurar valores nuevos para `CHAUT_ADMIN_PASSWORD`, `CHAUT_ADMIN_TOKEN` y `CHAUT_ADMIN_SESSION_SECRET`. Cambiar el secreto de sesión invalida las cookies administrativas anteriores.
4. Instalar únicamente credenciales de proveedores ya rotadas, con los permisos mínimos y restricciones de IP adecuados. Revisar historiales de retiros, transferencias y direcciones autorizadas antes de volver a operar. Cambiar también cualquier contraseña SETICAP expuesta que siga siendo válida o se haya reutilizado.
5. Provisionar `vendor/coinsenda/keys/` y `vendor/coinsenda/.env` en el host confiable, con permisos restringidos. Compose los monta en la API como solo lectura y exige que existan; `.dockerignore` excluye estos secretos del contexto de construcción. No copiarlos a imágenes ni al repositorio.
6. Actualizar `CHAUT_HTX_WORKER_INSTANCE_ID` y `CHAUT_HTX_WORKER_REGION` al worker recuperado. Revisar la IP de salida y las listas permitidas de los proveedores; el ID anterior no es un requisito de compatibilidad.
7. Validar configuración y funcionamiento en un entorno aislado antes de habilitar el bot. No restaurar `AdministratorAccess`: cualquier despliegue nuevo necesita una política revisada limitada a sus recursos y acciones.

Estas condiciones documentan la recuperación pendiente; no implican que ya se haya desplegado o probado infraestructura nueva.

## Topología anterior, conservada en cuarentena

- API, bot y Caddy: `chaut-dev` (`i-09127c011f918a30e`) en `us-east-1`.
- Base de datos: SQLite persistente en el volumen Docker `chaut_data`.
- Worker HTX: `chaut-htx-worker-mumbai` (`i-02a3c86e7d934c601`) en `ap-south-1`.
- IP de salida anterior del worker: `15.207.32.153`.

El stack serverless inicial (Lambda, API Gateway y DynamoDB) fue retirado el 2026-08-31 tras verificar sus dependencias.
