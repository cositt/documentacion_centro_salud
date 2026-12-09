# Guías de Usuario — Sistema Equilibrium

Centro Residencial Equilibrium · Odoo 19.0 Enterprise

---

## Mapa del sistema

```
cs_purse_pocket ──────────────────────────────────────┐
cs_resident (núcleo) ───────────────────────────────┐ │
                                                     ↓ ↓
cs_admission ─────────────────────────────── crea residente + wallet
                    │
                    ├─→ cs_medical_care ──── cs_cima (medicamentos)
                    ├─→ cs_psychology
                    ├─→ cs_monitoring
                    ├─→ cs_patient_followup_forms
                    └─→ cs_piai (depende de todos los anteriores)

cs_documents ─────── adjuntos a residente
cs_dni_ocr ───────── OCR en contactos (pre-admisión)
cs_residential_stock ─ inventario por residencia/habitación
cs_floorplan ─────── plano interactivo por planta

cs_billing ───────── suscripción de estancia, reparto entre empresas, SEPA, abonos
    └─→ cs_wallet_billing ── monedero en contabilidad, cobro cruzado, acompañamientos
```

---

## Índice de guías

| # | Módulo | Guía | Perfil de usuario |
|---|--------|------|-------------------|
| 1 | `cs_resident` | [Residentes, Residencias, Habitaciones, Trabajadores](docs/01_cs_resident/guia.md) | Todos |
| 2 | `cs_purse_pocket` | [Monedero y fondos de terceros](docs/02_cs_purse_pocket/guia.md) | Administración |
| 3 | `cs_admission` | [Proceso de admisión guiado](docs/03_cs_admission/guia.md) | Admisión / Dirección |
| 4 | `cs_medical_care` | [Atención médica y prescripciones](docs/04_cs_medical_care/guia.md) | Médicos / Enfermería |
| 5 | `cs_cima` | [Catálogo de medicamentos CIMA](docs/05_cs_cima/guia.md) | Médicos / Farmacia |
| 6 | `cs_psychology` | [Psicología y llamadas familiares](docs/06_cs_psychology/guia.md) | Psicólogos |
| 7 | `cs_monitoring` | [Monitoreo diario y guardias](docs/07_cs_monitoring/guia.md) | Monitoras |
| 8 | `cs_patient_followup_forms` | [Formularios de seguimiento](docs/08_cs_patient_followup_forms/guia.md) | Todos |
| 9 | `cs_piai` | [Plan Individualizado de Atención Integral](docs/09_cs_piai/guia.md) | Equipo terapéutico |
| 10 | `cs_documents` | [Gestión de documentos clínicos](docs/10_cs_documents/guia.md) | Todos |
| 11 | `cs_dni_ocr` | [OCR de DNI en contactos](docs/11_cs_dni_ocr/guia.md) | Admisión |
| 12 | `cs_residential_stock` | [Inventario residencial](docs/12_cs_residential_stock/guia.md) | Logística |
| 13 | `cs_social_work` | [Trabajo Social](docs/13_cs_social_work/guia.md) | Trabajadoras sociales |
| 14 | `cs_floorplan` | [Plano de Residencia](docs/14_cs_floorplan/guia.md) | Todos / Editor de Layout |
| 15 | `cs_billing` | [Facturación de la estancia](docs/15_cs_billing/guia.md) | Administración / Dirección |
| 16 | `cs_wallet_billing` | [Monedero en contabilidad y cobro cruzado](docs/16_cs_wallet_billing/guia.md) | Administración / Dirección |

---

## Índice completo de secciones

### [1. cs_resident](docs/01_cs_resident/guia.md) — Residentes, Residencias, Habitaciones y Trabajadores

