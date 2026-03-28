## Reference Manual

1. **The Environment**

    ```latex
    \begin{mohelper}[options]
        ...
    \end{mohelper}
    ```
    Wraps a `tikzpicture`. You can pass standard TikZ options like `[scale=0.8]`.

---

2. **Defining Orbitals**

    ```latex
    \degenerate{energy}{label_1/spin_1, label_2/spin_2, ...}{side}
    ```
    The `\degenerate` command is your Swiss Army knife. It automatically calculates the centering for multiple orbitals.
    | Parameter | Describtion                           | Example               |
    |-----------|---------------------------------------|-----------------------|
    | `#1`      | **Y-Level** (Energy)                      | `-2.5`                  |
    | `#2`      | **Label/Spin Array** (Format: `label_1/spin_1, label_2/spin_2, ...`) |`a1/pair, b1/up, b2/empty` (separate entries with comma)|
    | `#3`      | **Placement**                             | `left`, `middle` or `right` |

    **Supported Spins:** `up`, `down`, `pair` (any other value will result in an empty orbital)

    ---

    ```latex
    \orbital{x}{y}{label}{spin}
    ```
    The `\orbital` manually draws a single orbital at the specified coordinates. For standard orbital diagrams it should not be necessary to use this macro. Only use `\degenerate`.

    | Parameter | Describtion                           | Example               |
    |-----------|---------------------------------------|-----------------------|
    | `#1`      | **x** coordinate| `4.2`|
    | `#2`      | **y** coordinate (Energy)| `2.0`                  |
    | `#2`      | **Label**| `1s`|
    | `#4`      | **Spin**| `up`, `down`, `pair` (any other value will result in an empty orbital) |


---

3. **Connectring Orbitals**

    ```latex
    \connectorbital{left-E}{left-deg}{right-E}{right-deg}{side}
    ```

    | Parameter | Describtion                           | Example               |
    |-----------|---------------------------------------|-----------------------|
    | `#1`      | **Y-Level** (Energy) of the **left** orbital| `-5.3`|
    | `#2`      | **Degeneration** of the **left** orbital |`2`|
    | `#3`      | **Y-Level** (Energy) of the **right** orbital| `2.5`|
    | `#4`      | **Degeneration** of the **right** orbital |`3`|
    | `#5`      | **Placement** of the connection line| `left` or `right` |

    * By specifying a side (`left` or `right`) in `#5` the connection line is drawn between either
        * |`#5`|connection type|
          |----|---------------|
          |`left`|left AOs and MOs|
          |`right`|MOs and right AOs|

---

4. **Customization**

    You can tweak the look for each diagram by redefining these values:
    * `\def\columndistance{value}`: Space between the AO und MO columns.
    * `\def\diagrammode{compact}`: Switches to vertical stacking for degenerate orbitals (perfect for large systems).
    * `\def\electroncolor{color}`: Changes the electron color to a specified one. The redefining has to stand before the relevant orbital is created using `\degenerate`.

---

5. **Miscellaneous**

    ```latex
    \degeneratelabel{energy}{deg}{side}{align}{text}
    ```
    Draws a label for a group of degenerated orbitals. This is an alternate macro if the label is not specified in `\degenerate`. Furthermore, the label is intended to be describing all degenerated orbitals of concern. Here, you can specify the text position, very helpful if you want the label next to the degenerated orbitals (see param `#4`).
    | Parameter | Describtion                                                   | Example               |
    |-----------|---------------------------------------------------------------|-----------------------|
    | `#1`      | **Y-Level Array** (Energy) of the orbital | `1.0`           |
    | `#2`      | **Degeneration** of the orbital |`3`|
    | `#3`      | **Placement** (column) of the external label, in the diagram | `left` (left AO),`middle` (MO) or `right` (right AO)    |
    | `#4`      | **Text Position**           | `left`, `right`, `bottom` or `top`|
    | `#5`      | **Label text**                             |`$a_{1g}$`,`$t_{2g}$` ($a_{1g}$, $t_{2g}$)|

    ---

    ```latex
    \addenergyscale{offset}
    ```
    Adds an energy scale. `offset` (number) specifies the additional horizontal offset from the diagram. As a default, just set it to `0`.

    > This macro has to be executed after each orbital is drawn. Otherwise the scale's size and position will be calculated incorrect.

    ---

    ```latex
    \addlabel{label1, label2, label3}{offset}
    ```
    Gives all three columns a label (left AOs, MOs, right AOs). `offset` (number) specifies the additional vertical offset from the diagram. As a default, just set it to `0`.

    > This macro has to be executed after each orbital is drawn. Otherwise the vertical position will be calculated incorrect.

    ---

    ```latex
    \showenergydifference{leftenergy, rightenergy}{side}{offset}{text}
    ```
    Draws a double-sided red arrow pointing out an energy difference. `offset` (number) specifies an additional horizontal offset. As a default, just set it to `0` which will center it.
    | Parameter | Describtion                                                   | Example               |
    |-----------|---------------------------------------------------------------|-----------------------|
    | `#1`      | **Y-Level Array** (Energy) of the **left** & **right** orbital (Format: `leftenergy, rightenergy`) | `-2.5, 3.0`           |
    | `#2`      | **Placement** of the connection line                          | `left`, `middle` or `right`     |
    | `#3`      | **Horizontal offset**, moves the arrow along x-axis           | `0`                   |
    | `#4`      | **Label** of the **left** orbital                             |`bonding energy`, `$\Delta_O$` ($\Delta_O$)|