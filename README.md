# SUDO TÚ — Modo Root de tu vida

Un videojuego de plataformas y acción que corre en el navegador. **Tú eres el protagonista**: tus metas son los niveles, tus malos hábitos son los enemigos y tus fortalezas son tus superpoderes.

## Se creó a partir de una entrevista de 7 preguntas sobre tu vida.

---

## Cómo abrirlo

1. Guarda el archivo `sudo-tu.html` en tu computadora.
2. Haz **doble clic** sobre él. Se abre en tu navegador (Chrome, Firefox, Edge…).
3. Listo. No necesitas instalar nada, ni internet, ni un servidor.

Todo el juego (imágenes, música y código) está dentro de ese único archivo.
el link del juego es la versión 2 el archivo HTML es la versión 1
---

## Cuenta y progreso

Al abrir el juego aparece una pantalla para **registrarte o iniciar sesión**.

- **Registrarte:** elige un usuario (3 a 16 letras, números o `_`) y una contraseña (mínimo 8 caracteres).
- **Jugar como invitado:** entras sin cuenta, pero no se guarda nada.
- Con cuenta se guardan: mejor puntaje, nivel máximo, partidas jugadas y victorias.
- Las cuentas viven **solo en tu navegador** (en tu propia computadora). No se envía nada a internet.
- La contraseña **no se guarda como texto**: se guarda un hash (una versión revuelta que no se puede deshacer).
- Después de 5 intentos fallidos, el login se bloquea unos segundos.

> Si borras los datos del navegador, se borran las cuentas. Si usas otra computadora u otro navegador, tendrás que crear la cuenta de nuevo.

---

## Controles

| Acción | Teclas |
|---|---|
| Moverte | ← → o **A** **D** |
| Saltar | ↑, **W** o **Espacio** |
| Disparar (Tecnología) | **X** o **J** |
| Documentación en inglés (cuesta 40 de energía) | **C** o **K** |
| Modo Flow (cuesta 60 de energía) | **V** o **L** |
| Cambiar de arma | **Q** / **E** o teclas **1–5** |
| Pausa | **P** o **Esc** |
| Sonido sí/no | **M** |
| Empezar / confirmar | **Enter** |

En celular o tableta aparecen botones táctiles en la pantalla.

---

## Tus superpoderes (tus fortalezas)

- **Tecnología → Disparo (X):** tu herramienta principal para derrotar enemigos.
- **Inglés → Documentación (C):** un poder especial que gasta energía.
- **Paciencia y persistencia → Escudo y Modo Flow (V):** el escudo absorbe un golpe y se recarga solo; el Modo Flow potencia tu daño durante unos segundos.

---

## Los enemigos (tus malos hábitos)

| Enemigo | Qué representa |
|---|---|
| **La Procrastinación** (morado) | Se duerme y susurra "mañana lo hago". |
| **El Vicio del Gaming** (rojo) | "Una partida rápida" que se come tu tiempo. |
| **Dejar proyectos a medias** (naranja) | Proyectos que se quedan al 50%. |

Además:

- **Distracciones brillantes:** gemas que te tientan. Si las tomas, aparece un enemigo.
- **Aburrimiento:** si te quedas quieto demasiado tiempo, se llena una barra y te ataca.
- **Abismos:** caer es "dejarlo para después".

---

## Los niveles (tus metas)

Tu meta es **aprender ciberseguridad y hacking ético**. Cada nivel es una etapa del camino:

1. **Fundamentos** — Redes, Linux y la terminal
2. **Código** — Python y scripting
3. **Cazador Web** — Seguridad web (OWASP Top 10)
4. **CTF** — Práctica y laboratorios
5. **El Vacío** — Jefe final

En cada nivel recoges **habilidades** (chips). Cuando juntas todas, el portal **ROOT** se abre y puedes pasar al siguiente nivel.

---

## El jefe final: tu mayor miedo

Combate de tres fases, una por cada miedo que contaste:

1. **Soledad**
2. **Quedarte sin trabajo**
3. **Muerte (el tiempo)**

---

## La tienda (BIT-SHOP)

Entre niveles hay una tienda. Ahí gastas los **BITS** que vas recogiendo.

**Armas**

| Arma | Precio | Qué hace |
|---|---|---|
| PING | gratis | Disparo básico y fiable |
| NMAP SCAN | 150 | 3 disparos en abanico |
| WIRESHARK LÁSER | 300 | Atraviesa enemigos |
| METASPLOIT | 450 | Explosión en área (5 de daño) |
| FUERZA BRUTA | 600 | Ráfaga rapidísima |

**Mejoras**

| Mejora | Precios | Efecto |
|---|---|---|
| FIREWALL (hasta nivel 3) | 120 / 200 / 320 | El escudo se recarga más rápido |
| CORAZÓN EXTRA (hasta nivel 2) | 150 / 280 | +1 vida máxima |
| CAFÉ DOBLE (hasta nivel 3) | 100 / 180 / 280 | La energía se recupera más rápido |
| ZAPATILLAS | 350 | Desbloquea el doble salto |
| BOTIQUÍN | 90 | Recupera 2 corazones (se puede comprar varias veces) |

---

## Si pierdes

Aparece la pantalla de **Game Over**. Te dice **qué hábito específico te derrotó** y te da un consejo real para vencerlo en la vida (por ejemplo, la regla de los 5 minutos contra la procrastinación).

---

## Música y sonido

Todo es **chiptune** (estilo videojuego retro) y se genera dentro del propio navegador: una música distinta por nivel y efectos de sonido para disparos, golpes y compras. Con **M** lo silencias.

---

## Estado de la versión 3D

Estoy convirtiendo el juego a **3D** usando tu hoja de personaje (el héroe con capa de dragón, candado, laptop y emblema de dragón). **Todavía no está terminado ni incluido** en `sudo-tu.html`. La versión actual es la 2D de arriba. Cuando esté lista, la tecla **B** cambiará entre 3D y 2D.

---

## Problemas comunes

- **No suena la música:** haz clic o pulsa una tecla dentro del juego. Los navegadores no dejan sonar audio hasta que interactúas.
- **El juego se pausa solo:** pasa cuando cambias de pestaña o ventana. Pulsa **P** para seguir.
- **No puedo iniciar sesión:** espera unos segundos si fallaste 5 veces seguidas.
- **Perdí mi cuenta:** probablemente se borraron los datos del navegador.
- **Un teclado distinto:** las teclas están pensadas para teclado QWERTY.

---

## Para curiosos: cómo está hecho

- Un solo archivo HTML con CSS y JavaScript adentro (sin librerías).
- Los gráficos se dibujan con `<canvas>`.
- La música usa la **Web Audio API**.
- El login usa PBKDF2 (a través de `crypto.subtle`) y `localStorage`.
