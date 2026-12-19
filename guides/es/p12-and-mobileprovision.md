# ¿Qué son los archivos P12 y mobileprovision?

[English](../p12-and-mobileprovision.md) · [中文](../zh/p12-and-mobileprovision.md)

**Respuesta corta:** Un archivo `.p12` contiene un certificado de firma y su clave privada, y se desbloquea con la contraseña del P12. Un perfil `.mobileprovision` indica qué certificado, identidad de app, capacidades y UDID de dispositivos están permitidos. Las apps de firma como ESign o Feather necesitan los dos, y tienen que venir de la misma entrega.

| Archivo | Contiene | Contraseña | Caducidad |
|------|----------|----------|--------|
| certificate.p12 | Certificado de firma + clave privada | Sí: la contraseña del P12, no la de tu cuenta de Apple | La fecha propia del certificado |
| profile.mobileprovision | Certificado permitido, App ID, capacidades, UDID registrados | No | Una fecha de perfil aparte |

## Problemas habituales

- **Contraseña incorrecta:** la contraseña pertenece a un P12 concreto. Una descarga dañada da el mismo error, así que vuelve a descargar el paquete original.
- **No coinciden:** el perfil tiene que permitir el certificado que hay dentro del P12. Cambiar el nombre de los archivos no lo arregla; usa el par que se entregó junto.
- **Fecha de caducidad futura pero las apps fallan:** puede que Apple haya revocado el certificado. Las fechas dentro de los archivos no cambian tras una revocación.

## ¿Los necesitas?

No para la vía gratuita. AltStore Classic, SideStore y Sideloadly crean automáticamente un certificado y un perfil de 7 días a partir de tu propia cuenta de Apple. Los archivos P12 y mobileprovision importan cuando firmas con el certificado exportado de tu propia cuenta de desarrollador o con uno de un proveedor. Consulta [Cómo importar certificados P12](import-p12-certificate.md).

## Mantenlos en privado

Cualquiera que tenga el P12 y su contraseña puede firmar apps con tu certificado. Guarda la contraseña en un gestor de contraseñas, separada del archivo, y nunca publiques ninguno de los dos.

## Fuentes

- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple: [Certificates overview](https://developer.apple.com/help/account/certificates/certificates-overview)

## Relacionado

- [Cómo importar certificados P12](import-p12-certificate.md)
- [Cómo importar certificados en Feather](import-certificate-feather.md)
- Ayuda de IPAFuse (en español): [Explicación de los archivos P12 y mobileprovision](https://ipafuse.com/es/help/p12-mobileprovision-explained)

_Última actualización: 2026-12-19_
