# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Educational Python project (Equipo: Desarrollo Los Cortez) demonstrating eight GoF design patterns through a simulated e-commerce scenario. Uses only the Python standard library — no external dependencies. Keep changes focused on the educational purpose of the repository.

The system models eight concrete problems grouped by GoF category:

- **Creacionales**: shared DB connection (Singleton), centralised product creation (Factory), step-by-step order construction (Builder)
- **Estructurales**: optional product services stacked at runtime (Decorator), unified shipping API over incompatible systems (Adapter)
- **Comportamiento**: customer notification system (Observer), interchangeable payment methods (Strategy), multi-step order validation (Chain of Responsibility)

All eight patterns follow the same internal structure: an abstract base class (ABC) defines the interface, and one or more concrete classes implement it. Each pattern lives in its own subpackage nested under one of three category packages inside `patrones/`.

## Running the Project

```bash
python main.py
```

Quick sanity checks for individual patterns:

```bash
# Singleton — verifica que dos llamadas devuelven el mismo objeto
python -c "from patrones.creacionales.singleton import DatabaseConnection; db1 = DatabaseConnection.get_instance(); db2 = DatabaseConnection.get_instance(); print('OK' if db1 is db2 else 'FAIL')"

# Factory — verifica creación de producto por método tipado y acceso por propiedad
python -c "from patrones.creacionales.factory import ProductoFactory; p = ProductoFactory.crear_libro('Test', 10.0, 'Autor'); print('OK' if p.nombre == 'Test' else 'FAIL')"

# Factory — verifica creación genérica por string
python -c "from patrones.creacionales.factory import ProductoFactory; p = ProductoFactory.crear_producto('libro', 'Test', 10.0); print('OK' if p.nombre == 'Test' else 'FAIL')"

# Builder — verifica que el director inicializa el builder correctamente
python -c "from patrones.creacionales.builder import PedidoEstandarBuilder, DirectorPedido; b = PedidoEstandarBuilder(); DirectorPedido(b); print('Builder OK')"

# Decorator — verifica apilamiento de precio: base $10 + envoltura $5 = $15
python -c "
from patrones.estructurales.decorator import ProductoConcreto, EnvolturaRegalo
p = EnvolturaRegalo(ProductoConcreto('X', 10.0))
print('Decorator OK' if p.precio == 15.0 else 'FAIL')
"

# Adapter — verifica que el adaptador DHL devuelve un costo mayor que 0
python -c "
from patrones.estructurales.adapter import AdaptadorDHL
a = AdaptadorDHL()
print('Adapter OK' if a.calcular_costo(2.0, 'Buenos Aires') > 0 else 'FAIL')
"

# Observer — verifica suscripción y rechazo de duplicados
python -c "
from patrones.comportamiento.observer import Cliente, Tienda
t = Tienda('Test'); c = Cliente('Ana')
t.suscribir(c); t.suscribir(c)
print('OK' if len(t._clientes) == 1 else 'FAIL')
"

# Strategy — verifica checkout y reset del carrito
python -c "
from patrones.creacionales.factory import ProductoFactory
from patrones.comportamiento.strategy import CarritoCompra, PagoEfectivo
c = CarritoCompra(); c.set_estrategia_pago(PagoEfectivo())
c.agregar_producto(ProductoFactory.crear_libro('Test', 10.0, 'Autor'))
c.checkout()
print('OK' if c._productos == [] else 'FAIL')
"

# Chain — verifica que un pedido válido pasa toda la cadena
python -c "
from patrones.comportamiento.chain import ValidadorStock, ValidadorPago, ValidadorDireccion, ValidadorFraude
v = ValidadorStock()
v.set_siguiente(ValidadorPago()).set_siguiente(ValidadorDireccion()).set_siguiente(ValidadorFraude())
r = v.validar({'productos': ['x'], 'metodo_pago': 'tarjeta', 'direccion_envio': 'Calle Falsa 123', 'total': 100})
print('Chain OK' if r else 'FAIL')
"
```

No build step, no linter configured, no test framework. Target Python 3.6+.

## Architecture

`main.py` is the entry point — imports from `patrones` and demos each pattern in sequence inside `main()`. Products created in the Factory section (`libro1`, `laptop`, etc.) are deliberately reused in the Builder and Strategy sections to show realistic inter-pattern integration.

