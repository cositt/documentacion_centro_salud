# Guía de Usuario — cs_wallet_billing
## Monedero en contabilidad, cobro cruzado y acompañamientos

**Módulo:** `cs_wallet_billing` v19.0.1.7.0  
**Perfil:** Administración, Dirección (la configuración, quien administra la contabilidad)  
**Menú principal:** `Wallet Pacientes` (ajustes en `Ajustes > Monedero Pacientes`)

> **Ver también:** [Guía 2 — Monedero y fondos de terceros](../02_cs_purse_pocket/guia.md) · [Guía 15 — Facturación de la estancia](../15_cs_billing/guia.md)

---

## ¿Para qué sirve?

Añade la parte **contable** al monedero del residente (guía 2):

- Cada movimiento del monedero genera su **asiento** contra la cuenta de fondos de terceros.
- Las **recargas** se registran como **recibo** (no como factura).
- Los **suplidos** (gastos pagados a terceros) y las **devoluciones** salen de banco o caja.
- El **efectivo en mano** puede quedarse solo en el monedero, sin asiento.
- La **liquidación** devuelve el saldo a favor al dar de alta al residente.
- El **cobro cruzado** registra lo que paga un cliente en una empresa por una factura de otra empresa del grupo.
- Los **acompañamientos fuera de horario** se cargan al monedero y se **facturan cada semana**.

---

## Monedero, recibo y factura: qué es cada cosa

| Concepto | Qué es | Impuestos / Veri*Factu |
|----------|--------|------------------------|
| **Monedero** | Dinero de la familia que el centro guarda y gasta por cuenta del residente (fondos de terceros) | No es ingreso del centro |
| **Recibo** | Justificante de un cobro o de una devolución (pago de Odoo) | Sin impuesto, fuera de la serie de ventas y **fuera de Veri*Factu** |
| **Factura** | Servicio que presta el centro (estancia, acompañamiento) | Con su impuesto; sí es factura de venta |

Regla práctica: **una recarga o una devolución es un recibo; un servicio propio es una factura**.

---

## Parte 1 — Configuración (una sola vez, quien administra)

`Ajustes > Monedero Pacientes`. Configúralo por empresa.

| Ajuste | Para qué |
|--------|----------|
| **Diario de monedero** | Diario donde se anotan los asientos del monedero |
| **Cuenta de pasivo de monedero** | Cuenta de fondos de terceros (por ejemplo, la 55200000 del plan contable) |
| **Cuenta de banco/caja de monedero** | Cuenta de banco o caja que se usa cuando un movimiento no indica diario |
| **Cuenta de cobros por cuenta de otra empresa (55200001)** | Cuenta **conciliable** para el cobro cruzado (Parte 5) |
| **Tarifa por hora** (bloque «Acompañamiento fuera de horario») | Precio por hora del acompañamiento |

> **Sin las tres primeras (diario, pasivo y banco/caja) no se genera ningún asiento.** El monedero sigue funcionando, pero sin contabilidad.

> **Sin tarifa por hora no se puede confirmar ningún acompañamiento.**

### Otros pasos de configuración

1. **Categorías** (`Wallet Pacientes > Categorías`): dos casillas nuevas.
   - **Servicio propio (se factura)**: consumos que presta el centro. No generan salida de caja; se cobran por factura.
   - **Servicio extra (requiere aprobación)**: solo se carga tras el visto bueno de enfermería y del terapeuta (Parte 7).
2. **Impuestos de los productos «Acompañamiento fuera de horario» y «Servicio extra»**: se crean **sin impuestos** a propósito. Asigna el impuesto que indique tu asesor fiscal.
3. **Diarios de banco/caja**: conviene que tengan **cuenta de cobros pendientes**; si no, el sistema usa la de recibos pendientes del plan contable, para que el asiento exista en el momento.

<!-- Verificado en cs_wallet_billing/views/res_config_settings_views.xml, accompaniment_views.xml, models/company.py -->

---

## Parte 2 — Recargas como recibo

`Wallet Pacientes > Recargas`

Al crear una recarga aparece el campo **Cobrado en** (**obligatorio**): el diario de efectivo o banco donde ha entrado el dinero.

Al **confirmarla**:

- El monedero sube de saldo.
- Se crea un **recibo del pagador** contra la cuenta de fondos de terceros. No es una factura.
- La recarga muestra el enlace al **Recibo** (visible con permisos de contabilidad).

**Cancelar** la recarga cancela también el recibo. Si el recibo **ya está conciliado con el banco**, el sistema pide que Administración lo **desconcilie antes**.

