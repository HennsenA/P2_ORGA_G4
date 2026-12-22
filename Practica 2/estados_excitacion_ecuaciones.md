# Práctica 2 — Grupo 4: Diagrama de estados, tablas de excitación y ecuaciones booleanas

**Integrante / Responsable:** Gabriela Brito (Carné: 202300686)  
**Archivo de referencia de simulación:** `ALU_Control_G04j.pdsprj`  

---

## 1. Diagrama de estados (Contador síncrono descendente 9 a 0)

El contador recorre la secuencia válida `9 → 8 → 7 → 6 → 5 → 4 → 3 → 2 → 1 → 0 → 9`. Los estados no usados (`10` a `15`) cuentan con autocorrección y regresan a la secuencia válida en un máximo de 2 pulsos de reloj.

![Diagrama de estados del contador descendente 9 a 0](1.png)

<details>
<summary>Código Graphviz (DOT) utilizado</summary>

```dot
digraph Contador_Descendente_9_a_0 {
    rankdir=LR;
    node [shape=circle, style=filled, fillcolor="#E8F0FE", color="#1A73E8", fontname="Arial"];
    edge [fontname="Arial", fontsize=10];

    // Secuencia principal válida (9 a 0)
    9 -> 8 -> 7 -> 6 -> 5 -> 4 -> 3 -> 2 -> 1 -> 0 -> 9;

    // Estados no usados (10 a 15) - Autocorrección
    node [shape=circle, style=filled, fillcolor="#FCE8E6", color="#D93025"];
    10 -> 1 [style=dashed];
    11 -> 10 [style=dashed];
    12 -> 7 [style=dashed];
    13 -> 12 [style=dashed];
    14 -> 5 [style=dashed];
    15 -> 14 [style=dashed];

    // Etiquetas en binario
    9  [label="9\n(1001)"];
    8  [label="8\n(1000)"];
    7  [label="7\n(0111)"];
    6  [label="6\n(0110)"];
    5  [label="5\n(0101)"];
    4  [label="4\n(0100)"];
    3  [label="3\n(0011)"];
    2  [label="2\n(0010)"];
    1  [label="1\n(0001)"];
    0  [label="0\n(0000)"];
    10 [label="10\n(1010)"];
    11 [label="11\n(1011)"];
    12 [label="12\n(1100)"];
    13 [label="13\n(1101)"];
    14 [label="14\n(1110)"];
    15 [label="15\n(1111)"];
}
```

</details>

---

## 2. Tablas de excitación y transición

### 2.1 Contador síncrono descendente (`74LS74`, Flip-Flops tipo D)

Orden de bits: $Q_3$ (MSB, peso 8) a $Q_0$ (LSB, peso 1). Para flip-flops tipo D, $D_i = Q_i^+$. Los estados `10` a `15` se tratan inicialmente como condiciones indiferentes (`X`).

| Decimal Actual | $Q_3$ | $Q_2$ | $Q_1$ | $Q_0$ | Decimal Siguiente | $Q_3^+$ | $Q_2^+$ | $Q_1^+$ | $Q_0^+$ | $D_3$ | $D_2$ | $D_1$ | $D_0$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 0 | 0 | 9 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |
| 3 | 0 | 0 | 1 | 1 | 2 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| 4 | 0 | 1 | 0 | 0 | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 5 | 0 | 1 | 0 | 1 | 4 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 6 | 0 | 1 | 1 | 0 | 5 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 |
| 7 | 0 | 1 | 1 | 1 | 6 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 |
| 8 | 1 | 0 | 0 | 0 | 7 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 1 |
| 9 | 1 | 0 | 0 | 1 | 8 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| 10–15 | — | — | — | — | No usado | X | X | X | X | X | X | X | X |

### 2.2 Verificación de autocorrección (Estados 10 a 15)

| Estado no usado | Siguiente estado | Comportamiento |
| :---: | :---: | :--- |
| 10 (1010) | 1 (0001) | Entra directo a la secuencia válida en 1 pulso. |
| 11 (1011) | 10 (1010) → 1 | Regresa a la secuencia válida en 2 pulsos. |
| 12 (1100) | 7 (0111) | Entra directo a la secuencia válida en 1 pulso. |
| 13 (1101) | 12 (1100) → 7 | Regresa a la secuencia válida en 2 pulsos. |
| 14 (1110) | 5 (0101) | Entra directo a la secuencia válida en 1 pulso. |
| 15 (1111) | 14 (1110) → 5 | Regresa a la secuencia válida en 2 pulsos. |

---

## 3. Ecuaciones booleanas

### 3.1 Contador descendente (Flip-Flops D)

- $$D_0 = \overline{Q_0}$$
- $$D_1 = Q_1 Q_0 + \overline{Q_1}\,\overline{Q_0}\,(Q_3 + Q_2)$$
- $$D_2 = Q_2(Q_1 + Q_0) + Q_3\,\overline{Q_1}\,\overline{Q_0}$$
- $$D_3 = \overline{Q_3}\,\overline{Q_2}\,\overline{Q_1}\,\overline{Q_0} + Q_3 Q_0$$

### 3.2 ALU (Multiplicador, conversor BCD y selector)

- **Productos parciales (Multiplicador 4×4):** $p_{ij} = A_i \cdot B_j$
- **Sumador completo:**
  - $S = X \oplus Y \oplus C_{in}$
  - $C_{out} = X \cdot Y + C_{in} \cdot (X \oplus Y)$
- **Corrección Binario a BCD:**
  - $K = x_3 + x_2 \cdot (x_1 + x_0)$
  - $T = X + 3K$
  - Primera etapa ($x_3 = 0$, $X = 0\,M_6\,M_5\,M_4$): $K_1 = M_6 \cdot (M_5 + M_4)$
- **Selector de operaciones (Multiplexores 2 a 1):**
  - $Y = \overline{C} \cdot I_0 + C \cdot I_1$
  - Primera selección (Suma / Resta): $Y_i = \overline{SEL\_SR} \cdot S_i + SEL\_SR \cdot R_i$
  - Segunda selección (Resultado / Multiplicación): $OP_i = \overline{SEL\_M} \cdot Y_i + SEL\_M \cdot M_i$
````[cite: 14, 15, 16, 17, 18, 19, 20, 21]
