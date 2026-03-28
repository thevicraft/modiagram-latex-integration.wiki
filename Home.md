# mohelper 🧪 – Enhanced MO Diagrams for LaTeX


Stop fighting with pure TikZ. mohelper is a LaTeX package designed to create professional Molecular Orbital (MO) diagrams with minimal code. It handles the positioning, electron population, and dashed connection lines automatically, so you can focus on the chemistry, not the coordinates.

## 🚀 Quick Start

See [here](https://github.com/thevicraft/modiagram-latex-integration?tab=readme-ov-file#-how-to-use-in-latex).

### Basic Usage

The heart of the package is the `mohelper` environment. It follows a three-column logic: **Left (AO) | Middle (MO) | Right (AO)**.

```latex
\begin{mohelper}
    % Left Atom Orbitals
    \degenerate{0}{1s/pair}{left}
    
    % Molecular Orbitals
    \degenerate{-1.5}{$\sigma$/pair}{middle}
    \degenerate{1.5}{$\sigma^*$/empty}{middle}
    
    % Right Atom Orbitals
    \degenerate{0}{1s/pair}{right}
    
    % Connections
    \connectorbital{0}{1}{-1.5}{1}{left}
    \connectorbital{0}{1}{1.5}{1}{right}
\end{mohelper}
```

## 🛠 Commands Reference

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

## Example

```latex
\begin{figure}
    \centering
    \begin{mohelper}[scale=0.8] % scale it to 0.8 of original size to fit on page
        \def\columndistance{5.4} % set column distance to 5.4
        \def\diagrammode{normal} % draw in normal mode
        \degenerate{0}{/pair,/pair,3d/pair,/up,/up}{left}
        \degenerate{3}{4s/empty}{left}
        \degenerate{4.5}{/empty,4p/empty,/empty}{left}
        \def\electroncolor{brown} % change color for t2g
        \degenerate{0}{/pair,/pair,/pair}{middle}
        \def\electroncolor{black} % change color back for rest
        \degenerate{-4}{/pair}{middle}
        \degenerate{6}{/empty}{middle}
        \degenerate{-3}{/pair,/pair,/pair}{middle}
        \degenerate{6.5}{/empty,/empty,/empty}{middle}
        \degenerate{-2}{/pair,/pair}{middle}
        \def\electroncolor{brown} % change color for eg*
        \degenerate{1}{/up,/up}{middle}
        \def\electroncolor{black} % change color back for rest
        \degenerate{-1}{/pair,/pair,/pair,/pair,/pair,/pair}{right}
        \connectorbital{0}{5}{0}{3}{left}
        \connectorbital{0}{5}{-2}{2}{left}
        \connectorbital{0}{5}{1}{2}{left}
        \connectorbital{-2}{2}{-1}{6}{right}
        \connectorbital{1}{2}{-1}{6}{right}
        \connectorbital{3}{1}{-4}{1}{left}
        \connectorbital{3}{1}{6}{1}{left}
        \connectorbital{-4}{1}{-1}{6}{right}
        \connectorbital{6}{1}{-1}{6}{right}
        \connectorbital{4.5}{3}{-3}{3}{left}
        \connectorbital{4.5}{3}{6.5}{3}{left}
        \connectorbital{-3}{3}{-1}{6}{right}
        \connectorbital{6.5}{3}{-1}{6}{right}
        \addlabel{$Ni^{2+}$,,$6 \times H_2O$}{0} % draw labels
        \addenergyscale{0} % add the energy scale
        \showenergydifference{0,1}{middle}{1.5}{$\Delta_O$} % show ligand field splitting
    \end{mohelper}
    \caption{$[Ni(H_2O)_6]^{2+}$ complex}
    \label{fig:modiagram3}
\end{figure}
```
<img width="729" height="565" alt="image" src="https://github.com/user-attachments/assets/a72bff28-c31d-40f6-875d-271291bf2b7b" />

## 📝 License

This project is licensed under the **GPL v3 License** – feel free to use, modify, and share!