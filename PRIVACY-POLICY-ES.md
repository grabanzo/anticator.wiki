# Política de Privacidad

**Anticator** es una app de autenticación 2FA. La versión corta: **no recopilo nada**.

## ¿Qué datos recopila Anticator?

Ninguno. Cero. Nada de nada.

La app funciona completamente offline. No hay servidor, no hay analytics, no hay tracking. Literalmente no tengo forma de saber quién usa esta app ni qué cuentas tienes.

## ¿Dónde se guardan mis datos?

Todo se queda en tu iPhone:

- Tus secretos OTP van al Keychain de iOS (el mismo sitio seguro donde se guardan tus contraseñas)
- Los nombres de cuenta y ajustes se guardan localmente
- Si configuras un PIN, solo se guarda un hash (no el PIN real)

## ¿Y los backups?

Cuando exportas un backup, se cifra con tu contraseña usando AES-256. El archivo va donde tú elijas guardarlo (iCloud, Dropbox, donde sea). Yo nunca lo veo.

## ¿Face ID / Touch ID?

iOS se encarga de todo eso. Yo solo le pregunto a iOS "¿es esta persona?" y recibo un sí/no. Nunca toco tus datos biométricos.

## ¿Por qué debería fiarme?

El código es open source: https://github.com/grabanzo/anticator

Puedes leer cada línea. Si estuviera haciendo algo raro, cualquiera podría pillarme.

## Contacto

¿Dudas? Abre un issue en GitHub o escríbeme a [tu-email].

---

*Última actualización: Enero 2026*
