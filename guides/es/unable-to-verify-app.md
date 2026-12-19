# Cómo solucionar «No se puede verificar la app» en el iPhone

[English](../unable-to-verify-app.md) · [中文](../zh/unable-to-verify-app.md)

**Respuesta corta:** iOS no ha podido confirmar que el certificado de la app sigue siendo válido para este dispositivo. Conéctate a internet, pon la fecha y la hora en automático y vuelve a abrir la app. Si fallan todas las apps del mismo certificado, probablemente el certificado se ha revocado o ha caducado y hay que sustituirlo. Si solo falla una app, vuelve a firmarla a partir del IPA original. Activar el Modo de desarrollador o confiar en un desarrollador no arregla un certificado revocado.

> Estado de las pruebas: la lista de comprobación refleja el comportamiento documentado por Apple y casos habituales de soporte. Esta revisión no se ha vuelto a probar en un dispositivo.

## El problema

Tocas una app instalada por sideload e iOS muestra **«No se puede verificar la app»** (a veces con «Se necesita una conexión a internet para verificar…»), y la app no se abre.

## ¿Qué mensaje te aparece?

| Mensaje | Cuándo | Normalmente significa |
|---------|------|---------------|
| No se puede verificar la app | Al abrir | Sin internet al verificar, certificado revocado o caducado, o un perfil que no incluye este dispositivo |
| No se puede instalar | Al instalar | La app no encaja con el dispositivo, el perfil o la versión de iOS |
| No se ha podido verificar su integridad | Al instalar o abrir | La firma y el perfil de la copia firmada no coinciden |
| Desarrollador empresarial no fiable | Al abrir | Un certificado **empresarial** en el que aún no se ha confiado en este dispositivo |
| Se requiere el Modo de desarrollador | Al abrir (iOS 16+) | Una app firmada para desarrollo; activa el Modo de desarrollador |
| Se cierra sin mensaje | Al abrir | Certificado revocado, falta un permiso o versión de iOS no compatible |

## Lista de comprobación, en orden

1. Conexión a internet que funcione (prueba con Wi-Fi y con datos móviles; desactiva cualquier VPN o filtro DNS que bloquee los servidores de Apple).
2. **Ajustes > General > Fecha y hora** en ajuste automático.
3. ¿Se abre otra app firmada con el mismo certificado? Si no se abre ninguna, ve al paso 6.
4. ¿Incluye el perfil el UDID completo de este dispositivo? ([Busca tu UDID](find-iphone-udid.md))
5. Vuelve a firmar a partir del IPA original, sin modificar, con el P12 y el perfil de la misma entrega.
6. Si fallan todas las apps: comprueba el estado del certificado con quien lo emitió. Con una cuenta de Apple gratuita, probablemente ha caducado el perfil de 7 días; renuévalo en AltStore, SideStore o Sideloadly.

### Certificados personales frente a empresariales

Un certificado registrado al UDID de tu dispositivo (de tu propia cuenta de desarrollador, de una cuenta de Apple gratuita o de un proveedor) **no tiene nada en lo que confiar** en **Ajustes > General > VPN y gestión de dispositivos**. En iOS 16 y posterior, iOS pide en su lugar el Modo de desarrollador. Solo las apps con certificado empresarial muestran ahí un desarrollador en el que confiar, y tocar **Verificar app** en ellas también requiere conexión a internet ([Apple](https://support.apple.com/en-us/118254)).

## Soluciones gratuitas

- Apps de una cuenta de Apple gratuita: renueva antes del día 7, o vuelve a firmar la app en la misma herramienta. No hace falta borrar la app, y se pierden los datos.
- Las soluciones de red y de reloj no cuestan nada y resuelven los casos temporales.

## Cuándo encaja una opción de pago

Si el certificado se revocó, volver a firmar con los mismos archivos no funcionará. Necesitas un certificado nuevo. Si vino de un proveedor, comprueba si su garantía cubre una sustitución antes de volver a comprar. Si la causa es la caducidad semanal de una cuenta gratuita y se repite una y otra vez, consulta [Cómo instalar un IPA sin renovación semanal](install-ipa-without-weekly-refresh.md).

## Límites y riesgos

- Nadie puede recuperar un certificado revocado, tampoco el proveedor.
- Las fechas dentro del P12 y del perfil no cambian tras una revocación, así que no sirven para confirmar que el certificado sigue siendo válido.
- Atrasar el reloj del dispositivo no es una solución y estropea otras apps.

## Errores frecuentes

- Activar el Modo de desarrollador para arreglar un certificado revocado (no sirve).
- Confiar en un desarrollador empresarial que no reconoces solo para que se abra una app.
- Borrar primero todas las apps; renovar o volver a firmar conserva los datos.

## Fuentes

- Apple: [Install custom enterprise apps on iPhone](https://support.apple.com/en-us/118254)
- Apple: [Enabling Developer Mode on a device](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)
- Apple: [Choosing a membership (7-day profiles)](https://developer.apple.com/support/compare-memberships/)
- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)

## Relacionado

- [Mi certificado de firma de iOS se ha revocado. ¿Y ahora qué?](certificate-revoked.md)
- [Cómo importar certificados P12](import-p12-certificate.md)
- Ayuda de IPAFuse (en español): [Cómo solucionar «No se puede verificar la app» en iPhone después de firmar](https://ipafuse.com/es/help/unable-to-verify-app), [Cómo solucionar el error «No se pudo verificar la integridad» en iPhone](https://ipafuse.com/es/help/integrity-could-not-be-verified)

_Última actualización: 2026-12-19_
