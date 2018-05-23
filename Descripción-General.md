

**LABC** Listar/Altas/Bajas/Cambios
# Actores
- Dueño
- Empleado
  - Cajero
  - Supervisor

# Capacidades

## Dueño

### Capacidades
- **LABC** Empleados.
- **LABC** Catálogo de Medicamentos.
- **LABC** Paquetes de descuento.
- **LABC** Sucursales.
- **L** Ventas.

## Supervisor

### Capacidades

- **C** Estado de Caja : Abrir/Cerrar Turno de caja.
- **L** Ventas.
- **C** Lotes: Reducción de existencias por estropeos.
- **LC** Catálogo de Medicamentos.

## Cajero

### Capacidades

- **A** Ventas, **C** Lotes: Registrar una venta.
- **LABC** Clientes.
- **A** Lotes, **L** {Provedores, Catálogo de Medicamentos}: Registrar una entrega de medicamentos.

***

## Información del Sistema

### Relacionada a Actores

- Cajero
- Supervisores

### Inventario

- Catálogo de Medicamentos
- Lotes

### Historial

- Ventas

### Reglas de Operación

- Paquetes de Descuento
- Estado de Caja

### Adicional

- Sucursales
- Proveedores

***
