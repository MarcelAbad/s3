# ORION | Archivo de investigación

**SIMULACIÓN DOCENTE.** Instituto, proyectos, clasificaciones, resultados y documentos completamente ficticios. No representan documentación oficial real ni información personal.

## Encargo
El departamento debe trasladar su archivo de investigación a un servicio compatible con S3. Diseña los buckets, claves, permisos y conservación. El servicio comienza vacío.

## Material
- 240 expedientes, 8 proyectos, 4 clasificaciones, 11 formatos, 2640 archivos de datos.
- `archivos/`: fuente de solo lectura para evitar modificaciones accidentales.
- `descargas/`: destino de recuperaciones (en el cliente: `/descargas`).
- `inventario.csv`: catálogo con rutas, tamaños y SHA-256.
- `politicas/`, `evidencias/`, `java/`: espacios de trabajo.

## Inicio
1. Copia `.env.example` a `.env` y cambia el secreto.
2. Ejecuta `docker compose config --quiet` y `docker compose up -d rustfs`.
3. Abre http://localhost:9001.
4. Comprueba el cliente con `docker compose run --rm aws --version`.
5. Lista buckets con `docker compose run --rm aws s3 ls`.

No se instala AWS CLI en el anfitrión. Se requiere Docker operativo y acceso a las imágenes. Las etiquetas `latest` son provisionales: el profesor debe fijar imágenes verificadas antes de distribuir. El despliegue no se ha probado en Docker en esta entrega. No utilices `docker compose down -v` en el laboratorio principal.

## Clasificación ficticia
INTERNO: trabajo ordinario. RESTRINGIDO: acceso por proyecto. CONFIDENCIAL: acceso por función. RESERVADO: acceso explícitamente autorizado. Estas etiquetas no aplican permisos automáticamente.

## Investigación
Decide cómo trasladar este archivo a S3, mantener su estructura, comprobar integridad, limitar permisos y recuperar versiones. No se proporcionan buckets, políticas ni soluciones preconfiguradas.
