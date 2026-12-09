# Guía de Usuario — cs_billing
## Facturación de la estancia

**Módulo:** `cs_billing` v19.0.1.5.0  
**Perfil:** Administración, Dirección  
**Dónde se usa:** paso **Economía** de la admisión y pestaña de facturación de la ficha del residente (`Centro Sanitario > Residentes`)

> **Ver también:** [Guía 2 — Monedero](../02_cs_purse_pocket/guia.md) · [Guía 16 — Monedero en contabilidad](../16_cs_wallet_billing/guia.md) · [Guía 3 — Admisión](../03_cs_admission/guia.md)

---

## ¿Para qué sirve?

Convierte el precio mensual del residente en **facturación recurrente** sin tener que crear contratos a mano:

- Al **cerrar la admisión** con precio mensual mayor que cero, crea y confirma una **suscripción** a nombre del responsable del pago, con inicio en la fecha de admisión.
- Permite **repartir la cuota entre varias empresas** del grupo: cada empresa emite su propia factura con sus conceptos.
- Si la forma de pago es **recibo SEPA**, crea y valida el **mandato** con el IBAN del pagador (o reutiliza uno activo).
- Admite **conceptos de pago único** (por ejemplo, un tratamiento inicial) que se facturan una sola vez.
- Al dar de **alta o baja** al residente, cierra la suscripción y, si procede, prepara un **abono en borrador** por los días no disfrutados.

> Si el residente **no tiene precio mensual**, la admisión se cierra igualmente pero **no se genera ninguna facturación** (queda una nota en el historial de la admisión).

<!-- Verificado en cs_billing/models/admission.py (_close_admission) -->

---

## Acceso

| Dónde | Qué encuentras |
|-------|----------------|
| `Centro Sanitario > Admisiones` → ficha → paso **Economía** | Bloques «Cobro de la estancia» y «Reparto de la cuota entre empresas» |
| `Centro Sanitario > Residentes` → ficha | Bloque «Facturación de la estancia» y la misma tabla de reparto |

Una vez creada, la suscripción aparece en el campo **Suscripción de estancia** (con su estado). Si hay varias empresas, se muestran todas como etiquetas.

---

## Parte 1 — Datos de cobro

En el paso **Economía** de la admisión (o en la ficha del residente) rellena el bloque **Cobro de la estancia**:

| Campo | Obligatorio | Descripción |
|-------|:-----------:|-------------|
| Periodicidad de cobro | ✓ (si hay precio) | Plan de suscripción: **Estancia mensual** (por defecto) o **Estancia trimestral** |
| Forma de pago | ✓ (si hay precio) | Efectivo · Transferencia · Recibo domiciliado (SEPA) · Tarjeta |
| Responsable del pago | ✓ (si hay precio) | Contacto al que se factura. Por defecto, el familiar marcado como **pagador** en la admisión; si no hay, el propio residente |

El **precio mensual** se indica en el mismo paso Economía (campo «Precio mensual»).

> **El pagador pasa a ser un contacto independiente.** La admisión crea a los familiares como contactos «hijos» del paciente; si se facturase así, la factura llevaría el NIF del paciente. Por eso, al generar la suscripción el pagador se separa del paciente y conserva su propio NIF. El vínculo familiar no se pierde.

### Precio de cada periodo

El importe de cada factura se calcula a partir del precio mensual:

| Plan | Importe por factura |
|------|---------------------|
| Mensual | 1 × precio mensual |
| Trimestral | 3 × precio mensual |

<!-- Verificado en cs_billing/models/billing_tools.py (period_price) y data/billing_data.xml -->

---

## Parte 2 — Reparto de la cuota entre empresas

Tabla **Reparto de la cuota entre empresas** (paso Economía o ficha del residente):

| Columna | Descripción |
|---------|-------------|
| Empresa que factura | Empresa que emitirá la factura de ese concepto |
| Concepto | Texto que saldrá en la línea de factura |
| Importe | Importe mensual del concepto |
| Pago único | Marca el concepto como cobro de una sola vez (ver Parte 4) |

**Reglas:**

