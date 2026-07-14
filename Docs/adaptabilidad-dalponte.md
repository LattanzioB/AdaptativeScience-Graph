# Adaptabilidad Dalponte

## Estado

Extension semantica futura. La documentacion externa de Dalponte Ayastuy no esta disponible en el repositorio, asi que no se integra como requisito de aprobacion.

## Encaje propuesto

La capa se sumaria sobre el modelo PBL sin reemplazarlo. El objetivo seria describir preferencias, contexto, desempeno y adaptacion de desafios para una persona jugadora.

| Concepto futuro | Encaje actual |
|---|---|
| Perfil adaptativo | `cipa:Persona` y `cipa:nivelExpertise` |
| Evidencia de comportamiento | `pbl:PointAward`, `pbl:PlayerState`, `cipa:MuestraRespuesta` |
| Estado ludico | `pbl:PlayerState`, `pbl:pointsBalance`, `pbl:earnedBadge` |
| Recomendacion o ajuste | Nueva capa, por ejemplo `adapt:Recommendation` o `adapt:AdaptiveRule` |

## Trabajo pendiente

1. Conseguir la fuente primaria de Dalponte Ayastuy.
2. Identificar clases y propiedades que convenga reutilizar o mapear.
3. Definir un namespace separado, por ejemplo `adapt:`, para no mezclar decisiones futuras con la entrega base.
4. Agregar datos de ejemplo y una consulta que muestre una adaptacion concreta, como recomendar una actividad segun expertise, historial de aportes y medallas pendientes.
5. Validar con SHACL las condiciones minimas de un perfil adaptativo.

## Decision para la defensa

La entrega mantiene el alcance base en `cipa:` y `pbl:`. La adaptabilidad queda documentada como extension porque no hay material externo suficiente para implementarla con trazabilidad academica.
