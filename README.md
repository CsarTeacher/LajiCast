# LajiCast

Plugin escolar para retransmitir desde OBS Studio a las aulas mediante WebRTC.

La base del proyecto es la plantilla oficial de plugins de OBS. MediaMTX proporciona el transporte WebRTC mediante sus interfaces publicadas. El instalador incluye el complemento, MediaMTX y la página de reproducción para las aulas.

## Alcance

- Emisión desde OBS en el ordenador central, independiente de la salida de OBS habitual.
- Acceso de las aulas desde un navegador.
- Reconexión automática del cliente.
- Lista de aulas conectadas y dirección de red.
- Ajustes de ruta de emisión, puertos, bitrate de vídeo, intervalo de fotograma clave y reconexión.
- Interfaz en español y marca LajiCast.

## Procedencia y licencias

El código, la interfaz, la configuración, el empaquetado y la documentación se crean en este proyecto desde la plantilla oficial de OBS. Solo se han reutilizado los tres formatos del icono de LajiCast.

La revisión y adaptación escolar se atribuye a **ProfeCésar**. Se conserva la licencia GPL-2.0 de la plantilla oficial de OBS. El paquete incluye MediaMTX 1.21.4 y conserva su licencia MIT en `data/MEDIAMTX-LICENSE`.

## Compatibilidad objetivo

- Windows 11 x64
- OBS Studio 33.0.3
- MediaMTX 1.21.4 incluido en el instalador

## Configuración

Desde el panel LajiCast de OBS, pulsa **Configuración** antes de iniciar la emisión. Puedes cambiar la ruta de emisión, los puertos de la página y WebRTC, el bitrate de vídeo, el intervalo de fotograma clave y el intervalo de reconexión. Los valores se guardan en el ordenador central y se aplican al iniciar LajiCast.

Los puertos predeterminados son 8000 (página de aulas), 8889 (señalización WebRTC) y 8189 (WebRTC UDP). Si cambias alguno, asegúrate de que la red y el cortafuegos del ordenador central permiten el tráfico por el puerto correspondiente.

Un bitrate de vídeo mayor consume más ancho de banda. Un intervalo de fotograma clave más corto puede ayudar a que una aula recién conectada reciba imagen antes.

## Versión 1.0.0

La versión 1.0.0 incorpora un diálogo de configuración en OBS para adaptar LajiCast a cada centro. La configuración se guarda en el ordenador central y el enlace de las aulas usa el puerto configurado.

Incluye reconexión automática configurable del cliente, bitrate de vídeo e intervalo de fotograma clave ajustables, panel de emisión y configuración en OBS, consulta de sesiones WebRTC y un instalador gráfico para Windows. La versión 1.0.0 se ha comprobado en Windows 11 con OBS Studio 33.0.3, con emisión de vídeo y audio y reproducción en los clientes. La plantilla de desarrollo usa el SDK de OBS 31.1.1.

## Compilar el instalador

El proyecto está orientado a Windows x64. Para compilarlo desde el código fuente se necesita Visual Studio 2022 con las herramientas de C++ y CMake, además de las dependencias de desarrollo de OBS. El archivo `installer/` contiene el código fuente del instalador; sus archivos compilados y las dependencias locales no se incluyen en el repositorio.