- [¿Para qué sirve?](docs/01_cs_resident/guia.md#para-qué-sirve)
- [Acceso al módulo](docs/01_cs_resident/guia.md#acceso-al-módulo)
- [Parte 1 — Residencias](docs/01_cs_resident/guia.md#parte-1--residencias)
- [Parte 2 — Habitaciones](docs/01_cs_resident/guia.md#parte-2--habitaciones)
- [Parte 3 — Trabajadores](docs/01_cs_resident/guia.md#parte-3--trabajadores)
- [Parte 4 — Residentes](docs/01_cs_resident/guia.md#parte-4--residentes)
- [Flujo típico completo](docs/01_cs_resident/guia.md#flujo-típico-completo)
- [Casos de uso frecuentes](docs/01_cs_resident/guia.md#casos-de-uso-frecuentes)
- [Errores y avisos comunes](docs/01_cs_resident/guia.md#errores-y-avisos-comunes)

### [2. cs_purse_pocket](docs/02_cs_purse_pocket/guia.md) — Monedero y Fondos de Terceros

- [¿Para qué sirve?](docs/02_cs_purse_pocket/guia.md#para-qué-sirve)
- [Acceso al módulo](docs/02_cs_purse_pocket/guia.md#acceso-al-módulo)
- [Parte 1 — Configuración inicial](docs/02_cs_purse_pocket/guia.md#parte-1--configuración-inicial-una-sola-vez)
- [Parte 2 — Vínculos familiares](docs/02_cs_purse_pocket/guia.md#parte-2--vínculos-familiares)
- [Parte 3 — Cuenta Monedero](docs/02_cs_purse_pocket/guia.md#parte-3--cuenta-monedero-alta-del-monedero)
- [Parte 4 — Recargas](docs/02_cs_purse_pocket/guia.md#parte-4--recargas-ingresos-de-dinero)
- [Parte 5 — Imputaciones](docs/02_cs_purse_pocket/guia.md#parte-5--imputaciones-gastos)
- [Parte 6 — Liquidaciones](docs/02_cs_purse_pocket/guia.md#parte-6--liquidaciones-extractos)
- [Parte 7 — Movimientos](docs/02_cs_purse_pocket/guia.md#parte-7--movimientos-auditoría)
- [Flujo típico completo](docs/02_cs_purse_pocket/guia.md#flujo-típico-completo)
- [Alertas automáticas](docs/02_cs_purse_pocket/guia.md#alertas-automáticas)
- [Casos de uso frecuentes](docs/02_cs_purse_pocket/guia.md#casos-de-uso-frecuentes)
- [Errores y avisos comunes](docs/02_cs_purse_pocket/guia.md#errores-y-avisos-comunes)

### [3. cs_admission](docs/03_cs_admission/guia.md) — Proceso de Admisión Guiado

- [¿Para qué sirve?](docs/03_cs_admission/guia.md#para-qué-sirve)
- [Acceso al módulo](docs/03_cs_admission/guia.md#acceso-al-módulo)
- [Los 7 pasos del proceso](docs/03_cs_admission/guia.md#los-7-pasos-del-proceso)
- [Paso 1 — Identificación](docs/03_cs_admission/guia.md#paso-1--identificación)
- [Paso 2 — Ubicación](docs/03_cs_admission/guia.md#paso-2--ubicación)
- [Paso 3 — Médico](docs/03_cs_admission/guia.md#paso-3--médico-opcional)
- [Paso 4 — Psicología](docs/03_cs_admission/guia.md#paso-4--psicología)
- [Paso 5 — Enfermería](docs/03_cs_admission/guia.md#paso-5--enfermería)
- [Paso 6 — Documentación](docs/03_cs_admission/guia.md#paso-6--documentación)
- [Paso 7 — Economía](docs/03_cs_admission/guia.md#paso-7--economía)
- [Completar la admisión](docs/03_cs_admission/guia.md#completar-la-admisión)
- [Accesos rápidos (smart buttons)](docs/03_cs_admission/guia.md#accesos-rápidos-smart-buttons)
- [Flujo típico completo](docs/03_cs_admission/guia.md#flujo-típico-completo)
- [Casos de uso frecuentes](docs/03_cs_admission/guia.md#casos-de-uso-frecuentes)
- [Errores y avisos comunes](docs/03_cs_admission/guia.md#errores-y-avisos-comunes)

### [4. cs_medical_care](docs/04_cs_medical_care/guia.md) — Atención Médica

- [¿Para qué sirve?](docs/04_cs_medical_care/guia.md#para-qué-sirve)
- [Acceso al módulo](docs/04_cs_medical_care/guia.md#acceso-al-módulo)
- [Parte 1 — Consultas Médicas](docs/04_cs_medical_care/guia.md#parte-1--consultas-médicas)
- [Parte 2 — Prescripciones](docs/04_cs_medical_care/guia.md#parte-2--prescripciones)
- [Parte 3 — Tratamientos](docs/04_cs_medical_care/guia.md#parte-3--tratamientos)
- [Parte 4 — Analgesia](docs/04_cs_medical_care/guia.md#parte-4--analgesia)
- [Parte 5 — Rescates asistenciales](docs/04_cs_medical_care/guia.md#parte-5--rescates-asistenciales)
- [Parte 6 — Tests y pruebas clínicas](docs/04_cs_medical_care/guia.md#parte-6--tests-y-pruebas-clínicas)
- [Parte 7 — Rescates PRN (monitoras)](docs/04_cs_medical_care/guia.md#parte-7--rescates-prn-monitoras)
- [Parte 8 — Seguimiento médico](docs/04_cs_medical_care/guia.md#parte-8--seguimiento-médico)
- [Parte 9 — Historia clínica](docs/04_cs_medical_care/guia.md#parte-9--historia-clínica-básica)
- [Parte 10 — Hoja de Emergencias](docs/04_cs_medical_care/guia.md#parte-10--hoja-de-emergencias)
- [Flujo típico completo](docs/04_cs_medical_care/guia.md#flujo-típico-completo)
- [Casos de uso frecuentes](docs/04_cs_medical_care/guia.md#casos-de-uso-frecuentes)
- [Errores y avisos comunes](docs/04_cs_medical_care/guia.md#errores-y-avisos-comunes)

### [5. cs_cima](docs/05_cs_cima/guia.md) — Catálogo de Medicamentos CIMA

- [¿Para qué sirve?](docs/05_cs_cima/guia.md#para-qué-sirve)
- [Acceso al módulo](docs/05_cs_cima/guia.md#acceso-al-módulo)
- [Configuración inicial](docs/05_cs_cima/guia.md#configuración-una-sola-vez)
- [Parte 1 — Importar desde CIMA](docs/05_cs_cima/guia.md#parte-1--importar-medicamentos-desde-cima)
- [Parte 2 — Catálogo de Medicamentos](docs/05_cs_cima/guia.md#parte-2--catálogo-de-medicamentos)
- [Parte 3 — Integración con módulos clínicos](docs/05_cs_cima/guia.md#parte-3--integración-con-módulos-clínicos)
- [Parte 4 — Registro de uso](docs/05_cs_cima/guia.md#parte-4--registro-de-uso-solo-administradores)
- [Flujo típico completo](docs/05_cs_cima/guia.md#flujo-típico-completo)
- [Casos de uso frecuentes](docs/05_cs_cima/guia.md#casos-de-uso-frecuentes)
- [Errores y avisos comunes](docs/05_cs_cima/guia.md#errores-y-avisos-comunes)

### [6. cs_psychology](docs/06_cs_psychology/guia.md) — Psicología y Llamadas Familiares

- [¿Para qué sirve?](docs/06_cs_psychology/guia.md#para-qué-sirve)
- [Acceso al módulo](docs/06_cs_psychology/guia.md#acceso-al-módulo)
- [Parte 1 — Evaluación psicológica inicial](docs/06_cs_psychology/guia.md#parte-1--evaluación-psicológica-inicial)
- [Parte 2 — Sesiones de psicología](docs/06_cs_psychology/guia.md#parte-2--sesiones-de-psicología)
- [Parte 3 — Citas en el calendario](docs/06_cs_psychology/guia.md#parte-3--citas-en-el-calendario)
- [Parte 4 — Llamadas y contactos familiares](docs/06_cs_psychology/guia.md#parte-4--llamadas-y-contactos-familiares)
- [Flujo típico completo](docs/06_cs_psychology/guia.md#flujo-típico-completo)
- [Casos de uso frecuentes](docs/06_cs_psychology/guia.md#casos-de-uso-frecuentes)
- [Errores y avisos comunes](docs/06_cs_psychology/guia.md#errores-y-avisos-comunes)

### [7. cs_monitoring](docs/07_cs_monitoring/guia.md) — Monitorización diaria

- [¿Para qué sirve?](docs/07_cs_monitoring/guia.md#para-qué-sirve-este-módulo)
- [Acceso al módulo](docs/07_cs_monitoring/guia.md#acceso-al-módulo)
- [Parte 1 — Checklists diarios](docs/07_cs_monitoring/guia.md#parte-1--checklists-diarios)
- [Parte 2 — Plantillas de checklist](docs/07_cs_monitoring/guia.md#parte-2--plantillas-de-checklist)
- [Parte 3 — Temperaturas corporales](docs/07_cs_monitoring/guia.md#parte-3--temperaturas-corporales)
- [Parte 4 — Temperaturas de alimentos (HACCP)](docs/07_cs_monitoring/guia.md#parte-4--temperaturas-de-alimentos-haccp)
- [Parte 5 — Guardias de monitoras](docs/07_cs_monitoring/guia.md#parte-5--guardias-de-monitoras)
- [Flujo completo con ejemplo real](docs/07_cs_monitoring/guia.md#flujo-completo-con-ejemplo-real)
- [Casos de uso frecuentes](docs/07_cs_monitoring/guia.md#casos-de-uso-frecuentes)
- [Errores y avisos comunes](docs/07_cs_monitoring/guia.md#errores-y-avisos-comunes)

### [8. cs_patient_followup_forms](docs/08_cs_patient_followup_forms/guia.md) — Motor de formularios dinámicos

- [¿Para qué sirve?](docs/08_cs_patient_followup_forms/guia.md#para-qué-sirve-este-módulo)
- [Acceso al módulo](docs/08_cs_patient_followup_forms/guia.md#acceso-al-módulo)
- [Arquitectura del módulo](docs/08_cs_patient_followup_forms/guia.md#arquitectura-del-módulo)
- [Parte 1 — Crear una plantilla](docs/08_cs_patient_followup_forms/guia.md#parte-1--crear-una-plantilla)
- [Parte 2 — Crear una evaluación](docs/08_cs_patient_followup_forms/guia.md#parte-2--crear-una-evaluación)
- [Parte 3 — Rellenar una evaluación](docs/08_cs_patient_followup_forms/guia.md#parte-3--rellenar-una-evaluación)
- [Parte 4 — Exportar a PDF](docs/08_cs_patient_followup_forms/guia.md#parte-4--exportar-a-pdf)
- [Parte 5 — Estados de una evaluación](docs/08_cs_patient_followup_forms/guia.md#parte-5--estados-de-una-evaluación)
- [Flujo completo con ejemplo real](docs/08_cs_patient_followup_forms/guia.md#flujo-completo-con-ejemplo-real)
- [Casos de uso frecuentes](docs/08_cs_patient_followup_forms/guia.md#casos-de-uso-frecuentes)
- [Errores y avisos comunes](docs/08_cs_patient_followup_forms/guia.md#errores-y-avisos-comunes)

### [9. cs_piai](docs/09_cs_piai/guia.md) — Plan Individualizado de Atención Integral

- [¿Para qué sirve?](docs/09_cs_piai/guia.md#para-qué-sirve-este-módulo)
- [Acceso al módulo](docs/09_cs_piai/guia.md#acceso-al-módulo)
- [Parte 1 — Ciclo de vida del PIAI](docs/09_cs_piai/guia.md#parte-1--ciclo-de-vida-del-piai)
- [Parte 2 — Crear un PIAI](docs/09_cs_piai/guia.md#parte-2--crear-un-piai)
- [Parte 3 — Valoraciones Iniciales](docs/09_cs_piai/guia.md#parte-3--valoraciones-iniciales)
- [Parte 4 — Diagnóstico / Formulación](docs/09_cs_piai/guia.md#parte-4--diagnóstico--formulación)
- [Parte 5 — Objetivos Terapéuticos](docs/09_cs_piai/guia.md#parte-5--objetivos-terapéuticos)
- [Parte 6 — Intervenciones](docs/09_cs_piai/guia.md#parte-6--intervenciones)
- [Parte 7 — Riesgos y Alertas Clínicas](docs/09_cs_piai/guia.md#parte-7--riesgos-y-alertas-clínicas)
- [Parte 8 — Plan Familiar y Restricciones](docs/09_cs_piai/guia.md#parte-8--plan-familiar-y-restricciones)
- [Parte 9 — Revisiones del PIAI](docs/09_cs_piai/guia.md#parte-9--revisiones-del-piai)
- [Parte 10 — Notas de Evolución](docs/09_cs_piai/guia.md#parte-10--notas-de-evolución)
- [Parte 11 — Plan de Prevención de Recaídas](docs/09_cs_piai/guia.md#parte-11--plan-de-prevención-de-recaídas)
- [Parte 12 — Plan de Alta](docs/09_cs_piai/guia.md#parte-12--plan-de-alta)
- [Parte 13 — Firmas y Validaciones](docs/09_cs_piai/guia.md#parte-13--firmas-y-validaciones)
- [Parte 14 — Registros integrados de otros módulos](docs/09_cs_piai/guia.md#parte-14--registros-integrados-de-otros-módulos)
- [Parte 15 — Informes PDF](docs/09_cs_piai/guia.md#parte-15--informes-pdf)
- [Flujo completo con ejemplo real](docs/09_cs_piai/guia.md#flujo-completo-con-ejemplo-real)
- [Vista de Monitoras](docs/09_cs_piai/guia.md#vista-de-monitoras-menú-residentes)
- [Errores y avisos comunes](docs/09_cs_piai/guia.md#errores-y-avisos-comunes)

### [10. cs_documents](docs/10_cs_documents/guia.md) — Gestión de documentos clínicos

- [¿Para qué sirve?](docs/10_cs_documents/guia.md#para-qué-sirve-este-módulo)
- [Acceso al módulo](docs/10_cs_documents/guia.md#acceso-al-módulo)
- [Parte 1 — Lista de documentos](docs/10_cs_documents/guia.md#parte-1--lista-de-documentos)
- [Parte 2 — Tipos de documento](docs/10_cs_documents/guia.md#parte-2--tipos-de-documento)
- [Parte 3 — Estados de un documento](docs/10_cs_documents/guia.md#parte-3--estados-de-un-documento)
- [Parte 4 — Crear un documento](docs/10_cs_documents/guia.md#parte-4--crear-un-documento)
- [Parte 5 — Adjuntar archivos](docs/10_cs_documents/guia.md#parte-5--adjuntar-archivos)
- [Flujo completo con ejemplo real](docs/10_cs_documents/guia.md#flujo-completo-con-ejemplo-real)
- [Casos de uso frecuentes](docs/10_cs_documents/guia.md#casos-de-uso-frecuentes)
- [Errores y avisos comunes](docs/10_cs_documents/guia.md#errores-y-avisos-comunes)

### [11. cs_dni_ocr](docs/11_cs_dni_ocr/guia.md) — OCR de DNI/NIE

- [¿Para qué sirve?](docs/11_cs_dni_ocr/guia.md#para-qué-sirve-este-módulo)
- [Acceso al módulo](docs/11_cs_dni_ocr/guia.md#acceso-al-módulo)
- [Parte 1 — Pestaña DNI OCR en el contacto](docs/11_cs_dni_ocr/guia.md#parte-1--pestaña-dni-ocr-en-el-contacto)
- [Parte 2 — Estados de una captura](docs/11_cs_dni_ocr/guia.md#parte-2--estados-de-una-captura)
- [Parte 3 — Flujo desde WhatsApp](docs/11_cs_dni_ocr/guia.md#parte-3--flujo-de-importación-desde-whatsapp)
- [Parte 4 — Subida directa de imagen](docs/11_cs_dni_ocr/guia.md#parte-4--subida-directa-de-imagen-sin-whatsapp)
- [Parte 5 — Qué hace el OCR](docs/11_cs_dni_ocr/guia.md#parte-5--qué-hace-el-ocr-automáticamente)
- [Parte 6 — Resolución manual](docs/11_cs_dni_ocr/guia.md#parte-6--resolución-manual-estado-revisión)
- [Flujo completo con ejemplo real](docs/11_cs_dni_ocr/guia.md#flujo-completo-con-ejemplo-real)
- [Casos de uso frecuentes](docs/11_cs_dni_ocr/guia.md#casos-de-uso-frecuentes)
- [Errores y avisos comunes](docs/11_cs_dni_ocr/guia.md#errores-y-avisos-comunes)

### [12. cs_residential_stock](docs/12_cs_residential_stock/guia.md) — Inventario residencial

- [¿Para qué sirve?](docs/12_cs_residential_stock/guia.md#para-qué-sirve-este-módulo)
- [Acceso al módulo](docs/12_cs_residential_stock/guia.md#acceso-al-módulo)
- [Parte 1 — Jerarquía de ubicaciones](docs/12_cs_residential_stock/guia.md#parte-1--jerarquía-de-ubicaciones)
- [Parte 2 — Productos Equilibrium](docs/12_cs_residential_stock/guia.md#parte-2--productos-equilibrium)
- [Parte 3 — Ver existencias por ubicación](docs/12_cs_residential_stock/guia.md#parte-3--ver-existencias-por-ubicación)
- [Parte 4 — Albaranes con información residencial](docs/12_cs_residential_stock/guia.md#parte-4--albaranes-con-información-residencial)
- [Flujo completo con ejemplo real](docs/12_cs_residential_stock/guia.md#flujo-completo-con-ejemplo-real)
- [Casos de uso frecuentes](docs/12_cs_residential_stock/guia.md#casos-de-uso-frecuentes)
- [Errores y avisos comunes](docs/12_cs_residential_stock/guia.md#errores-y-avisos-comunes)

---

## Orden recomendado de lectura (nuevo empleado)

1. Guía 1 (residentes) — base conceptual
2. Guía 11 (OCR DNI) — antes de dar de alta pacientes
3. Guía 3 (admisión) — proceso de ingreso completo
4. Guía 2 (monedero) — si gestionas economía del paciente
5. Guías 4–7 según tu rol clínico
   (Administración: guías 15 y 16 tras la guía 2)
6. Guía 9 (PIAI) — cuando domines las guías 4–7
