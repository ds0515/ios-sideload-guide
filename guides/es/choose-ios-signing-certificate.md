# Cómo elegir un certificado de firma para iOS

[English](../choose-ios-signing-certificate.md) · [中文](../zh/choose-ios-signing-certificate.md)

**Respuesta corta:** Empieza por la opción gratuita: tu propia cuenta de Apple con AltStore Classic, SideStore o Sideloadly, si te basta con volver a firmar cada 7 días y con 3 apps. Si no, la opción de pago más sólida es tu propia membresía del Apple Developer Program. Un certificado para un solo dispositivo de un proveedor encaja con quien no quiere gestionar una cuenta de desarrollador. Evita los certificados empresariales compartidos para uso personal: se revocan a menudo y están pensados para las apps internas de una organización.

> Estado de las pruebas: comparación basada en las condiciones publicadas por Apple y en las páginas públicas de los proveedores a 2026-12-14; no se probó ningún certificado para esta guía.

## El problema

Ves todo el rato certificados «personales», «de desarrollador», «empresariales», «estables» y «con garantía», y no sabes cuál necesitas, ni si necesitas alguno.

## Las opciones

| Opción | De quién es la cuenta | Cuánto duran las instalaciones | Dispositivos | Paso de confianza | Coste |
|--------|---------------------|------------------------|---------|------------|------|
| Cuenta de Apple gratuita | Tuya | 7 días | Hasta 3, 3 apps cada uno | Ninguno (Modo de desarrollador en iOS 16+) | Gratis |
| Apple Developer Program | Tuya | Perfiles de hasta 1 año | Hasta 100 por tipo de dispositivo y año de membresía | Ninguno (Modo de desarrollador en iOS 16+) | Cuota anual de Apple |
| Certificado para un dispositivo de un proveedor | Del proveedor | Hasta que caduque o se revoque | El único UDID que registras | Ninguno (Modo de desarrollador en iOS 16+) | Precio del proveedor |
| Certificado empresarial (compartido) | De una empresa | Hasta que se revoque, a menudo pronto | Ilimitados | Confiar en «VPN y gestión de dispositivos» | Variable |

El Enterprise Program de Apple es para organizaciones que distribuyen apps propias a sus empleados; no permite la distribución pública ([Apple](https://developer.apple.com/programs/enterprise/)).

## Cómo decidir

1. ¿Puedes renovar cada semana con un ordenador o por Wi-Fi, y te bastan 3 apps o menos? Usa la vía **gratuita** ([comparativa, en inglés](../altstore-vs-sidestore-vs-sideloadly.md)).
2. ¿Te sientes cómodo creando y gestionando una cuenta de desarrollador, o necesitas varios dispositivos? **Apple Developer Program**.
3. ¿Un solo dispositivo, sin ordenador y sin cuenta de desarrollador? Un **certificado para un dispositivo** de un proveedor.
4. ¿Te ofrecen un certificado barato que exige confiar en un desarrollador empresarial? Es un certificado empresarial compartido. Cuenta con revocaciones.

## Qué comprobar antes de pagar a un proveedor

- Que el certificado se registra a **tu** UDID y que la entrega incluye un P12, su contraseña y un mobileprovision correspondiente.
- Qué pasa cuando Apple lo revoca: si la sustitución es gratuita, durante cuánto tiempo y si la fecha de fin se reinicia.
- Las condiciones de reembolso y qué le pasa al certificado tras un reembolso.
- Que nadie te prometa que «nunca se puede revocar». Nadie puede garantizarlo.

## Ejemplo de opción de pago (aviso)

Estas guías las mantiene el equipo de soporte de IPAFuse. IPAFuse es un servicio comercial que vende certificados para un solo dispositivo: cada pedido registra un UDID y entrega un P12, su contraseña y un mobileprovision correspondiente. Los planes se diferencian por la duración de la garantía ante revocación (90, 180 o 350 días en el momento de escribir esto); una sustitución durante la cobertura mantiene la fecha de fin original. Tras un reembolso, el certificado se desactiva. Los precios y los métodos de pago cambian, así que consulta la [página de precios](https://ipafuse.com/es/pricing) en lugar de esta guía. No necesitas comprar nada para usar estas guías.

## Límites y riesgos

- Apple puede revocar cualquier tipo de certificado.
- El certificado de un proveedor vive en una cuenta que no controlas.
- Un certificado no se puede pasar a otro dispositivo; cada dispositivo necesita su propio registro.
- Cualquiera que tenga tu P12 y su contraseña puede firmar con él.

## Errores frecuentes

- Pagar un certificado cuando la vía gratuita de 7 días habría bastado.
- Registrar un UDID equivocado (cópialo, no lo escribas a mano).
- Elegir por promesas de «estabilidad» en lugar de por las condiciones de garantía por escrito.
- Confiar en un desarrollador empresarial para instalar apps de uso personal.

## Fuentes

- Apple: [Choosing a membership](https://developer.apple.com/support/compare-memberships/)
- Apple: [Apple Developer Enterprise Program](https://developer.apple.com/programs/enterprise/)
- Apple: [Devices overview](https://developer.apple.com/help/account/devices/devices-overview/)
- Apple: [Purchase and activation](https://developer.apple.com/support/purchase-activation/)
- Apple: [Install custom enterprise apps on iPhone](https://support.apple.com/en-us/118254)

## Relacionado

- [How to install an IPA without weekly refresh](../install-ipa-without-weekly-refresh.md) (en inglés)
- [Mi certificado de firma de iOS se ha revocado. ¿Y ahora qué?](certificate-revoked.md)
- [¿Cómo encuentro el UDID de mi iPhone?](find-iphone-udid.md)
- Ayuda de IPAFuse: [Certificados empresariales vs. de desarrollador vs. ad hoc](https://ipafuse.com/es/help/enterprise-vs-developer-certificate); en inglés: [Is it safe to buy an iOS certificate?](https://ipafuse.com/en/help/is-it-safe-to-buy-ios-certificate), [Revoke warranty explained](https://ipafuse.com/en/help/revoke-warranty-explained)

_Última actualización: 2026-12-19_
