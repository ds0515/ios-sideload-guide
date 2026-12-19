# Cómo instalar un IPA sin ordenador

[English](../install-ipa-without-computer.md) · [中文](../zh/install-ipa-without-computer.md)

**Respuesta corta:** No existe una forma totalmente gratuita de instalar por sideload un IPA cualquiera sin tocar nunca un ordenador. La opción gratuita más cercana es SideStore: necesita un ordenador una vez para la configuración y después firma y renueva las apps en el iPhone por Wi-Fi cada 7 días. En la UE, Japón y Brasil, las apps notarizadas se pueden instalar desde tiendas alternativas como AltStore PAL sin ordenador. La vía sin ordenador para cualquier IPA es un firmador en el dispositivo (Feather, ESign) más un certificado que incluya tu UDID, y es de pago.

> Estado de las pruebas: recopilado de la documentación oficial; esta revisión no se ha vuelto a probar en un dispositivo.

## El problema

Solo tienes un iPhone o un iPad, sin Mac ni PC, y quieres instalar un `.ipa`.

## A quién se aplica

| Tu situación | Opción realista |
|----------------|------------------|
| Puedes pedir prestado un ordenador una vez | SideStore (gratis) |
| Vives en la UE, Japón o Brasil y la app se ofrece en una tienda alternativa | AltStore PAL u otra tienda alternativa (gratis o el precio de la app) |
| El desarrollador ofrece TestFlight | TestFlight desde el App Store (gratis) |
| Sin ningún ordenador, cualquier IPA | Certificado + firmador en el dispositivo (de pago) |

## Opción gratuita: SideStore (ordenador una vez)

Según la documentación de SideStore necesitas: iOS/iPadOS 15.0 o posterior con código de acceso, una cuenta de Apple, una conexión **Wi-Fi** (los datos móviles no bastan), la app LocalDevVPN del App Store y un ordenador solo para la primera instalación.

1. Instala LocalDevVPN y conéctala; permite la configuración de VPN.
2. En un ordenador, sigue la [guía de instalación](https://docs.sidestore.io/docs/installation/install) de SideStore para ponerlo en el teléfono.
3. A partir de ahí, abre los IPA en SideStore en el teléfono. Mantén LocalDevVPN activada siempre que instales, actualices o renueves.
4. Renueva dentro de los 7 días. Los límites de la cuenta de Apple gratuita (3 apps, 10 App ID) siguen aplicándose.

## Opción gratuita: tiendas alternativas (UE, Japón, Brasil)

AltStore PAL es una tienda de apps alternativa oficial. Instala apps **notarizadas** que los desarrolladores publican allí, sin ordenador y sin caducidad de 7 días. No instala archivos IPA cualesquiera que hayas descargado. Consulta [AltStore PAL v. AltStore Classic](https://faq.altstore.io/altstore-pal-v.-altstore-classic) y la [página de Apple sobre distribución de apps en la UE](https://developer.apple.com/support/dma-and-apps-in-the-eu/).

## Opción de pago: certificado + firmador en el dispositivo

1. Busca tu [UDID](find-iphone-udid.md) en Safari, sin ordenador.
2. Consigue un P12, su contraseña y un mobileprovision que incluyan ese UDID.
3. Instala un firmador en el dispositivo. En este paso se atasca mucha gente: el propio firmador es un IPA que hay que instalar con una firma válida. Usa el método que documenta su desarrollador o un enlace de instalación que ofrezca tu proveedor de certificados. Evita los espejos desconocidos, porque el firmador verá tu P12 y tu contraseña. Para Feather, consulta [Cómo instalar Feather con tu propio certificado](install-feather.md).
4. Importa el certificado ([guía de Feather](import-certificate-feather.md)), firma el IPA e instálalo.
5. En iOS 16 y posterior, activa el Modo de desarrollador si se pide. Con un certificado registrado a tu UDID no hace falta ningún paso de «confiar».

**Cuándo encaja:** no tienes acceso habitual a un ordenador, necesitas que las apps sigan funcionando más de 7 días o necesitas más de 3 apps. Compara opciones en [Cómo elegir un certificado de firma para iOS](choose-ios-signing-certificate.md).

## Límites y riesgos

- Los servicios de firma «sin ordenador» que te dan un certificado empresarial compartido por mucha gente se revocan a menudo y exigen confiar en el desarrollador en «VPN y gestión de dispositivos». Es preferible un certificado ligado a tu propio UDID.
- Apple puede revocar cualquier certificado en cualquier momento.
- Las webs que prometen «instala cualquier IPA con un toque, sin certificado» o usan un certificado compartido o no son lo que dicen.

## Errores frecuentes

- Esperar que SideStore renueve con datos móviles (necesita Wi-Fi y LocalDevVPN).
- Instalar un firmador desde un espejo cualquiera e importar después tu P12 en él.
- Confiar en un perfil de desarrollador empresarial que no reconoces.

## Fuentes

- SideStore: [Prerequisites](https://docs.sidestore.io/docs/installation/prerequisites), [Install](https://docs.sidestore.io/docs/installation/install)
- AltStore: [AltStore PAL v. AltStore Classic](https://faq.altstore.io/altstore-pal-v.-altstore-classic)
- Apple Developer: [Apps in the EU](https://developer.apple.com/support/dma-and-apps-in-the-eu/)
- Apple: [Install custom enterprise apps on iPhone](https://support.apple.com/en-us/118254)
- Feather: [repositorio de GitHub](https://github.com/claration/feather)

## Relacionado

- [AltStore vs SideStore vs Sideloadly](altstore-vs-sidestore-vs-sideloadly.md)
- [Cómo importar certificados P12](import-p12-certificate.md)
- Ayuda de IPAFuse (en español): [Firmar un IPA en el iPhone sin ordenador](https://ipafuse.com/es/help/sign-ipa-without-computer)

_Última actualización: 2026-12-19_