| Error | Causa | Solución |
|-------|-------|----------|
| «Indica en qué diario ha entrado el dinero…» | «Cobrado en» vacío | Elige el diario |
| «El diario … no sirve…» | Diario que no es de efectivo/banco o de otra empresa | Elige uno de efectivo/banco de la misma empresa |
| «No se puede cancelar la recarga … ya está conciliado con el banco» | Recibo conciliado | Que Administración lo desconcilie |

---

## Parte 3 — Efectivo en mano

Para efectivo recibido o gastado a mano en recepción que **no debe pasar por contabilidad**, marca **Sin contabilidad (efectivo en mano)** en:

- la **Recarga** (entonces ya no hace falta «Cobrado en»),
- la **Imputación** (gasto),
- los **Movimientos** (siempre sin asiento; ver abajo).

El movimiento solo cambia el saldo del monedero: **sin recibo, sin asiento**.

> **Movimientos** (`Wallet Pacientes > Movimientos`) queda para ajustes puntuales y **nunca genera asiento**. El efectivo se registra con **Recargas** e **Imputaciones**.

---

## Parte 4 — Suplidos, imputaciones y devoluciones

### Suplidos (gastos pagados a terceros)

En una **Imputación** (`Wallet Pacientes > Imputaciones`) aparece **Se paga desde**: banco o caja de donde sale el dinero. El asiento va contra la cuenta de ese diario. Si lo dejas vacío, se usa la cuenta de banco/caja de Ajustes.

Los suplidos, devoluciones y ajustes de salida **bajan el pasivo y salen de banco/caja**. Son movimientos de fondos de terceros, **no facturas**.

### Liquidación y devolución del saldo

`Wallet Pacientes > Liquidaciones`

- **Solo se puede liquidar con el residente de alta o baja.** Si no, aparece «el residente no está de alta». La liquidación **pone el saldo a cero y cierra el monedero**; no se puede reabrir.
- Si queda **saldo a favor**, indica:
  - **Devolución desde**: banco o caja de donde sale el dinero.
  - **Devolver a**: por defecto, el **responsable del pago** del residente (guía 15) o, si no tiene, el paciente.
- Se registra un **pago de salida (recibo)** contra los fondos de terceros, enlazado en **Pago de devolución**.
- Con saldo cero, con deuda, o sin contabilidad configurada, no se pide nada.

| Error | Causa | Solución |
|-------|-------|----------|
| «No se puede liquidar el monedero de …: el residente no está de alta» | Residente aún activo | Da de alta al residente primero |
| «Indica en “Devolución desde” …» | Hay saldo a favor y falta el diario | Rellena «Devolución desde» |
| «Indica a quién se devuelve el saldo» | «Devolver a» vacío | Rellénalo |

---

## Parte 5 — Cobro cruzado entre empresas

**Cuándo:** un cliente paga, en **esta** empresa, una factura que pertenece a **otra** empresa del grupo.

`Wallet Pacientes > Cobro por cuenta de otra empresa` (visible para administradores del monedero y facturación)

El dinero **no pasa por el monedero ni por la cuenta del cliente**: entra en la cuenta **55200001** (ajuste `wallet_cross_account_id`, configurado en la Parte 1) y luego se **traspasa** a la otra empresa.

### Crear el cobro

| Campo | Descripción |
|-------|-------------|
| Quien paga | Contacto que abona |
| Importe | Mayor que cero |
| Fecha | Fecha del cobro |
| Cobrado en | Diario de efectivo o banco de **esta** empresa |
| Cobrado por cuenta de | **La otra empresa** (dueña de la factura); no puede ser la misma |
| Nota | Opcional |

La referencia sale automáticamente (formato `CXR/AAAA/NNNN`).

### Los botones y los estados

| Botón | Cuándo aparece | Qué hace |
|-------|----------------|----------|
| **Confirmar cobro** | Borrador | Crea el **recibo** de entrada contra la cuenta 55200001, con memo **«Cobro recibido por cuenta de [empresa]»**. Estado → **Cobrado** |
| **Traspasar** | Cobrado | Crea el **pago saliente** a la otra empresa con la misma cuenta y **concilia** ambas líneas: la 55200001 queda a **0**. Estado → **Traspasado** |
| **Cancelar** | Borrador o Cobrado | Cancela el cobro y su recibo. Estado → **Cancelado** |

```
Borrador → Cobrado → Traspasado
    ↘        ↘
       Cancelado
```

### Después, en la otra empresa

La empresa dueña de la factura **registra el cobro como un pago normal** de su factura, desde su propia contabilidad.

