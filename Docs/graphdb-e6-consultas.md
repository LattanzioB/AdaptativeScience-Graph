# E6 - Carga integral y consultas GraphDB

Esta guia desarrolla la epica `Docs/backlog/E6-graphdb-consultas`: carga completa del grafo en GraphDB, materializacion de medallas y ejecucion de las seis consultas del requisito 6.

## Orden de carga

El repositorio esperado es `cipa-local`, creado desde `graphdb/repositories/cipa-local.ttl` con ruleset `rdfsplus-optimized`.

1. T-Box de dominio y PBL:
   - `ontology/cipa-domain.ttl`
   - `ontology/pbl.ttl`
2. A-Box de dominio:
   - `data/personas.ttl`
   - `data/proyectos.ttl`
   - `data/protocolo-arbol.ttl`
   - `data/protocolo-aves.ttl`
   - `data/muestras.ttl`
3. A-Box PBL:
   - `data/juego.ttl`
   - `data/juego-eventos.ttl`
   - `data/player-state.ttl`
4. Resultado derivado de H5.4:
   - `data/earned-badges.ttl`

`data/earned-badges.ttl` es un snapshot generado con `shapes/materialize-badges.rq`; no reemplaza las shapes, solo deja disponible `pbl:earnedBadge` para las consultas 6.b.

## Comandos de carga

```powershell
docker compose up -d graphdb
curl.exe -X POST http://localhost:7200/rest/repositories -F "config=@graphdb/repositories/cipa-local.ttl"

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

Para regenerar el snapshot materializado (usar `Set-Content -Encoding utf8`: el redirect `>` de PowerShell escribe UTF-16 y GraphDB no lo parsea como Turtle):

```powershell
python -c "from rdflib import Graph; g = Graph(); [g.parse(f, format='turtle') for f in ['data/personas.ttl','data/juego.ttl','data/juego-eventos.ttl','data/player-state.ttl']]; print(g.query(open('shapes/materialize-badges.rq', encoding='utf-8').read()).serialize(format='turtle').decode())" | Set-Content -Encoding utf8 data/earned-badges.ttl
```

## Consultas

Ejecutar cada archivo desde la pestana SPARQL de GraphDB o por REST:

```powershell
curl.exe -X POST -H "Content-Type: application/sparql-query" -H "Accept: application/sparql-results+json" --data-binary "@queries/6a-i-1-intereses-por-area.rq" "http://localhost:7200/repositories/cipa-local"
```

Archivos:

| Requisito | Archivo | Resultado esperado |
|---|---|---|
| 6.a.i A | `queries/6a-i-1-intereses-por-area.rq` | Personas con aportes en el area `cipa:area-botanica`, via muestra -> protocolo -> proyecto -> area. |
| 6.a.i B | `queries/6a-i-2-camino-protocolo.rq` | Transiciones alcanzables desde el primer paso de `data:protocolo/arboles-nativos`, incluidas las ramas nativa/exotica. |
| 6.a.ii | `queries/6a-ii-inferencia.rq` | Personas inferidas como `foaf:Person` desde `cipa:Persona rdfs:subClassOf foaf:Person`; sin razonador no deben aparecer. |
| 6.b.i | `queries/6b-i-estatus-jugador.rq` | Para Ana: balance 240 y las tres medallas con progreso 100. |
| 6.b.ii | `queries/6b-ii-medallas-asignadas-pendientes.rq` | Para Matias: Aficionado obtenida; Explorador pendiente con 20 puntos restantes y Naturalista pendiente con 120. |
| 6.b.iii | `queries/6b-iii-medallas-de-persona.rq` | Para Ana: Aficionado, Explorador y Naturalista via `pbl:earnedBadge`. |

## Conteo de carga

Carga live verificada en GraphDB 10.8.8 (`cipa-local`, ruleset `rdfsplus-optimized`):

| Conteo | Triplas |
|---|---:|
| Explicitas (`FROM <http://www.ontotext.com/explicit>`) | 872 |
| Inferidas por el ruleset | 214 |
| Totales | 1086 |

Como referencia fuera de GraphDB, un cierre RDFS local (owlrl) produce 1579 triplas totales: 872 explicitas y 707 derivadas. La diferencia con GraphDB es esperable: el ruleset `-optimized` omite triplas axiomaticas triviales que el cierre RDFS completo si genera.

Prueba de H6.3 (`queries/6a-ii-inferencia.rq`):

| Modo | Filas |
|---|---:|
| Sin inferencia (rdflib, solo triplas explicitas) | 0 |
| Con cierre RDFS local | 4 |
| GraphDB live con `rdfsplus-optimized` | 4 |

## Nota: bug de GraphDB con OPTIONAL + BIND + BOUND

GraphDB 10.8.8 evalua mal el idiom `OPTIONAL { <patron> BIND(true AS ?x) }` seguido de `IF(BOUND(?x), ...)`: devuelve el resultado invertido (verificado con un caso minimo sobre `pbl:earnedBadge`). Por eso `queries/6b-i-estatus-jugador.rq` y `queries/6b-ii-medallas-asignadas-pendientes.rq` usan `EXISTS { ... }` dentro del `BIND`, que da la semantica correcta tanto en GraphDB como en RDFLib.