- Las líneas **mensuales** (sin «Pago único») deben **sumar exactamente el precio mensual**. Si no cuadra, al cerrar la admisión aparece un error indicando la suma y el precio.
- Las líneas de la **misma empresa** comparten una única suscripción; cada empresa distinta tiene la suya.
- **Si el precio mensual es mayor que cero, el reparto es obligatorio al cerrar la admisión**: sin él aparece «No se puede cerrar la admisión … sin el reparto de la cuota». Si factura una sola empresa, pon **una línea con el importe completo**.

> El texto de ayuda de la pantalla dice que el reparto es «opcional». El código exige al menos una línea para cerrar una admisión con precio.

<!-- Verificado en cs_billing/models/admission.py (_billing_check_split) y models/resident.py (_billing_check_data) -->

### Ejemplo (datos inventados)

Precio mensual **1.800 €**, plan mensual:

| Empresa | Concepto | Importe | Pago único |
|---------|----------|--------:|:----------:|
| Empresa A | Alojamiento y manutención | 1.200 € | — |
| Empresa B | Atención terapéutica | 600 € | — |
| Empresa B | Valoración inicial | 300 € | ✓ |

Resultado: dos suscripciones (una por empresa). La de la Empresa B incluirá los 300 € solo en su primera factura.

---

## Parte 3 — Qué ocurre al completar la admisión

Al pulsar **✓ Completar Admisión** (paso Economía) con precio mensual > 0:

1. **Validación previa** (antes de cerrar nada): precio, periodicidad, forma de pago, responsable y reparto. Si falta algo, el error lo enumera y **la admisión no queda a medias**.
2. Se cierra la admisión.
3. Se crea una suscripción **por empresa** del reparto, se confirma y arranca en la **fecha de admisión**.
4. Si la forma de pago es SEPA, se prepara el mandato (Parte 5).
5. En el historial del residente se anota la suscripción creada.

Si el residente ya tiene una suscripción de estancia en curso, no se crea otra (aviso: «ya tiene una suscripción de estancia en curso»).

### Las facturas se crean en borrador

Las facturas de estancia **no se publican solas**: quedan en **borrador** para que Administración las revise y las publique. Si un mes no debe emitirse una factura, se **cancela el borrador** y la facturación sigue con el periodo siguiente. Un borrador pendiente **no marca la suscripción como fallo de cobro**.

<!-- Verificado en cs_billing/models/sale_order.py -->

### Tarifa y moneda

La suscripción usa siempre una **tarifa en la moneda de la empresa**. Si no existe ninguna, el sistema crea una llamada «Estancias (EUR)».

---

## Parte 4 — Pago único

Una línea marcada como **Pago único**:

- Se factura **una sola vez**.
- **No cuenta** para el precio mensual ni para el reparto mensual.
- **No entra** en el abono por salida anticipada.
- Si la empresa tiene también conceptos mensuales: va en la **primera factura** de su suscripción.
- Si la empresa **solo** tiene pagos únicos: se crea un pedido normal y su factura (en borrador) al momento, sin suscripción.

---

## Parte 5 — Mandato SEPA

Si la forma de pago es **Recibo domiciliado (SEPA)**, para cada empresa que factura:

1. Se busca un mandato **activo** del pagador y se reutiliza si existe.
2. Si no existe, se crea con el **primer IBAN** registrado en el contacto del pagador, con fecha de inicio la de la admisión, y se **valida**.

El mandato creado se muestra en la ficha del residente (campo **Mandato SEPA**, solo visible con forma de pago SEPA).

**Requisitos del pagador** (si faltan, la admisión no se cierra y el error lo indica):

| Requisito | Dónde se corrige |
|-----------|------------------|
| **País** informado | Contacto del pagador |
| **IBAN** registrado | Familiar pagador de la admisión, o cuentas bancarias de su contacto |

<!-- Verificado en cs_billing/models/resident.py (_billing_ensure_mandate) -->

---

## Parte 6 — Alta o baja y abono por salida anticipada

Cuando el residente pasa a estado **Alta** o **Baja**:

