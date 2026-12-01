# Puente

Tu Mac, tu PC con Windows y tu Linux, como si fueran una sola computadora: el mouse y el teclado pasan de una pantalla a otra,
copias en una y pegas en la otra, y te mandas archivos y links. Todo por tu red local, cifrado y sin cuentas.

## Descargar

- **Windows 10/11**: [Puente-Windows.exe](https://github.com/hectormonte1/puente-releases/releases/latest/download/Puente-Windows.exe)
- **Mac** (macOS 14 o superior, Intel o Apple Silicon): [Puente-Mac.zip](https://github.com/hectormonte1/puente-releases/releases/latest/download/Puente-Mac.zip)
- **Linux (beta)** (Ubuntu con GNOME en Wayland, x86_64): [Puente-Linux-x86_64.tar.gz](https://github.com/hectormonte1/puente-releases/releases/download/linux-v0.1.0/Puente-Linux-x86_64.tar.gz)

Los links de Windows y Mac siempre bajan la versión más nueva.

## Instalar

**Windows**: abre `Puente-Windows.exe`. Se instala solo (sin permisos de administrador) y queda en la barra junto al
reloj. Si Windows muestra "Windows protegió tu PC", elige **Más información → Ejecutar de todas formas**. Si pregunta
por el firewall, permite el acceso en redes privadas.

**Mac**: descomprime `Puente-Mac.zip` y arrastra **Puente** a Aplicaciones. Está notarizada por Apple, así que abre
sin avisos. Al abrirla, permite la red local y, para el mouse y el teclado, Accesibilidad.

**Linux (beta)**: `tar xzf Puente-Linux-x86_64.tar.gz && ./Puente-Linux-x86_64/install.sh`. Se instala en tu usuario
(sin contraseña), en el menú de aplicaciones y en Archivos (clic derecho → Scripts → «Enviar con Puente»). La primera
vez GNOME pregunta «Permitir control remoto»: acéptalo.

Luego abre Puente en las dos computadoras (misma red Wi-Fi), elige **Conectar** y confirma que las dos muestran el
mismo código de 6 dígitos.
