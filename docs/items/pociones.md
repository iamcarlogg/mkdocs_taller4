# Pociones y Consumibles 🧪

Las pociones son esenciales para sobrevivir en Hyrule. Ya sea restaurar corazones,
potenciar el ataque o resistir el fuego, siempre hay una poción para cada situación.

---

## Tipos de pociones

| Poción                   | Efecto principal             | Duración  | Dónde conseguirla              |
|--------------------------|------------------------------|-----------|-------------------------------|
| Poción Roja              | Restaura corazones (completo)| Instantáneo | Tiendas, Zora's Domain       |
| Poción Azul              | Restaura vida y magia        | Instantáneo | Bruja del Bosque              |
| Poción Verde             | Restaura magia               | Instantáneo | Great Fairy Fountain          |
| Elixir de Velocidad      | +50% velocidad de movimiento | 3 minutos | Cocinado (BotW/TotK)          |
| Elixir Resistente al Frío| Inmunidad al frío            | 8 minutos | Cocinado con pimienta picante |
| Elixir de Sigilo         | Ruido reducido al caminar    | 4 minutos | Cocinado con cola de Sunset Firefly |
| Poción de Hadas          | Revive automáticamente       | Permanente (hasta usar) | Capturar hadas    |

---

## Sistema de cocina (Breath of the Wild / Tears of the Kingdom)

En los juegos modernos de Zelda, Link puede **cocinar** sus propias pociones y platillos
combinando ingredientes en una fogata.

!!! tip "Regla de oro de la cocina"
    Combina **5 ingredientes del mismo tipo de efecto** para maximizar la duración o potencia.
    Mezclar efectos incompatibles produce un platillo sin bonus especiales.

=== "Receta básica"
    ```python
    # Simulación del sistema de cocina
    def cocinar(ingredientes: list[str]) -> dict:
        efectos = {
            "manzana": {"corazones": 1},
            "seta_hearty": {"corazones": 4, "extra_hearts": 3},
            "pimienta_picante": {"resistencia_frio": 2},
            "cola_firefly": {"sigilo": 3},
        }

        resultado = {"nombre": "Platillo cocinado", "bonus": {}}
        for item in ingredientes:
            for stat, valor in efectos.get(item, {}).items():
                resultado["bonus"][stat] = resultado["bonus"].get(stat, 0) + valor

        return resultado

    platillo = cocinar(["pimienta_picante", "pimienta_picante", "pimienta_picante"])
    print(platillo)
    # {'nombre': 'Platillo cocinado', 'bonus': {'resistencia_frio': 6}}
    ```

=== "Recetas recomendadas"
    ```yaml
    # recetas_favoritas.yml
    elixir_de_sigilo:
      ingredientes:
        - cola_sunset_firefly: 3
        - cuerpo_keese: 2
      efecto: "Sigilo nivel 3 durante 9 minutos"

    elixir_resistente_al_frio:
      ingredientes:
        - pimienta_picante: 3
        - insecto_blizzrobe: 2
      efecto: "Resistencia al frío durante 12 minutos"

    platillo_hearty:
      ingredientes:
        - seta_hearty: 5
      efecto: "Restaura vida completa + 20 corazones extra"
    ```

=== "Errores comunes"
    ```text
    ❌ Mezclas que NO funcionan bien:

    pimienta_picante + cola_firefly
    → Efecto: Platillo Salteado sin bonus
    → Razón: resistencia_frio + sigilo = efectos incompatibles

    ingredientes_sin_efecto × 5
    → Efecto: Plato de arroz simple
    → Restaura solo 1 corazón, sin bonus
    ```

---

## Pociones especiales por juego

### Ocarina of Time — Pociones de Bruja

!!! warning "Recipiente necesario"
    Para comprar pociones en la tienda de la Bruja, necesitas tener una
    **Botella vacía** en tu inventario. Sin ella, no podrás almacenarlas.

Las hermanas brujas Kotake y Koume venden pociones especiales en el
[Mercado del Desierto](https://zelda.fandom.com/wiki/Haunted_Wasteland):

| Poción           | Precio (Rupias) | Efecto                          |
|------------------|-----------------|---------------------------------|
| Poción Roja      | 30 R            | Restaura vida completa          |
| Poción Azul      | 100 R           | Restaura vida y magia completas |
| Poción Extraña   | —               | Cura a Nabooru (evento único)   |

### Majora's Mask — Pociones de Hadas

!!! note "Las Hadas Stray"
    Coleccionar las **15 Hadas Stray** de cada mazmorra y llevarlas al
    Fountain of a Great Fairy te recompensa con mejoras permanentes al
    terminar la mazmorra, en lugar de solo recuperar vida.

---

## Enlace relacionado

Para combinar tus pociones con el mejor equipo posible, revisa la guía de
[Armas y Equipo](armas.md) donde se detallan las sinergias de daño y resistencia.