1. Se **cierra la suscripción** (todas las del residente, si hay varias empresas).
2. Para cada **factura publicada** de la estancia cuyo periodo llega más allá de la fecha de salida, se calculan los **días no disfrutados**.
3. **Solo si quedan MÁS de 15 días sin disfrutar** se crea un **abono en borrador** proporcional: `importe facturado × días no disfrutados ÷ días del periodo`.
4. Si quedan 15 días o menos, **no hay abono** y se anota en el historial.

El residente se considera presente **hasta la fecha de salida incluida**; los días no disfrutados van desde el día siguiente hasta el fin del periodo. El abono se enlaza en el campo **Abono por salida anticipada** de la ficha.

### Ejemplo (datos inventados)

Factura de 1.500 € del periodo 1–30 de un mes (30 días):

| Fecha de salida | Días no disfrutados | Resultado |
|-----------------|:-------------------:|-----------|
| Día 10 | 20 | Abono en borrador de 1.000,00 € |
| Día 15 | 15 | Sin abono (no supera 15) |
| Día 20 | 10 | Sin abono |

> - El abono queda en **borrador**: revísalo y publícalo (o descártalo) desde Facturación.
> - Solo se tienen en cuenta facturas **ya publicadas**; si la factura del periodo sigue en borrador no hay nada que abonar.
> - Los conceptos de **pago único** nunca se abonan.

<!-- Verificado en cs_billing/models/billing_tools.py (EARLY_DEPARTURE_MIN_DAYS = 15) y resident.py (_billing_discharge) -->

---

## Parte 7 — Configuración (quien administra)

Lo configura cada empresa desde la interfaz:

### 7.1 Impuestos de los productos

El módulo crea dos productos **sin impuestos** a propósito, porque dependen de cada empresa:

| Producto | Uso |
|----------|-----|
| **Estancia residencial** | Cuota mensual recurrente |
| **Estancia: concepto de pago único** | Conceptos facturados una sola vez |

Abre cada producto (listado de Productos) y, en **Impuestos de cliente**, asigna a **cada empresa** el impuesto que le corresponda (por ejemplo, IVA reducido en una empresa y exento en otra). Consulta con el asesor fiscal cuál aplica.

### 7.2 Periodicidades

Se crean dos planes de suscripción: **Estancia mensual** y **Estancia trimestral**. No hace falta tocarlos.

---

## Flujo típico completo

1. Admisión, paso **Economía**: indica **precio mensual**.
2. Elige **periodicidad**, **forma de pago** y confirma el **responsable del pago**.
3. Rellena el **reparto** entre empresas (una línea si factura una sola).
4. Si es SEPA, comprueba que el pagador tiene **país** e **IBAN**.
5. **Completa la admisión**: se crea la suscripción (y el mandato).
6. Cada periodo, revisa el **borrador** de factura y **publícalo** (o cancélalo si ese mes no procede).
7. Al **alta/baja**: revisa el **abono en borrador**, si lo hay.

---

## Problemas frecuentes

| Mensaje / situación | Causa | Solución |
|---------------------|-------|----------|
| «No se puede generar la facturación de … Falta: …» | Falta precio, periodicidad, forma de pago o responsable | Rellena lo que enumera el mensaje en Economía |
| «No se puede cerrar la admisión … sin el reparto de la cuota» | Hay precio pero la tabla de reparto está vacía | Añade al menos una línea con el importe completo |
| «El reparto de la cuota … suma X y el precio mensual es Y» | Las líneas mensuales no suman el precio | Ajusta importes (los de «Pago único» no cuentan) |
| «El responsable del pago … no tiene país; SEPA lo exige» | Contacto sin país | Informa el país del pagador |
| «… no tiene un IBAN registrado» | Pagador sin cuenta IBAN | Añade el IBAN en el familiar pagador o en su contacto |
| «… ya tiene una suscripción de estancia en curso» | Se intenta generar otra | Usa la existente (campo Suscripción de estancia) |
| La factura lleva un NIF equivocado | Pagador no independiente o sin NIF propio | Revisa el NIF del contacto del pagador |
| No aparece abono al dar de alta | Quedaban 15 días o menos, o la factura sigue en borrador | Es el comportamiento esperado; ver Parte 6 |
| Admisión cerrada sin facturación | Precio mensual a 0 al completarla | La facturación solo se genera al completar la admisión; no hay botón posterior en la pantalla, consulta con soporte |
