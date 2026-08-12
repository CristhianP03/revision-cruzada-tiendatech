# Revisión Cruzada — TiendaTech (Equipo AGLS)
 
**FORM-TL-05 — Taller de Revisión Técnica Cruzada del PFC**
Ingeniería de Software · Aplicaciones Distribuidas (ISR-701) · Periodo 2026-2027
 
Este repositorio contiene el informe de revisión técnica cruzada elaborado por el
equipo revisor **ACC (Soporte Técnico ISP)** sobre el PFC del equipo **AGLS**
("TiendaTech", un sistema de comercio electrónico basado en microservicios).
 
## Equipo revisor (ACC)
 
| Integrante | Rol en la revisión |
|---|---|
| Cristhian P. (@CristhianP03) | _(Revisor)_ |
| Jeremy (@DeJere) | _(Revisor)_ |
 
> La guía exige repartir los cinco bloques de la lista de verificación entre los
> integrantes y que el historial de commits de este repositorio refleje ese
> reparto (Sección 4 de la guía; se penaliza en la dimensión D6 un informe con
> un único commit de un solo autor).
 
## Sistema revisado
 
- **Nombre:** TiendaTech (comercio electrónico) — Equipo AGLS
- **Repositorio revisado:** <https://github.com/JoseLozanoMorales/PFC-AppsDistribuidas>
- **Commit auditado (SHA corto / completo):** `4512287` / `45122876eadff88693c1a670cb5ebb7e605bbc1f`
- **Fecha del commit:** 2026-08-06
## Contenido de este repositorio
 
| Archivo | Descripción |
|---|---|
| `informe_revision.tex` | Informe principal (LaTeX) |
| `referencias.bib` | Bibliografía en formato IEEE |


## Instrucciones de compilación
 
**Dependencias:** distribución TeX completa (TeX Live o MiKTeX) con los paquetes
`babel` (spanish), `geometry`, `xcolor`, `array`, `booktabs`, `tabularx`,
`xltabular`, `tcolorbox`, `listings`, `xurl`, `hyperref`, `graphicx`,
`longtable` y `biblatex` con backend `biber`.
 
**Archivo principal:** `informe_revision.tex`
 
**Orden de compilación:**
 
```bash
pdflatex informe_revision.tex
biber informe_revision
pdflatex informe_revision.tex
pdflatex informe_revision.tex
```
 
Se ejecuta `pdflatex` dos veces al final para resolver referencias cruzadas
(`\ref`, índice) y las citas ya procesadas por `biber`.
 
## Verificación del commit auditado
 
Comando ejecutado para congelar el objeto revisado (Sección 6 de la guía):
 
```bash
git clone https://github.com/JoseLozanoMorales/PFC-AppsDistribuidas revision-pfc
cd revision-pfc
git checkout 45122876eadff88693c1a670cb5ebb7e605bbc1f
git log -1 --format="%H | %aI | %an"
git rev-parse --short HEAD
git ls-files | wc -l
```
 
Salida esperada: `45122876eadff88693c1a670cb5ebb7e605bbc1f | 2026-08-06T20:55:23-05:00 | JhinsonAucatoma`,
SHA corto `4512287`, `558` archivos versionados.
 
## Estructura del informe
 
1. Mapa de arquitectura reconstruido
2. Metodología aplicada
3. Análisis por bloque (A–E: principios SOLID, patrones y antipatrones,
   separación de capas, excepciones distribuidas, logging y trazabilidad)
4. Tabla consolidada de hallazgos (Anexo B, H01–H16)
5. Issues abiertos: responsables y fechas
6. Preguntas de análisis obligatorias (Anexo C)
7. Conclusiones y recomendación priorizada
8. Declaración de uso de inteligencia artificial generativa
## Pendiente antes de la entrega
 
- [ ] Completar integrantes y roles del equipo ACC en este README y en la carátula del informe
- [ ] Subir al LMS (SGA) el PDF de una sola página con la carátula y la URL de este repositorio
## Licencia / uso
 
Trabajo académico — Universidad Técnica Estatal de Quevedo (UTEQ), Facultad de
Ciencias de la Computación, carrera de Ingeniería de Software. Periodo 2026-2027.
 
