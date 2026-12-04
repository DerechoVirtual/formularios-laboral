---
name: indice
description: "Índice de los 54 formularios de Proceso laboral: conciliación, demandas y escritos — Demandas y solicitudes y Contestaciones y oposiciones. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Proceso laboral: conciliación, demandas y escritos — Demandas y solicitudes y Contestaciones y oposiciones: índice de formularios

> Plugin `formularios-laboral` · 54 formularios · normativa revisada el 25-11-2026.

## Qué es

Para litigar en lo social: papeleta de conciliación ante el SMAC, reclamación previa, demandas (cantidad, reconocimiento de derechos, relación laboral, tutela), otrosíes, prueba, poder apud acta, acumulación y escritos de trámite ante la Sección de lo Social. Los recursos y la ejecución están en `formularios-recursos-y-ejecucion-laboral`.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-laboral:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-laboral-tramite-1`: Escritos de trámite I
- `formularios-laboral-tramite-2`: Escritos de trámite II
- `formularios-laboral-comunicaciones-y-actas`: Comunicaciones y cartas y Actas, estatutos y escrituras

### Demandas, peticiones y solicitudes iniciales (47)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0002 | Papeleta de conciliación contra el despido objetivo por causas económicas de empresa en concurso | `papeleta-conciliacion-contra-despido-objetivo-causas-lab-0002` |
| LAB-0733 | Demanda del sindicato en nombre y en interés de un trabajador afiliado | `demanda-sindicato-nombre-interes-trabajador-afiliado-lab-0733` |
| LAB-0739 | Demanda para que el empleado de finca urbana desaloje la vivienda | `demanda-empleado-finca-urbana-desaloje-vivienda-lab-0739` |
| LAB-0740 | Demanda de la empresa contra un representante de comercio por violar el pacto de no concurrencia | `demanda-empresa-contra-representante-comercio-violar-lab-0740` |
| LAB-0741 | Demanda de la empresa reclamando cantidad por incumplir el pacto de no competencia postcontractual | `demanda-empresa-reclamando-cantidad-incumplir-pacto-no-lab-0741` |
| LAB-0742 | Demanda reclamando el pago de horas extraordinarias | `demanda-reclamando-pago-horas-extraordinarias-lab-0742` |
| LAB-0756 | Demanda para impugnar un acuerdo de conciliación por error excusable | `demanda-impugnar-acuerdo-conciliacion-error-excusable-lab-0756` |
| LAB-0795 | Demanda de un tercero perjudicado que impugna el acuerdo de conciliación alcanzado en el SMAC | `demanda-tercero-perjudicado-impugna-acuerdo-lab-0795` |
| LAB-0812 | Petición inicial del proceso monitorio laboral para reclamar una cantidad | `peticion-inicial-proceso-monitorio-laboral-reclamar-lab-0812` |
| LAB-0826 | Solicitud de mediación ante el servicio administrativo previa al proceso laboral | `solicitud-mediacion-ante-servicio-administrativo-lab-0826` |
| LAB-0834 | Demanda que impugna un laudo arbitral ante la Sección de lo Social | `demanda-impugna-laudo-arbitral-ante-seccion-lo-social-lab-0834` |
| LAB-0840 | Demanda para que el trabajador desaloje la vivienda que ocupa por razón de su trabajo | `demanda-trabajador-desaloje-vivienda-ocupa-razon-lab-0840` |
| LAB-0860 | Demanda del TRADE que reclama a su cliente indemnización por resolución unilateral del contrato | `demanda-trade-reclama-cliente-indemnizacion-resolucion-lab-0860` |
| LAB-0872 | Demanda de la empresa contra el Estado para recuperar los salarios de tramitación pagados | `demanda-empresa-contra-estado-recuperar-salarios-lab-0872` |
| LAB-0873 | Demanda de indemnización de daños y perjuicios por accidente de trabajo | `demanda-indemnizacion-danos-perjuicios-accidente-lab-0873` |
| LAB-0874 | Demanda que impugna un convenio colectivo | `demanda-impugna-convenio-colectivo-lab-0874` |
| LAB-0875 | Demanda contra la denegación del registro de un acta de elecciones sindicales | `demanda-contra-denegacion-registro-acta-elecciones-lab-0875` |
| LAB-0876 | Demanda de la autoridad laboral que inicia el procedimiento de oficio | `demanda-autoridad-laboral-inicia-procedimiento-oficio-lab-0876` |
| LAB-0877 | Demanda para concretar el horario de la reducción de jornada por guarda legal o cuidado familiar | `demanda-concretar-horario-reduccion-jornada-guarda-lab-0877` |
| LAB-0880 | Demanda en el proceso de conflicto colectivo | `demanda-proceso-conflicto-colectivo-lab-0880` |
| LAB-0883 | Demanda declarativa para que se reconozca la existencia de una relación laboral | `demanda-declarativa-reconozca-existencia-relacion-lab-0883` |
| LAB-0884 | Demanda del trabajador que reclama sus derechos por cesión ilegal | `demanda-trabajador-reclama-derechos-cesion-ilegal-lab-0884` |
| LAB-0885 | Demanda individual del trabajador contra su traslado | `demanda-individual-trabajador-contra-traslado-lab-0885` |
| LAB-0886 | Demanda de extinción del contrato por acoso moral en el trabajo con indemnización de daños | `demanda-extincion-contrato-acoso-moral-trabajo-lab-0886` |
| LAB-0887 | Demanda de conflicto colectivo contra una modificación sustancial colectiva de condiciones | `demanda-conflicto-colectivo-contra-modificacion-lab-0887` |
| LAB-0889 | Papeleta de conciliación previa a la demanda de conflicto colectivo | `papeleta-conciliacion-previa-demanda-conflicto-lab-0889` |
| LAB-0890 | Demanda que impugna un laudo arbitral en materia de elecciones sindicales | `demanda-impugna-laudo-arbitral-materia-elecciones-lab-0890` |
| LAB-0892 | Demanda para que se declare que la relación laboral es indefinida | `demanda-declare-relacion-laboral-es-indefinida-lab-0892` |
| LAB-0893 | Demanda del trabajador para extinguir el contrato por incumplimiento grave del empresario | `demanda-trabajador-extinguir-contrato-incumplimiento-lab-0893` |
| LAB-0898 | Demanda de reclamación de categoría o grupo profesional | `demanda-reclamacion-categoria-grupo-profesional-lab-0898` |
| LAB-0900 | Demanda para fijar la fecha de disfrute de las vacaciones | `demanda-fijar-fecha-disfrute-vacaciones-lab-0900` |
| LAB-0902 | Demanda del trabajador que impugna una sanción disciplinaria | `demanda-trabajador-impugna-sancion-disciplinaria-lab-0902` |
| LAB-0903 | Demanda que impugna los estatutos de un sindicato o asociación empresarial | `demanda-impugna-estatutos-sindicato-asociacion-lab-0903` |
| LAB-0909 | Demanda contra la denegación del depósito de los estatutos de un sindicato | `demanda-contra-denegacion-deposito-estatutos-sindicato-lab-0909` |
| LAB-0910 | Demanda en defensa de la libertad sindical vulnerada | `demanda-defensa-libertad-sindical-vulnerada-lab-0910` |
| LAB-0911 | Demanda de reingreso tras una excedencia por cuidado de hijos o familiares | `demanda-reingreso-tras-excedencia-cuidado-hijos-lab-0911` |
| LAB-0912 | Demanda contra el despido objetivo por causas ETOP pidiendo que se declare improcedente | `demanda-contra-despido-objetivo-causas-etop-pidiendo-lab-0912` |
| LAB-0913 | Demanda que impugna la conciliación alcanzada ante el LAJ antes del juicio | `demanda-impugna-conciliacion-alcanzada-ante-laj-antes-lab-0913` |
| LAB-0917 | Demanda del trabajador contra el Estado por salarios de tramitación | `demanda-trabajador-contra-estado-salarios-tramitacion-lab-0917` |
| LAB-0951 | Demanda genérica ante la Sección de lo Social | `demanda-generica-ante-seccion-lo-social-lab-0951` |
| LAB-0954 | Demanda que impugna un acuerdo de conciliación por actuación dolosa | `demanda-impugna-acuerdo-conciliacion-actuacion-dolosa-lab-0954` |
| LAB-0958 | Demanda para disfrutar el permiso de lactancia de una hora diaria | `demanda-disfrutar-permiso-lactancia-hora-diaria-lab-0958` |
| LAB-0959 | Demanda contra una decisión de movilidad geográfica | `demanda-contra-decision-movilidad-geografica-lab-0959` |
| LAB-0960 | Demanda de revisión de una sentencia firme del orden social | `demanda-revision-sentencia-firme-orden-social-lab-0960` |
| LAB-0978 | Papeleta de conciliación por despido en la que se pide su nulidad | `papeleta-conciliacion-despido-pide-nulidad-lab-0978` |
| LAB-0979 | Papeleta de conciliación en un conflicto individual con petición de nombrar representante | `papeleta-conciliacion-conflicto-individual-peticion-lab-0979` |
| LAB-0980 | Papeleta de conciliación para reclamar cantidades tras el despido | `papeleta-conciliacion-reclamar-cantidades-tras-despido-lab-0980` |
### Contestaciones, oposiciones y alegaciones (7)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0757 | Alegaciones ante la posible declaración de oficio de incompetencia territorial del tribunal | `alegaciones-ante-posible-declaracion-oficio-lab-0757` |
| LAB-0760 | Alegaciones sobre el resultado de las diligencias finales | `alegaciones-sobre-resultado-diligencias-finales-lab-0760` |
| LAB-0788 | Alegaciones ante la posible apreciación de oficio de la falta de competencia funcional | `alegaciones-ante-posible-apreciacion-oficio-falta-lab-0788` |
| LAB-0792 | Alegaciones ante la posible apreciación de oficio de la incompetencia por razón de la materia | `alegaciones-ante-posible-apreciacion-oficio-lab-0792` |
| LAB-0817 | Contestación a la demanda de revisión de una sentencia firme del orden social | `contestacion-demanda-revision-sentencia-firme-orden-lab-0817` |
| LAB-0822 | Alegaciones de la parte sobre el resultado de las diligencias finales | `alegaciones-parte-sobre-resultado-diligencias-finales-lab-0822` |
| LAB-0856 | Reconvención que se formula en el acto de conciliación administrativa previa | `reconvencion-formula-acto-conciliacion-administrativa-lab-0856` |
