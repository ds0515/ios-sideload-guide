# Mi certificado de firma de iOS se ha revocado. ¿Y ahora qué?

[English](../certificate-revoked.md) · [中文](../zh/certificate-revoked.md)

**Respuesta corta:** Un certificado revocado no se puede recuperar. Apple ha dejado de confiar en él, así que todas las apps firmadas con él fallan. Guarda tus archivos IPA originales, confirma la revocación con tu proveedor, consigue un certificado nuevo (muchos proveedores lo sustituyen gratis dentro de un periodo de garantía) y vuelve a firmar tus apps con el nuevo par.

## ¿Revocado, caducado o no cubre tu dispositivo?

| Caso | Cuándo dejan de funcionar las apps | A qué afecta | Solución habitual |
|------|----------------|------------------|-------------|
| Revocado | Antes de tiempo, cuando Apple lo decide | A todas las apps firmadas con ese certificado | Certificado nuevo; revisa la garantía del proveedor |
| Caducado | En la fecha de fin prevista | A todas las apps firmadas con ese certificado | Renovar |
| UDID fuera del perfil | Desde la primera instalación | Solo al dispositivo no registrado | Registrar el UDID correcto |

## Qué hacer, en orden

1. Guarda los archivos IPA originales.
2. Confirma el estado del certificado con tu proveedor.
3. Consigue el sustituto e importa juntos el **nuevo** P12 y el nuevo perfil; quita el antiguo de tu app de firma.
4. Vuelve a firmar a partir del IPA original e instala encima de la app existente para conservar sus datos cuando sea posible.

## Sobre las promesas

Ningún servicio puede impedir que Apple revoque un certificado. Compara las condiciones de garantía, como su duración y si la fecha de fin se reinicia tras una sustitución, en lugar de promesas de que un certificado no se puede revocar.

## Nota sobre la vía gratuita

Las apps firmadas con una cuenta de Apple gratuita no se «revocan» a los 7 días; simplemente caduca su perfil. Renuévalas o vuelve a firmarlas en AltStore, SideStore o Sideloadly. Consulta [AltStore vs SideStore vs Sideloadly](../altstore-vs-sidestore-vs-sideloadly.md) (en inglés).

## Fuentes

- Apple: [Certificates overview](https://developer.apple.com/help/account/certificates/certificates-overview)
- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)

## Relacionado

- [How to fix "Unable to Verify App"](../unable-to-verify-app.md) (en inglés)
- [How to update a sideloaded app](../update-sideloaded-app.md) (en inglés)
- [Cómo elegir un certificado de firma para iOS](choose-ios-signing-certificate.md)
- Ayuda de IPAFuse (en español): [¿Certificado de iOS revocado? Qué hacer a continuación](https://ipafuse.com/es/help/ios-certificate-revoked)

_Última actualización: 2026-12-19_
