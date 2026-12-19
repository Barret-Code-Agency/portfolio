# Excepciones

| Regla | Motivo | Riesgo | Mitigación | Revisión |
|---|---|---|---|---|
| CSP sin estilos en línea | `style-src-attr 'unsafe-inline'`: el recorte de cada captura se define con una variable en el atributo `style` | Bajo: no habilita scripts ni hojas en línea | `script-src 'self'`, sin entrada de usuarios | 2027-06-19 |
| Sin recursos de terceros | La tipografía se carga desde Google Fonts, que recibe la IP del visitante | Bajo | `Referrer-Policy` y CSP limitada a esos dos dominios | 2027-06-19 |
