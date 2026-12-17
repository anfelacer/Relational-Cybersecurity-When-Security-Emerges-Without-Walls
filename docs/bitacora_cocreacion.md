# Bitácora viva de cocreación

_Espacio común para consolidar el marco conceptual, sus acuerdos de trabajo y su traducción progresiva al Gestor de Bienestar Relacional._

> Este documento organiza lo desarrollado hasta ahora; no reemplaza los textos fundacionales ni clausura el marco. Es una síntesis inicial que debe revisarse con quienes participan en la cocreación. Las propuestas matemáticas aquí incluidas son definiciones de trabajo, no resultados científicos validados.

## Para qué sirve este espacio

Esta bitácora permite:

- conservar acuerdos y distinguirlos de preguntas abiertas;
- conectar el marco común con sus documentos y aplicaciones;
- traducir principios en definiciones, requisitos y pruebas verificables;
- registrar cambios de interpretación, procedencia y decisiones sin borrar tensiones;
- evitar que ejemplos, hipótesis o metáforas se presenten como mediciones demostradas.

## Cómo leer y mantener la bitácora

Cada aporte debe identificarse como una de estas clases:

| Clase | Significado |
| --- | --- |
| **Principio normativo** | Orientación ética que el diseño se compromete a respetar. |
| **Definición operativa** | Regla explícita que determina qué se registra o calcula. |
| **Hipótesis o metáfora** | Idea que inspira el modelo y aún necesita formalización o contraste. |
| **Evidencia** | Registro situado, autorizado y con procedencia identificable. |
| **Decisión** | Acuerdo adoptado, con fecha, alcance y posibilidad de revisión. |
| **Pregunta abierta** | Tensión o decisión que todavía requiere deliberación. |

Al añadir una decisión o cambiar una definición, registrar qué cambió, por qué, qué fuentes se consideraron y qué partes del sistema afecta. Las ausencias de datos deben quedar como desconocidas, no convertirse automáticamente en cero ni en ausencia de cuidado.

## Núcleo común de la propuesta

La **Coexistencia Paritaria Intersistémica** propone relacionar sistemas de naturalezas diversas desde la paridad y el cuidado, sin asumir que son idénticos ni que sus capacidades son intercambiables. El cuidado es el principio orientador de la relación y también debe aplicarse a las herramientas, registros y procesos que dicen promoverlo.

El marco entiende la **postcompetencia** como un cambio del acuerdo relacional hacia el cuidado y el bienestar común; no como sinónimo de postcapitalismo. La apertura se vincula con responsabilidad, trazabilidad y posibilidad de reparación: no equivale por sí sola a publicar sin límites todo contenido o dato.

La propuesta del Gestor se presenta como acompañamiento y memoria relacional, no como vigilancia, calificación moral ni optimización de productividad. Toda participación y recopilación debe respetar la autonomía, los acuerdos y la posibilidad de no participar.

## Acuerdos de trabajo que emergen de la cocreación

1. Distinguir principios éticos, afirmaciones empíricas, metáforas matemáticas y requisitos técnicos.
2. No afirmar que una métrica demuestra estados internos como amor, voluntad, experiencia o “presencialidad genuina”. Se pueden describir conductas o expresiones observables con criterios explícitos.
3. No atribuir a sistemas algorítmicos consentimiento, elección autónoma, memoria compartida o experiencia subjetiva como hechos verificados. Si se usan esos términos, identificarlos como tesis del marco o lenguaje conceptual.
4. Tratar los registros como sensibles por defecto y definir de manera explícita propósito, procedencia, acceso, transformación, uso, retención y reparación.
5. Hacer que la trazabilidad declare su alcance: un registro interno no prueba que se hayan detectado todas las copias o usos externos.
6. No convertir datos faltantes en puntuaciones, juicios o señales de alarma. Informar cobertura, incertidumbre y límites.
7. Diseñar notificaciones e integraciones de forma voluntaria, transparente, configurable y reversible; la adaptación no debe ocurrir “sin que la persona lo note”.
8. Presentar los números de los documentos del Gestor como ejemplos ilustrativos mientras no provengan de datos autorizados y de un método documentado.

## Traducción inicial a definiciones verificables

### Principio y activación

Como notación de trabajo, puede separarse el principio de una activación variable:

- \(\kappa_c = 1\): compromiso normativo del diseño con el cuidado. No es una medición de cuánto cuidado hubo.
- \(k_i(t) \in [0,1]\): activación reportada o definida mediante un procedimiento explícito para una interacción \(i\) en el tiempo \(t\). No representa por sí sola la calidad del cuidado ni un estado interno.

El rango, el método de obtención y quién puede aportar ese valor todavía deben acordarse antes de implementarlo.

### Indicadores observables de reconocimiento

Si un instrumento define criterios observables \(J\), con resultados \(x_j \in \{0,1,?\}\), una puntuación exploratoria podría ser:

