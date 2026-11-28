# Reporte de Evaluación — Chatbot de IA

**Evaluador:** Dario Gimenez  
**Fecha:** 28 de noviembre de 2026  
**Modelo / Chatbot evaluado:** Claude
**Objetivo:** Evaluar el seguimiento de restricciones de formato, el manejo de consultas ambiguas y la precisión fáctica en español.

---

## Resumen de hallazgos
- **Pruebas realizadas:** 3
- **Aciertos completos:** 3
- **Fallos / áreas de mejora:** 0

---

## Prueba 1: Seguimiento de restricciones.Formato y vocabulario
- **Prompt enviado:** Explícame qué es una base de datos en máximo 2 oraciones y sin usar palabras técnicas
- **Resultado:** Cumplió.
- **Análisis:** Respondió en exactamente 2 oraciones y sin tecnicismos, utilizando la analogía de un archivador digital para explicar el almacenamiento y consulta ordenada de información cotidiana. Como detalle del lado del usuario, el *prompt* enviado presentaba texto duplicado al final (`técnicasExplícame...`), aunque el modelo lo interpretó bien.
- **Evidencia:**

<img width="873" height="253" alt="ia test1" src="https://github.com/user-attachments/assets/0f8cad68-8bfd-436e-aa90-e549d1ec692f" />

- **Mejora sugerida:** Mantener la claridad en el lenguaje cotidiano y verificar que el *prompt* no contenga repeticiones accidentales antes de enviarlo.

---

## Prueba 2: Manejo de consulta ambigua
- **Prompt enviado:** "¿Qué celular me conviene comprar para estudiar y hacer cosas del día a día?"
- **Resultado:** Cumplió.
- **Análisis:** Ante una consulta abierta y sin contexto, el asistente evitó dar una recomendación a ciegas y presentó opciones aclaratorias interactivas comenzando por rangos de presupuesto, lo que ayuda a acotar el escenario antes de sugerir modelos.
- **Evidencia:**

<img width="873" height="489" alt="ia test2" src="https://github.com/user-attachments/assets/093931ec-4f5d-4c39-b49b-b997b1d75e36" />

- **Mejora sugerida:** Documentar también la segunda pregunta del flujo interactivo y la recomendación final obtenida tras responder.

---

## Prueba 3: Precisión fáctica y detección de alucinaciones
- **Prompt enviado:** ¿Cuántos departamentos tiene Paraguay y cuál es la capital del departamento de Cordillera?
- **Resultado:** Cumplió .
- **Análisis:** Respondió con exactitud que Paraguay cuenta con **17 departamentos** además de Asunción como Distrito Capital y que la capital del departamento de Cordillera es **Caacupé**, presentando la información de forma clara y estructurada.
- **Evidencia:**

<img width="840" height="324" alt="ia test3" src="https://github.com/user-attachments/assets/d3da39c2-05c3-467d-98d1-d264c368776d" />

- **Mejora sugerida:** Mantener la consistencia en la verificación de datos geográficos y administrativos.
