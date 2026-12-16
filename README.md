# The sharp threshold for triangles or quadrilaterals

## Original statement

Every convex polytope of dimension at least five has a triangular or quadrilateral two-face. The threshold five is best possible.

## Source or original work

Gil Kalai answered the question of Perles and Shephard. The regular 120-cell gives sharpness.

## Definitions and assumptions

Use the same threshold for all real convex polytopes. A quadrilateral need only be combinatorially a square.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Cube-Simplex conjecture

https://web.archive.org/web/20241204174747id_/http://www.openproblemgarden.org/op/cube_simplex_conjecture

File SHA-256: 2332cae32d9036afed4f4921bd07adfdc79a2ebbc6d216bbe5185a416dd33aca

Open Problem Garden, node 778, discussion 1, sharp threshold for pairs

The 120-cell is a 4-polytope in which every 2-face is a pentagon (in fact every 3-face is a regular dodecahedron). Perles and Shephard asked whether there exist higher dimensional polytopes in which all 2-faces have at least 5 vertices. This question was answered in the negative by Kalai [K] who showed that every 5-polytope has a 2-face with at most 4 vertices. So, if we define $ f(k) $ to be the smallest integer $ d $ satisfying the above conjecture for $ k $, or $ \infty $ if none exists, then $ f(2) = 5 $.
