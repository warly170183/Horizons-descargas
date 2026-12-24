# Horizons: descargas

Instaladores de **Horizons**, un navegador con grupos de pestañas, cielo propio y bóveda de contraseñas: para **Windows 10 y 11** (con Windows Hello) y para **Android 8 o más nuevo** (con la huella o el bloqueo de pantalla). Lo del PC y lo del móvil no se sincroniza: cada uno guarda lo suyo.

**Descarga la última versión:** [Releases → la más reciente](https://github.com/warly170183/Horizons-descargas/releases/latest):

- Windows: `Horizons-<versión>-instalador.exe`
- Android: `Horizons-<versión>.apk`

## Instalar en Windows

1. Abre el instalador. La primera vez Windows dirá «Windows protegió su PC»: pulsa **Más información → Ejecutar de todas formas**.
2. Pulsa **Instalar**. No pide permisos de administrador.
3. Si quieres que los enlaces se abran con Horizons, pulsa **Hacer predeterminado** al final.

## Instalar en Android

1. Descarga el APK en el móvil y ábrelo.
2. La primera vez Android dirá que no permite instalar apps de esa fuente: toca **Ajustes → Permitir de esta fuente** y vuelve.
3. Toca **Instalar**. Si Play Protect no conoce la app, toca **Más detalles → Instalar de todas formas**.
4. Para que los enlaces se abran con Horizons: menú **⋮ → Ajustes → Hacer predeterminado**.

## Actualizaciones

Horizons se actualiza solo en los dos sistemas. Cada versión publicada aquí lleva un manifiesto firmado por plataforma (`horizons-actualizacion.json` para Windows y `horizons-android.json` para Android, cada uno con su `.firma`). Horizons solo instala una actualización si la firma es auténtica y la versión es más nueva que la que tienes. En Android, además, el sistema exige que el APK nuevo esté firmado con la misma clave que el instalado y pide confirmar la instalación.

## Desinstalar

- **Windows:** Configuración → Aplicaciones → Aplicaciones instaladas → Horizons → Desinstalar. Puedes elegir si se borran también tus datos.
- **Android:** mantén pulsado el icono → Desinstalar. Se borra todo lo de Horizons en el móvil, también la bóveda.

## Licencias de terceros

Horizons usa el motor WebView2 de Microsoft en Windows y Android System WebView en Android, e incluye:

- Fuentes **Inter** y **Space Grotesk**: SIL Open Font License 1.1.
- En Android, las bibliotecas **AndroidX** y **Jetpack Compose**: Apache License 2.0.
- Listas de bloqueo **EasyList** y **EasyPrivacy** (https://easylist.to/), con su licencia: https://easylist.to/pages/licence.html
- **NoCoin Filter List** (https://github.com/hoshsadiq/adblock-nocoin-list/): licencia MIT.
- **Online Malicious URL Blocklist** de malware-filter (https://gitlab.com/malware-filter/urlhaus-filter), con datos de URLhaus (abuse.ch): ver su licencia en esa página.
