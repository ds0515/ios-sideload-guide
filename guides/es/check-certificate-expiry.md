# Cómo comprobar cuándo caduca un certificado de firma de iOS

[English](../check-certificate-expiry.md) · [中文](../zh/check-certificate-expiry.md)

**Respuesta corta:** Dos fechas deciden cuándo deja de abrirse una app firmada: el periodo de validez del certificado que hay dentro del P12 y el `ExpirationDate` del perfil mobileprovision. Las apps se detienen en la **más temprana** de las dos, y Apple también puede revocar un certificado antes de que llegue cualquiera de ellas. Puedes leer ambas fechas en tu app de firma, en la página del pedido de tu proveedor o directamente en los archivos: en un Mac con Acceso a Llaveros o con el comando `security`.

> Esta guía la mantiene IPAFuse, un servicio comercial que vende certificados de firma de iOS para un solo dispositivo. No necesitas comprar nada para usarla; todas las comprobaciones descritas aquí también funcionan con las vías de firma gratuitas.

> Estado de las pruebas: los pasos para consultar las fechas siguen la nota técnica TN3125 de Apple y el artículo de ayuda de IPAFuse enlazado abajo. Los comandos de Mac no se volvieron a ejecutar para esta revisión, y los pasos en el dispositivo no se volvieron a probar en un dispositivo.

## Dos fechas, no una

Una configuración de firma es un par de archivos, y cada uno tiene su propia fecha de fin:

| Archivo | Dónde está la fecha | Qué limita |
|------|----------------------|----------------|
| certificate.p12 | El periodo de validez X.509 (Not Before / Not After) del certificado de firma que contiene | Si el certificado todavía puede firmar |
| profile.mobileprovision | El campo `ExpirationDate` de su lista de propiedades | Si iOS todavía acepta las apps firmadas con él |

Las dos tienen que seguir siendo válidas cuando iOS abre la app, así que la fecha que hay que vigilar es la más temprana. Un perfil nunca dura más que el certificado para el que se creó y, en la práctica, el perfil suele caducar antes, así que su fecha suele ser la que decide cuándo dejan de funcionar las apps. Así lo explica también el [artículo de ayuda de IPAFuse sobre la validez de los certificados](https://ipafuse.com/es/help/how-long-ios-certificate-lasts).

Una advertencia: las fechas impresas dentro de los archivos nunca cambian. Un certificado que Apple ha revocado sigue mostrando una fecha de caducidad futura, así que una fecha futura no demuestra que el certificado siga funcionando. Las apps que dejan de funcionar mucho antes de la fecha de fin suelen deberse a una revocación, no a una caducidad: consulta [Mi certificado se ha revocado](certificate-revoked.md).

## Comprobarlo en el iPhone

No necesitas un ordenador para obtener una respuesta útil:

1. **Abre la página de tu pedido** ([consulta de pedidos](https://ipafuse.com/es/order-lookup)). Indica si el certificado está activo o revocado y la fecha hasta la que dura la cobertura.
2. **Mira en la app de firma.** En ESign o Feather, abre el certificado importado: la mayoría de las apps de firma muestran la fecha de caducidad a su lado, y por separado la del perfil.
3. **Anota la más temprana de las dos fechas** en tu calendario, con un recordatorio una semana antes.

Si las apps dejan de funcionar antes de la fecha que muestra tu app de firma, trátalo como una posible revocación y revisa primero el estado del pedido.

**Vía gratuita:** los perfiles emitidos con una cuenta de Apple gratuita caducan 7 días después de emitirse, con un límite de 3 apps por dispositivo ([Apple](https://developer.apple.com/support/compare-memberships/)). Si firmas con AltStore, SideStore o Sideloadly, la fecha exacta importa menos, porque volver a firmar cada semana ya forma parte de la rutina.

## Comprobarlo en un Mac

**Desde el archivo del perfil** (funciona con `.mobileprovision` y con el `.provisionprofile` de macOS de Apple). El comando de abajo es el que usa la [nota técnica TN3125](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles) de Apple para quitar el envoltorio CMS y escribir la lista de propiedades:

```console
% security cms -D -i profile.mobileprovision -o profile.plist
```

Abre `profile.plist` en cualquier editor de texto y busca `ExpirationDate` (y `CreationDate`).

**Desde el certificado.** Haz doble clic en un archivo `.cer` y Acceso a Llaveros muestra sus fechas Not Before y de caducidad en el resumen del certificado. Para un P12 (certificado más clave privada), los comandos `pkcs12` y `x509` del manual de OpenSSL imprimen las fechas:

```console
% openssl pkcs12 -in certificate.p12 -nokeys -out cert.pem
% openssl x509 -in cert.pem -noout -dates
```

Se te pedirá la contraseña del P12; OpenSSL solo la usa para abrir el archivo en local. Nunca pegues un P12 ni su contraseña en una web en la que no confíes.

## Un comprobador gratuito, sin subir archivos

Si prefieres no ejecutar comandos, IPAFuse ofrece un [Comprobador de caducidad de certificados](https://ipafuse.com/es/tools/certificate-expiry-checker) gratuito que lee archivos `.cer`, `.pem`, `.der`, `.mobileprovision` y `.p12` en el navegador. El archivo nunca sale de tu dispositivo, y la contraseña de un P12 solo se usa en memoria: nunca se guarda ni se envía. La página muestra el sujeto, el emisor, las fechas de validez, los días que quedan y la huella SHA-256. Es un visor estático: lee las fechas, pero no comprueba en línea la revocación ni la cadena de certificados de Apple, así que puede decirte cuándo terminan los archivos, no si se han revocado.

## Fuentes

- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple: [Certificates overview](https://developer.apple.com/help/account/certificates/certificates-overview)
- Apple: [Choosing a membership (free-account limits)](https://developer.apple.com/support/compare-memberships/)
- Apple: [Keychain Access User Guide](https://support.apple.com/guide/keychain-access/mac)
- OpenSSL: manuales de los comandos [pkcs12](https://docs.openssl.org/3.0/man1/openssl-pkcs12/) y [x509](https://docs.openssl.org/3.0/man1/openssl-x509/)

## Relacionado

- [¿Qué son los archivos P12 y mobileprovision?](p12-and-mobileprovision.md)
- [Mi certificado de firma de iOS se ha revocado. ¿Y ahora qué?](certificate-revoked.md)
- [Cómo elegir un certificado de firma para iOS](choose-ios-signing-certificate.md)
- [¿Qué hay dentro de un perfil de aprovisionamiento?](whats-inside-a-provisioning-profile.md)
- Ayuda de IPAFuse (en español): [¿Cuánto dura un certificado de firma de iOS?](https://ipafuse.com/es/help/how-long-ios-certificate-lasts)

_Última actualización: 2026-12-19_
