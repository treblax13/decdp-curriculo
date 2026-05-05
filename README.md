# Sistema documental curricular DEDCP

Este repositorio organiza el diseno curricular del Doctorado en Educacion y Cultura Digital Pedagogica (DEDCP) como un sistema documental trazable, auditable y escalable.

Fuente normativa inicial: `DESCRIPCION DEL PROYECTO.md`.

## Flujo maestro

```text
Investigacion base
  -> Competencias
  -> Perfil de egreso
  -> Matriz curricular
  -> Syllabus de 16 seminarios
  -> Diseno granular por sesion
  -> Implementacion en Moodle
  -> Auditoria y trazabilidad
```

## Criterio operativo fijo

- 16 seminarios distribuidos en 4 semestres.
- Cada seminario dura 5 semanas.
- Cada seminario tiene exactamente 5 sesiones sincronas.
- Cada sesion sincrona dura 210 minutos / 3.5 horas.
- Cada seminario incluye 16 a 20 horas asincronas en Moodle.
- Moodle se disena como ecosistema de mediacion doctoral, no como repositorio de archivos.

## Carpetas del sistema

```text
00_GOBIERNO_CURRICULAR/
01_INVESTIGACION_BASE/
02_COMPETENCIAS_Y_PERFIL/
03_MATRIZ_CURRICULAR/
04_SYLLABUS_16_SEMINARIOS/
05_DISENO_GRANULAR_SESIONES/
06_IMPLEMENTACION_MOODLE/
07_EVALUACION_RUBRICAS/
08_AUDITORIA_Y_TRAZABILIDAD/
99_PLANTILLAS/
```

## Orden de produccion

1. Completar la investigacion base y sus nodos de problematizacion.
2. Derivar competencias doctorales desde evidencia, necesidades y ADN institucional.
3. Formular el perfil de egreso desde las competencias validadas.
4. Alinear la matriz curricular completa de 16 seminarios.
5. Elaborar cada syllabus con Backward Design: RAE, evidencias y criterios antes que actividades.
6. Disenar las 5 sesiones de cada seminario con tiempos, consignas y evidencias.
7. Traducir cada seminario a Moodle con accesibilidad, trazabilidad y finalizacion.
8. Auditar la cadena `INV -> COMP -> PERF -> MOD -> RAE -> EVI -> SES -> LMS`.

## Reglas transversales

- El humanismo critico situado es punto de partida, no dogma ni cierre.
- Toda integracion tecnologica debe justificarse por valor formativo, etico y epistemologico.
- Cada modulo debe trabajar pluralidad epistemologica real, con al menos dos marcos en tension.
- Ninguna actividad debe existir sin evidencia y criterio evaluativo previo.
- Ningun producto debe depender de condiciones tecnicas ideales no declaradas.
- Todo artefacto debe incluir `Metadata Curricular`.