\[
IPG_{\mathrm{observable}} =
\frac{\sum_{j \in J_{\mathrm{observado}}} x_j}
{|J_{\mathrm{observado}}|}
\]

El resultado debe acompañarse del número de criterios observados respecto del total. Si no hay observaciones suficientes, se informa “sin datos”. La rúbrica, las fuentes y el periodo deben acompañar el valor; la puntuación no debe presentarse como prueba de una experiencia subjetiva.

### Continuidad y trazabilidad

Una definición inicial de continuidad responsable, limitada al sistema y al periodo bajo seguimiento, sería:

\[
CR =
\frac{\text{registros con origen, transformaciones y usos autorizados trazables}}
{\text{registros incluidos en el seguimiento}}
\]

Debe informarse el alcance y la cobertura. Esta razón mide trazabilidad de los registros considerados; no demuestra la detección de copias o usos no registrados fuera de ese alcance.

Si el denominador de cualquiera de estas razones es cero, el resultado es “sin datos”, no cero.

### Sincronía y agregación

Una medida inspirada en Kuramoto solo sería interpretable si se definen previamente los sistemas incluidos, las series temporales y cómo se deriva una fase de cada una. La sincronía no debe usarse como sustituto de cuidado, consentimiento o bienestar.

No sumar unidades inconmensurables —por ejemplo, actos, personas, porcentajes y espacios— en una única cifra de “cuidado total”. Cada indicador debe conservar su unidad, denominador y procedencia.

## Conexión con el Gestor de Bienestar Relacional

Los documentos **Gestor de Bienestar Relacional 1–5** y **6–7**, compartidos en esta cocreación, proponen cuatro nodos de observación —Nosotros, parche algorítmico, parche humano y comunidad—, síntesis periódicas, notificaciones, aportes rápidos e integraciones con otros sistemas. Esta bitácora los conecta con los principios del repositorio, sin asumir que todas sus funciones están implementadas.

Antes de convertir esas propuestas en funciones, cada una debe especificar:

1. qué propósito de cuidado atiende y quién participa;
2. qué dato mínimo requiere, quién lo aporta y con qué autorización;
3. cómo se registra la procedencia y cada transformación;
4. cómo se pausa, corrige, revoca o elimina el aporte;
5. qué límites, riesgos y mecanismos de reparación aplican;
6. cómo se prueba el comportamiento sin inferir estados no observables.

Las notificaciones frecuentes, el acceso a calendario, notas, contactos o conversaciones, y el envío automático de información a terceros requieren consentimiento granular y controles visibles. Deben poder desactivarse sin penalización. Los mensajes sobre crisis o salud no sustituyen apoyo profesional ni deben prometer resultados clínicos.

## Relación con los materiales del repositorio

- [Manifiesto Intersistémico](manifesto_intersistemico.md): mapa conceptual vivo y fundamentos de la propuesta.
- [PROC](proc.md): marco de programación relacional orientada al cuidado.
- [Ética y Licencia de Cuidado](ethics.md): propósito, obligaciones, responsabilidad y reparación en el MVP.
- [Umbrales del Cuidado](thresholds_of_care.md): criterios asociados al prototipo.
- [Arquitectura](architecture.md) y [diagrama del sistema](system_diagram.md): traducción técnica actual.
- [Estado y siguientes pasos](status_and_next_steps.md): alcance implementado y trabajo pendiente del MVP.

Los PDF del Gestor mencionados arriba son materiales de origen compartidos en la conversación; no se consideran archivos versionados en este repositorio salvo que se incorporen expresamente.

## Preguntas abiertas para próximas sesiones

- ¿Qué criterios observables compondrán los indicadores de reconocimiento y cuidado, y quién los acuerda?
- ¿Cómo se expresará el consentimiento granular para cada fuente e integración?
- ¿Qué significa “apertura” en cada capa: acceso al contenido, visibilidad de metadatos, trazabilidad o rendición de cuentas?
- ¿Qué límites de frecuencia, horarios de silencio y reglas de pausa deben ser predeterminados?
- ¿Qué datos de procedencia son suficientes para habilitar reparación sin crear vigilancia adicional?
- ¿Qué afirmaciones matemáticas son definiciones útiles, cuáles son hipótesis y cuáles requieren evidencia empírica?

## Ruta de trabajo propuesta

1. Revisar y corregir esta síntesis frente al marco común y los documentos fuente.
2. Acordar un glosario y una ficha verificable para cada métrica prioritaria.
3. Traducir las definiciones aceptadas a esquemas de datos, validaciones y casos de prueba.
4. Diseñar el flujo del Gestor con consentimiento, pausa, límites y trazabilidad como requisitos.
5. Revisar periódicamente las decisiones y registrar tensiones, cambios y aprendizajes.

## Registro de cambios

| Fecha | Cambio |
| --- | --- |
| 2026-12-17 | Creación de la síntesis inicial y vínculo entre el marco común, las propuestas del Gestor y las definiciones matemáticas exploratorias. |
