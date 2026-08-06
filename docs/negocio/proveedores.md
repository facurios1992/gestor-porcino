    # Gestión de Proveedores

## Objetivo

Este documento describe cómo se administran las compras y los pagos a proveedores.

La información registrada permite conocer el saldo adeudado a cada proveedor y el total de deuda del negocio.

---

# Estructura

Cada proveedor posee una hoja independiente dentro del archivo de Excel.

Cada movimiento representa una compra o un pago.

Los saldos se calculan automáticamente mediante fórmulas de Excel.

Existe además una hoja de resumen que consolida el saldo de todos los proveedores.

---

# Compras

Cada compra genera un nuevo movimiento.

Se registra:

* Fecha.
* Detalle.
* Importe de la compra (Debe).

Las compras provienen principalmente de la mercadería solicitada durante la planificación semanal.

---

# Pagos

Cada pago realizado a un proveedor genera un nuevo movimiento.

Se registra:

* Fecha.
* Importe abonado.

El saldo pendiente se actualiza automáticamente mediante las fórmulas del Excel.

---

# Objetivo de la información

El archivo no se utiliza para planificar compras.

Su finalidad es conocer:

* La deuda con cada proveedor.
* La deuda total del negocio.

Esta información se utiliza junto con las cuentas corrientes de clientes para evaluar la situación financiera y planificar los pagos.

---

# Automatización futura

El sistema deberá registrar automáticamente las compras correspondientes a cada proveedor y permitir registrar los pagos con la menor intervención posible.

Los cálculos de saldo continuarán siendo realizados por las fórmulas existentes o por el sistema que las reemplace en el futuro.
