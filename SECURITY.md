# Seguridad — Neralu L Portal & OTA

- El manifiesto `version.json` se valida en la web antes de usarse: paquete
  esperado, `versionCode` no inferior al conocido (anti-downgrade), formato
  estricto de versión y SHA-256, y URLs de APK solo de la lista blanca
  (este sitio en GitHub Pages o Releases de este repositorio).
- La página aplica Content-Security-Policy (script fijado por hash SHA-256) y
  Referrer-Policy. El texto del manifiesto se muestra con `textContent`.
- El workflow verifica con `sha256sum` que los APK coinciden con el SHA-256
  de `version.json` antes de desplegar o publicar una Release, usa permisos
  mínimos por job y no sobrescribe APK de releases ya publicadas.
- Nunca subas llaves, tokens ni archivos `.env` reales (ver `.gitignore`).
  Activa en GitHub: Secret scanning con Push protection, Dependabot alerts y
  protección de la rama `main` (PR obligatorio y checks en verde).
