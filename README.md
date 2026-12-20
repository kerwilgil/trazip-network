<div align="center">
  <img src="assets/branding/trazip-logo-square.png" alt="Logo oficial de Trazip" width="144">
  <h1>TRAZIP 1.1.0</h1>
  <p><strong>Diagnóstico, observabilidad y análisis defensivo de redes y VoIP desde el escritorio.</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Go-backend-007D9C?logo=go&amp;logoColor=white" alt="Backend Go">
    <img src="https://img.shields.io/badge/Wails-desktop-A82F38?logo=wails&amp;logoColor=white" alt="Escritorio con Wails">
    <img src="https://img.shields.io/badge/React-TypeScript-3178C6?logo=react&amp;logoColor=white" alt="React y TypeScript">
    <img src="https://img.shields.io/badge/Idiomas-ES%20%7C%20EN-11675D" alt="Español e inglés">
  </p>
</div>

Trazip reúne diagnósticos de conectividad, análisis de tráfico e inteligencia de red en una sola sesión. Procesa las capturas localmente y distingue las observaciones de los datos que aportan proveedores externos.

## Descargas de TRAZIP 1.1.0

En [Descargas oficiales](https://github.com/kerwilgil/trazip-network/releases) encontrarás los paquetes publicados. Comprueba que el encabezado indique **v1.1.0** antes de descargar. Si todavía aparece una versión anterior, la nueva distribución sigue en preparación. Cada descarga tiene un archivo `.sha256` para verificar su integridad. Además, cada plataforma (Windows, macOS y Ubuntu) incluye su inventario de componentes SBOM en formato CycloneDX (`.cdx.json`).

| Plataforma | Paquete | Uso y límites |
|---|---|---|
| Windows amd64 | `TRAZIP-1.1.0-Setup.exe` o `TRAZIP-1.1.0-portable.zip` | Requiere WebView2. Para capturar en vivo desde un adaptador local, instala Npcap por separado. Puedes abrir PCAP y TXT sin Npcap. |
| macOS arm64 (Apple Silicon) | `TRAZIP-macos-1.1.0-arm64.zip` | **La app no está notarizada por Apple.** macOS puede mostrar una advertencia al abrirla. La captura local requiere acceso a BPF. Actualización manual. |
| Ubuntu 24.04 amd64 | `trazip_1.1.0_amd64.deb` | Sin captura en vivo, sin escaneo Wi-Fi y sin actualización automática. Funcionan el análisis de PCAP, las trazas SS7 TXT, OSINT y los demás módulos. |

**Modo portable en Windows.** Descomprime el ZIP completo en una carpeta con permisos de escritura y ejecuta `TRAZIP.exe` desde allí. Conserva las subcarpetas junto al ejecutable.

**Instalación en Ubuntu 24.04.** Ejecuta `sudo apt install ./trazip_1.1.0_amd64.deb` (instala las dependencias automáticamente) y abre `trazip` desde el menú de aplicaciones o la terminal.

Solo Windows dispone del actualizador integrado. La comprobación puede ser automática y el usuario confirma la descarga e instalación. En macOS y Ubuntu, descarga e instala manualmente el paquete nuevo.

## Novedades de 1.1.0

- **Trazas SS7 de AXE.** En el Analizador PCAP, pulsa **Abrir captura o traza SS7**. El filtro inicial muestra juntos los archivos `.pcap`, `.pcapng`, `.cap`, `.gz` y `.txt`. Elige un TXT del «C7 ISUP analyser for AXE» para revisar mensajes y llamadas. Los informes distinguen las trazas de texto de las capturas. VoIP mantiene su selector de capturas.
- **Wi-Fi en Windows.** La vista distingue radio apagada, radio encendida sin asociación y conexión activa. Si falla la consulta, indica que el estado de la radio es desconocido.
- **Catálogo CISA KEV.** La aplicación conserva el catálogo entre sesiones y lo renueva cuando falta, caduca o se daña. Distingue un catálogo no disponible de una búsqueda sin coincidencias.
- **Accesibilidad.** Las filas con detalles se pueden abrir y cerrar con el teclado. Mejoran el contraste en el tema claro, los nombres de los controles y la visibilidad del foco.

## Galería

| Resumen e informe de sesión | Analizador PCAP y flujos |
|---|---|
| ![Resumen de una sesión de demostración](assets/screenshots/resumen.png) | ![Flujos de una captura de demostración](assets/screenshots/pcap.png) |
| **Detalle de una llamada VoIP** | **Análisis de dominios** |
| ![Llamada SIP y diagnóstico de calidad RTP](assets/screenshots/voip.png) | ![Consulta de un dominio de demostración](assets/screenshots/dominios.png) |

Las capturas muestran datos de demostración en Windows.

## Funcionalidades

| Área | Qué permite hacer |
| --- | --- |
| Diagnóstico de red | Ping, traceroute, MTR, medición de rendimiento, monitores y exploración LAN/Wi-Fi según plataforma y permisos. |
| Tráfico y capturas | Leer PCAP/PCAPNG y analizar flujos, endpoints, DNS, HTTP, TLS/SNI y WebSocket. La captura en vivo requiere permisos y componentes del sistema. La recepción TZSP puede utilizar `tzsp-sender` cuando se incluye en el paquete. |
| Inteligencia IP, MAC y BGP | Clasificar rangos, consultar OUI, ASN, RDAP y RPKI, y examinar rutas y topologías. La topología observada no demuestra relaciones comerciales. |
| Dominios, web y OSINT | Consultar DNS, datos registrales y registros de correo, exportar resultados de dominio en XLSX o CSV comprimido, y explorar certificados, referencias CVE e infraestructura. El reconocimiento activo exige autorización y alcance definido. |
| VoIP y SS7 | Correlacionar SIP, SDP, RTP/RTCP, estimar calidad y reconstruir o exportar audio en formatos compatibles. Analizar SS7 sin conexión con los tipos de enlace y mensajes admitidos. |
| Contactos | Analizar teléfonos y correos localmente, consultar el plan de numeración de Panamá a partir de una copia de ASEP y solicitar reputación externa opcional mediante IPQualityScore. Una asignación histórica no identifica al titular ni al operador actual después de una portabilidad. |
| Investigación y reportes | Reunir sesiones, evidencias y resultados con atribución, contexto y límites para su revisión. |

La señalización SIP sobre TCP está soportada. El análisis pasivo de SIP sobre TLS requiere claves compatibles aportadas por el operador. Sin ellas, TLS se identifica como cifrado. Trazip no descifra SRTP.

## Privacidad y conexiones externas

- El análisis de capturas se realiza en el equipo. Trazip no envía telemetría propia ni sube capturas mediante el actualizador.
- «Consultar IP pública» contacta con ipify solo al pulsar el control. Los diagnósticos activos, las consultas externas y las descargas pueden transmitir los datos necesarios para esa operación y los metadatos normales de conexión.
- Las consultas pasivas usan fuentes externas sin sondear directamente el objetivo. IPQualityScore requiere habilitación, credencial protegida y confirmación de la consulta. Su respuesta no es una prueba de fraude.
- GeoLite2 requiere configuración de MaxMind. Los datasets descargables se gestionan desde Ajustes. En modo instalado se usan directorios por usuario. En portable, la mayoría de los datos operativos queda junto al ejecutable, aunque algunos ajustes protegidos pueden quedar en el perfil o en el almacén seguro.

El actualizador de Windows verifica la firma Ed25519 del manifiesto y los hashes SHA-256 de los binarios. Puede comprobar el canal al iniciar si está habilitado y requiere acciones explícitas para descargar e instalar. En un portable nuevo, la comprobación automática y las notificaciones del monitor empiezan desactivadas.

## Tecnología

TRAZIP utiliza Go 1.26.12 y Wails con una interfaz React y TypeScript en español e inglés. Este repositorio distribuye la aplicación y su documentación. El código fuente se gestiona por separado.
