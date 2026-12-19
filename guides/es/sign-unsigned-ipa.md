# Cómo firmar un IPA sin firmar

[English](../sign-unsigned-ipa.md) · [中文](../zh/sign-unsigned-ipa.md)

**Respuesta corta:** Un IPA sin firmar (o con firma falsa, «fakesigned») no se puede instalar hasta que se firma con un certificado y un perfil de aprovisionamiento que incluyan tu dispositivo. Gratis: deja que AltStore Classic, SideStore o Sideloadly lo firmen con tu cuenta de Apple (válido 7 días). Con un P12 + mobileprovision: fírmalo en el iPhone con Feather o ESign, o en un ordenador con una herramienta de código abierto como zsign. Firmar no arregla un IPA cifrado del App Store.

> Estado de las pruebas: recopilado de la documentación oficial de cada herramienta; esta revisión no se ha vuelto a probar en un dispositivo.

## El problema

Compilaste una app tú mismo, descargaste un IPA de los releases de un proyecto en GitHub o recibiste un IPA marcado como «unsigned». La instalación falla, o tu instalador dice que la firma falta o no es válida.

## Antes de empezar

- **Comprueba que el IPA está descifrado.** Los IPA que publican los desarrolladores y tus propias compilaciones normalmente lo están. Los IPA sacados del App Store están cifrados y fallan tras volver a firmarlos.
- Ten a mano el [UDID](find-iphone-udid.md) de tu dispositivo si vas a usar un certificado.
- No toques el IPA original; firma siempre una copia.
- Firma solo apps que sean tuyas o que tengas autorización para probar.

## Qué hace la firma

Firmar escribe una nueva firma de código en la app usando la clave privada de tu certificado, e incrusta un perfil de aprovisionamiento que indica qué dispositivos pueden ejecutarla. iOS comprueba ambas cosas al instalar y al abrir la app. Consulta [Archivos P12 y mobileprovision](p12-and-mobileprovision.md).

## Pasos gratuitos (cuenta de Apple)

1. Elige una herramienta: Sideloadly (ordenador), AltStore Classic (ordenador + AltServer) o SideStore (ordenador una vez). Consulta la [comparativa](altstore-vs-sidestore-vs-sideloadly.md).
2. Abre el IPA sin firmar en la herramienta. La herramienta pide a Apple un certificado y un perfil de desarrollo gratuitos para tu dispositivo, firma la app y la instala.
3. Con una cuenta gratuita, puede que se cambie el identificador de paquete de la app para que encaje con tu cuenta; es lo esperado.
4. Vuelve a firmar dentro de los 7 días.

## Pasos con un P12 + mobileprovision

En el iPhone (sin ordenador):

1. Instala un firmador en el dispositivo en el que confíes, como [Feather](import-certificate-feather.md) (código abierto, GPL-3.0). Si aún no lo tienes, consulta [Cómo instalar Feather con tu propio certificado](install-feather.md).
2. Importa el P12, su contraseña y el mobileprovision correspondiente.
3. Importa el IPA desde Archivos, elige **Sign**, comprueba el certificado seleccionado e inicia la firma.
4. Instala la copia firmada.

En un ordenador (avanzado): [zsign](https://github.com/zhlynn/zsign) es un firmador de línea de comandos de código abierto. Una llamada típica indica el P12 (`-k`), su contraseña (`-p`), el perfil (`-m`) y un archivo de salida (`-o`). Consulta su README para ver las opciones actuales antes de ejecutarlo.

## Cuándo encaja una opción de pago

Usa un certificado en lugar de una cuenta de Apple gratuita cuando la app tenga que seguir funcionando más de una semana sin ordenador, o cuando necesites más de 3 apps instaladas por sideload. Tu propia membresía del Apple Developer Program te da control total; un certificado para un dispositivo de un proveedor es una alternativa si no quieres una cuenta de desarrollador. Compáralos en [Cómo elegir un certificado de firma para iOS](choose-ios-signing-certificate.md).

## Límites y riesgos

- Las apps con extensiones, notificaciones push, iCloud o App Groups necesitan permisos que tu perfil puede no incluir. Las cuentas gratuitas están más limitadas en esto.
- Cambiar el identificador de paquete crea otra app distinta; sus datos no pasan a la nueva.
- Cualquiera que tenga tu P12 y tu contraseña puede firmar con tu certificado.

## Errores frecuentes

| Síntoma | Causa probable |
|---------|--------------|
| La firma funciona, pero la app se cierra al abrirla | IPA cifrado, o falta un permiso |
| «No se puede instalar» | El perfil no incluye este UDID, o el IPA no es compatible con esta versión de iOS |
| «No se ha podido verificar su integridad» | La firma y el perfil no coinciden; vuelve a firmar a partir del IPA original |
| Contraseña rechazada | Contraseña del P12 incorrecta o descarga del P12 dañada |

## Fuentes

- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple: [Choosing a membership](https://developer.apple.com/support/compare-memberships/)
- Feather: [repositorio de GitHub](https://github.com/claration/feather)
- zsign: [repositorio de GitHub](https://github.com/zhlynn/zsign)
- Sideloadly: [Web oficial y preguntas frecuentes](https://sideloadly.io/)

## Relacionado

- [Cómo instalar archivos IPA en el iPhone](install-ipa-on-iphone.md)
- [Cómo importar certificados P12](import-p12-certificate.md)
- Ayuda de IPAFuse (en español): [Cómo firmar un IPA en el iPhone sin una computadora](https://ipafuse.com/es/help/sign-ipa-without-computer)

_Última actualización: 2026-12-19_
