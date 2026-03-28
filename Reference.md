## Reference Manual

1. **The Environment**

    `\begin{mohelper}[options] ... \end{mohelper}`
    Wraps a `tikzpicture`. You can pass standard TikZ options like `[scale=0.8]`.
2. **Defining Orbitals**

    The `\degenerate` command is your Swiss Army knife. It automatically calculates the centering for multiple orbitals.
    | Parameter | Describtion                           | Example               |
    |-----------|---------------------------------------|-----------------------|
    | `#1`      | **Y-Level** (Energy)                      | `-2.5`                  |
    | `#2`      | **Label/Spin Array** (Format: `label/spin`) |`a1/pair, b1/up, b2/empty` (separate entries with comma)|
    | `#3`      | **Placement**                             | `left`, `middle` or `right` |

    **Supported Spins:** `up`, `down`, `pair` (any other value will result in an empty orbital)
3. **Connectring Orbitals**

    `\connectorbital{left-E}{left-deg}{right-E}{right-deg}{side}`

    | Parameter | Describtion                           | Example               |
    |-----------|---------------------------------------|-----------------------|
    | `#1`      | **Y-Level** (Energy) of the **left** orbital| `-2.5`|
    | `#2`      | **Degeneration** of the **left** orbital |`3`|
    | `#3`      | **Y-Level** (Energy) of the **right** orbital| `-2.5`|
    | `#4`      | **Degeneration** of the **left** orbital |`3`|
    | `#5`      | **Placement** of the connection line| `left` or `right` |

    * By specifying a side (`left` or `right`) in `#5` the connection line is drawn between either
        * |`#5`|connection type|
          |----|---------------|
          |`left`|left atomic orbitals and molecular orbitals|
          |`right`|molecular orbitals and right atomic orbitals|
4. **Customization**

    You can tweak the look for each diagram by redefining these values:
    * `\def\columndistance{value}`: Space between the AO und MO columns.
    * `\def\diagrammode{compact}`: Switches to vertical stacking for degenerate orbitals (perfect for large systems).
    * `\def\electroncolor{color}`: Changes the electron color to a specified one. The redefining has to stand before the relevant orbital is created using `\degenerate`.
5. **Miscellaneous**

    `\addenergyscale{offset}`: Add an energy scale. `offset` (number) specifies the additional horizontal offset from the diagram. As a default, just set it to `0`.

        > This macro has to be executed after each orbital is drawn. Otherwise the scale's size and position will be calculated incorrect.

    ---

    `\addlabel{label1, label2, label3}{offset}`: Give all three columns a label (left AOs, MOs, right AOs). `offset` (number) specifies the additional vertical offset from the diagram. As a default, just set it to `0`.

        > This macro has to be executed after each orbital is drawn. Otherwise the vertical position will be calculated incorrect.

    ---

    `\showenergydifference{left-E,right-E}{side}{offset}{text}`: Give all three columns a label (left AOs, MOs, right AOs). `offset` (number) specifies the additional vertical offset from the diagram. As a default, just set it to `0`.
    * | Parameter | Describtion                                                   | Example               |
      |-----------|---------------------------------------------------------------|-----------------------|
      | `#1`      | **Y-Level Array** (Energy) of the **left** & **right** orbital (Format: `leftenergy,rightenergy`) | `-2.5, 3.0`           |
      | `#2`      | **Placement** of the connection line                          | `left`,`middle` or `right`     |
      | `#3`      | **Horizontal offset**, moves the arrow along x-axis           | `0`                   |
      | `#4`      | **Label** of the **left** orbital                             |`bonding energy`,<br>`$\Delta_O$`|