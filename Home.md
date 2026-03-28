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

See the Reference page: [here](https://github.com/thevicraft/modiagram-latex-integration/wiki/Reference)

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