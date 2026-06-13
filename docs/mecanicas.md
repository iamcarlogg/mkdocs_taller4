# Mecánicas de Juego 🎮

Zelda ha evolucionado enormemente en sus mecánicas a lo largo de los años.
Esta sección cubre los sistemas más importantes de los juegos modernos.

---

## Sistema de Stamina (Breath of the Wild / Tears of the Kingdom)

La barra de **Stamina** (resistencia) controla cuánto puede correr, trepar o planear Link
antes de agotarse. Se representa con un círculo verde en pantalla.

!!! warning "Quedarse sin stamina en altura"
    Si tu stamina se agota mientras trepas una pared, Link caerá automáticamente.
    Planifica tus rutas de escalada y lleva **Elixires de Energía** para emergencias.

### Cómo expandir la stamina

| Método                  | Stamina ganada | Requisito                            |
|-------------------------|----------------|--------------------------------------|
| Ofrenda en estatua Diosa| +1 rueda (1/5) | 4 Orbes de Korok / Lágrimas de Dragón|
| Completar mazmorra      | Varía          | Derrotar al jefe de mazmorra         |
| Equipar ropa especial   | Temporal       | Set Hyliano o del Desierto           |
| Cocinar con Endura Shroom| Temporal      | Disponible en tiendas o mundo abierto|

---

## Física y Ultrahand (Tears of the Kingdom)

Tears of the Kingdom introdujo **Ultrahand**, un poder que permite mover y fusionar objetos
del mundo para crear vehículos, estructuras y soluciones creativas a los puzles.

=== "Principios básicos"
    ```
    ULTRAHAND — Reglas fundamentales:
    ┌─────────────────────────────────────────┐
    │ • Puedes mover cualquier objeto del     │
    │   entorno (troncos, piedras, paneles)   │
    │ • Puedes FUSIONAR objetos entre sí      │
    │ • Los objetos fusionados actúan como    │
    │   una sola unidad física                │
    │ • La física de Hyrule Engine es real:   │
    │   peso, inercia y gravedad importan     │
    └─────────────────────────────────────────┘
    ```

=== "Ejemplo: Bote de vela"
    ```lua
    -- Construcción: Bote de vela básico
    local bote = {
        base = "tronco_plano",       -- flota en agua
        propulsion = "vela_grande",  -- captura viento
        control = "timon_madera"     -- gira izquierda/derecha
    }

    -- Pasos con Ultrahand:
    -- 1. Fusionar tronco + vela (frente al mástil)
    -- 2. Fusionar resultado + timón (en la popa)
    -- 3. Activar con Hoja del Korok para viento
    ```

=== "Ejemplo: Vehículo con Zonai"
    ```lua
    -- Vehículo motorizado con piezas Zonai
    local vehiculo = {
        chasis = "tabla_plana_grande",
        motores = {"rueda_zonai", "rueda_zonai"},
        control = "palanca_direccion",
        energia = "bateria_zonai"  -- se agota con el tiempo
    }

    -- Tip: Recargar energía Zonai con cápsulas de energía
    -- o construyendo una batería adicional
    ```

---

## Escalada y exploración vertical

Zelda: Breath of the Wild popularizó la **escalada libre**: Link puede trepar casi cualquier
superficie, convirtiendo el mundo en un puzle tridimensional.

!!! tip "Escalar más eficientemente"
    - **Trepa bajo la lluvia con cuidado**: las superficies mojadas reducen la adherencia.
    - Usa el **Paravela** (paraglider) al llegar a la cima para cubrir distancias grandes.
    - El **Set de Escalada** (ropa especial) aumenta la velocidad de trepa notablemente.

### Comparativa de movilidad por juego

| Juego               | Escalada libre | Paravela | Mapa vertical | Física real |
|---------------------|:--------------:|:--------:|:-------------:|:-----------:|
| Ocarina of Time     | ❌             | ❌       | ❌            | ❌          |
| Twilight Princess   | ❌             | ❌       | ❌            | Parcial     |
| Skyward Sword       | ✅ (limitada)  | ❌       | Parcial       | Parcial     |
| Breath of the Wild  | ✅             | ✅       | ✅            | ✅          |
| Tears of the Kingdom| ✅             | ✅       | ✅✅ (cielo)  | ✅✅        |

---

## Combate: Sistema de lock-on (Z-targeting)

Introducido en **Ocarina of Time** en 1998, el **Z-Targeting** (o L-targeting) revolucionó
el combate en 3D. Mantener presionado Z centra la cámara en un enemigo y habilita maniobras
especiales de combate.

!!! note "Impacto en la industria"
    El Z-targeting de Ocarina of Time fue tan influyente que prácticamente todos los juegos de
    acción en tercera persona adoptaron un sistema similar. Es considerado uno de los aportes
    más importantes de Zelda al diseño de videojuegos.

### Maniobras con Z-Targeting activo

=== "Movimientos básicos"
    ```
    Z (mantener)  → Fijar objetivo en enemigo
    A + Dirección → Salto lateral (esquiva)
    B             → Ataque horizontal
    B (cargado)   → Ataque giratorio (spin attack)
    R (en tiempo) → Parry / contra-ataque
    ```

=== "Movimientos avanzados"
    ```
    Z + A (al borde) → Salto mortal hacia atrás
    Z + B + dirección → Salto con ataque (jump strike)
    Z + destravar     → Cambiar de objetivo rápidamente
    ```

---

## Más recursos

Para sacar el máximo provecho de estas mecánicas, equípate correctamente.
Revisa las páginas de [Armas](items/armas.md) y [Pociones](items/pociones.md)
para prepararte antes de cada aventura.
