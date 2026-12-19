# Cómo instalar archivos IPA en el iPhone

[English](../install-ipa-on-iphone.md) · [中文](../zh/install-ipa-on-iphone.md)

**Respuesta corta:** iOS solo instala un archivo `.ipa` que lleve una firma válida para tu dispositivo. Tocar un IPA en la app Archivos no hace nada por sí solo. Necesitas una herramienta que firme el archivo (o que instale una copia ya firmada): la vía gratuita es AltStore Classic, SideStore o Sideloadly con tu propia cuenta de Apple, lo que obliga a volver a firmar cada 7 días. Un certificado registrado al UDID de tu dispositivo elimina la renovación semanal, pero cuesta dinero y Apple puede revocarlo.

> Estado de las pruebas: los pasos de abajo resumen la documentación oficial de cada herramienta. Esta revisión no se ha vuelto a probar en un dispositivo. Los nombres de los menús cambian entre versiones; sigue las etiquetas de tu copia de la herramienta.

## El problema

Tienes un archivo `.ipa` (un paquete de app de iOS) y lo quieres en tu iPhone o iPad, pero no hay opción de «Abrir» ni «Instalar», o iOS dice que la app «no se ha podido instalar».

## Antes de empezar

- El IPA tiene que estar **descifrado**. Los IPA sacados directamente del App Store están cifrados para la cuenta que los compró y no se pueden volver a firmar para otro dispositivo.
- La app tiene que ser compatible con tu versión de iOS y tu tipo de dispositivo.
- Instala solo apps que sean tuyas o que tengas autorización para probar.
- En la UE, Japón y Brasil, las apps distribuidas a través de una tienda de apps alternativa (por ejemplo AltStore PAL) son otra vía, con apps notarizadas; esta guía trata del sideload de un archivo IPA normal.

## Elige una vía

| Tienes | Vía | Coste | Renovación |
|----------|-------|------|---------|
| Un Mac o PC, Wi-Fi | AltStore Classic o Sideloadly con tu cuenta de Apple | Gratis | Cada 7 días |
| Un ordenador una vez, y después Wi-Fi | SideStore con tu cuenta de Apple | Gratis | Cada 7 días, en el dispositivo |
| Tu propia membresía de pago del Apple Developer Program | Xcode, Sideloadly o un firmador en el dispositivo | Cuota anual de Apple | Cuando caduca el perfil (hasta un año) |
| Un P12 + mobileprovision que incluyen tu UDID | Feather o ESign en el iPhone | Certificado de pago | Hasta que el certificado caduque o se revoque |

## Pasos: vía gratuita con ordenador (Sideloadly)

1. Instala Sideloadly en macOS o Windows desde [sideloadly.io](https://sideloadly.io/). En Windows, Sideloadly pide las versiones web (no las de Microsoft Store) de iTunes e iCloud.
2. Conecta el iPhone por USB, desbloquéalo y toca **Confiar** solo si el ordenador es tuyo.
3. Arrastra el IPA a Sideloadly e introduce el correo de tu cuenta de Apple. Usa una cuenta de Apple secundaria si prefieres no usar la principal.
4. Inicia la instalación y espera a que aparezca «Done».
5. En iOS 16 y posterior, activa **Ajustes > Privacidad y seguridad > Modo de desarrollador** si iOS lo pide, y reinicia.
6. Vuelve a firmar antes de que pasen 7 días. Sideloadly puede renovar automáticamente mientras el ordenador esté encendido y el teléfono sea accesible.

AltStore Classic funciona igual, salvo que primero instalas AltStore en el teléfono mediante AltServer y después abres los IPA desde dentro de AltStore. Consulta [AltStore vs SideStore vs Sideloadly](altstore-vs-sidestore-vs-sideloadly.md).

## Pasos: vía con certificado en el iPhone

1. Consigue un P12, su contraseña y un mobileprovision que incluyan el [UDID](find-iphone-udid.md) de tu dispositivo.
2. Impórtalos en un firmador en el dispositivo: [Feather](import-certificate-feather.md) u otro firmador ([importación general de P12](import-p12-certificate.md)).
3. Importa el IPA desde Archivos, fírmalo con ese certificado y toca instalar.
4. En iOS 16 y posterior, iOS puede pedir el Modo de desarrollador. Las apps firmadas con un certificado registrado a tu UDID **no** necesitan «confiar» en «VPN y gestión de dispositivos»; ese paso es solo para certificados empresariales.

## Cuándo encaja una opción de pago

Una vía de pago tiene sentido si no puedes acceder a un ordenador cada semana, necesitas más de 3 apps instaladas por sideload o quieres que las instalaciones duren meses en lugar de días. Hay dos tipos: tu propia membresía del Apple Developer Program (tú controlas la cuenta) o un certificado para un dispositivo comprado a un proveedor (la cuenta es de otra persona y tu UDID se registra en ella). Consulta [Cómo elegir un certificado de firma para iOS](choose-ios-signing-certificate.md).

## Límites y riesgos

- Cuentas de Apple gratuitas: los perfiles caducan 7 días después de emitirse; 3 apps por dispositivo; 10 App ID ([Apple](https://developer.apple.com/support/compare-memberships/)).
- Apple puede revocar cualquier certificado en cualquier momento; entonces todas las apps firmadas con él dejan de abrirse a la vez.
- Un IPA modificado de una fuente desconocida puede contener cualquier cosa. Firmar una app no la hace segura.
- Estas herramientas envían la contraseña de tu cuenta de Apple a Apple, pero aun así estás confiando en la herramienta que ejecutas.

## Errores frecuentes

- Descargar un IPA del App Store y esperar poder volver a firmarlo (los IPA cifrados fallan).
- Confiar en un desarrollador en «VPN y gestión de dispositivos» con un certificado personal (no hay nada en lo que confiar; activa el Modo de desarrollador si se pide).
- Dejar que pase la ventana de 7 días mientras estás de viaje.
- Mezclar un P12 de una entrega con un perfil de otra.

## Fuentes

- Apple: [Choosing a membership (free vs paid limits)](https://developer.apple.com/support/compare-memberships/)
- Apple: [Enabling Developer Mode on a device](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)
- Apple: [Distributing apps to your development devices](https://developer.apple.com/documentation/xcode/distributing-apps-to-your-development-devices)
- AltStore: [AltStore PAL v. AltStore Classic](https://faq.altstore.io/altstore-pal-v.-altstore-classic)
- SideStore: [Prerequisites](https://docs.sidestore.io/docs/installation/prerequisites)
- Sideloadly: [Web oficial y preguntas frecuentes](https://sideloadly.io/)

## Relacionado

- [Cómo firmar un IPA sin firmar](sign-unsigned-ipa.md)
- [Cómo instalar un IPA sin ordenador](install-ipa-without-computer.md)
- [Cómo solucionar «No se puede verificar la app»](unable-to-verify-app.md)
- Ayuda de IPAFuse (en español): [Cómo instalar apps fuera del App Store en iPhone en 2026](https://ipafuse.com/es/help/sideloading-iphone-2026)

_Última actualización: 2026-12-19_
