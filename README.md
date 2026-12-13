# Cartera

Visor personal de una cartera de inversiones, pensado para usarse en el móvil (se puede añadir a la pantalla de inicio).

- Los datos de la cartera van **cifrados** en la página (AES-GCM de 256 bits; clave derivada de la contraseña con PBKDF2-SHA256, 600.000 iteraciones). Sin la contraseña solo se ve la pantalla de bloqueo.
- Precios: TradingView (15 minutos de retraso). Tipo de cambio: open.er-api.com.
- Página estática publicada con GitHub Pages; no hay servidor.
