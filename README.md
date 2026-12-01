# Dar Salud en la Calle

Juego de la fiesta de fin de año de Dar Salud (Internación Domiciliaria): manejás el utilitario de Dar Salud por la ciudad, pasás por el depósito, la casa de un paciente, Rehabilitación, la obra social y Énfasis, y volvés a la sede. Gana el menor tiempo.

Se juega desde el celular, en vertical: https://aguscrespi.github.io/juegods/

Ranking en vivo para proyectar (dos podios, Fácil y Difícil): https://aguscrespi.github.io/juegods/ranking-calle.html

- `index.html`: el juego completo (three.js r128 + Firebase para el ranking).
- `ranking-calle.html`: pantalla del ranking con QR para entrar a jugar.
- `admin.html`: solo para el administrador (entra con Google): carga la lista de jugadores, el comodín, cambia beta/fiesta y libera partidas. El archivo con los DNI se elige desde la compu y nunca se sube acá.
- `firebase-config.js`: datos públicos del proyecto de Firebase (es normal que se vean; la seguridad la ponen las reglas).
- Usa la misma lista de nombres y DNI que "Dar Salud en Juego", pero guarda las partidas en colecciones aparte (`carreras_calle`, `inicios_calle`, `ranking_calle` y sus versiones `_beta`).
- Nunca subir a este repositorio archivos con DNI ni datos privados (por eso `.gitignore` bloquea los `.csv`).
