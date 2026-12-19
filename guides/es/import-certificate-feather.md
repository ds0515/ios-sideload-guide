# Cómo importar certificados en Feather

[English](../import-certificate-feather.md) · [中文](../zh/import-certificate-feather.md)

**Respuesta corta:** En Feather, abre **Settings > Certificates**, toca **+**, elige **Import Certificate File** para el `.p12` e **Import Provisioning File** para el `.mobileprovision`, escribe la contraseña del P12 y toca **Save**. Después importa un IPA en **Library**, elige **Sign**, comprueba el certificado seleccionado, toca **Start Signing** e instala la copia que aparece en **Signed**.

> Estado de las pruebas: los nombres de los botones se han tomado del código abierto de Feather (commit fijado más abajo) y de su interfaz pública. Esta revisión no se ha vuelto a probar en un dispositivo; la posición de los menús puede cambiar entre versiones. Los botones se muestran en inglés; si tienes Feather en español, pueden aparecer traducidos.

## El problema

Ya tienes Feather instalado y un certificado (P12 + mobileprovision + contraseña), y quieres firmar e instalar IPA en el iPhone sin ordenador.

## Sobre Feather

Feather es un gestor e instalador de apps gratuito y de código abierto (GPL-3.0) que funciona en el propio dispositivo y firma con certificados del Apple Developer Program. No incluye ningún certificado, y él mismo es un IPA que primero hay que instalar con una firma válida. Descárgalo desde su [repositorio de GitHub](https://github.com/claration/feather); si todavía no lo tienes instalado, consulta [Cómo instalar Feather con tu propio certificado](install-feather.md).

## Antes de empezar

- Feather ya instalado y abriéndose correctamente.
- `certificate.p12`, su contraseña y el `profile.mobileprovision` correspondiente, de la misma entrega y descomprimidos en la app Archivos.
- Un IPA descifrado que sea tuyo o que tengas permiso para probar. Guarda una copia del original.

## Pasos

### 1. Añadir el certificado

1. Abre **Settings** y luego **Certificates**. Toca **+** (si la lista está vacía puede aparecer **Import** en su lugar).
2. En **New Certificate**, toca **Import Certificate File** y elige el `.p12`.
3. Toca **Import Provisioning File** y elige el `.mobileprovision`.
4. Escribe la contraseña del P12 en **Password**. Déjala vacía solo si el P12 realmente no tiene contraseña.
5. Si quieres, añade un nombre y toca **Save**. **Save** no se activa hasta que eliges los dos archivos.

### 2. Comprobarlo

Abre **Get Info** del certificado. Donde esté disponible, mira **Expires**, **Revoked** y **Provisioned Devices**, y comprueba que tu dispositivo aparece en la lista. Una fecha de caducidad futura no demuestra que el certificado no se haya revocado.

### 3. Firmar e instalar un IPA

1. Abre **Library**, toca **+**, elige **Import from Files** y selecciona el IPA.
2. En **Imported**, elige **Sign** entre las acciones de la app.
3. En **Signing**, comprueba que está seleccionado el certificado correcto si guardaste más de uno.
4. Toca **Start Signing** y espera al resultado.
5. Busca la copia en **Signed** e instálala. Firmar e instalar son pasos distintos.
6. En iOS 16 o posterior, iOS puede pedirte que actives el Modo de desarrollador (**Ajustes > Privacidad y seguridad > Modo de desarrollador**). Con un certificado registrado a tu UDID no hay ningún desarrollador que validar.

## Si falla la importación

- **Error de contraseña**: copia la contraseña del archivo de texto que viene con el certificado en lugar de escribirla, y revisa que no haya un espacio al final ni un carácter parecido. La contraseña solo sirve para este P12; la de otra entrega no funcionará.
- **Save sigue desactivado**: falta uno de los dos archivos, o el archivo sigue dentro del ZIP. Descomprímelo antes en la app Archivos.
- **La importación funciona pero las apps firmadas no se instalan**: el P12 y el perfil son de entregas distintas, o el perfil no incluye el UDID de este dispositivo. Revisa **Provisioned Devices** en **Get Info**.

## Alternativa gratuita

Feather necesita un certificado del Apple Developer Program. Si no tienes ninguno y no quieres pagar, usa una herramienta con cuenta de Apple gratuita (SideStore, AltStore Classic o Sideloadly) y acepta la renovación cada 7 días. Consulta [AltStore vs SideStore vs Sideloadly](../altstore-vs-sidestore-vs-sideloadly.md) (en inglés).

## Cuándo encaja una opción de pago

Feather es la herramienta adecuada cuando tienes un P12 y un perfil que incluyen tu UDID, ya sea de tu propia membresía de desarrollador o de un proveedor. Consulta [How to choose an iOS signing certificate](../choose-ios-signing-certificate.md) (en inglés).

## Límites y riesgos

- Feather guarda tu P12 en el dispositivo. Bloquea el teléfono y no compartas copias de seguridad que lo contengan.
- Cambiar el identificador del paquete o quitar extensiones al firmar crea otra app distinta o puede romper funciones; deja los valores por defecto salvo que sepas por qué los cambias.
- Feather no puede impedir que Apple revoque un certificado.

## Errores frecuentes

- Importar el P12 y el perfil de dos entregas distintas.
- Tocar la app en **Imported** esperando que se instale (solo se instala la copia de **Signed**).
- Volver a firmar una copia ya modificada tras un fallo en lugar del IPA original.

## Fuentes

- Feather: [repositorio de GitHub](https://github.com/claration/feather)
- Código de Feather (fijado): [CertificatesAddView.swift](https://github.com/claration/feather/blob/31ab6de455f2a6108f6830e343dee826310c03be/Feather/Views/Settings/Certificates/CertificatesAddView.swift), [CertificatesInfoView.swift](https://github.com/claration/feather/blob/31ab6de455f2a6108f6830e343dee826310c03be/Feather/Views/Settings/Certificates/Info/CertificatesInfoView.swift)
- Apple: [Enabling Developer Mode on a device](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)

## Relacionado

- [Cómo instalar Feather con tu propio certificado](install-feather.md)
- [How to import P12 certificates](../import-p12-certificate.md) (en inglés)
- [How to update a sideloaded app](../update-sideloaded-app.md) (en inglés)
- Ayuda de IPAFuse: [Cómo importar un certificado P12 en Feather](https://ipafuse.com/es/help/import-certificate-feather)

_Última actualización: 2026-12-19_
