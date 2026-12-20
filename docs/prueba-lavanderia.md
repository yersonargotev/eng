# Prueba real: app de lavandería

Para validar `start` y el flujo completo se construyó una app de mostrador para una lavandería en [yersonargotev/lavanderia](https://github.com/yersonargotev/lavanderia) (privado).

| Paso | Resultado |
| --- | --- |
| `start` en carpeta vacía (agente nuevo) | Funcionó; dejó 10 hallazgos que se corrigieron en la skill |
| `/setup-matt-pocock-skills` | Tracker en GitHub Issues, etiquetas por defecto, un contexto |
| `/grill-with-docs` | 12 preguntas en 3 rondas, `GLOSSARY.md`, un ADR |
| `/prototype` | 3 variantes (tablero, lista, mostrador); ganó mostrador combinado con piezas de las otras dos |
| `/to-spec`, `/to-tickets` | Spec en el issue #1, 4 tickets con bloqueos nativos |
| `/implement` + `/tdd` | Un commit por ticket, pruebas primero |
| `/code-review` | Dos revisores en paralelo; 7 correcciones; 28 pruebas en verde (PR #6) |

## Lo que cambió en `start` por la prueba

- El agente lanza las skills user-invoked tras el sí del usuario, en vez de pedirle que escriba el comando.
- `/grill-with-docs` por defecto; `/wayfinder` solo si la mayoría de preguntas no tiene respuesta todavía.
- Commit inicial tras `git init`, porque las ramas de prototipo y research lo necesitan.
- En un repo vacío, armar la base de la app antes de prototipar.
- Al prototipar: elegir una variante y decir qué se toma de las demás.