The `patrones/` package is organised into **three category packages**, each containing the relevant pattern subpackages with their own `__init__.py` re-exports:

```
patrones/
├── __init__.py
├── creacionales/
│   ├── __init__.py
│   ├── singleton/
│   │   ├── __init__.py              # re-exports DatabaseConnection
│   │   └── database_connection.py
│   ├── factory/
│   │   ├── __init__.py              # re-exports Producto, Libro, Electronico, ProductoFactory
│   │   ├── producto.py
│   │   └── producto_factory.py
│   └── builder/
│       ├── __init__.py              # re-exports Pedido, PedidoBuilder, Pedido*Builder, DirectorPedido
│       ├── pedido.py
│       └── pedido_builder.py
├── estructurales/
│   ├── __init__.py
│   ├── decorator/
│   │   ├── __init__.py              # re-exports ComponenteProducto, ProductoConcreto, Decorador*, servicios
│   │   └── decorador_producto.py
│   └── adapter/
│       ├── __init__.py              # re-exports SistemaEnvio, SistemaLegado*, Adaptador*
│       └── adaptador_envio.py
└── comportamiento/
    ├── __init__.py
    ├── observer/
    │   ├── __init__.py              # re-exports Observer, Cliente, Tienda
    │   ├── observer.py
    │   └── tienda.py
    ├── strategy/
    │   ├── __init__.py              # re-exports EstrategiaPago, Pago*, CarritoCompra
    │   ├── estrategia_pago.py
    │   └── carrito_compra.py
    └── chain/
        ├── __init__.py              # re-exports ValidadorPedido, Validador*
        └── validador_pedido.py
```

| Category | Pattern | Subpackage path | Key Classes |
|----------|---------|-----------------|-------------|
| Creacional | Singleton | `creacionales.singleton` | `DatabaseConnection` — `__new__` + `_initialized` flag prevent re-init |
| Creacional | Factory | `creacionales.factory` | Abstract `Producto` → `Libro`, `Electronico`; `ProductoFactory` (static methods, raises `ValueError` for unknown types) |
| Creacional | Builder | `creacionales.builder` | `Pedido` (product); abstract `PedidoBuilder` → `PedidoEstandarBuilder`, `PedidoExpressBuilder`; `DirectorPedido` orchestrates sequences |
| Estructural | Decorator | `estructurales.decorator` | Abstract `ComponenteProducto` → `ProductoConcreto`; abstract `DecoradorProducto` → `EnvolturaRegalo`, `SeguroProducto`, `GarantiaExtendida` |
| Estructural | Adapter | `estructurales.adapter` | Abstract `SistemaEnvio` (target); `SistemaLegadoDHL`, `SistemaLegadoFedEx` (adaptees); `AdaptadorDHL`, `AdaptadorFedEx` wrap adaptees |
| Comportamiento | Observer | `comportamiento.observer` | Abstract `Observer` → `Cliente`; `Tienda` validates `isinstance`, rejects duplicates, handles missing subscriber gracefully |
| Comportamiento | Strategy | `comportamiento.strategy` | Abstract `EstrategiaPago` → `PagoTarjeta`, `PagoEfectivo`, `PagoPayPal`; `CarritoCompra` resets after checkout |
| Comportamiento | Chain | `comportamiento.chain` | Abstract `ValidadorPedido` → `ValidadorStock`, `ValidadorPago`, `ValidadorDireccion`, `ValidadorFraude`; `set_siguiente()` returns next handler for fluent chaining |

All imports use the three-level path: `from patrones.<categoria>.<patron> import <Clase>`, e.g.:
```python
from patrones.creacionales.singleton import DatabaseConnection
from patrones.estructurales.adapter import AdaptadorDHL
from patrones.comportamiento.chain import ValidadorStock
```

## Key Implementation Details

