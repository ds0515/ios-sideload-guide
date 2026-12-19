# Cómo instalar Feather en el iPhone con tu propio certificado

[English](../install-feather.md) · [中文](../zh/install-feather.md)

**Respuesta corta:** Feather también es un IPA, así que hay que firmarlo antes de que pueda firmar cualquier otra app. Descarga `Feather.ipa` desde su [página de releases](https://github.com/claration/feather/releases) y fírmalo una vez con tu `.p12` y tu `.mobileprovision` usando un firmador en el que ya confíes: otro firmador en el iPhone, `zsign` en un ordenador o un firmador web. Instala la copia firmada, activa el Modo de desarrollador si iOS lo pide, abre Feather e importa el mismo certificado en **Settings > Certificates**.

> Estado de las pruebas: los pasos se basan en el README y la wiki de Feather y en el README de zsign (enlaces fijados más abajo). Esta revisión no se ha vuelto a probar en un dispositivo; los nombres de los menús pueden cambiar entre versiones. Los botones de Feather se muestran en inglés; si tienes Feather en español, pueden aparecer traducidos.

## El problema

Tienes un certificado (P12 + mobileprovision + contraseña) que incluye el UDID de tu dispositivo y quieres Feather para firmar apps en el iPhone. Pero Feather no está en el App Store y un `Feather.ipa` sin firmar no se instala.

## Antes de empezar

- `certificate.p12`, su contraseña y el `profile.mobileprovision` correspondiente, todos de la misma entrega.
- El perfil incluye el UDID de tu dispositivo. Si no estás seguro, compruébalo con [What's inside a provisioning profile?](../whats-inside-a-provisioning-profile.md) (en inglés).
- La última versión de `Feather.ipa` desde <https://github.com/claration/feather/releases>. Descárgalo solo de ahí: una copia modificada podría hacer cualquier cosa con el certificado que importes después.

## Elige una forma de firmar Feather

| Forma | Qué necesitas | ¿Tu P12 sigue siendo privado? |
|-----|-------|-------------------------|
| A. Otro firmador en el iPhone (ESign, KSign, etc.) | Ese firmador ya instalado | Sí, se queda en el teléfono |
| B. `zsign` en un ordenador | Mac, Linux o Windows; un cable USB o Apple Configurator para instalar | Sí, se queda en tu ordenador |
| C. Un firmador web | Un navegador en el iPhone | **No**, subes el P12 y su contraseña |
| D. Primero AltStore o SideStore | Cuenta de Apple gratuita; renovación cada 7 días | Sí, pero Feather queda firmado con tu cuenta de Apple, no con tu certificado |

### A. Con otro firmador en el iPhone

1. Guarda `Feather.ipa` en la app Archivos.
2. En el firmador que ya tienes, importa el IPA, fírmalo con tu certificado e instálalo, igual que cualquier otra app.
3. Sigue con [Después de instalar](#después-de-instalar).

### B. Con zsign en un ordenador

[zsign](https://github.com/zhlynn/zsign) es un firmador de línea de comandos de código abierto.

```sh
zsign -k certificate.p12 -p 'TU_CONTRASEÑA_P12' -m profile.mobileprovision -o Feather-signed.ipa Feather.ipa
```

- `-k` el P12, `-p` su contraseña, `-m` el perfil de aprovisionamiento, `-o` el archivo de salida.
- Instala `Feather-signed.ipa` por USB, por ejemplo con Apple Configurator en un Mac o con `ideviceinstaller` de libimobiledevice. La opción `-i` de zsign firma e instala en un solo paso mediante `ideviceinstaller`.
- Pon la contraseña entre comillas para que la terminal no altere caracteres como `$` o `!`.

### C. Con un firmador web

La propia wiki de Feather muestra un firmador web que recibe el `.p12`, el `.mobileprovision`, la contraseña y el IPA, firma en su servidor e instala. Funciona, pero quien gestiona ese servidor recibe tu clave privada y tu contraseña, y podría firmar cualquier cosa con tu certificado. Mejor usa A o B. Si aun así usas un firmador web, que sea el de la empresa que te emitió el certificado (algunos proveedores lo incluyen en la página del pedido), no el de un sitio desconocido.

### D. Primero con AltStore o SideStore

Feather publica una fuente de AltStore (enlazada en su README). Al añadirla en AltStore Classic o SideStore se instala Feather firmado con tu cuenta de Apple gratuita, así que Feather sigue necesitando la renovación cada 7 días. Dentro de Feather puedes importar tu certificado y firmar otras apps con él. Consulta [AltStore vs SideStore vs Sideloadly](../altstore-vs-sidestore-vs-sideloadly.md) (en inglés).

## Después de instalar

1. En iOS 16 o posterior, si iOS indica que hace falta el Modo de desarrollador, abre **Ajustes > Privacidad y seguridad > Modo de desarrollador**, actívalo y reinicia. Con un certificado registrado a tu UDID no hay ningún desarrollador que validar en «VPN y gestión de dispositivos».
2. Abre Feather, ve a **Settings > Certificates**, toca **+** e importa el mismo `.p12`, `.mobileprovision` y contraseña. Pasos completos: [Cómo importar certificados en Feather](import-certificate-feather.md).
3. Firma e instala tu primera app desde **Library**.

## Si no funciona

- **«No se puede instalar» o «no se ha podido verificar su integridad»**: el perfil no incluye el UDID de este dispositivo, el P12 y el perfil son de entregas distintas o el certificado se ha revocado. Consulta [iOS signing and install errors: quick lookup](../signing-errors-quick-lookup.md) (en inglés).
- **Feather se instala pero se cierra nada más abrirlo**: normalmente el Modo de desarrollador está desactivado o el certificado se ha revocado. Consulta [My certificate was revoked. What now?](../certificate-revoked.md) (en inglés).
- **Las apps firmadas en Feather se quedan en «Ready»**: es el servidor de instalación de Feather, no tu certificado. La wiki de Feather lo explica en [Troubleshooting](https://github.com/claration/feather/wiki/Troubleshooting).

## Límites y riesgos

- Feather solo es tan fiable como el IPA que instalaste. Usa los releases oficiales.
- Cuando el certificado caduca o se revoca, Feather también deja de abrirse. Vuelve a firmar `Feather.ipa` con el nuevo certificado de la misma forma.
- No compartas en público tu P12, su contraseña ni tu UDID completo.

## Fuentes

- Feather: [README y enlaces de descarga](https://github.com/claration/feather), [releases](https://github.com/claration/feather/releases)
- Wiki de Feather (versión fijada): [Using an Apple Developer Account](https://github.com/claration/feather/wiki/Using-an-Apple-Developer-Account/2ecb8e822fd47e5dc942f82df381c0dcd7517077), [Troubleshooting](https://github.com/claration/feather/wiki/Troubleshooting/2ecb8e822fd47e5dc942f82df381c0dcd7517077)
- zsign (versión fijada): [README, uso](https://github.com/zhlynn/zsign/blob/9299685bab7ef99827e06e5dfda93af747386590/README.md#usage)
- Apple: [Enabling Developer Mode on a device](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)

## Relacionado

- [Cómo importar certificados en Feather](import-certificate-feather.md)
- [What are P12 and mobileprovision files?](../p12-and-mobileprovision.md) (en inglés)
- Ayuda de IPAFuse: [Cómo importar un certificado P12 en Feather](https://ipafuse.com/es/help/import-certificate-feather)

_Última actualización: 2026-12-19_
