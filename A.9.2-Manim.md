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

<img width="432" height="243" alt="image" src="https://github.com/user-attachments/assets/5ade88c3-8e79-4c40-b91d-db94c97c1103" />
