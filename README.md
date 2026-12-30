# Control DMX AV

[Descargar para Windows x64 · 2.287](https://github.com/checobeltran/Control-DMX-AV-Descargas/releases/download/v2.287/Control-DMX-AV-v2.287-Windows-Setup.exe) · [Android en Google Play](https://play.google.com/store/apps/details?id=org.qlcplus.custom.remote) · [Sitio oficial](https://controldmxav.com/)

Diseña y opera tu iluminación en Windows. Vincula tu teléfono o tablet Android por QR para controlar el proyecto desde la misma red local. Las dos aplicaciones son gratuitas.

## Windows

1. En la [última versión estable](https://github.com/checobeltran/Control-DMX-AV-Descargas/releases/latest), descarga el instalador que termina en `Windows-Setup.exe` y el archivo `SHA256.txt`.
2. Desde PowerShell, ejecuta `Get-FileHash -Algorithm SHA256 .\Control-DMX-AV-v2.287-Windows-Setup.exe` para comprobar la versión 2.287. Verifica que la huella coincida con la del instalador en `SHA256.txt`.
3. Guarda tu trabajo y cierra la aplicación antes de actualizar. Comprueba las salidas DMX en tu proyecto antes de operar en vivo.

**Actualizaciones en Windows.** Desde la 2.287, en Diseño puedes abrir **Ayuda → Buscar actualizaciones** o dejar activada la consulta automática. Durante Play se aplazan las consultas. Si hay una nueva versión, elige **Actualizar ahora** para descargarla y verificar su SHA-256. Guarda el proyecto antes de elegir **Cerrar e instalar**.

El ejecutable instalado se llama `controldmxav.exe`. Si configuraste una excepción manual en el cortafuegos para conectar Android, revisa la ruta en tu red privada. Consulta la [guía de instalación](https://controldmxav.com/windows.html).

## Android

Abre **QR y dispositivos** en Windows con **Ctrl + R**. Conecta ambos equipos a la misma red local, escanea el código desde la app Android y elige los permisos en Windows.

## Créditos y archivos de distribución

Control DMX AV para Windows es un fork de [QLC+](https://www.qlcplus.org/). Cada entrega incluye las atribuciones correspondientes en la carpeta **Licencias**. Las [fuentes de terceros de la versión 2.287](https://github.com/checobeltran/Control-DMX-AV-Descargas/releases/download/v2.287/Control-DMX-AV-2.287-Fuentes-terceros.zip) se distribuyen junto con el instalador. Los archivos ZIP y TAR.GZ generados automáticamente por GitHub contienen esta guía.
