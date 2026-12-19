# ¿Qué hay dentro de un perfil de aprovisionamiento (.mobileprovision)?

[English](../whats-inside-a-provisioning-profile.md) · [中文](../zh/whats-inside-a-provisioning-profile.md)

**Respuesta corta:** Un archivo `.mobileprovision` es una lista de propiedades firmada, envuelta en una firma CMS. Une cinco cosas: quién puede firmar (certificados), qué app (App ID), dónde puede ejecutarse (UDID de dispositivos), hasta cuándo (`ExpirationDate`) y qué capacidades se permiten (entitlements). iOS comprueba las cinco al instalar o abrir una app, por eso un perfil que no encaja puede fallar en cualquiera de esos puntos.

> Esta guía la mantiene IPAFuse, un servicio comercial que vende certificados de firma de iOS para un solo dispositivo. No necesitas comprar nada para usarla; todas las formas de leer un perfil descritas aquí son gratuitas.

> Estado de las pruebas: las descripciones de los campos siguen la nota técnica TN3125 de Apple. Los pasos con editor de texto y Terminal no se volvieron a probar para esta revisión; los perfiles generados por herramientas distintas pueden diferir en detalles.

## El formato del archivo

La [nota técnica TN3125 de Apple](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles) describe el formato: un perfil de aprovisionamiento es una **lista de propiedades envuelta en una firma Cryptographic Message Syntax (CMS)**. Apple lo firma y el dispositivo comprueba primero esa firma; solo después comprueba que la app cumple los criterios que contiene. Las apps llevan el perfil incrustado en `Payload/*.app/embedded.mobileprovision`, por eso las herramientas de firma piden el perfil y el IPA juntos.

## Los campos, uno a uno

| Campo | Qué dice | Por qué importa para instalar |
|-------|--------------|------------------------------|
| `Name` | El nombre visible del perfil | Lo que tu herramienta de firma muestra en su selector de perfiles |
| `UUID` | El identificador único del perfil | Las herramientas lo usan para distinguir perfiles |
| `TeamName` / `TeamIdentifier` | El equipo de desarrollo propietario del perfil | Tiene que pertenecer a quien emitió tu certificado |
| `AppIDName` y `Entitlements["application-identifier"]` | El App ID: un prefijo más un bundle ID, a veces comodín | El bundle ID de la app tiene que estar dentro de él, o la firma falla por bundle ID que no coincide |
| `ProvisionedDevices` | Los UDID que pueden instalar | El UDID de tu dispositivo tiene que estar en esta lista, o la primera instalación falla |
| `ProvisionsAllDevices` | La marca empresarial: vale para todos los dispositivos | Por eso las apps con firma empresarial piden que se «confíe» en ellas en Ajustes |
| `DeveloperCertificates` | Los certificados que pueden firmar con este perfil | Tiene que coincidir con el certificado que hay dentro de tu P12 |
| `CreationDate` / `ExpirationDate` | La ventana de validez | Las apps se detienen tras `ExpirationDate`; normalmente no más de un año |

Notas sobre los campos por los que más se pregunta:

- **App ID.** El `application-identifier` es un prefijo más un bundle ID, por ejemplo `TEAMID.com.example.app`. Un App ID comodín como `TEAMID.com.example.*` cubre cualquier bundle ID que empiece por ese prefijo; un App ID fijo cubre exactamente una app. Un bundle ID fuera de ese rango falla al firmar, y un ID cambiado también puede aparecer al instalar como un error de integridad.
- **ProvisionedDevices.** Es el campo de «qué dispositivo puede instalar». Los perfiles de tipo desarrollo enumeran UDID exactos; los perfiles de distribución del App Store no tienen lista de dispositivos; los perfiles empresariales (In-House) llevan en su lugar `ProvisionsAllDevices`, es decir, todos los dispositivos. Si solo un dispositivo no puede instalar mientras los demás sí, compara primero el [UDID](find-iphone-udid.md) de ese dispositivo con esta lista.
- **Entitlements.** Los entitlements del perfil son una lista de permitidos: todo entitlement que reclame la app tiene que estar en el perfil, pero no al revés; el perfil puede permitir más de lo que usa la app. `get-task-allow` marca una compilación depurable; `aps-environment` habilita las notificaciones push. Una app que reclama una capacidad fuera de la lista falla por entitlements que no coinciden, y las extensiones de la app necesitan su propia cobertura.
- **ExpirationDate.** Limita cuánto tiempo sigue siendo válido el perfil, normalmente no más de un año, y es una fecha distinta de la validez propia del certificado: consulta [cómo comprobar cuándo caduca un certificado](check-certificate-expiry.md).

## Cómo mirar dentro gratis

1. **Cualquier editor de texto.** La lista de propiedades que hay dentro del envoltorio CMS se guarda como XML, así que al abrir un `.mobileprovision` en un editor de texto plano (VS Code, Bloc de notas, TextEdit en modo texto plano) se ve un bloque `<plist>` legible entre las partes binarias. Busca `<key>ExpirationDate</key>`, `<key>ProvisionedDevices</key>` y el resto.
2. **Terminal de macOS.** El comando `security` que usa Apple en TN3125 escribe la plist limpia:
   ```console
   % security cms -D -i profile.mobileprovision -o profile.plist
   ```
3. **En el iPhone.** Las herramientas de firma como ESign o Feather muestran, junto al certificado, el App ID del perfil importado, los dispositivos permitidos y la caducidad, lo que suele bastar para detectar algo que no encaja.

Un perfil incluye tu equipo y los UDID de tus dispositivos, así que piénsalo antes de publicarlo. El archivo por sí solo no puede firmar nada (la clave privada está en el P12), pero sí revela tu ID de equipo, los UDID de tus dispositivos y las capacidades.

## Un visor gratuito, sin subir archivos

IPAFuse ofrece un [Visor de perfiles de aprovisionamiento](https://ipafuse.com/es/tools/provisioning-profile-viewer) gratuito que lee un `.mobileprovision`, un `.provisionprofile` de macOS o el perfil incrustado dentro de un `.ipa` directamente en el navegador; no se sube nada. Muestra el nombre, el UUID, el equipo, el App ID, las fechas, los entitlements, los certificados que contiene y el **número** de dispositivos registrados (los UDID en sí nunca se muestran). Como el comprobador de arriba, es un visor estático: lee el archivo, no verifica la firma de Apple en línea.

## Fuentes

- Apple: [TN3125: Inside code signing: provisioning profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- Apple: [Entitlements documentation](https://developer.apple.com/documentation/bundleresources/entitlements)

## Relacionado

- [¿Qué son los archivos P12 y mobileprovision?](p12-and-mobileprovision.md)
- [¿Cómo encuentro el UDID de mi iPhone?](find-iphone-udid.md)
- [Cómo comprobar cuándo caduca un certificado de firma de iOS](check-certificate-expiry.md)
- [Cómo solucionar «No se puede verificar la app»](unable-to-verify-app.md)
- Ayuda de IPAFuse (en español): [Explicación de los archivos P12 y mobileprovision](https://ipafuse.com/es/help/p12-mobileprovision-explained)

_Última actualización: 2026-12-19_
