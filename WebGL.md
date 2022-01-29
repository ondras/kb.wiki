# Počty

## Normální kreslení

  - `gl.vertexAttribPointer(location, *3*, ...)` -> každé tři hodnoty v bufferu jsou vrchol
  - `gl.drawArrays(gl.TRIANGLES, 0, 6)` -> zpracovat 6 **vrcholů** = 18 hodnot z vertex bufferu = 2 trojúhelníky
  - `gl.drawElements(gl.TRIANGLES, 6, ...)` -> zpracovat 6 **vrcholů** = 6 hodnot z index bufferu
    - jedno číslo v index bufferu = jeden vrchol
    - délka index bufferu = délka vertex bufferu / nums_per_vertex
