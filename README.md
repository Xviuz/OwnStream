# OwnStream

Aplicacion web privada para organizar y reproducir bibliotecas locales de series y videos desde el navegador. OwnStream convierte una coleccion de carpetas en un catalogo con busqueda, etiquetas, historial, miniaturas y un reproductor con soporte para subtitulos.

> Proyecto pensado para uso personal o dentro de una red de confianza. No debe exponerse directamente a Internet sin una capa adicional de seguridad.

## Caracteristicas

- Catalogo automatico de series y episodios.
- Busqueda por nombre y etiquetas.
- Soporte para videos `mp4`, `mkv`, `webm`, `mov`, `avi`, `flv` y `ogg`.
- Reproduccion mediante streaming HTTP con solicitudes `Range`.
- Navegacion entre episodios y temporadas.
- Miniaturas generadas automaticamente con FFmpeg.
- Deteccion de cambios en la biblioteca y actualizacion de la cache.
- Subtitulos externos en formato `SRT` y `VTT`.
- Extraccion de subtitulos embebidos y conversion a WebVTT.
- Normalizacion y seleccion de idiomas de subtitulos.
- Adaptacion automatica de audio AC3 y E-AC3 a AAC cuando es necesario.
- Historial de reproduccion por usuario.
- Banners personalizados para los perfiles.
- Etiquetas automaticas basadas en palabras clave.
- Proteccion de contenido para adultos mediante verificacion de edad.
- Contenido administrativo separado mediante permisos.
- Biblioteca secundaria tipo mirror, aislada de la biblioteca principal.
- Persistencia con SQLite y compatibilidad opcional con almacenamiento JSON.

## Requisitos

- Python 3.10 o posterior.
- FFmpeg y FFprobe disponibles en el sistema.
- Un directorio local con las series y videos que se quieran catalogar.
- Windows, Linux o macOS. Algunas acciones administrativas del sistema son especificas de Windows.

## Instalacion

1. Clona o descarga el proyecto.
2. Crea un entorno virtual:

   ```bash
   python -m venv .venv
   ```

3. Activa el entorno virtual:

   ```bash
   # Windows PowerShell
  .venv\Scripts\Activate.ps1

   # Linux o macOS
   source .venv/bin/activate
   ```

4. Instala las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

5. Instala FFmpeg y FFprobe y comprueba que ambos comandos esten disponibles desde la terminal.

## Configuracion

Antes del primer arranque, configura en la aplicacion los directorios que contienen la biblioteca principal y, si se utiliza, la biblioteca mirror. Es recomendable revisar tambien el puerto, el modo debug y el usuario administrador.

Las opciones sensibles pueden establecerse mediante variables de entorno:

| Variable | Uso |
| --- | --- |
| `OWNSTREAM_SECRET_KEY` | Clave secreta para las sesiones de Flask. Debe cambiarse antes de cualquier uso real. |
| `OWNSTREAM_DEBUG` | Activa o desactiva el modo debug. Se recomienda mantenerlo desactivado. |
| `OWNSTREAM_PERSISTENCE_MODE` | Selecciona `sqlite` o `json`. SQLite es el modo recomendado. |
| `OWNSTREAM_ENABLE_JSON_FALLBACK` | Permite usar los datos JSON como respaldo cuando SQLite no esta disponible. |

No publiques credenciales, claves secretas, bases de datos ni archivos de usuarios en un repositorio.

## Puesta en marcha

Desde la carpeta del proyecto, ejecuta:

```bash
python app.py
```

Despues abre en el navegador la direccion local y el puerto configurado para la aplicacion.

En el primer escaneo, OwnStream puede tardar mas tiempo porque genera la cache y las miniaturas que falten.

## Organizacion de la biblioteca

OwnStream espera encontrar series organizadas en carpetas. Las temporadas pueden estar dentro de cada serie, aunque tambien se admiten episodios directamente en la carpeta de la serie.

Ejemplo conceptual:

```text
Biblioteca/
  Serie A/
    T1/
      01.mkv
      02.mkv
    T2/
      01.mkv
  Serie B/
    episodio-01.mp4
```

Los nombres concretos de las carpetas dependen de la configuracion local y no forman parte del repositorio.

## Persistencia y archivos generados

SQLite es la opcion recomendada para usuarios, historial y etiquetas. La biblioteca principal y la mirror utilizan almacenamientos separados para evitar mezclar sus datos.

Durante el uso se generan datos locales como:

- Cache del catalogo.
- Miniaturas de series.
- Subtitulos convertidos.
- Videos transcodificados para compatibilidad del audio.
- Banners de usuario.
- Historial y etiquetas.

Estos datos deben tratarse como informacion privada y mantenerse fuera de repositorios publicos.

## Seguridad

- Utiliza una clave secreta unica y aleatoria.
- Mantiene el modo debug desactivado fuera del desarrollo.
- No expongas el servidor directamente a Internet.
- Usa un proxy inverso, HTTPS y autenticacion adicional si necesitas acceso remoto.
- Protege especialmente las bases de datos, los archivos JSON y los videos originales.
- Revisa los permisos del usuario administrador antes de compartir la aplicacion.
- Considera la biblioteca mirror como contenido sensible y limita su acceso a usuarios autorizados.

## Arquitectura

La aplicacion esta construida con Flask y separa sus responsabilidades principales en modulos de configuracion, autenticacion, rutas, persistencia, catalogo multimedia y utilidades. Las plantillas HTML y los recursos estaticos proporcionan la interfaz de catalogo y el reproductor.

El flujo habitual es:

1. La aplicacion escanea la biblioteca configurada.
2. Agrupa los videos por serie, temporada y episodio.
3. Recupera o actualiza la cache.
4. Genera miniaturas cuando son necesarias.
5. Muestra el catalogo y permite reproducir los episodios.
6. Registra el historial y aplica las reglas de acceso.

## Pruebas

Ejecuta la suite de pruebas con:

```bash
python -m pytest -q
```

Las pruebas cubren, entre otros aspectos, el indice de episodios, la seguridad del acceso remoto, la migracion a SQLite y los subtitulos.

## Limitaciones conocidas

- La aplicacion depende de que la biblioteca multimedia este disponible en el equipo donde se ejecuta.
- La generacion de miniaturas y la transcodificacion inicial pueden consumir tiempo y espacio de almacenamiento.
- La configuracion de rutas de bibliotecas debe adaptarse a cada instalacion.
- Las acciones administrativas sobre el sistema operativo requieren una configuracion local adecuada.

## Licencia

Este proyecto no declara una licencia publica en este README. Anade una licencia antes de distribuirlo si quieres definir los permisos de uso, modificacion y redistribucion.
