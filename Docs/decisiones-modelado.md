# Decisiones de modelado

Este documento registra las decisiones semanticas usadas por la ontologia de dominio `cipa:` y sirve como puente hacia las historias de entrega.

## Ontologia de dominio

- La T-Box principal vive en `ontology/cipa-domain.ttl`.
- `cipa:Proyecto` es la unidad central y se clasifica con `cipa:perteneceA` hacia `cipa:AreaConocimiento`.
- Un proyecto puede tener varios protocolos historicos con `cipa:tieneProtocolo`, pero solo un protocolo activo con `cipa:tieneProtocoloActivo`. La propiedad activa es funcional y ademas se documenta con una restriccion OWL de cardinalidad maxima 1.
- `cipa:Protocolo` se compone con `cipa:tienePaso` y declara su inicio con `cipa:tienePrimerPaso`.

## Pasos, transiciones y bifurcaciones

- `cipa:Paso` separa la definicion del protocolo de la ejecucion concreta.
- `cipa:PasoMultimedia` y `cipa:PasoCuestionario` solo especializan el tipo de enunciado y respuesta esperada.
- Las bifurcaciones se modelan con `cipa:Transicion` reificada, usando `cipa:desdePaso`, `cipa:haciaPaso` y opcionalmente `cipa:disparadaPor`.
- `cipa:siguientePaso` queda como atajo materializable para consultas `cipa:siguientePaso+`; no reemplaza a la transicion reificada porque la condicion necesita vivir en la arista.

## Ejecucion de muestras

- `cipa:Muestra` representa una ejecucion concreta de un protocolo.
- Cada paso recorrido se registra como `cipa:MuestraRespuesta`, enlazada por `cipa:tieneRespuesta` y `cipa:correspondeAPaso`.
- El adjunto subido por una persona cuelga de `cipa:MuestraRespuesta` mediante `cipa:valorMultimedia`; no cuelga de `cipa:EnunciadoMultimedia`, porque el enunciado pertenece a la definicion del protocolo.
- Las reglas de compatibilidad se validan con SHACL en `shapes/domain-smoke.ttl`: respuestas multimedia requieren `cipa:valorMultimedia`; respuestas de cuestionario requieren `cipa:valorTexto` o `cipa:seleccionaOpcion`.

## Alineaciones con vocabularios estandar

Criterio adoptado: una alineacion con un vocabulario externo (`rdfs:subClassOf`/`rdfs:subPropertyOf`, sin
`owl:imports`) solo se justifica si aporta semantica verificable mas alla de la clase heredada, es decir, si
alguna propiedad propia de ese vocabulario se usa en los datos o en una consulta. Bajo ese criterio se descartan
las alineaciones con SOSA, PROV-O, SKOS y GeoSPARQL: SKOS es un vocabulario para taxonomias/vocabularios
controlados y no aplica a clases de dominio propias como `AreaConocimiento` o `EstadoProtocolo` (que no son un
tesauro externo); tampoco se usaban propiedades propias de SOSA (`sosa:hasResult`, `sosa:usedProcedure`, ...) ni
de GeoSPARQL (`geo:asWKT`); y `prov:wasAttributedTo` solo se ejercitaba por inferencia sin sumar semantica que
`cipa:respondidaPor` no diera ya por si sola.

Decision: se descartan las alineaciones con `sosa:`, `prov:`, `skos:` y `geo:`. El dominio modela sus
propios conceptos cerrados (`AreaConocimiento`, `EstadoProtocolo`, `TipoRespuesta`, `TipoExpertise`) como clases e
individuos `cipa:` simples, etiquetados con `rdfs:label` en vez de `skos:prefLabel`; `Ubicacion` expone
`cipa:latitud`/`cipa:longitud` como atributos propios en vez de alinearse con `geo:Feature`. Se elimino tambien
`cipa:EsquemaAreasConocimiento` (existia solo para sostener el patron `skos:ConceptScheme`).

Se mantiene unicamente la alineacion con **FOAF**: `cipa:Persona rdfs:subClassOf foaf:Person`. A diferencia de las
demas, esta si se explota en los datos (`foaf:name` aparece asertado en `data/personas.ttl` y `data/smoke.ttl`), por
lo que la reutilizacion tiene un beneficio semantico real y verificable, no solo declarativo.

> Nota de impacto: la consulta de humo `queries/inference-smoke.rq` ya no depende de `prov:wasAttributedTo`. El
> requisito 6.a.ii (consulta sobre tripletas inferidas, historia H6.3) debera apoyarse en una inferencia
> `rdfs:subClassOf`/`rdfs:subPropertyOf` propia del dominio `cipa:` (por ejemplo `cipa:tieneProtocoloActivo
> rdfs:subPropertyOf cipa:tieneProtocolo`) en lugar de la alineacion con PROV-O.

## Perfil colaborador

- `cipa:personaId` es funcional y se declara como clave OWL de `cipa:Persona`.
- La participacion de una persona en proyectos no se duplica manualmente: se deriva desde `Persona <- respondidaPor <- Muestra -> ejecutaProtocolo <- tieneProtocoloActivo <- Proyecto`.
- `cipa:areaInteres` queda como propiedad derivable para consultas o materializacion posterior.
- `cipa:nivelExpertise` apunta a `cipa:TipoExpertise` (`novato`, `intermedio`, `experto`) y puede asignarse por regla o curacion manual segun frecuencia/calidad de muestras.

## Consistencia

- No se declaran clases disjuntas en esta primera version para evitar inconsistencias accidentales al poblar el grafo.
- Las cardinalidades duras se mantienen al minimo: la regla de unico protocolo activo se expresa como propiedad funcional y como maximo 1, mientras que obligatoriedad de datos de humo se verifica con SHACL.
- El chequeo local cubre parsing RDF/OWL y reglas SHACL; el razonador de Protege y la carga GraphDB completa quedan documentados como validacion manual de entorno.