| Error | Causa | Solución |
|-------|-------|----------|
| «Falta la cuenta de cobros por cuenta de otra empresa (55200001)…» | Ajuste sin configurar | `Ajustes > Monedero Pacientes` |
| «Elige la otra empresa…» | «Cobrado por cuenta de» es la misma empresa | Elige la otra empresa |
| «No se puede cancelar … ya está traspasado» | Estado Traspasado | No se puede cancelar |
| «No se puede cancelar … su recibo ya está conciliado con el banco» | Recibo conciliado | Que Administración lo desconcilie |
| «Solo se puede traspasar un cobro ya cobrado y sin traspasar» | Estado distinto de Cobrado | Confirma antes de traspasar |

<!-- Verificado en cs_wallet_billing/models/cross_receipt.py y views/cross_receipt_views.xml -->

---

## Parte 6 — Acompañamientos fuera de horario y facturación semanal

`Wallet Pacientes > Acompañamientos`

Una monitora acompaña al residente fuera de horario (consulta médica, gestión, salida…). Se cobra con el monedero y se factura.

### Registrar

| Campo | Descripción |
|-------|-------------|
| Residente | Persona acompañada (debe tener **monedero abierto** en la empresa) |
| Monitora | Trabajadora que acompaña |
| Inicio / Fin | El fin debe ser posterior al inicio |
| Motivo | Texto libre |
| Tarifa (€/h) | Se rellena con la tarifa de Ajustes |

**Horas** e **Importe** (horas × tarifa) se calculan solos.

### Estados

```
Borrador → Cargado al monedero → Facturado
    ↘            ↘
        Cancelado
```

- **Cargar al monedero**: descuenta el importe del saldo. Sin tarifa, sin horas o sin monedero abierto, aparece un error.
- **Cancelar** (administradores del monedero): si estaba cargado, **revierte** el movimiento. Un acompañamiento **ya facturado** no se cancela: se anula la factura con una rectificativa.
- **Volver a borrador**: desde Cancelado.

### Facturación semanal

Cada semana un proceso automático (**«Monedero: facturar acompañamientos de la semana»**), o el botón **Facturar pendientes** de la lista (administradores), genera **una factura en borrador por monedero** con todos los acompañamientos cargados y aún no facturados. También incluye los **servicios extra** propios aprobados.

- Se factura al **responsable del pago** del residente (guía 15) o, si no tiene, al residente.
- Al **validar** la factura se **cobra sola contra el monedero** (asiento contra la cuenta de fondos de terceros) y queda conciliada; en la factura verás **Monedero (cobro)** y **Cobro con monedero**.

<!-- Verificado en cs_wallet_billing/models/accompaniment.py y models/account_move.py -->

---

## Parte 7 — Servicios extra con aprobación

`Wallet Pacientes > Servicios extra`

Para categorías marcadas «Servicio extra (requiere aprobación)»:

1. Se crea la solicitud (**Borrador**) con residente, servicio, fecha, importe y motivo.
2. **Solicitar aprobación**: se asigna una tarea a enfermería y al terapeuta de referencia del residente (o, si no tiene, a psicología).
3. Hacen falta **los dos vistos buenos** (**V.º B.º enfermería** y **V.º B.º terapeuta**). Con ambos, el importe se **carga al monedero** automáticamente.
4. Cualquiera de los dos puede **Rechazar**. Solo el administrador del monedero puede **Cancelar**.
5. Si la categoría es además «Servicio propio», se factura con la facturación semanal.

---

## Flujo típico completo

1. Quien administra configura **Ajustes > Monedero Pacientes** (diario, cuentas, tarifa).
2. La familia ingresa dinero: **Recarga** con «Cobrado en» → recibo.
3. Se imputan gastos a terceros (suplidos) con «Se paga desde».
4. Un acompañamiento se **carga al monedero**; la semana siguiente sale en **factura en borrador**; al validarla se cobra con el monedero.
5. Si alguien paga en la empresa equivocada: **Cobro por cuenta de otra empresa** → Confirmar → Traspasar.
6. Al alta del residente: **Liquidación** con «Devolución desde» y «Devolver a».

---

## Errores típicos (resumen)

| Situación | Qué mirar |
|-----------|-----------|
| No se generan asientos | Faltan diario, cuenta de pasivo o de banco/caja en Ajustes |
| No se puede confirmar un acompañamiento | Tarifa por hora vacía, sin horas o sin monedero abierto |
| La factura del acompañamiento no sale | No está «Cargado al monedero», o ya se facturó |
| Una recarga no deja confirmar | Falta «Cobrado en» (salvo efectivo en mano) |
| No se puede liquidar | El residente no está de alta/baja |
| El cobro cruzado no se confirma | Falta la cuenta 55200001 o se eligió la misma empresa |
