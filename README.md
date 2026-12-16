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

## Estructura del repositorio
```
.
├── archivos/          # Fuente de datos (solo lectura): proyecto/año/mes/tipo
├── configuracion/     # aws-config: región us-east-1 y direccionamiento path-style
├── descargas/         # Destino de recuperaciones y copias de verificación
├── evidencias/        # Capturas y resultados del laboratorio (ignorado por git)
├── java/              # Espacio de trabajo para código Java
├── politicas/         # Políticas de acceso S3 (JSON)
├── compose.yaml       # Servicios Docker
├── inventario.csv     # Catálogo con rutas, tamaños y SHA-256
└── .env.example       # Plantilla de variables de entorno
```

## Servicios (`compose.yaml`)
| Servicio | Descripción | Puertos |
|----------|-------------|---------|
| `rustfs` | Servidor S3 principal (API y consola web) | 9000 (API), 9001 (consola), solo en localhost |
| `aws` | Cliente AWS CLI en contenedor (perfil `herramientas`) | — |
| `replica` | Segundo servidor RustFS para pruebas de replicación | 9002 (API), 9003 (consola) |

## Comandos útiles
```bash
# Levantar el servidor principal
docker compose up -d rustfs

# Crear un bucket y subir un archivo
docker compose run --rm aws s3 mb s3://mi-bucket
docker compose run --rm aws s3 cp ./atlas/2026/01/notas/ori-atlas-0019.txt s3://mi-bucket/

# Sincronizar una carpeta completa
docker compose run --rm aws s3 sync ./atlas s3://mi-bucket/atlas

# Recuperar a la carpeta de descargas
docker compose run --rm aws s3 cp s3://mi-bucket/atlas /descargas/atlas --recursive
```

## Seguridad
- `.env` contiene las credenciales y **no se versiona**; usa `.env.example` como plantilla y cambia el secreto.
- El servicio `replica` usa credenciales fijas de laboratorio en `compose.yaml`: no las reutilices fuera de este entorno.
- Los datos de `archivos/` son ficticios, aunque estén etiquetados como CONFIDENCIAL o RESERVADO.
