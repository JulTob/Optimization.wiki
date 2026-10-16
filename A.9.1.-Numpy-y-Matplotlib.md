```python
# utils.py — funciones auxiliares simples
import numpy as np
import matplotlib.pyplot as plt




# Intención: trazar región factible 2D para PL con desigualdades Ax <= b, x >= 0




def PlotFeasible(ax, A, b, xlim=(0,6), ylim=(0,6), grid=True):
    x1 = np.linspace(xlim[0], xlim[1], 400)
    ax.set_xlim(*xlim); ax.set_ylim(*ylim)
    for i, (a1, a2) in enumerate(A):
    # a1*x1 + a2*x2 <= b_i ⇒ x2 <= (b_i - a1*x1)/a2 si a2!=0; si a2=0 se traza vertical
        if abs(a2) > 1e-12:
            x2 = (b[i] - a1*x1)/a2
            ax.plot(x1, x2, linewidth=1)
        else:
            x_vert = b[i]/a1
            ax.axvline(x_vert, linewidth=1)
    ax.axhline(0, linewidth=1); ax.axvline(0, linewidth=1)
    if grid: ax.grid(True, alpha=0.3)
    ax.set_xlabel("variable-1"); ax.set_ylabel("variable-2")




# Intención: dibujar family-line de niveles para Z = c1*x1 + c2*x2




def PlotIsoLines(ax, c, levels, xlim=(0,6)):
    c1, c2 = c
    x1 = np.linspace(xlim[0], xlim[1], 200)
    for L in levels:
        if abs(c2) > 1e-12:
            x2 = (L - c1*x1)/c2
            ax.plot(x1, x2, linestyle='--', alpha=0.6)
```