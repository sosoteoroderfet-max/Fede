# Fede

Explora películas y series, sigue próximas emisiones y organiza tus vídeos en Windows. Puedes trabajar en tu PC o conectar una biblioteca mediante SFTP, SMB, WebDAV o File Browser.

**[Descargar Fede 1.1.59 para Windows x64](https://github.com/sosoteoroderfet-max/Fede/releases/download/v1.1.59/Fede-1.1.59-Windows-x64.zip)** · [Todas las versiones](https://github.com/sosoteoroderfet-max/Fede/releases)

Si una versión anterior muestra un error de **Python.Runtime.dll** al abrirse, extrae el ZIP nuevo en una carpeta independiente. Conserva cualquier instalación anterior que contenga datos.

## Primer inicio

1. En Windows 10 u 11 de 64 bits, pulsa **Extraer todo** y elige una carpeta local con permisos de escritura. Abre **Fede.exe** desde la carpeta extraída. Mantén **bin** y **_internal** junto al ejecutable. Si falta [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/), instala Evergreen x64.
2. Sigue el asistente. Selecciona tu cliente BitTorrent, por ejemplo [qBittorrent](https://www.qbittorrent.org/download). Para consultar sus búsquedas, activa la interfaz web y los complementos de búsqueda en el cliente y configura el acceso en Fede.
3. Revisa las carpetas Para subir, Para reemplazar y Para recodificar. Introduce tu [clave de API v3 de TMDB](https://www.themoviedb.org/settings/api) para el catálogo. Trakt, aMule y el servidor son opcionales.
4. Si conectas un servidor, elige la carpeta que contiene tus bibliotecas y pulsa **Biblioteca → Escanear ahora**. El escaneo es manual y reutiliza las pistas identificadas de los archivos que siguen iguales. En **Ajustes → Ver guía** puedes volver al asistente.

## Uso diario

- **Catálogo y Seguimiento**. Elige tendencias de 24 horas, semana o mes (con Trakt), consulta próximas emisiones y títulos que te faltan. Abre una ficha, elige capítulos o una temporada completa, aplica filtros y selecciona los archivos que quieres descargar. Los filtros se recuerdan en este PC hasta que los cambies o pulses **Restablecer filtros**. Utiliza contenido que tengas derecho a descargar.
- **Pestañas de búsqueda**. La marca verde indica qué pestañas tienen selección. La barra inferior suma el número y el peso de los archivos de todas las pestañas. **Descargar selección** los envía juntos tras confirmar la lista. Si alguno falla, queda marcado para reintentarlo. **Desmarcar todo** vacía la selección completa. Pulsa **×** para cerrar una pestaña. Si se van a quitar marcas, Fede pide confirmación.
- **Resultados**. **Compatibilidad** indica si el formato cumple tu perfil. El idioma aparece junto a cada pista. **Español sin variante** indica que la muestra no permite distinguir castellano y latino. **Edición similar** sugiere coincidencias con otros capítulos por el grupo o las etiquetas del archivo. Cada vídeo se comprueba por separado. El desglose de qBittorrent indica qué complementos requieren acceso propio.
- **Filtros de resultados**. Abre **Desglose de qBittorrent** para ver cuántos archivos pasan los filtros, cuántos quedan sin confirmar y por qué se han descartado los demás. El resumen cuenta cada archivo una vez entre todas las pestañas de esa búsqueda. Los anuncios repetidos aparecen en el detalle de cada consulta. Los candidatos con datos pendientes aparecen de forma predeterminada. Pulsa **Ocultar sin confirmar** para apartarlos o **Incluir sin confirmar** para recuperarlos. Los archivos que incumplen un filtro quedan fuera. El nombre del archivo no garantiza el idioma de la pista.
- **Forzados e idiomas**. Desde Biblioteca o Para subir, revisa el idioma de las pistas y los subtítulos. En Ajustes → Catálogo añade la clave de [OpenSubtitles](https://www.opensubtitles.com/en/consumers) si quieres buscar forzados. Elige la edición antes de integrarla en el MKV. El reconocimiento de voz funciona en tu PC. La variante regional es orientativa.
- El contador de cada motor muestra cuántos archivos corresponden al título y capítulo entre todos los anuncios recibidos antes de aplicar tus filtros. Un archivo puede aparecer en varios motores y ocupar una sola fila. **Sin anuncios** indica que la búsqueda no recibió resultados. **Sin conexión** indica que aMule necesita conectarse a un servidor eD2k. Puedes usar Kad por separado.
- **Descargas y Recodificación**. Consulta el progreso y convierte los vídeos que lo necesiten según tu perfil de audio y vídeo. **Pausar** conserva el progreso. **Cancelar** quita la descarga de aMule o qBittorrent y borra sus datos parciales tras pedir confirmación. En un torrent con varios archivos se retira la tarea entera. Puedes volver a elegir el archivo desde la búsqueda para empezar de cero. Los parciales que quedaron en pausa en versiones anteriores se pueden reanudar si aún existen en aMule.
- **Descargas → En este PC** permite reproducir las copias con [VLC](https://www.videolan.org/vlc/) y eliminarlas del PC con confirmación. Abre **Pendientes de verificación** para confirmar el audio o los forzados antes de enviar el archivo. En **Verificar pistas**, elige el idioma de cada audio que reconozcas y pulsa **Guardar idiomas**. Puedes identificar solo el audio 3 y dejar los demás sin confirmar. Fede etiqueta la copia local sin recodificar. La decisión sobre los forzados se guarda en Fede. «Sin pista detectada» puede incluir traducciones incrustadas en la imagen.
- **Para subir**. Marca una serie, una temporada o capítulos sueltos. Comprueba el destino antes de enviar. Fede reutiliza las carpetas identificadas.
- **Biblioteca → Archivos**. Alterna entre **Por recodificar** y **Compatibles**. Despliega series y temporadas, ordena por tamaño y marca uno o varios vídeos para buscar otra versión o convertirlos con el perfil activo. Si un archivo solo contiene audio, abre **Sin vídeo** y pulsa **Buscar reemplazo**. Si faltan datos, abre **Sin confirmar → Analizar pendientes** para leer solo las pistas pendientes.
- **Archivos remotos**. Puedes renombrar, crear carpetas o borrar archivos ajenos a un envío en curso, incluso en la misma temporada. Fede protege las rutas de la cola y avisa si un cambio afecta a un archivo en uso. Durante el escaneo completo, espera a que se guarde el inventario.
- **Seguimiento**. Las películas y los episodios que envías desde **Para subir** dejan de aparecer como faltantes al entrar en la cola. Si cancelas el envío o falla, vuelven a aparecer si siguen ausentes. Solo los envíos confirmados cuentan en la biblioteca.
- **Limpieza local**. Fede retira las copias de las nuevas descargas gestionadas después de confirmar el envío o el reemplazo. Eliminar o descartar una versión también retira su original gestionado. Si un envío falla o está incompleto, conserva los archivos.
- **aMule**. Si otro usuario está recibiendo el archivo, Fede espera antes de retirar el original. Mantén las dos aplicaciones abiertas para terminar la limpieza.
- **qBittorrent**. Al completar o descartar todos los vídeos de un torrent gestionado, Fede deja de compartirlo y elimina sus archivos y extras identificados. Los documentos añadidos por separado se conservan. Consulta el estado en **Descargas → Historial**.
- **Subtítulos**. Si el torrent incluye un único SRT forzado en español identificado junto al vídeo, por ejemplo «Título.es.forced.srt», Fede lo integra en el MKV y comprueba las pistas. Para otras ediciones, revisa **Forzados e idiomas** antes de enviar.
- **Reemplazar**. Compara los vídeos o revisa el perfil de una conversión. Solo al confirmar se sustituye el archivo del servidor. Reserva espacio para ambos vídeos en el servidor.

Fede comprueba las actualizaciones al abrirse y cada cinco minutos. También puedes pulsar **Ajustes → Equipo → Buscar actualizaciones**. El ZIP incluye la guía de uso completa.

This product uses the TMDB API but is not endorsed or certified by TMDB. Fede uses Trakt but is not endorsed or certified by Trakt.

## Filtros y archivos de la biblioteca

**Peso máximo** permite elegir hasta 3, 6 o 12 GB, incluido el límite. En una temporada completa cuenta el peso de todo el torrent. Elige **Cualquiera** para incluir los archivos de peso desconocido.

En **Biblioteca → Archivos → Compatibles**, elige películas o series. Abre un archivo para ver qué significa su aviso de subtítulos. **Sin pista** indica que Fede no identificó forzados en español. **Sin coincidencias** significa que tampoco encontró una referencia fiable en OpenSubtitles. Solo marca **No necesarios** si has comprobado que esa edición no los necesita. **Solo audio** indica que al archivo le falta vídeo.

Durante un reemplazo, espera a que terminen el envío y la comprobación de la copia en el servidor. Cada fase muestra su propio avance. Puedes cancelar un escaneo mientras espera el acceso al servidor sin interrumpir el reemplazo.

## Bibliotecas en varios discos

En **Ajustes → Servidor** elige SFTP. Si todas las bibliotecas están juntas en un disco, puedes elegir **Carpeta común** y pulsar **Usar esta carpeta**.

1. Si usas discos o ubicaciones diferentes, selecciona **Varias rutas o discos → Añadir biblioteca**.
2. Entra en cada disco y marca la casilla de la carpeta final de películas o series. Utiliza las rutas que ves en WinSCP y elige carpetas con nombres distintos. También puedes pulsar **Añadir otra biblioteca** después de cerrar el explorador.
3. Comprueba la lista de rutas. En **Probar una subida** puedes elegir cada destino y comprobar la escritura, lectura y eliminación de un archivo temporal de 64 KiB.
4. Guarda los ajustes y pulsa **Biblioteca → Escanear ahora**. Fede recorre solo las carpetas seleccionadas, reúne los títulos en una vista y muestra el espacio de cada ruta por separado.

El tamaño de la biblioteca cuenta los archivos de esa carpeta. El espacio ocupado y el libre corresponden a todo su disco. Si seleccionas dos carpetas del mismo disco, comparten capacidad. Si el servidor no informa del espacio, Fede lo indica. Quitar una ruta de Ajustes conserva los archivos en el servidor.

## Acceso por Tailscale

En **Ajustes → Servidor**, marca **Conectar a través de Tailscale** y pulsa **Ver equipos de Tailscale**. Elige el servidor que contiene la biblioteca. Tailscale debe estar conectado en Windows y el equipo debe ser visible para tu cuenta.

- **WinSCP y SSH**. Elige SFTP, importa la sesión o indica los datos del servidor y comprueba la huella SHA-256 con WinSCP. Si el servidor tiene activado **Tailscale SSH**, selecciónalo en **Acceso SSH** y usa el usuario del sistema remoto. Para SSH convencional, elige el acceso que admite tu servidor, con **Contraseña del servidor**, **Clave privada** o **Agente SSH**. Si utilizas un archivo, selecciona tu clave privada local de OpenSSH o PPK Ed25519 desde **Elegir clave privada**. Escribe su frase solo si está protegida. También puedes cargar la clave en Pageant o el agente OpenSSH y seleccionar su huella en Fede. Puedes elegir **SCP** para las subidas si el servidor admite ese comando. La exploración, lectura y verificación requieren SFTP.
- **File Browser o WebDAV**. Indica el nombre completo del equipo con HTTPS, el puerto y la ruta del servicio. HTTP solo está disponible con una IP de Tailscale verificada en la lista de equipos. Escribe las credenciales del servicio.
- **SMB**. Abre primero la ruta de red del equipo compartido en el Explorador de Windows y selecciona esa carpeta desde Fede.

Pulsa **Explorar servidor**, elige la raíz de la biblioteca y guarda los ajustes. Si no puedes entrar, revisa los permisos de red, de SSH y de la carpeta con quien administra el servidor.

## Comparar versiones

Abre **Biblioteca → Archivos**, marca los vídeos y pulsa **Buscar reemplazos**. Cada pestaña muestra el tamaño y los códecs de su original. Los resultados indican la diferencia de espacio cuando se conoce el tamaño. El anuncio solo orienta. Comprueba las pistas del candidato antes de sustituirlo. Para actualizar los datos de un archivo concreto, selecciónalo y pulsa **Reanalizar pistas**.

Para reemplazar un archivo, reserva espacio en el servidor para el original y el candidato. Fede sube el candidato con un nombre temporal y comprueba su huella SHA-256. El original permanece en el servidor hasta que Fede ha verificado el envío y actualizado el inventario.

En **Reemplazar**, puedes **Retirar de la cola** una tarea pendiente o **Cancelar** durante la preparación, el envío o la verificación. Si el candidato ya llegó, pulsa **Continuar verificación** para aprovechar la subida. El intercambio final y la recuperación del original deben terminar sin interrupciones. Tras un corte de conexión, vuelve a conectar la misma biblioteca y usa **Comprobar y recuperar**.

## Conversión de vídeo

Fede calcula la tasa de vídeo según la duración, el tamaño del original y las pistas de audio. Si una conversión anterior superó el límite del 120 %, abre **Recodificación → Revisar**, revisa las pistas y pulsa **Convertir**.
