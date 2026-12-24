# Plano de Construcción: Base Cráneo de T-Rex (Minecraft)

> **Web interactiva en vivo:** [**https://nealroco.github.io/plano-craneo-trex-minecraft/**](https://nealroco.github.io/plano-craneo-trex-minecraft/)
>
> Abre el enlace desde tu celular o PC para explorar las **17 capas (`Y = 1..17`)** en 2D y 3D isométrico, usar la animación paso a paso, consultar el corte lateral/alzado frontal y marcar el checklist de materiales en Survival.

Reconstrucción bloque a bloque de la base prehistórica del Reel de **ALKE Builds** (`https://www.instagram.com/reel/DfqNGrwq2gR/`), adaptada a una cuadrícula exacta de **15 × 23 × 17 bloques** con interior funcional de **3 pisos** (almacén, sala de 27 hornos, zona de encantamientos, biblioteca y dormitorio).

---

## Referencias del Video Original

![Vista exterior final del cráneo de T-Rex](./ref_exterior.jpg)

| Nivel 1 — Huella y piso de abeto | Nivel 2 — Entrepiso y hornos |
| :---: | :---: |
| ![Nivel 1](./ref_piso1.jpg) | ![Nivel 2](./ref_piso2.jpg) |

| Nivel 3 — Biblioteca trasera, cama y barandas blancas |
| :---: |
| ![Nivel 3](./ref_piso3.jpg) |

---

## Dimensiones y Sistema de Coordenadas

| Eje | Rango | Total | Referencia |
| :--- | :---: | :---: | :--- |
| **X (Ancho)** | `0 .. 14` | **15 bloques** | Izquierda (`0`) → Derecha (`14`) mirando hacia la entrada. **Eje de simetría en `X = 7`**. Cuerpo principal `X = 1..13`; pómulos y hojas en `X = 0` y `X = 14`. |
| **Z (Largo)** | `0 .. 22` | **23 bloques** | Frente / escalón rojo inferior (`Z = 0`) → Pared trasera central (`Z = 22`). |
| **Y (Altura)** | `1 .. 17` | **17 bloques** | Sobre el suelo de césped (`Y = 0`). |

### Distribución de pisos

| Nivel | Piso | Altura interior libre | Contenido |
| :--- | :---: | :---: | :--- |
| **Nivel 1 — Entrada y Almacén** | `Y = 1` | `Y = 2..4` (3 bloques) | Escalinata roja frontal, alfombra central, 10 estanterías de entrada, escalera monumental (`X = 6..8`), 46 cofres (3 bahías laterales por lado + almacén bajo escalera). |
| **Nivel 2 — Sala de Hornos** | `Y = 5` | `Y = 6..8` (3 bloques) | Muro trasero de **27 hornos** (`9 altos hornos`, `9 ahumadores`, `9 hornos`), mesas de trabajo, barriles y 2 escaleras laterales hacia adelante (`Z = 15 → 12`). |
| **Nivel 3 — Encantamientos y Dormitorio** | `Y = 9` | `Y = 10..15` (hasta 6 bloques) | Alfombra roja en cruz, barandas en L sobre huecos de escalera, mesa de encantamientos con 16 estanterías en el hocico, cama roja central y bibliotecas altas en las esquinas. |
| **Techo / Domo del Cráneo** | `Y = 12..17` | — | Fosas nasales de diorita (`Z = 1, Y = 11`), fenestra antorbital, órbita ocular, fenestra temporal y pendiente continua hasta la corona (`Z = 13..20, Y = 17`). |

---

## Lista Completa de Materiales (1 875 bloques)

| Categoría | Código | Bloque (ES / EN) | Cantidad | Stacks (64) | Uso principal |
| :--- | :---: | :--- | ---: | :---: | :--- |
| **Hueso** | `Q` | Cuarzo Liso (*Smooth Quartz*) | 429 | 6 st + 45 | Estructura base del cráneo |
| **Hueso** | `C` | Calcita (*Calcite*) | 285 | 4 st + 29 | Textura ósea porosa mezclada |
| **Hueso** | `W` | Concreto Blanco (*White Concrete*) | 174 | 2 st + 46 | Variación mate suave del hueso |
| **Hueso** | `m` | Muro de Diorita (*Diorite Wall*) | 27 | 27 | Barandas, raíces de colmillos y dientes |
| **Hueso** | `q` | Escalera de Cuarzo Liso (*Smooth Quartz Stairs*) | 12 | 12 | Flancos de entrada y bordes de colmillos |
| **Hueso** | `s` | Losa de Cuarzo Liso (*Smooth Quartz Slab*) | 12 | 12 | Pómulos, hocico y transiciones |
| **Hueso** | `D` | Diorita (*Diorite*) | 2 | 2 | Fosas nasales frontales `(5,11,1)` y `(9,11,1)` |
| **Barandas** | `t` | Trampilla de Roble Pálido* (*Pale Oak Trapdoor*) | 20 | 20 | Remates blancos de barandas y ventanas |
| **Barandas** | `g` | Puerta de Valla de Roble Pálido* (*Pale Oak Fence Gate*) | 8 | 8 | Barandas en L del Nivel 3 |
| **Madera** | `P` | Tablones de Abeto (*Spruce Planks*) | 321 | 5 st + 1 | Pisos de los 3 niveles |
| **Madera** | `S` | Abeto sin Corteza (*Stripped Spruce Log*) | 100 | 1 st + 36 | Veta aleatoria mezclada en los pisos |
| **Madera** | `O` | Tronco de Roble Oscuro (*Dark Oak Log*) | 50 | 50 | Columnas del almacén y marco de cama |
| **Madera** | `o` | Tablones de Roble Oscuro (*Dark Oak Planks*) | 31 | 31 | Vigas de techo y remates oscuros |
| **Madera** | `d` | Trampilla de Roble Oscuro (*Dark Oak Trapdoor*) | 18 | 18 | Marcos de estanterías y columnas |
| **Madera** | `l` | Losa de Roble Oscuro (*Dark Oak Slab*) | 8 | 8 | Repisa de cabecera y estanterías |
| **Rojo** | `r` | Alfombra Roja (*Red Carpet*) | 118 | 1 st + 54 | Pasillos principales y cruz del Nivel 3 |
| **Rojo** | `e` | Escalera Roja* (*Red Stairs*) | 31 | 31 | Entrada, escalera central y laterales |
| **Rojo** | `R` | Lana Roja (*Red Wool*) | 10 | 10 | Base sólida de escalones |
| **Interior** | `K` | Estantería (*Bookshelf*) | 82 | 1 st + 18 | Entrada, encantamientos y biblioteca |
| **Interior** | `X` | Cofre (*Chest*) | 46 | 46 | 3 bahías por lado + bajo escalera |
| **Interior** | `L` | Farol (*Lantern*) | 20 | 20 | Iluminación interior y colgante |
| **Interior** | `H` | Alto Horno (*Blast Furnace*) | 9 | 9 | Bloque 3×3 izquierdo en Piso 2 |
| **Interior** | `A` | Ahumador (*Smoker*) | 9 | 9 | Nicho 3×3 central en Piso 2 |
| **Interior** | `F` | Horno (*Furnace*) | 9 | 9 | Bloque 3×3 derecho en Piso 2 |
| **Interior** | `B` | Barril (*Barrel*) | 8 | 8 | Piso 2 y mesitas de noche en Piso 3 |
| **Interior** | `i` | Cadena (*Chain*) | 6 | 6 | Sostiene faroles en boca y dormitorio |
| **Interior** | `T` | Mesa de Trabajo (*Crafting Table*) | 4 | 4 | Almacén Piso 1 y sala de hornos |
| **Interior** | `Z` | Cama Roja (*Red Bed*) | 1 (2 bloq.) | 1 cama | Nicho central trasero del Piso 3 |
| **Interior** | `E` | Mesa de Encantamientos (*Enchanting Table*) | 1 | 1 | Centro del hocico en `(7, 10, 5)` |
| **Interior** | `f` | Maceta Decorativa (*Flower Pot*) | 1 | 1 | Repisa sobre cabecera `(6, 13, 20)` |
| **Exterior** | `V` | Hojas de Roble (*Oak Leaves*) | 22 | 22 | Arbustos en base y enredadera derecha |

> [!NOTE]
> **Compatibilidad Minecraft Vanilla sin mods:**
> - **Escalera Roja (`e`)**: en Minecraft Vanilla puro no existe escalera de lana; usa **Escaleras de Manglar** (*Mangrove Stairs*) o bloques de **Lana Roja** cubiertos con **Alfombra Roja** (o *Crimson Stairs* si prefieres un tono más oscuro).
> - **Roble Pálido (`t`, `g`)**: disponible desde **Minecraft 1.21.4**. En versiones anteriores sustitúyelo por **Trampilla/Valla de Abedul** o **Trampilla de Hierro**.
> - **Encantamientos Nivel 30 en Survival**: la **alfombra roja** situada en `(6,10,5)`, `(8,10,5)`, `(7,10,4)`, `(7,10,6)` y sus diagonales bloquea el poder de las estanterías en Java/Bedrock. Si usas la mesa para encantar al máximo, reemplaza esos bloques por **Lana Roja en el piso `Y = 9`** dejando el aire libre en `Y = 10`.

---

## Planos ASCII Exactos de las 3 Plantas Principales

**Leyenda rápida:** `.` = piso de abeto (`P`/`S`), `Q/C/W` = hueso mezclado, `q/s` = escalera/losa cuarzo, `m` = muro diorita, `t/g` = baranda blanca, `r/R/e` = alfombra/lana/escalera roja, `O/o` = roble oscuro, `X` = cofre, `B` = barril, `T` = mesa trabajo, `H/A/F` = alto horno/ahumador/horno, `K` = estantería, `E` = encantamientos, `Z` = cama, `V` = hojas. (`A=10, B=11, C=12, D=13, E=14`).

### Planta 1 — Entrada y Almacén (`Y = 1` base + `Y = 2` encima)
```text
Z\X 0 1 2 3 4 5 6 7 8 9 A B C D E
 0            q e e e q
 1          q Q R R R Q q
 2          Q . r r r . Q
 3        W m . r r r . m W
 4        Q . . r r r . . C
 5        K . . r r r . . K
 6      W K . . r r r . . K C
 7      Q K . . r r r . . K Q
 8      Q K . . r r r . . K W
 9      W K . . r r r . . K Q
10    Q W . . . r r r . . . Q Q
11    W O . . m e e e m . . O Q
12    Q X . . Q R R R Q . . X Q
13  V Q X . . O R P R O . . X Q V
14  V C O . . O . . . O . . O C V
15    C X . . . . . . . . . X Q V
16    Q X . . . X T X . . . X C V
17  V Q O . . . X T X . . . O C
18  V C X . . . . . . . . . X Q V
19    Q X . . . X O X . . . X C V
20    C O . . . . . . . . . O Q
21    C Q Q . . . . . . . Q C Q
22        W W W Q C Q W C Q
```

### Planta 2 — Entrepiso y Sala de Hornos (`Y = 5` base + `Y = 6` encima)
```text
Z\X 0 1 2 3 4 5 6 7 8 9 A B C D E
 2                m
 3        q               q
 5      Q                   Q
 9      Q                   Q
12    m                       m
13    Q       t       t       Q
14    Q o o o t e e e t o o o Q
15      . e e m r r r m e e .
16      B r r r r r r r r r B   V
17    Q B r r r r r r r r r B Q V
18    W T r r r r r r r r r T W
19    W B . . . r r r . . . B C
20    W O H H H . . . F F F O W
21    C C Q . . A A A . . Q C Q
22        Q Q C C W W C C C
```

### Planta 3 — Encantamientos, Biblioteca y Cama (`Y = 9` base + `Y = 10` encima)
```text
Z\X 0 1 2 3 4 5 6 7 8 9 A B C D E
 2          Q Q C C Q W C
 3        Q C K K K K K Q Q
 4      Q . K . r r r . K . Q
 5      Q . K . r E r . K . Q
 6      Q . K . r r r . K . C
 7      Q . . . r r r . . . C
 8    Q Q . . . r r r . . . C C
 9    W t . . . r r r . . . t C
10    C t r r r r r r r r r t C
11    Q t r r r r r r r r r t Q
12    Q t e e . r r r . e e t C
13  C C .     m r r r m     . Q Q
14  s Q .     g r r r g     . C s
15  Q W .     g r r r g     . W C
16    W . g g m r r r m g g . C
17    W K . . . r r r . . . K Q
18    C K . . . r r r . . . K Q
19    Q K . . . r Z r . . . K Q
20    C K K K O B Z B O K K K Q
21    C W Q Q C Q C Q W W Q W W
22        Q Q C Q W Q C C C
```

---

## Guía Paso a Paso en 6 Fases

1. **Fase 1 — Terreno y Huella (`Y = 1`)**
   - Aplana un rectángulo de al menos **17 × 25 bloques** (deja margen para tierra estéril y camino de tierra al frente en `Z = -2..-1`).
   - Traza la plataforma de madera de abeto mezclando **Tablones (`P`)** con ~28% de **Abeto sin Corteza (`S`)**.
   - Coloca el borde blanco exterior mezclando aleatoriamente **Cuarzo Liso (`Q`)**, **Calcita (`C`)** y **Concreto Blanco (`W`)** para imitar textura de hueso real.
   - Arma la entrada roja en `Z = 0..1, X = 6..8` flanqueada por escaleras y bloques de cuarzo.

2. **Fase 2 — Mandíbula Inferior y Almacén (`Y = 2..4`)**
   - Extiende la alfombra roja central (`X = 6..8, Z = 2..10`).
   - Coloca 5 estanterías a cada lado de la entrada (`X = 3` y `X = 11`, `Z = 5..9`), rematadas con trampillas de roble oscuro y un farol central en `Z = 7`.
   - Levanta la escalera central (`X = 6..8`, `Z = 11..14`, subiendo de `Y = 2` a `Y = 5`) con barandas de muro de diorita + trampillas blancas.
   - Debajo del entrepiso, coloca columnas de tronco de roble oscuro en `Z = 11, 14, 17, 20` y llena las 3 bahías laterales con cofres apilados 3 de alto (`Y = 2..4`), más el grupo central bajo la escalera (`Z = 16..19`).
   - Esculpe los dientes inferiores alternando bloques y muros de diorita hasta la bisagra trasera, dejando abierta la **fenestra mandibular** en `Z = 15..16, Y = 5..6`.

3. **Fase 3 — Entrepiso y Sala de Hornos (`Y = 5..8`)**
   - Construye el piso de abeto en `Y = 5` (`Z = 14..21`, dejando `Z = 14, X = 6..8` como último escalón rojo).
   - Instala el muro de hornos trasero en `Y = 6..8`: **9 altos hornos** a la izquierda (`X = 3..5, Z = 20`), **9 ahumadores** en el nicho central (`X = 6..8, Z = 21`) y **9 hornos** a la derecha (`X = 9..11, Z = 20`).
   - Añade barriles y mesas de trabajo en `X = 2` y `X = 12` (`Z = 16..19`).
   - Construye las dos escaleras laterales subiendo **hacia adelante** (`X = 3..4` y `X = 10..11`: `Z = 15` en `Y = 6` → `Z = 12` en `Y = 9`).

4. **Fase 4 — Mandíbula Superior y Colmillos (`Y = 6..9`)**
   - Construye el piso del Nivel 3 en `Y = 9` (`Z = 3..20`) dejando los **2 huecos rectangulares simétricos** de las escaleras en `X = 3..4, Z = 13..15` y `X = 10..11, Z = 13..15`.
   - Cuelga la encía superior (`Y = 8`) y los colmillos frontales/laterales (`Y = 7` y `Y = 6`).
   - Cuelga 4 faroles con cadenas bajo el hocico en `X = 4, 10` y `Z = 4, 8`.
   - Añade el relieve lateral de los pómulos en `X = 0` y `X = 14` (`Z = 13..15, Y = 8..10`).

5. **Fase 5 — Encantamientos, Biblioteca y Dormitorio (`Y = 10..15`)**
   - Coloca la alfombra roja en cruz (`X = 6..8, Z = 4..19` y `Z = 10..11, X = 3..11`).
   - Cierra los huecos de escalera con barandas blancas en L (muros de diorita + puertas de valla en `Y = 10`).
   - Monta la **Mesa de Encantamientos** en `(7, 10, 5)` rodeada de 16 estanterías en herradura (`Z = 3` dos de alto + laterales `Z = 4..6`).
   - En la pared trasera, coloca la **Cama Roja** en `X = 7, Z = 19..20`, 2 barriles laterales, marco de troncos oscuros, repisa con maceta + farol en `Y = 13`, estanterías aéreas en `Z = 21` (`Y = 13..14`), y las bibliotecas altas en L en las esquinas (`Z = 17..20`).

6. **Fase 6 — Esculpido del Cráneo, Domo y Paisajismo (`Y = 10..17`)**
   - Levanta las paredes blancas dejando las 4 aberturas anatómicas bilaterales: **ranura nasal** (`Z = 4..6, Y = 12`), **fenestra antorbital** (`Z = 8..13, Y = 11..13`), **órbita ocular** (`Z = 16..18, Y = 11..15`) y **fenestra temporal** (`Z = 20, Y = 11..14`).
   - Coloca las **2 fosas nasales de diorita** sobresaliendo en `(5, 11, 1)` y `(9, 11, 1)`.
   - Cierra el domo estrechando las paredes en cada capa hasta la corona plana en `Z = 13..20, Y = 17`, añade las vigas oscuras en `Y = 15` y cuelga la cadena + farol principal del dormitorio desde `(7, 17, 18)` hasta `Y = 14`.
   - Rodea la base con parches aleatorios de **Tierra Estéril**, traza el camino frontal de **Camino de Tierra** y coloca **Hojas de Roble** en la base y trepando por la mejilla derecha (`X = 14, Z = 14..17, Y = 1..8`).

---

## Crédito

Diseño original inspirado en **ALKE Builds**: [https://www.instagram.com/reel/DfqNGrwq2gR/](https://www.instagram.com/reel/DfqNGrwq2gR/)
