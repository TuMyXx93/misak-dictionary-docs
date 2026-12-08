# ADR-0014: Ingesta Léxica No Destructiva, Códigos Estables y `HomeSlot`s Dinámicos 📝

- **Fecha**: 2026-12-04
- **Estado**: Aceptada
- **Hito Asociado**: `Spec 019` · Relacionada con [`ADR-0003`](ADR-0003-canonical-lexicon-sense-and-forms.md), [`ADR-0008`](ADR-0008-bilingual-equivalence-matrix-and-hybrid-search.md), [`ADR-0012`](ADR-0012-webp-image-pipeline-hero-taxonomy-media-and-cloud-storage.md), [`ADR-0013`](ADR-0013-cloudflare-r2-edge-proxy-and-zero-cost-staging.md)

---

## 📌 Contexto
Con la incorporación de los campos `C5` (*Tusrmera*) y `C6` (*Namui nu pirɵ*) en la segunda entrega lingüística (`.xlsm` de 7 hojas) sobre una base de datos viva con medios ratificados y curaciones humanas, la auditoría demostró que la ingesta posicional inicial presentaba seis riesgos:
1. **Acoplamiento de `SentidoLexico.codigo` a la fila Excel**: Reordenamientos desplazaban 314 códigos posicionales incluyendo sentidos con `MedioCultural` activo o en estado `ratificado`.
2. **Recreación destructiva de `FormaNamtrik` (`deleteMany`)**: Desvinculaba `medios_culturales.forma_id` (`ON DELETE SET NULL`) en variantes `V. 1`/`V. 2`.
3. **Sobrescritura de curaciones humanas y descripciones**: Reimportar sobrescribía sentidos curados y blanqueaba descripciones o introducía falsos positivos en `nombreCientifico`.
4. **Deduplicaciones con FKs vivas**: Retirar duplicados sin transferir medios, equivalencias (`uq_equivalencias_sentido_termino_tipo`) y ratificaciones generaba inconsistencias.
5. **Rigidez `.length(7)` y colisión `UNIQUE(clave)` en `home_slots`**: Impedía retirar slots sin corpus o crecer a `N` campos futuros, además de colisionar con la clave `tusrmera`.
6. **Lectura OOXML parcial y riesgos en poolers**: Se requería resolver relaciones `.rels` sin ejecutar macros VBA y bloquear URLs `-pooler.` en CLIs DDL/bulk.

## 💡 Decisión
1. **Identidad Estable de `SentidoLexico.codigo`**: `codigo` se vuelve un identificador de negocio inmutable desacoplado de `posicion`; `lexiconCodePreserver.ts` (`--preserve-codes-from`, `--preserve-missing`) empareja sentidos existentes en pasadas deterministas, conserva sentidos ausentes por truncamiento de hoja y asigna `max + 1` únicamente a altas nuevas.
2. **Reconciliación *In-Place* de `FormaNamtrik` y Protección de Curaciones**: Se prohíbe `tx.formaNamtrik.deleteMany()` al actualizar sentidos existentes; las formas se reconcilian *in-place* por `orden`, reasignando `medios_culturales.forma_id` a `orden = 1` antes de eliminar excedentes, protegiendo sentidos `ratificado` (`--force-ratified`) y no sobrescribiendo `nombreCientifico` o descripciones no nulas.
3. **Consolidación Idempotente de Duplicados (`lexicon:consolidate`)**: Transfiere `MedioCultural` y `EquivalenciaBilingue`, promueve ratificaciones, aplica soft-delete al origen y registra `LEXICON_DEDUPLICATE` en `audit_log` dentro de una única transacción.
4. **Desacople entre Migración `0019` y `HomeSlot`s Dinámicos (`.min(1)`)**: La migración `0019` desplaza posiciones (`+100`) y usa claves temporales para evitar colisiones `UNIQUE`, retira los slots proyectados sin corpus, elimina `campos_estado_check` e inserta `5` nuevas abreviaturas (`loc. adv.`, `entom.`, `polit.`, `gén.`, `s.c.`) para totalizar `46`; `taxonomy:import --apply` crea `C5`/`C6` y sus slots (`6` activos 1:1 extensibles a `N`), mientras `findSummary()` expone `_count.sentidosUbicacion` para campos planos como `C5`.
5. **Lector OOXML Seguro, Defensa Unicode UTS #39 y Guarda `-pooler.`**: `ooxmlWorkbookReader.ts` lee solo XML/rels ignorando `vbaProject.bin`, procesa `threadedComments` y `<mergeCells>` verticales; `namtrik.ts`/`slug.ts` aplican `NFC` y mapeo UTS #39 (`\u04e9` → `ɵ`); `lexiconParser.ts` distingue `plac.`/`plaq.`/`plaqui.`/`plan.` y modos científicos; y `assertDirectDatabaseUrl()` bloquea hostnames `-pooler.` en todos los CLIs de escritura.

## ⚖️ Consecuencias
- **Positivas**: Cero pérdida de audios, imágenes o ratificaciones ante reingestas incrementales, escalabilidad directa a `C7`+ sin cambios de esquema y paridad determinista entre desarrollo, PostgreSQL 18 Testcontainers y nube.
- **Compromisos**: Toda regeneración futura desde `.xlsm` debe ejecutarse con `--preserve-codes-from` y precederse de `--dry-run` y respaldo verificado.
