### Manim

```python
from manim import *
class Hello(Scene):
    def construct(self):
        self.play(Write(Text("Manim")))
        self.wait(5.5)
```
```python
%%manim -v WARNING -qm --renderer=cairo Hello
```
```python
!sudo apt-get install -y texlive-latex-extra texlive-fonts-extra texlive-pictures texlive-science texlive-latex-recommended
```