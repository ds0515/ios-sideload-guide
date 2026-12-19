# Cómo importar certificados P12

[English](../import-p12-certificate.md) · [中文](../zh/import-p12-certificate.md)

**Respuesta corta:** Un P12 se importa en una **app de firma** (Feather, ESign y similares) junto con su `.mobileprovision` correspondiente y la contraseña del P12. No se instala desde los Ajustes del iPhone como un perfil de configuración. Descomprime la entrega en la app Archivos, elige en la pantalla de certificados del firmador el `.p12` y el `.mobileprovision` de la misma entrega, escribe la contraseña y guarda. Después comprueba que el perfil incluye tu dispositivo.

> Estado de las pruebas: recopilado del código fuente de Feather y de su documentación pública; los textos de ESign varían según la versión. Esta revisión no se ha vuelto a probar en un dispositivo.

## El problema

Recibiste `certificate.p12`, `profile.mobileprovision` y una contraseña (a menudo en un ZIP) y no sabes dónde van, o la importación falla con un error de contraseña o de que no coinciden.

## Antes de empezar

- Los dos archivos tienen que venir de la **misma entrega**. Un P12 solo funciona con un perfil que permita ese certificado.
- La contraseña pertenece a ese P12 concreto. No es la contraseña de tu cuenta de Apple.
- Instala primero la app de firma. Comprar o recibir un certificado no instala ningún firmador.
- Si los archivos llegan en un ZIP, tócalo en la app Archivos para descomprimirlo.

## Pasos (cualquier firmador en el dispositivo)

1. Abre la pantalla de certificados del firmador (en Feather: **Settings > Certificates** y luego **+**).
2. Elige el archivo `.p12`.
3. Elige el archivo `.mobileprovision`.
4. Escribe la contraseña del P12 y guarda.
5. Abre los detalles del certificado guardado. Comprueba la fecha de caducidad y, donde se muestre, que tu dispositivo está en la lista de dispositivos aprovisionados.

Feather tiene su propia página paso a paso: [Cómo importar certificados en Feather](import-certificate-feather.md).

### No instales el P12 en Ajustes

Al abrir un P12 desde Archivos, puede que se ofrezca instalarlo como perfil en Ajustes. Eso pone una identidad en el llavero del sistema, pero no da acceso a ella a ninguna app de firma. Para el sideload, impórtalo dentro del firmador.

## Alternativa gratuita

Si no tienes ningún P12, no te hace falta para la vía gratuita: AltStore Classic, SideStore y Sideloadly crean automáticamente un certificado de desarrollo de 7 días a partir de tu propia cuenta de Apple. Consulta [AltStore vs SideStore vs Sideloadly](altstore-vs-sidestore-vs-sideloadly.md).

## Cuándo encaja una opción de pago

Un P12 + mobileprovision viene o bien de tu propia membresía del Apple Developer Program (exportas el P12 desde Acceso a Llaveros en un Mac y descargas el perfil desde tu cuenta de desarrollador), o bien de un proveedor que registra tu UDID por ti. Consulta [Cómo elegir un certificado de firma para iOS](choose-ios-signing-certificate.md).

## Límites y riesgos

- Cualquiera que tenga el P12 y la contraseña puede firmar apps con él. Guárdalos en sitios distintos, por ejemplo el archivo en Archivos y la contraseña en un gestor de contraseñas.
- Que la importación funcione solo demuestra que los archivos se abren. No demuestra que el certificado no se haya revocado.
- Las fechas dentro de los archivos no cambian tras una revocación.

## Errores frecuentes

| Error o síntoma | Causa | Solución |
|------------------|-------|-----|
| Contraseña incorrecta | Contraseña de otro P12, una errata o una descarga dañada | Copia la contraseña de la misma entrega; vuelve a descargar el paquete |
| El certificado y el perfil no coinciden | Archivos de entregas distintas | Usa el par que se entregó junto |
| Botón de guardar desactivado | Solo se ha seleccionado uno de los dos archivos | Selecciona los dos archivos |
| Importado, pero las apps fallan con «No se puede instalar» | El perfil no incluye el UDID de este dispositivo | Revisa el UDID en el pedido o en el perfil |
| Importado, pero todas las apps dicen «No se puede verificar» | Certificado revocado | Consulta [certificado revocado](certificate-revoked.md) |

## Fuentes

- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple: [Certificates overview](https://developer.apple.com/help/account/certificates/certificates-overview)
- Feather: [pantalla de importación de certificados (código fuente)](https://github.com/claration/feather/blob/31ab6de455f2a6108f6830e343dee826310c03be/Feather/Views/Settings/Certificates/CertificatesAddView.swift)

## Relacionado

- [¿Qué son los archivos P12 y mobileprovision?](p12-and-mobileprovision.md)
- Ayuda de IPAFuse (en español): [El iPhone dice que la contraseña del certificado P12 es incorrecta](https://ipafuse.com/es/help/p12-password-incorrect), [Cómo importar archivos P12 y mobileprovision en ESign](https://ipafuse.com/es/help/import-certificate-esign)

_Última actualización: 2026-12-19_
