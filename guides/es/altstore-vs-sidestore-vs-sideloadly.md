# AltStore vs SideStore vs Sideloadly

[English](../altstore-vs-sidestore-vs-sideloadly.md) · [中文](../zh/altstore-vs-sidestore-vs-sideloadly.md)

**Respuesta corta:** Los tres son gratuitos y firman las apps con tu propia cuenta de Apple, así que con una cuenta gratuita cada app caduca a los 7 días y puedes tener 3 a la vez. **Sideloadly** instala desde un Mac o un PC. **AltStore Classic** vive en el iPhone, pero renueva mediante AltServer en tu ordenador. **SideStore** solo necesita un ordenador para la configuración y después renueva en el iPhone por Wi-Fi con LocalDevVPN. AltStore PAL es otro producto: una tienda oficial de apps notarizadas en la UE, Japón y Brasil.

> Estado de las pruebas: recopilado de la web y la documentación oficial de cada proyecto a 2026-12-14. Esta revisión no se ha vuelto a probar en un dispositivo. Las funciones cambian entre versiones.

## El problema

Quieres la vía gratuita para instalar apps por sideload y no sabes qué herramienta encaja con cómo usas el teléfono.

## Comparativa

| | Sideloadly | AltStore Classic | SideStore |
|---|---|---|---|
| Dónde firma | En el ordenador | En el iPhone, con AltServer en un ordenador | En el iPhone |
| ¿Necesita ordenador? | Para instalar y renovar | Para la configuración y las renovaciones | Solo para la primera instalación |
| Renovación | Cada 7 días (cuenta gratuita); proceso de renovación automática en el ordenador | Cada 7 días, mediante AltServer en la misma red | Cada 7 días, en el dispositivo con LocalDevVPN y Wi-Fi |
| Sistema del ordenador | macOS, Windows | macOS, Windows | macOS, Windows, Linux, Chromebook (configuración) |
| iOS mínimo | iOS 7 o posterior (según su web) | Consulta la documentación de AltStore | iOS 15.0 |
| Código fuente | Cerrado | Abierto | Abierto |
| También funciona con una cuenta de desarrollador de pago | Sí | Sí | Sí |

Los límites de 7 días y 3 apps vienen de la cuenta gratuita de Apple, no de las herramientas ([Apple](https://developer.apple.com/support/compare-memberships/)).

## Cómo elegir

1. **Sueles estar cerca de tu propio ordenador:** Sideloadly es lo más sencillo; puede renovar automáticamente mientras el ordenador está encendido.
2. **Quieres una experiencia tipo tienda de apps en el teléfono y tu ordenador se queda encendido en casa:** AltStore Classic.
3. **Solo puedes usar un ordenador una vez:** SideStore. Mantén LocalDevVPN instalada y quédate en Wi-Fi al renovar.
4. **Estás en la UE, Japón o Brasil y la app se publica allí:** AltStore PAL, sin límite de 7 días, pero solo para apps notarizadas de sus fuentes.

## Pasos (resumen)

- Sideloadly: instálalo en el ordenador, conecta el iPhone, arrastra el IPA, introduce tu cuenta de Apple e instala. [sideloadly.io](https://sideloadly.io/)
- AltStore Classic: instala AltServer, úsalo para instalar AltStore en el teléfono y después abre los IPA en AltStore. [Instalar en Windows](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows), [Instalar en macOS](https://faq.altstore.io/altstore-classic/how-to-install-altstore-macos)
- SideStore: instala LocalDevVPN, sigue una vez la guía de instalación en un ordenador y después usa SideStore en el teléfono. [Documentación de SideStore](https://docs.sidestore.io/docs/installation/prerequisites)

En iOS 16 y posterior, las apps firmadas así pueden requerir el Modo de desarrollador.

## Cuándo encaja una opción de pago

Ninguna de estas herramientas puede quitar la caducidad de 7 días de una cuenta gratuita. Si la renovación semanal no encaja con tu día a día, o necesitas más de 3 apps, usa una cuenta de pago del Apple Developer Program en las mismas herramientas (los perfiles duran hasta un año) o un certificado con un firmador en el dispositivo. Consulta [Cómo instalar un IPA sin renovación semanal](install-ipa-without-weekly-refresh.md).

## Límites y riesgos

- Das a la herramienta las credenciales de tu cuenta de Apple para que pueda comunicarse con Apple. Mucha gente usa una cuenta de Apple secundaria.
- Si se te pasa una renovación, las apps dejan de abrirse hasta que las vuelvas a firmar; los datos de la app normalmente se conservan si renuevas en lugar de borrar.
- Las cuentas gratuitas no pueden usar muchas capacidades (por ejemplo, algunas extensiones y las notificaciones push).

## Errores frecuentes

- Usar dos de estas herramientas con la misma cuenta de Apple y chocar con el límite de 10 App ID.
- Esperar que SideStore renueve con datos móviles.
- Confundir AltStore PAL (tienda) con AltStore Classic (sideload de IPA).

## Fuentes

- Apple: [Choosing a membership](https://developer.apple.com/support/compare-memberships/)
- AltStore: [AltStore PAL v. AltStore Classic](https://faq.altstore.io/altstore-pal-v.-altstore-classic), [GitHub](https://github.com/altstoreio/AltStore)
- SideStore: [Prerequisites](https://docs.sidestore.io/docs/installation/prerequisites), [GitHub](https://github.com/SideStore/SideStore)
- Sideloadly: [Web oficial y preguntas frecuentes](https://sideloadly.io/)

## Relacionado

- [Cómo instalar archivos IPA en el iPhone](install-ipa-on-iphone.md)
- [Cómo instalar un IPA sin ordenador](install-ipa-without-computer.md)
- Ayuda de IPAFuse: [ESign vs. Feather vs. Sideloadly vs. AltStore](https://ipafuse.com/es/help/esign-vs-feather-vs-sideloadly-vs-altstore)

_Última actualización: 2026-12-19_
