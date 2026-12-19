# Cómo instalar un IPA sin renovación semanal

[English](../install-ipa-without-weekly-refresh.md) · [中文](../zh/install-ipa-without-weekly-refresh.md)

**Respuesta corta:** La renovación de 7 días viene de la cuenta gratuita de Apple: sus perfiles de aprovisionamiento caducan 7 días después de emitirse. Para dejar de renovar cada semana necesitas una firma que dure más: tu propia membresía de pago del Apple Developer Program (perfiles de hasta un año), un certificado cuyo perfil incluya tu UDID o, para apps notarizadas en la UE, Japón o Brasil, una tienda alternativa como AltStore PAL. TrollStore evita la caducidad solo en un conjunto reducido de versiones antiguas de iOS.

> Estado de las pruebas: recopilado de la documentación de Apple y de cada proyecto; esta revisión no se ha vuelto a probar en un dispositivo.

## El problema

Las apps que instalaste por sideload con AltStore Classic, SideStore o Sideloadly dejan de abrirse al cabo de una semana, o siempre se te olvida renovarlas.

## Por qué pasa

Con una cuenta de Apple gratuita, Apple permite hasta 3 apps por dispositivo y 10 App ID, y los perfiles de aprovisionamiento que permiten que una app funcione caducan 7 días después de emitirse ([Apple](https://developer.apple.com/support/compare-memberships/)). Ninguna herramienta puede alargar ese plazo; solo pueden volver a firmar automáticamente antes de que se acabe.

## Opciones gratuitas

| Opción | Qué hace | Inconveniente |
|--------|--------------|-------|
| Automatizar la renovación | El proceso de Sideloadly, AltServer o la renovación en el dispositivo de SideStore vuelven a firmar antes del día 7 | Sigue siendo semanal; la renovación tiene que salir bien |
| AltStore PAL (UE, Japón, Brasil) | Instala apps notarizadas sin caducidad | Solo apps publicadas en sus fuentes, no cualquier IPA |
| TrollStore | Instala apps de forma permanente | Solo iOS 14.0 beta 2 – 16.6.1, 16.7 RC (20H18) y 17.0; nunca 16.7.x ni 17.0.1+ ([TrollStore](https://github.com/opa334/TrollStore)) |

Si solo necesitas renovar de forma fiable, la solución más barata suele ser SideStore con renovación por Wi-Fi, o dejar el ordenador encendido con Sideloadly o AltServer.

## Opciones de pago

**Tu propia membresía del Apple Developer Program.** La cuota anual de Apple te da perfiles que duran hasta un año y hasta 100 dispositivos por tipo de dispositivo y año de membresía. Puedes usarla en Sideloadly, AltStore, Xcode o un firmador en el dispositivo. Tú controlas la cuenta y el certificado no se comparte con desconocidos, aunque Apple aún puede revocarlo por motivos de sus normas. Es la opción más sólida si te sientes cómodo gestionando una cuenta de desarrollador.

**Un certificado para tu UDID de un proveedor.** Recibes un P12, su contraseña y un mobileprovision que incluyen tu dispositivo; firmas en el iPhone con [Feather](import-certificate-feather.md) o ESign. Las apps funcionan hasta que el certificado caduca o se revoca, sin renovación semanal. La cuenta pertenece al proveedor, así que comprueba qué pasa si Apple la revoca.

Aviso: estas guías las mantiene el equipo de soporte de IPAFuse, e IPAFuse vende certificados de este tipo para un solo dispositivo. Los planes se diferencian por la duración de la garantía ante revocación (90, 180 o 350 días en el momento de escribir esto); consulta la [página de precios](https://ipafuse.com/es/pricing) para ver las condiciones y los métodos de pago actuales. Cualquier proveedor puede servir; compara sus condiciones de garantía en lugar de sus promesas.

## Pasos (vía con certificado)

1. Busca tu [UDID](find-iphone-udid.md).
2. Consigue un P12 + mobileprovision que lo incluyan.
3. Importa los dos en un firmador en el dispositivo y firma tu IPA ([guía de importación](import-p12-certificate.md)).
4. Instala. En iOS 16+ activa el Modo de desarrollador si se pide; no hay ningún desarrollador en el que confiar.
5. Guarda el IPA original y los archivos del certificado en un sitio seguro para volver a firmar más adelante.

## Límites y riesgos

- Un certificado de pago elimina la caducidad de 7 días, no el riesgo de revocación. Cuando Apple lo revoca, todas las apps firmadas con él dejan de funcionar a la vez.
- Las garantías de «nunca se revoca» no son posibles. Fíjate en cambio en si la sustitución es gratuita durante un periodo de garantía y si la fecha de fin se reinicia.
- Los certificados empresariales compartidos entre muchos usuarios se revocan más a menudo y exigen un paso de confianza en «VPN y gestión de dispositivos».

## Errores frecuentes

- Comprar un certificado para un UDID equivocado (no se puede pasar a otro dispositivo).
- Suponer que una fecha de caducidad posterior dentro del archivo significa que no se ha revocado.
- Borrar la app antes de volver a firmarla, lo que elimina sus datos.

## Fuentes

- Apple: [Choosing a membership](https://developer.apple.com/support/compare-memberships/)
- Apple: [Devices overview (100 devices per type)](https://developer.apple.com/help/account/devices/devices-overview/)
- Apple: [Purchase and activation](https://developer.apple.com/support/purchase-activation/)
- AltStore: [AltStore PAL v. AltStore Classic](https://faq.altstore.io/altstore-pal-v.-altstore-classic)
- TrollStore: [repositorio de GitHub](https://github.com/opa334/TrollStore)

## Relacionado

- [Mi certificado de firma de iOS se ha revocado. ¿Y ahora qué?](certificate-revoked.md)
- [Cómo elegir un certificado de firma para iOS](choose-ios-signing-certificate.md)
- Ayuda de IPAFuse (en español): [Instalar por sideload sin el límite de 7 días](https://ipafuse.com/es/help/sideload-without-7-day-limit)

_Última actualización: 2026-12-19_
