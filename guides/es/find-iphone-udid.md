# ¿Cómo encuentro el UDID de mi iPhone?

[English](../find-iphone-udid.md) · [中文](../zh/find-iphone-udid.md)

**Respuesta corta:** iOS no muestra el UDID en Ajustes. En el propio dispositivo, abre en Safari una página de captura de UDID, descarga el perfil de configuración e instálalo desde Ajustes; después la página muestra el UDID. Sin perfil, conecta el dispositivo a un Mac y míralo en el Finder.

## UDID frente a otros identificadores

| Identificador | Aspecto | Dónde encontrarlo | ¿Lo usan los certificados de firma? |
|------------|-----------|------------------|-------------------------------|
| UDID | 25 caracteres con un guion (dispositivos actuales); 40 caracteres (antiguos) | Perfil de captura, o Finder en un Mac | Sí |
| Número de serie | 10–12 letras y números | Ajustes > General > Información | No |
| IMEI | 15 dígitos | Ajustes > General > Información | No |
| EID | 32 dígitos (eSIM) | Ajustes > General > Información | No |

## Opción 1: perfil en Safari (sin ordenador)

1. Abre la página de captura en **Safari** en el dispositivo que vas a usar, no en el navegador integrado de otra app.
2. Permite la descarga del perfil solo si reconoces el sitio.
3. Abre **Ajustes > Perfil descargado** (o General > VPN y gestión de dispositivos) y revísalo. Solo debería pedir el UDID; nunca necesita la contraseña de tu cuenta de Apple.
4. Instálalo, vuelve a Safari y copia el valor completo, incluido el guion.

iOS elimina un perfil descargado que no se instala en unos ocho minutos. Si no aparece «Perfil descargado», empieza de nuevo.

## Opción 2: Finder en un Mac

1. Conecta el dispositivo y confía en el ordenador solo si es tuyo.
2. Selecciona el dispositivo en el Finder, abre **General** y haz clic en la línea que hay bajo el nombre del dispositivo hasta que aparezca el UDID.
3. Haz clic con la tecla Control pulsada y elige **Copiar UDID**.

## Antes de comprar un certificado vinculado a un dispositivo

Copia y pega en lugar de escribirlo a mano, comprueba el valor en el dispositivo que vas a usar y no lo compartas en público. Un certificado registrado a un UDID no se puede pasar a otro teléfono.

## Fuentes

- Apple: [Locating device identifiers](https://developer.apple.com/documentation/xcode/locating-device-identifiers)
- Apple: [Find the serial number or IMEI on your iPhone](https://support.apple.com/en-us/108037)

## Relacionado

- [How to install IPA files on iPhone](../install-ipa-on-iphone.md) (en inglés)
- [Cómo elegir un certificado de firma para iOS](choose-ios-signing-certificate.md)
- Ayuda de IPAFuse (en español): [Cómo encontrar el UDID de tu iPhone o iPad](https://ipafuse.com/es/help/get-udid-iphone)

_Última actualización: 2026-12-19_
