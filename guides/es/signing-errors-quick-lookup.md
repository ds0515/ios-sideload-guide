# Errores de firma e instalación en iOS: consulta rápida

[English](../signing-errors-quick-lookup.md) · [中文](../zh/signing-errors-quick-lookup.md)

**Respuesta corta:** La mayoría de los fallos de firma e instalación encajan en cuatro fases: instalación, primera apertura, deja de funcionar más tarde y errores de la herramienta de firma. La tabla de abajo relaciona cada mensaje habitual con su causa más probable y con lo primero que hay que comprobar. Hay una versión con buscador de esta misma referencia, con fuentes para cada entrada, gratis en [ipafuse.com/es/tools/signing-errors](https://ipafuse.com/es/tools/signing-errors).

> Esta guía la mantiene IPAFuse, un servicio comercial que vende certificados de firma de iOS para un solo dispositivo. No necesitas comprar nada para usarla: casi todas las soluciones de abajo empiezan por la vía gratuita, y las herramientas de firma gratuitas son la forma más rápida de aislar qué está roto.

> Estado de las pruebas: las causas y los primeros pasos se han recopilado de la documentación de Apple y de los artículos de ayuda de IPAFuse enlazados en «Relacionado»; esta revisión no se ha vuelto a probar en un dispositivo. Apple no documenta los códigos de error que muestran las herramientas de sideload, así que ninguna relación entre código y causa debe tomarse como un diagnóstico confirmado.

> Los mensajes se muestran como aparecen en un iPhone en español, con el texto en inglés entre paréntesis; la redacción exacta puede variar según la versión de iOS.

## Cómo usar esta página

Busca la fase que corresponde a tu síntoma, prueba el paso de «haz esto primero» y solo después revisa las causas más profundas. Dos hábitos ahorran más tiempo que ningún otro:

- **Prueba con otra app del mismo certificado.** Si fallan a la vez todas las apps firmadas con un certificado, el problema es el certificado; si solo falla una app, el problema es ese IPA.
- **Vuelve a firmar un IPA original sin tocar.** Un archivo modificado o transferido a medias produce los mismos errores que un certificado roto.

## Tabla de consulta rápida

| Mensaje | Fase | Causa más probable | Haz esto primero |
|---------|-------|--------------------|---------------|
| «No se puede instalar la app» ("Unable to Install App") | Instalación | El UDID no está en el perfil, o se mezclaron un P12 y un perfil de entregas distintas | Compara el UDID del dispositivo con el valor registrado, carácter a carácter |
| «…no se ha podido verificar su integridad» ("…its integrity could not be verified") | Instalación | Las mismas dos causas; también es posible un certificado revocado | Vuelve a firmar un IPA original sin tocar; confirma que el P12 y el perfil vinieron en una misma entrega |
| "Application verification failed" (en una herramienta de firma) | Instalación | El IPA firmado no pasó la comprobación del dispositivo: par o UDID que no coinciden, o el archivo se modificó tras firmarlo | Vuelve a firmar una vez el IPA original y guarda el texto completo del error de la herramienta |
| 0xE800801C / 0xE800801D / 0xE8008018 (herramientas de ordenador) | Instalación | Se suele atribuir a un fallo en la comprobación del perfil o de la firma; es una relación de la comunidad, Apple no documenta estos códigos | No diagnostiques por el código; haz las mismas comprobaciones de UDID, par y revocación |
| «No se puede verificar la app» ("Unable to Verify App") | Primera apertura | El certificado se revocó, o la red bloqueó la verificación en línea | Abre otras apps del mismo certificado; vuelve a intentarlo una vez en otra red |
| «Desarrollador empresarial no fiable» ("Untrusted Enterprise Developer") | Primera apertura | Un certificado empresarial en el que aún no se ha confiado: es un paso normal de una sola vez, no un fallo | Ajustes > General > VPN y gestión de dispositivos > Confiar, con conexión a internet |
| Se requiere el Modo de desarrollador | Primera apertura | Desde iOS 16, las apps instaladas por sideload quedan desactivadas hasta activar el Modo de desarrollador | Ajustes > Privacidad y seguridad > Modo de desarrollador, y reinicia cuando se pida |
| «Esta app ya no está disponible» ("This app is no longer available") | Deja de funcionar más tarde | El certificado se revocó, o llegó a su fecha de fin prevista | Prueba otras apps del mismo certificado para separar un problema del certificado de un daño en una sola app |
| Las apps se detienen en una fecha conocida | Deja de funcionar más tarde | Caducidad prevista: la fecha del perfil suele llegar antes | Comprueba qué fecha ha vencido; vuelve a firmar gratis (7 días) o sustituye el certificado |
| "Invalid provisioning profile" / perfil caducado / no coincide | Herramienta de firma | Archivos mezclados de dos entregas, o solo ha caducado el perfil | Importa juntos, como par, el P12 y el perfil de la entrega más reciente |
| «La contraseña del certificado … es incorrecta» ("The password for the certificate … is incorrect") | Herramienta de firma | Un espacio suelto en una contraseña pegada, la contraseña de una entrega anterior o un formato de P12 que iOS no puede leer | Escribe la contraseña a mano; si sigue fallando, lee el P12 con una herramienta de escritorio antes de volver a importarlo |
| Entitlements / capacidad que no coincide | Firma o instalación | La app (o una de sus extensiones) reclama una capacidad que el perfil no permite | Si es aceptable, firma sin las extensiones; si no, el perfil tiene que cubrir esa capacidad |
| "Bundle ID does not match the provisioning profile" | Herramienta de firma | El ID se editó a mano, o queda fuera del App ID del perfil | Restaura el bundle ID original y vuelve a firmar |
| La primera instalación falla en un solo dispositivo | Instalación | Se registró un UDID equivocado (se introdujo por error el número de serie o el IMEI), o el dispositivo nunca se registró | Lee el UDID completo en ese dispositivo y compáralo con el valor registrado |

## Lo que volver a firmar no puede arreglar

Tres causas necesitan archivos nuevos y no ajustes nuevos: un certificado **revocado** (no se puede recuperar), un **UDID equivocado** registrado al comprar (no se puede cambiar tras el registro) y un certificado **caducado** (la fecha de fin es definitiva). Todo lo demás de la tabla se arregla en el dispositivo o en la herramienta de firma. Consulta [Mi certificado de firma de iOS se ha revocado. ¿Y ahora qué?](certificate-revoked.md).

## Aísla el problema con la vía gratuita

Firmar el mismo IPA con una herramienta gratuita (AltStore, SideStore o Sideloadly, volviendo a firmar cada 7 días) es la prueba más rápida para separar causas: si la firma gratuita se instala pero el certificado de pago no, el problema está en el lado del certificado o del perfil; si no se instala ninguna, la causa probable es el propio IPA. Las cuentas gratuitas están limitadas a 3 apps por dispositivo y 7 días de validez ([Apple](https://developer.apple.com/support/compare-memberships/)).

## La consulta completa

La tabla de arriba está resumida. La [Búsqueda de errores de firma iOS](https://ipafuse.com/es/tools/signing-errors) gratuita de ipafuse.com recoge cada mensaje con sus causas probables por orden, cómo distinguirlas y qué se puede arreglar sin pagar. Buscas por mensaje o por código, el filtrado se hace en local en el navegador y cada entrada indica sus fuentes (documentación de Apple cuando existe) y los artículos de ayuda correspondientes.

## Fuentes

- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple Support: [Install custom enterprise apps on iOS](https://support.apple.com/en-us/118254)
- Apple: [Enabling Developer Mode on a device](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)
- Apple: [Certificates overview](https://developer.apple.com/help/account/certificates/certificates-overview)
- Apple: [Choosing a membership (free-account limits)](https://developer.apple.com/support/compare-memberships/)

## Relacionado

Fase de instalación:

- Ayuda de IPAFuse: [no se pudo verificar la integridad](https://ipafuse.com/es/help/integrity-could-not-be-verified) · [encuentra tu UDID](https://ipafuse.com/es/help/get-udid-iphone)
- Guía: [¿Cómo encuentro el UDID de mi iPhone?](find-iphone-udid.md)

Primera apertura:

- Ayuda de IPAFuse: [no se puede verificar la app](https://ipafuse.com/es/help/unable-to-verify-app) · [desarrollador empresarial no fiable](https://ipafuse.com/es/help/untrusted-enterprise-developer) · [Modo de desarrollador](https://ipafuse.com/es/help/enable-developer-mode-iphone)
- Guía: [Cómo solucionar «No se puede verificar la app»](unable-to-verify-app.md)

Deja de funcionar más tarde:

- Ayuda de IPAFuse: [cuánto dura un certificado](https://ipafuse.com/es/help/how-long-ios-certificate-lasts) · [certificado revocado](https://ipafuse.com/es/help/ios-certificate-revoked) · [la app ya no está disponible](https://ipafuse.com/es/help/app-no-longer-available)

Errores de la herramienta de firma:

- Ayuda de IPAFuse: [explicación de P12 y mobileprovision](https://ipafuse.com/es/help/p12-mobileprovision-explained) · [contraseña del P12 incorrecta](https://ipafuse.com/es/help/p12-password-incorrect)
- Guías: [¿Qué son los archivos P12 y mobileprovision?](p12-and-mobileprovision.md) · [Cómo firmar un IPA sin firmar](sign-unsigned-ipa.md)

_Última actualización: 2026-12-19_
