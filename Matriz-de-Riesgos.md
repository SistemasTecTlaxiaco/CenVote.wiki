# Matriz de Riesgos - Proyecto CenVote

**Proyecto:** Sistema de Votación Descentralizado con Blockchain y Stellar  
**Equipo:** CenVote  
**Fecha:** 08/10/2025  

---

## 1. Identificación de Riesgos

| ID | Riesgo Identificado | Tipo | Descripción |
|----|---------------------|------|--------------|
| R1 | Fallos en la conexión frontend–contrato | Técnico | El frontend puede no comunicarse correctamente con el contrato Soroban. |
| R2 | Dificultad con SDK de Stellar/Soroban | Técnico | Problemas de comprensión o errores al usar el SDK en Rust o TypeScript. |
| R3 | Retrasos en entregas por coordinación | Operativo | Falta de comunicación entre miembros que genera demoras. |
| R4 | Errores en el contrato inteligente | Técnico | Bugs o cálculos erróneos pueden alterar el conteo de votos. |
| R5 | Cambios en APIs o versiones de Soroban | Externo | Actualizaciones imprevistas pueden romper compatibilidad del código. |
| R6 | Pérdida de información o errores de despliegue | Operativo | Fallas en la gestión del repositorio o despliegue en testnet. |

---

## 2. Evaluación de Riesgos (Impacto vs Probabilidad)

| ID | Probabilidad | Impacto | Nivel de Riesgo |
|----|---------------|----------|-----------------|
| R1 | Alta | Alta | Crítico |
| R2 | Media | Alta | Alto |
| R3 | Media | Media | Moderado |
| R4 | Baja | Alta | Alto |
| R5 | Baja | Media | Bajo |
| R6 | Media | Alta | Alto |

---

## 3. Estrategias de Mitigación y Respuesta

| ID | Estrategia | Descripción de la Acción |
|----|-------------|--------------------------|
| R1 | Mitigar | Realizar pruebas locales antes del despliegue y verificar conexión mediante mock data. |
| R2 | Mitigar | Revisar documentación oficial, usar ejemplos del SDK y capacitar al equipo semanalmente. |
| R3 | Mitigar | Establecer reuniones semanales, usar GitHub Projects y asignar responsables por módulo. |
| R4 | Mitigar | Realizar revisiones de código entre pares y pruebas unitarias de funciones críticas. |
| R5 | Evitar | Fijar versiones estables del SDK y revisar changelogs antes de actualizar dependencias. |
| R6 | Transferir | Usar respaldos automáticos en GitHub y documentación clara del proceso de despliegue. |

---

## 4. Conclusión

La matriz de riesgos permite identificar y priorizar las amenazas técnicas y operativas más relevantes del proyecto **CenVote**.  
Al aplicar estrategias preventivas, se fortalece la estabilidad del desarrollo y se asegura la continuidad del sistema de votación descentralizado en la red Stellar.
