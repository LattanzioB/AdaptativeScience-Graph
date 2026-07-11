# Verificación E5 — Medallas vía Shapes

Evidencia de H5.3: corrida de `shapes/badges.ttl` sobre el dataset poblado en E4
(`data/personas.ttl`, `data/juego.ttl`, `data/juego-eventos.ttl`, `data/player-state.ttl`).

## Comando

```powershell
python shapes/validate.py --data data/personas.ttl data/juego.ttl data/juego-eventos.ttl data/player-state.ttl --shapes shapes/badges.ttl --inference none
```

## Resultado

`Conforms: False`, con exactamente **6 violaciones** (cada violación = "esta persona NO gana esta medalla"):

| Persona | Balance | Viola M1 (Aficionado) | Viola M2 (Explorador) | Viola M3 (Naturalista) | Medallas ganadas (conforma) |
|---|---|---|---|---|---|
| Lucía Gómez | 10 | sí | sí | sí | — |
| Matías Cabrera | 80 | no | sí | sí | Aficionado |
| Bruno Lattanzio | 140 | no | no | sí | Aficionado, Explorador |
| Ana Pérez | 240 | no | no | no | Aficionado, Explorador, Naturalista |

Coincide exactamente con el resultado esperado de [Docs/estados-jugador-e4.md](estados-jugador-e4.md). El
resultado es reproducible: el `SELECT` de cada shape es determinístico sobre datos estáticos (sin `NOW()`,
`RAND()` ni dependencia de orden de carga).

## Materialización (H5.4)

```powershell
python -c "from rdflib import Graph; g = Graph(); [g.parse(f, format='turtle') for f in ['data/personas.ttl','data/juego.ttl','data/juego-eventos.ttl','data/player-state.ttl']]; print(g.query(open('shapes/materialize-badges.rq', encoding='utf-8').read()).serialize(format='turtle').decode())"
```

Produce 6 triplas `pbl:earnedBadge`, una por cada combinación (persona, medalla) que conforma en la tabla de
arriba — mismo criterio que las shapes, por lo que el resultado coincide con H5.3 por construcción.
