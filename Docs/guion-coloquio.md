# Guion de coloquio

Este guion recorre la consigna por requisito y deja una demo reproducible para GraphDB, consultas SPARQL y shapes SHACL.

## Preparacion

1. Clonar el repositorio y abrir una terminal en la raiz.
2. Crear el entorno Python e instalar dependencias:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

3. Levantar GraphDB y crear el repositorio `cipa-local`:

```powershell
docker compose up -d graphdb
curl.exe -X POST http://localhost:7200/rest/repositories -F "config=@graphdb/repositories/cipa-local.ttl"
```

4. Cargar archivos en este orden: T-Box de dominio, T-Box PBL, A-Box de dominio, A-Box PBL y medallas materializadas.

## Checklist por requisito

| Req. | Que se demuestra | Artefactos |
|---|---|---|
| 1 | Ontologia OWL del dominio de ciencia participativa. | `ontology/cipa-domain.ttl`, `Docs/decisiones-modelado.md`, `Docs/diagramas/dominio-cipa.svg` |
| 2 | Grafo poblado con proyectos, protocolos, participantes, muestras y respuestas. | `data/personas.ttl`, `data/proyectos.ttl`, `data/protocolo-*.ttl`, `data/muestras.ttl` |
| 3 | Ontologia PBL con juego, reglas, puntos, badges y leaderboard. | `ontology/pbl.ttl`, `data/juego.ttl`, `Docs/diagramas/pbl.svg` |
| 4 | Participantes jugando y estado por jugador. | `data/juego-eventos.ttl`, `data/player-state.ttl`, `Docs/estados-jugador-e4.md` |
| 5 | Medallas por SHACL y materializacion de ganadores. | `shapes/badges.ttl`, `shapes/materialize-badges.rq`, `data/earned-badges.ttl`, `Docs/verificacion-e5-medallas.md` |
| 6 | Consultas SPARQL directas, inferidas y PBL. | `queries/6*.rq`, `Docs/graphdb-e6-consultas.md` |

## Secuencia de demo

### 1. Validacion local

```powershell
python -c "from rdflib import Graph; Graph().parse('ontology/cipa-domain.ttl', format='turtle'); Graph().parse('ontology/pbl.ttl', format='turtle'); print('ontologias OK')"
python shapes/validate.py --data data/smoke.ttl --shapes shapes/domain-smoke.ttl --inference rdfs
python shapes/validate.py --data data/personas.ttl data/juego.ttl data/juego-eventos.ttl data/player-state.ttl --shapes shapes/badges.ttl --inference none
```

Resultado esperado: las ontologias parsean; `domain-smoke.ttl` conforma; `badges.ttl` devuelve `Conforms: False` con violaciones esperadas para las medallas que cada persona no alcanza. En `shapes/examples/` hay fixtures positivo y negativo para mostrar que una shape SPARQL puede aceptar o rechazar datos.

### 2. Carga GraphDB

```powershell
$files = @(
  "ontology/cipa-domain.ttl",
  "ontology/pbl.ttl",
  "data/personas.ttl",
  "data/proyectos.ttl",
  "data/protocolo-arbol.ttl",
  "data/protocolo-aves.ttl",
  "data/muestras.ttl",
  "data/juego.ttl",
  "data/juego-eventos.ttl",
  "data/player-state.ttl",
  "data/earned-badges.ttl"
)

foreach ($file in $files) {
  curl.exe -X POST -H "Content-Type: text/turtle" --data-binary "@$file" "http://localhost:7200/repositories/cipa-local/statements"
}
```

Resultado esperado: GraphDB acepta todos los Turtle en `cipa-local` con ruleset `rdfsplus-optimized`.

### 3. Consultas de entrega

| Consulta | Que narrar | Resultado esperado |
|---|---|---|
| `queries/6a-i-1-intereses-por-area.rq` | Intereses de colaboradores por area, derivados desde muestras y proyectos. | Filas por persona/area con conteo de aportes. |
| `queries/6a-i-2-camino-protocolo.rq` | Camino del protocolo como DAG usando transiciones. | Pasos ordenados y transiciones condicionales del protocolo. |
| `queries/6a-ii-inferencia.rq` | Uso real de inferencia del dominio. | Personas recuperadas como `foaf:Person` por `cipa:Persona rdfs:subClassOf foaf:Person`. |
| `queries/6b-i-estatus-jugador.rq` | Estado PBL de Ana Perez. | Balance, badges posibles, progreso y si cada badge esta materializada. |
| `queries/6b-ii-medallas-asignadas-pendientes.rq` | Medallas obtenidas vs. pendientes para Matias Cabrera. | Aficionado obtenida; Explorador y Naturalista pendientes. |
| `queries/6b-iii-medallas-de-persona.rq` | Medallas obtenidas por Ana Perez. | Aficionado, Explorador y Naturalista. |

Comando reusable:

```powershell
curl.exe -X POST -H "Content-Type: application/sparql-query" -H "Accept: application/sparql-results+json" --data-binary "@queries/6a-i-1-intereses-por-area.rq" "http://localhost:7200/repositories/cipa-local"
```

### 4. Medallas y estados para narrar

| Persona | Estado esperado |
|---|---|
| Ana Perez | Naturalista: alcanza todos los umbrales y tiene todas las medallas materializadas. |
| Bruno Lattanzio | Explorador: alcanza Aficionado y Explorador, queda pendiente Naturalista. |
| Matias Cabrera | Aficionado: alcanza el primer umbral, quedan pendientes Explorador y Naturalista. |
| Lucia Gomez | Sin medalla: queda pendiente Aficionado, Explorador y Naturalista. |

La idea clave para defender E5: en `shapes/badges.ttl`, cada `sh:sparql` devuelve violaciones cuando una persona no alcanza el umbral. Por eso, conformar la shape equivale a ganar la medalla. `shapes/materialize-badges.rq` usa el mismo criterio para generar `pbl:earnedBadge`.

## Cierre

1. Mostrar `Docs/diagramas/dominio-cipa.svg` y explicar separacion definicion/ejecucion.
2. Mostrar `Docs/diagramas/pbl.svg` y explicar el puente `cipa:Persona -> owl:sameAs -> pbl:Player`.
3. Mostrar `Docs/adaptabilidad-dalponte.md` como extension futura: se deja el punto preparado sin afectar la aprobacion de la entrega.
