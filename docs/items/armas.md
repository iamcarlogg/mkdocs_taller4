# Armas de Hyrule ⚔️

Las armas son el corazón del combate en Zelda. Desde la humilde espada de madera hasta la
legendaria **Espada del Tiempo**, cada juego ofrece un arsenal único.

!!! warning "Durabilidad en Breath of the Wild y Tears of the Kingdom"
    En los títulos más recientes, las armas tienen **durabilidad limitada** y se rompen con el uso.
    Guarda siempre las más poderosas para los jefes importantes.

---

## Espadas principales

| Arma                   | Juego              | Daño base | Especial                    |
|------------------------|--------------------|-----------|-----------------------------|
| Espada del Tiempo      | Ocarina of Time    | 4         | Mata a no-muertos            |
| Four Sword             | Four Swords        | 2         | Crea clones de Link         |
| Espada Maestra         | Múltiples títulos  | 8         | Haz de luz vs. mal          |
| Espada del Crepúsculo  | Twilight Princess  | 6         | Poder de oscuridad           |
| Espada del Viento      | Wind Waker         | 5         | Conduce electricidad         |
| Espada de la Diosa     | Skyward Sword      | 6         | Evoluciona con oraciones     |

---

## Cómo usar la Espada Maestra

La **Espada Maestra** (*Master Sword*) es el arma emblemática de la saga.
A continuación se muestra cómo interactuar con ella según el juego:

=== "Ocarina of Time"
    ```python
    # Lógica simplificada de obtención de la Espada Maestra
    def obtener_espada_maestra(link):
        if link.espirituales_completos >= 3:
            link.equipo.agregar("Espada Maestra")
            link.edad = "adulto"
            print("¡Link extrajo la Espada Maestra y fue sellado 7 años!")
        else:
            print("Link aún no es digno de empuñar la Espada Maestra.")

    obtener_espada_maestra(link_heroe)
    ```

=== "Breath of the Wild"
    ```javascript
    // Sistema de durabilidad de la Espada Maestra en BotW
    const maestraSword = {
      nombre: "Espada Maestra",
      poder: 30,
      durabilidad: Infinity, // Se recarga sola con el tiempo
      recargarTiempo: 600,   // segundos (10 minutos)
      cargada: false,

      atacar(enemigo) {
        if (enemigo.esMalvado) {
          this.poder = 60; // Doble de daño vs. Ganon
        }
        enemigo.vida -= this.poder;
      }
    };
    ```

=== "Tears of the Kingdom"
    ```lua
    -- Sistema Ultrahand: fusión de armas
    function fusionar_arma(arma_base, material)
      local nueva_arma = {}
      nueva_arma.nombre = arma_base.nombre .. " + " .. material.nombre
      nueva_arma.dano  = arma_base.dano + material.bonus_dano
      nueva_arma.efecto = material.efecto_especial
      return nueva_arma
    end

    -- Ejemplo: Espada Maestra + Garra de Lynel
    local espada_fusionada = fusionar_arma(espada_maestra, garra_lynel)
    print(espada_fusionada.dano) -- 90
    ```

---

## Arcos y proyectiles

Los arcos permiten atacar a distancia y resolver puzles ambientales.
Para información sobre consumibles como flechas de fuego, revisa la página de [Pociones y Consumibles](pociones.md).

!!! note "Flechas de Luz"
    Las **Flechas de Luz** son el arma definitiva contra Ganon en varios juegos.
    Solo aparecen al final de la aventura y suelen ser de un solo uso.

---

## Escudos

| Escudo                  | Defensa | Material    | Nota                          |
|-------------------------|---------|-------------|-------------------------------|
| Escudo de Madera        | 4       | Madera      | Se quema con fuego            |
| Escudo Hyliano          | 8       | Metal       | El más icónico de la saga     |
| Escudo Espejo           | 20      | Cristal     | Refleja proyectiles mágicos   |
| Escudo de Hebra         | 18      | Acero       | Resiste temperaturas extremas |

---

!!! tip "Consejo de combate"
    Aprende el **parry** (contraataque perfecto): bloquea justo antes del impacto del enemigo
    para hacer que se tambalee y poder atacar con un golpe crítico.
