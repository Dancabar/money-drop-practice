# The Money Drop Practice

Simulador para practicar el formato *The Money Drop* (Banijay): categorías, trampillas, fajos, reloj y marcador.

- **Acceso:** cada persona crea su cuenta con correo y contraseña; el administrador aprueba las solicitudes desde el botón «Administrar».
- **Datos:** usuarios, partidas (marcador y bitácora) y preguntas ya jugadas se guardan en Supabase, protegidos con reglas de seguridad por fila.
- **Preguntas:** `bank.json` y el banco dentro de `index.html` son preguntas de ensayo; ninguna es del programa.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La app completa |
| `bank.json` | Banco de preguntas de ensayo |

La llave de Supabase que aparece en `index.html` es la llave pública (publishable): está hecha para ir en el navegador. La seguridad la dan las reglas de la base de datos.