- **Singleton**: `get_instance()` simply calls `DatabaseConnection()` — `__new__` handles the guard. The `_initialized` flag in `__init__` prevents re-execution since Python always calls `__init__` after `__new__`.
- **Factory**: `ProductoFactory.crear_producto(tipo, ...)` accepts a case-insensitive string and raises `ValueError` for unknown types. `crear_libro` / `crear_electronico` are typed convenience methods.
- **Builder**: `PedidoEstandarBuilder.build()` resets `self._pedido = Pedido()` after returning, allowing builder reuse. `DirectorPedido.set_builder()` swaps the builder at runtime without recreating the director.
- **Decorator**: `ComponenteProducto` defines `descripcion` and `precio` as `@property @abstractmethod` — all subclasses must expose them as properties. `SeguroProducto` computes 2% of `self._componente.precio` (already-decorated price, not base). `round(..., 2)` guards floating-point precision.
- **Adapter**: `AdaptadorDHL.estimar_dias()` parses `"2-3 días hábiles"` by splitting on `"-"` and taking `[0]`. `AdaptadorFedEx` converts kg → libras using `* 2.205`.
- **Observer — Tienda.suscribir()**: validates `isinstance(cliente, Observer)` raising `TypeError`, short-circuits on duplicate without error.
- **Observer — Tienda.desuscribir()**: checks `if cliente not in self._clientes` before `remove()` to avoid `ValueError`.
- **Strategy — PagoEfectivo.pagar()**: uses `round(monto * 0.95, 2)` to guard floating-point precision.
- **Strategy — CarritoCompra.checkout()**: guards empty cart and `None` strategy; clears `_productos` and `_estrategia_pago` after purchase.
- **Chain**: `set_siguiente()` returns the handler it receives enabling fluent chaining: `a.set_siguiente(b).set_siguiente(c)`. `_pasar_al_siguiente()` returns `True` at chain end (no next = approved). The `pedido` dict keys: `"productos"`, `"metodo_pago"`, `"direccion_envio"`, `"total"`.

## Code Conventions

- Classes: `CamelCase`. Methods/variables: `snake_case`. Protected attributes: `_single_underscore`.
- Abstract interfaces use `abc.ABC` + `@abstractmethod`. Factory methods use `@staticmethod`.
- All output is via `print()` to stdout — no real DB, network, or file I/O.
- Keep lines under ~100 chars. Use f-strings for formatting.
- All code, output, and documentation is in Spanish.
- Every module, class, and method has a Google-style docstring (Args/Returns/Raises sections). Maintain this when adding new code.
- Type hints are present on all method signatures (`param: type`, `-> return`). Use `from typing import List, Optional, Dict, Any` for complex types (Python 3.6 compatibility).
- Domain objects expose read-only data via `@property` (Python idiom) — not Java-style `get_*()` methods. `Producto` exposes `nombre`/`precio`; `ComponenteProducto` exposes `descripcion`/`precio`; `Cliente` exposes `nombre`.
- Key domain classes implement `__repr__` for debugging: `Libro`, `Electronico`, `ProductoConcreto`, `Cliente`, `Pedido`.

## Nota sobre README.md

El `README.md` del repositorio está **desactualizado**: describe solo 4 patrones (Singleton, Factory, Observer, Strategy), usa rutas de 2 niveles (`patrones/singleton/`), getters `get_nombre()`/`get_precio()` en lugar de propiedades, y muestra salida de programa incompleta. No utilizarlo como referencia de arquitectura — usar este CLAUDE.md.

## Extending the Project

Follow the existing idiom for each pattern category:

- **New product type**: subclass `Producto` (ABC in `creacionales.factory`), implement `mostrar_info()`.
- **New payment method**: subclass `EstrategiaPago` (ABC in `comportamiento.strategy`), implement `pagar(monto: float) -> None`, inject via `set_estrategia_pago`.
- **New observer**: subclass `Observer` (ABC in `comportamiento.observer`), implement `actualizar(mensaje)`.
- **New order builder**: subclass `PedidoBuilder` (ABC in `creacionales.builder`), implement all abstract steps.
- **New product decorator**: subclass `DecoradorProducto` (in `estructurales.decorator`), override the `descripcion` and `precio` properties adding surcharge on top of `self._componente.precio`.
- **New shipping system**: create an adaptee class, then subclass `SistemaEnvio` (ABC in `estructurales.adapter`) to wrap it.
- **New validation rule**: subclass `ValidadorPedido` (ABC in `comportamiento.chain`), implement `validar(pedido)` calling `self._pasar_al_siguiente(pedido)` on success.

New patterns should be placed in the appropriate category directory (`creacionales/`, `estructurales/`, or `comportamiento/`) following the same subpackage structure. Patterns are intentionally decoupled — avoid importing across category packages except in `main.py`.
