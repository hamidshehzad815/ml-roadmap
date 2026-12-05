# Week 1 summary: Python, NumPy, Linear Algebra I (30 Nov – 5 Dec 2026)

## Review order (notebooks)
1. `01-python-scratch` → `ex1-python-warmups`, `ex2-dataset-class`
2. `02-numpy-scratch` → `ex3-vector-ops`, `ex4-matmul`
3. `ex5-broadcasting`, `ex6-masks`
4. `03-LinearAlgebra` → `ex7-LinearTrans`, `ex8-composition`
5. `notes/w1-d6.md` (independence, basis, linear maps)
6. `week1Revision`

## Key ideas, one line each
- **Vectorization:** NumPy runs loops in precompiled C, with no per-item type checks, so it's fast.
- **Broadcasting:** compare shapes from the right; each pair must be equal or 1. `(3,3)+(3,)` ✅ · `(2,3)+(2,)` ❌
- **Matrix = 2 arrows:** column 1 = where î (1,0) lands, column 2 = where ĵ (0,1) lands.
- **M·v** = v.x · (new î) + v.y · (new ĵ), adding x with x and y with y.
- **Composition:** in `A·B·v`, B acts first. Order matters: `A·B ≠ B·A`.
- **Linear map:** grid lines stay straight and evenly spaced, and the origin stays put.
- **Basis:** the smallest set of arrows that can reach everywhere, with nothing extra.

## Transformations for [[a, b], [c, d]]
| Effect | Matrix |
|---|---|
| Scale ×2 | [[2,0],[0,2]] |
| Stretch x only | [[3,0],[0,1]] |
| Reflect over the y-axis | [[-1,0],[0,1]] |
| Rotate 90° | [[0,-1],[1,0]] |
| Shear | [[1,1],[0,1]] |
| Flatten onto a line (singular) | [[1,2],[2,4]] |

## Self-test: 3/5
- ✅ Vectorization, matrix columns, AB ≠ BA (checked in Desmos)
- 🔁 Recheck on W2 Sunday: broadcasting vs reshape, span

## Lesson
Visuals first (3B1B + Desmos), with the book only for definitions.
When the math looks wrong, check the variable names first. My Desmos "identity rotates" bug was really the wrong matrix.
