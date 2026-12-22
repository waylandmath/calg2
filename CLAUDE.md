# College Algebra 2 study site: instructions for Claude

Live site: https://waylandmath.github.io/calg2/ (GitHub Pages from `main`, root).
Built from the shared engine at https://github.com/waylandmath/study-engine. Read that repo's
CLAUDE.md for the workflow, the problem type contract and the build/test commands.

- Webmaster: Mr. Hopps (Mike). Co-teachers: Coughlin and Ms. Grant. Only the webmaster pushes.
- `course.json` holds the title, footer, units, weights (`pts`), groups and which documents each unit came from.
- `index.html`, `katex/`, `fonts/` and `ENGINE_VERSION` are build output. Don't edit them by hand;
  run `python3 <study-engine>/tools/build.py <this repo>`.
- Push only when Mike says so.

## Course conventions (from Mike)
- Students are grade-level sophomores; they use TI-84 calculators.
- Vertex and point-slope forms keep y alone: y = a(x − h)² + k and y = m(x − h) + k.
- Interval notation for domain/range (single intervals, no unions) and for quadratic and polynomial
  inequalities (unions allowed). Linear inequalities get both the inequality and the interval.
- Vertical changes are "taller/shorter" when a > 0, "stretched/shrunk" when a flip is involved.
- Graphing problems: intercepts and vertices are whole numbers (no fractional y-intercepts),
  even when a stretch factor like 1/4 is a fraction.
- Quadratics: real roots only. "Solve by factoring" never uses pure x² = c (that is square-rooting).
- Function or not: no equations of sideways parabolas or sideways V's (their graphs are fine);
  circle equations are in.
- Weights for Units 1 and 3 are estimates (no point values on those tests). Reweight everything from
  the midyear exam when it exists.
