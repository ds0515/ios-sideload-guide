# Cómo actualizar una app instalada por sideload

[English](../update-sideloaded-app.md) · [中文](../zh/update-sideloaded-app.md)

**Respuesta corta:** Firma el nuevo IPA con el mismo método e instálalo encima de la app existente **sin borrarla antes**. iOS conserva los datos de la app cuando la nueva copia tiene el mismo identificador de paquete. Si el identificador de paquete cambia (algunas herramientas lo cambian a propósito), iOS instala una segunda app independiente y los datos antiguos no se trasladan. Haz copia de lo importante antes de actualizar.

> Estado de las pruebas: recopilado de la documentación de Apple y de cada herramienta. La conservación de datos al cambiar de certificado **no** se ha probado para esta guía y puede depender de la app.

## El problema

Ha salido una versión nueva de una app que instalaste por sideload y quieres actualizarla sin perder tus ajustes, sesiones iniciadas ni archivos.

## Antes de empezar

- Consigue el nuevo IPA de la misma fuente de confianza que la vez anterior.
- Anota qué herramienta y qué cuenta de Apple o certificado usaste la última vez.
- Haz copia de los datos de la app si ofrece una opción de exportar, o haz copia del dispositivo.

## Pasos

### Misma herramienta, misma cuenta o certificado (lo más seguro)

1. **Sideloadly:** carga el nuevo IPA e instala con la misma cuenta de Apple; deja cualquier ajuste del bundle ID igual que la última vez.
2. **AltStore Classic / SideStore:** usa la acción de actualizar de la app si su fuente ofrece actualizaciones, o abre el nuevo IPA en la misma tienda.
3. **Feather u otro firmador en el dispositivo:** importa el nuevo IPA, fírmalo con el mismo certificado, deja el identificador de paquete sin cambios e instala la copia de **Signed** encima de la app existente.
4. Abre la app y comprueba que tus datos siguen ahí.

### Cambiar de herramienta, cuenta o certificado

- De una **cuenta de Apple gratuita** a un certificado (o entre cuentas): las herramientas de cuenta gratuita suelen reescribir el identificador de paquete para que encaje con tu equipo. Por eso la copia firmada con el certificado puede ser una app distinta. Exporta antes los datos.
- Entre dos **certificados** con el mismo identificador de paquete: normalmente la instalación sustituye a la app antigua, pero puede que una copia firmada por otro equipo no pueda leer los datos guardados en el llavero. Cuenta con tener que volver a iniciar sesión.

## Nota sobre la vía gratuita

Con una cuenta de Apple gratuita, cada actualización cuenta contra los mismos límites de 3 apps y 10 App ID, y la nueva instalación recibe un perfil nuevo de 7 días. Renovar una app existente no es actualizarla; solo vuelve a firmar la misma versión.

## Cuándo encaja una opción de pago

Si las actualizaciones frecuentes te hacen chocar con los límites de App ID o con las firmas semanales, una cuenta de pago del Apple Developer Program o un certificado para tu UDID eliminan esos límites. Consulta [Cómo instalar un IPA sin renovación semanal](install-ipa-without-weekly-refresh.md).

## Límites y riesgos

- Borrar la app antes de instalar la actualización borra sus datos.
- Una actualización que requiera un iOS más reciente que el tuyo fallará con «No se puede instalar».
- Si tu certificado se revocó, actualizar con los mismos archivos no ayuda; consigue antes archivos nuevos ([certificado revocado](certificate-revoked.md)).

## Errores frecuentes

| Síntoma | Causa |
|---------|-------|
| Dos copias de la app en la pantalla de inicio | El identificador de paquete cambió al firmar |
| La actualización se instala, pero los ajustes han desaparecido | Otro identificador de paquete, app borrada antes de instalar, o datos del llavero de otro equipo |
| «No se puede instalar» | La nueva versión necesita un iOS más reciente, o el perfil no incluye este dispositivo |
| Límite de App ID alcanzado (cuenta gratuita) | Cada identificador de paquete distinto ocupa un App ID durante 7 días |

## Fuentes

- Apple: [Choosing a membership (App ID and app limits)](https://developer.apple.com/support/compare-memberships/)
- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- AltStore: [App IDs](https://faq.altstore.io/altstore-classic/app-ids)
- Feather: [repositorio de GitHub](https://github.com/claration/feather)

## Relacionado

- [Cómo firmar un IPA sin firmar](sign-unsigned-ipa.md)
- [Cómo importar certificados en Feather](import-certificate-feather.md)
- Ayuda de IPAFuse (en español): [¿Por qué mi app se cierra al abrirse después de instalarla por sideload?](https://ipafuse.com/es/help/sideloaded-app-crashes-on-launch)

_Última actualización: 2026-12-19_
