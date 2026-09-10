<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Python Library Development — Learning Roadmap</h1>
<blockquote>
<p>Goal: Learn Python deeply enough to design and ship a professional-grade Python library (large-scale, performance-sensitive, well-architected).
Philosophy: <strong>Learn a concept → immediately apply it to your library.</strong> Don't binge theory then build later.</p>
</blockquote>
<hr>
<h2>How to Use This Roadmap</h2>
<ul>
<li>Each stage lists <strong>what to learn</strong> + <strong>primary resource</strong> + <strong>what to build with it</strong>.</li>
<li>Don't wait to "finish learning" before coding — start your project in Week 1.</li>
<li>Check off topics as you go. Re-read this file periodically and update it.</li>
</ul>
<hr>
<h2>Stage 1 — Python OOP Fundamentals</h2>
<p><strong>Learn:</strong></p>
<ul>
<li>[ ] Classes &amp; objects</li>
<li>[ ] Inheritance</li>
<li>[ ] Composition</li>
<li>[ ] Iterators &amp; Generators</li>
<li>[ ] Exceptions</li>
<li>[ ] Context managers</li>
<li>[ ] Decorators</li>
<li>[ ] Type hints</li>
<li>[ ] Modules &amp; packages</li>
<li>[ ] Data model / magic methods (<code>__init__</code>, <code>__repr__</code>, <code>__iter__</code>, etc.)</li>
</ul>
<p><strong>Resource:</strong> <a href="https://docs.python.org/3/">Official Python Docs</a></p>
<p><strong>Apply it:</strong> Build your first core classes (e.g. <code>Genome</code>, <code>Sector</code>, or whatever your domain objects are).</p>
<hr>
<h2>Stage 2 — Writing Idiomatic (Pythonic) Code</h2>
<p><strong>Learn:</strong></p>
<ul>
<li>[ ] Effective use of generators vs. lists</li>
<li>[ ] Error handling patterns</li>
<li>[ ] Robustness &amp; performance idioms</li>
<li>[ ] Python/C extension basics (advanced)</li>
</ul>
<p><strong>Resource:</strong> <em>Effective Python, 3rd Edition</em> — Brett Slatkin (<a href="https://effectivepython.com/">book site</a>)</p>
<p><strong>Apply it:</strong> Whenever you read a recommendation, immediately refactor your code with it.
Example: replace</p>
<pre><code class="language-python">features = genome.load_all_features()
</code></pre>
<p>with</p>
<pre><code class="language-python">for feature in genome.iter_features():
    ...
</code></pre>
<hr>
<h2>Stage 3 — Software Architecture</h2>
<p><strong>Learn:</strong></p>
<ul>
<li>[ ] Encapsulation &amp; abstraction</li>
<li>[ ] Layering</li>
<li>[ ] Dependency inversion</li>
<li>[ ] Domain models</li>
<li>[ ] Repository pattern</li>
<li>[ ] Unit of Work pattern</li>
<li>[ ] Testing strategy</li>
<li>[ ] Package architecture</li>
</ul>
<p><strong>Resource:</strong> <em>Architecture Patterns with Python</em> — Harry Percival &amp; Bob Gregory (<a href="https://www.cosmicpython.com/">free online</a>)</p>
<p><strong>Apply it:</strong> Design your package layout, e.g.:</p>
<pre><code>yourlibrary/
├── core/
├── model/
├── layout/
├── tracks/
├── links/
├── rules/
├── render/
├── io/
└── interactive/
</code></pre>
<p>Ask constantly: <em>"Should this module know about that one?"</em> — if no, decouple it.</p>
<hr>
<h2>Stage 4 — Algorithms &amp; Data Structures</h2>
<p><strong>Learn (basics):</strong></p>
<ul>
<li>[ ] Arrays, stacks, queues</li>
<li>[ ] Hash tables</li>
<li>[ ] Trees &amp; graphs</li>
<li>[ ] Sorting &amp; searching</li>
</ul>
<p><strong>Learn (project-specific, high priority):</strong></p>
<ul>
<li>[ ] Interval trees</li>
<li>[ ] Spatial indexing</li>
<li>[ ] Range queries</li>
<li>[ ] Nearest-neighbor search</li>
<li>[ ] Clustering</li>
<li>[ ] Graph algorithms</li>
<li>[ ] Collision detection</li>
<li>[ ] Computational geometry basics</li>
</ul>
<p><strong>Why it matters:</strong> Real libraries need to handle scale — e.g. querying millions of records efficiently, not brute-force looping.</p>
<hr>
<h2>Stage 5 — NumPy &amp; Memory Management</h2>
<p><strong>Learn:</strong></p>
<ul>
<li>[ ] <code>ndarray</code> fundamentals</li>
<li>[ ] <code>dtype</code>, <code>shape</code></li>
<li>[ ] Broadcasting &amp; vectorization</li>
<li>[ ] Views vs. copies (<strong>critical</strong>)</li>
<li>[ ] Strides &amp; memory layout</li>
<li>[ ] Boolean indexing</li>
</ul>
<p><strong>Resource:</strong> <a href="https://numpy.org/doc/">NumPy Documentation</a></p>
<p><strong>Why it matters:</strong> Avoid accidental memory blowups:</p>
<pre><code class="language-python">a = data.copy()
b = a.copy()
c = b.copy()
# 10GB dataset → 30GB+ RAM usage
</code></pre>
<hr>
<h2>Stage 6 — Performance Engineering</h2>
<p><strong>Learn:</strong></p>
<ul>
<li>[ ] <code>cProfile</code> &amp; profiling workflow</li>
<li>[ ] Memory profiling</li>
<li>[ ] Benchmarking</li>
<li>[ ] I/O profiling</li>
<li>[ ] Caching strategies</li>
<li>[ ] Lazy evaluation</li>
<li>[ ] Parallel processing basics</li>
</ul>
<p><strong>Then explore:</strong> Numba, Dask, Zarr, HDF5</p>
<p><strong>Principle:</strong> <em>Measure, don't guess.</em> Profile before you optimize.</p>
<p><strong>Target architecture pattern:</strong></p>
<pre><code>Huge dataset → lazy access → chunking → only requested region → aggregation → render
</code></pre>
<hr>
<h2>Stage 7 — Scientific / Large-Data Architecture</h2>
<p><strong>Learn:</strong></p>
<ul>
<li>[ ] Zarr — chunked, cloud-scale, multiscale data</li>
<li>[ ] HDF5 — large scientific arrays, hierarchical datasets</li>
<li>[ ] Xarray — labeled multidimensional arrays</li>
<li>[ ] Dask — out-of-memory &amp; parallel computation</li>
</ul>
<p>Use these once your library needs to handle datasets larger than RAM.</p>
<hr>
<h2>Stage 8 — Testing</h2>
<p><strong>Learn:</strong></p>
<ul>
<li>[ ] <code>pytest</code> basics &amp; fixtures</li>
<li>[ ] Parametrized tests</li>
<li>[ ] <code>Hypothesis</code> — property-based testing</li>
</ul>
<p><strong>Resource:</strong> <a href="https://docs.pytest.org/">pytest documentation</a></p>
<p><strong>Apply it:</strong> Write tests as you build, not after v1.0:</p>
<pre><code>test_coordinate_conversion()
test_data_indexing()
test_rendering_geometry()
test_rule_engine()
</code></pre>
<hr>
<h2>Stage 9 — Packaging &amp; Distribution</h2>
<p><strong>Learn:</strong></p>
<ul>
<li>[ ] <code>pyproject.toml</code></li>
<li>[ ] <code>src</code> layout</li>
<li>[ ] Editable installs</li>
<li>[ ] Dependencies &amp; optional dependencies</li>
<li>[ ] Wheels &amp; sdist</li>
<li>[ ] PyPI / TestPyPI</li>
<li>[ ] Versioning</li>
<li>[ ] Basic CI/CD</li>
</ul>
<p><strong>Resource:</strong> <a href="https://packaging.python.org/">Python Packaging User Guide</a> → follow the <a href="https://packaging.python.org/en/latest/tutorials/packaging-projects/">Packaging Python Projects tutorial</a></p>
<p><strong>Apply it:</strong> Ship <code>v0.1</code> to TestPyPI as soon as something works end-to-end.</p>
<hr>
<h2>Stage 10 — Computational Geometry (if your library is visual/spatial)</h2>
<p><strong>Learn:</strong></p>
<ul>
<li>[ ] Polar &amp; Cartesian coordinate transforms</li>
<li>[ ] Bezier curves</li>
<li>[ ] Arc geometry</li>
<li>[ ] Intersection detection</li>
<li>[ ] Path generation</li>
</ul>
<p><strong>Resource:</strong> SciPy + general computational geometry references</p>
<p><strong>Apply it:</strong> Coordinate pipelines like:</p>
<pre><code>Domain coordinate → angular coordinate → (x, y) → renderable geometry
</code></pre>
<hr>
<h2>Stage 11 — Rendering (if applicable)</h2>
<p><strong>Learn:</strong></p>
<ul>
<li>[ ] Matplotlib internals: transforms, artists, paths, patches, backends</li>
<li>[ ] SVG structure: <code>path</code>, <code>circle</code>, <code>line</code>, <code>group</code>, <code>transform</code>, <code>clipPath</code></li>
</ul>
<p>Useful if your library produces visual output (plots, diagrams, custom graphics).</p>
<hr>
<h2>Suggested Timeline</h2>

Month | Focus
-- | --
1 | OOP, composition, generators/iterators
2 | Effective Python, NumPy, memory management, profiling
3 | Software architecture, design patterns, testing
4 | Algorithms, computational geometry, spatial indexing
5 | Rendering internals (Matplotlib/SVG) if visual library
6 | Zarr, HDF5, Dask, lazy loading, large-data handling


<hr>
<h2>Notes / Personal Progress Log</h2>
<p><em>(Use this section to track your own progress — update as you go)</em></p>
<ul>
<li>[ ] Stage 1 complete</li>
<li>[ ] Stage 2 complete</li>
<li>[ ] Stage 3 complete</li>
<li>[ ] Stage 4 complete</li>
<li>[ ] Stage 5 complete</li>
<li>[ ] Stage 6 complete</li>
<li>[ ] Stage 7 complete</li>
<li>[ ] Stage 8 complete</li>
<li>[ ] Stage 9 complete</li>
<li>[ ] First <code>v0.1</code> shipped to TestPyPI: ____________</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Python Library Development — Learning Roadmap

> Goal: Learn Python deeply enough to design and ship a professional-grade Python library (large-scale, performance-sensitive, well-architected).
> Philosophy: **Learn a concept → immediately apply it to your library.** Don't binge theory then build later.

---

## How to Use This Roadmap

- Each stage lists **what to learn** + **primary resource** + **what to build with it**.
- Don't wait to "finish learning" before coding — start your project in Week 1.
- Check off topics as you go. Re-read this file periodically and update it.

---

## Stage 1 — Python OOP Fundamentals

**Learn:**
- [ ] Classes & objects
- [ ] Inheritance
- [ ] Composition
- [ ] Iterators & Generators
- [ ] Exceptions
- [ ] Context managers
- [ ] Decorators
- [ ] Type hints
- [ ] Modules & packages
- [ ] Data model / magic methods (`__init__`, `__repr__`, `__iter__`, etc.)

**Resource:** [[Official Python Docs](https://docs.python.org/3/)](https://docs.python.org/3/)

**Apply it:** Build your first core classes (e.g. `Genome`, `Sector`, or whatever your domain objects are).

---

## Stage 2 — Writing Idiomatic (Pythonic) Code

**Learn:**
- [ ] Effective use of generators vs. lists
- [ ] Error handling patterns
- [ ] Robustness & performance idioms
- [ ] Python/C extension basics (advanced)

**Resource:** *Effective Python, 3rd Edition* — Brett Slatkin ([[book site](https://effectivepython.com/)](https://effectivepython.com/))

**Apply it:** Whenever you read a recommendation, immediately refactor your code with it.
Example: replace
```python
features = genome.load_all_features()
```
with
```python
for feature in genome.iter_features():
    ...
```

---

## Stage 3 — Software Architecture

**Learn:**
- [ ] Encapsulation & abstraction
- [ ] Layering
- [ ] Dependency inversion
- [ ] Domain models
- [ ] Repository pattern
- [ ] Unit of Work pattern
- [ ] Testing strategy
- [ ] Package architecture

**Resource:** *Architecture Patterns with Python* — Harry Percival & Bob Gregory ([[free online](https://www.cosmicpython.com/)](https://www.cosmicpython.com/))

**Apply it:** Design your package layout, e.g.:
```
yourlibrary/
├── core/
├── model/
├── layout/
├── tracks/
├── links/
├── rules/
├── render/
├── io/
└── interactive/
```
Ask constantly: *"Should this module know about that one?"* — if no, decouple it.

---

## Stage 4 — Algorithms & Data Structures

**Learn (basics):**
- [ ] Arrays, stacks, queues
- [ ] Hash tables
- [ ] Trees & graphs
- [ ] Sorting & searching

**Learn (project-specific, high priority):**
- [ ] Interval trees
- [ ] Spatial indexing
- [ ] Range queries
- [ ] Nearest-neighbor search
- [ ] Clustering
- [ ] Graph algorithms
- [ ] Collision detection
- [ ] Computational geometry basics

**Why it matters:** Real libraries need to handle scale — e.g. querying millions of records efficiently, not brute-force looping.

---

## Stage 5 — NumPy & Memory Management

**Learn:**
- [ ] `ndarray` fundamentals
- [ ] `dtype`, `shape`
- [ ] Broadcasting & vectorization
- [ ] Views vs. copies (**critical**)
- [ ] Strides & memory layout
- [ ] Boolean indexing

**Resource:** [[NumPy Documentation](https://numpy.org/doc/)](https://numpy.org/doc/)

**Why it matters:** Avoid accidental memory blowups:
```python
a = data.copy()
b = a.copy()
c = b.copy()
# 10GB dataset → 30GB+ RAM usage
```

---

## Stage 6 — Performance Engineering

**Learn:**
- [ ] `cProfile` & profiling workflow
- [ ] Memory profiling
- [ ] Benchmarking
- [ ] I/O profiling
- [ ] Caching strategies
- [ ] Lazy evaluation
- [ ] Parallel processing basics

**Then explore:** Numba, Dask, Zarr, HDF5

**Principle:** *Measure, don't guess.* Profile before you optimize.

**Target architecture pattern:**
```
Huge dataset → lazy access → chunking → only requested region → aggregation → render
```

---

## Stage 7 — Scientific / Large-Data Architecture

**Learn:**
- [ ] Zarr — chunked, cloud-scale, multiscale data
- [ ] HDF5 — large scientific arrays, hierarchical datasets
- [ ] Xarray — labeled multidimensional arrays
- [ ] Dask — out-of-memory & parallel computation

Use these once your library needs to handle datasets larger than RAM.

---

## Stage 8 — Testing

**Learn:**
- [ ] `pytest` basics & fixtures
- [ ] Parametrized tests
- [ ] `Hypothesis` — property-based testing

**Resource:** [[pytest documentation](https://docs.pytest.org/)](https://docs.pytest.org/)

**Apply it:** Write tests as you build, not after v1.0:
```
test_coordinate_conversion()
test_data_indexing()
test_rendering_geometry()
test_rule_engine()
```

---

## Stage 9 — Packaging & Distribution

**Learn:**
- [ ] `pyproject.toml`
- [ ] `src` layout
- [ ] Editable installs
- [ ] Dependencies & optional dependencies
- [ ] Wheels & sdist
- [ ] PyPI / TestPyPI
- [ ] Versioning
- [ ] Basic CI/CD

**Resource:** [[Python Packaging User Guide](https://packaging.python.org/)](https://packaging.python.org/) → follow the [[Packaging Python Projects tutorial](https://packaging.python.org/en/latest/tutorials/packaging-projects/)](https://packaging.python.org/en/latest/tutorials/packaging-projects/)

**Apply it:** Ship `v0.1` to TestPyPI as soon as something works end-to-end.

---

## Stage 10 — Computational Geometry (if your library is visual/spatial)

**Learn:**
- [ ] Polar & Cartesian coordinate transforms
- [ ] Bezier curves
- [ ] Arc geometry
- [ ] Intersection detection
- [ ] Path generation

**Resource:** SciPy + general computational geometry references

**Apply it:** Coordinate pipelines like:
```
Domain coordinate → angular coordinate → (x, y) → renderable geometry
```

---

## Stage 11 — Rendering (if applicable)

**Learn:**
- [ ] Matplotlib internals: transforms, artists, paths, patches, backends
- [ ] SVG structure: `path`, `circle`, `line`, `group`, `transform`, `clipPath`

Useful if your library produces visual output (plots, diagrams, custom graphics).

---

## Suggested Timeline

| Month | Focus |
|---|---|
| 1 | OOP, composition, generators/iterators |
| 2 | Effective Python, NumPy, memory management, profiling |
| 3 | Software architecture, design patterns, testing |
| 4 | Algorithms, computational geometry, spatial indexing |
| 5 | Rendering internals (Matplotlib/SVG) if visual library |
| 6 | Zarr, HDF5, Dask, lazy loading, large-data handling |

**Rule: Start building in Month 1. Don't wait.**

---

## Quick-Reference Resource Table

| Topic | Resource |
|---|---|
| Python/OOP | [[Official Python Docs](https://docs.python.org/3/)](https://docs.python.org/3/) |
| Pythonic coding | *Effective Python*, 3rd Ed. |
| Architecture | *Architecture Patterns with Python* |
| Packaging | [[Python Packaging User Guide](https://packaging.python.org/)](https://packaging.python.org/) |
| NumPy | [[NumPy Docs](https://numpy.org/doc/)](https://numpy.org/doc/) |
| Testing | [[pytest Docs](https://docs.pytest.org/)](https://docs.pytest.org/) |
| Large/scientific data | Zarr + HDF5 + Xarray docs |
| Performance | Python profiling docs + Numba docs |
| Geometry | SciPy + computational geometry resources |
| Rendering | Matplotlib internals + SVG spec |

---

## YouTube Channels (Python-focused only)

1. **[[Corey Schafer](https://www.youtube.com/@coreyms)](https://www.youtube.com/@coreyms)** — Python fundamentals: OOP, decorators, modules, testing, Git. Start here if fundamentals feel shaky. ⭐⭐⭐⭐⭐
2. **[[ArjanCodes](https://www.youtube.com/@ArjanCodes)](https://www.youtube.com/@ArjanCodes)** — Architecture, composition, SOLID, dependency injection, clean/Pythonic design. Your "how to design the library" channel. ⭐⭐⭐⭐⭐
3. **[[mCoding](https://www.youtube.com/@mCoding)](https://www.youtube.com/@mCoding)** — Python internals, memory, performance, generators/iterators at depth. ⭐⭐⭐⭐⭐
4. **[[Real Python](https://www.youtube.com/@realpython)](https://www.youtube.com/@realpython)** — Packaging, testing, professional workflows, PyPI publishing. ⭐⭐⭐⭐
5. **[[freeCodeCamp](https://www.youtube.com/@freecodecamp)](https://www.youtube.com/@freecodecamp)** — Long-form full courses (Python, data structures, algorithms). Use to fill gaps only. ⭐⭐⭐⭐

**If you only pick 3:** Corey Schafer → ArjanCodes → mCoding

---

## Learn → Build Mapping (core habit)

| Learn this | Build this |
|---|---|
| OOP | Core domain classes |
| Composition | Separated Layout/Renderer/IO modules |
| Generators | `iter_*()` style lazy accessors |
| Algorithms / spatial indexing | Query/indexing logic for your data |
| Geometry | Coordinate transform pipeline |
| Profiling | Optimize your slowest operation |
| Zarr/Dask | Lazy, chunked data access layer |
| Testing | Test suite alongside every module |
| Packaging | `pip install` your own library (v0.1) |

---

## Notes / Personal Progress Log
_(Use this section to track your own progress — update as you go)_

- [ ] Stage 1 complete
- [ ] Stage 2 complete
- [ ] Stage 3 complete
- [ ] Stage 4 complete
- [ ] Stage 5 complete
- [ ] Stage 6 complete
- [ ] Stage 7 complete
- [ ] Stage 8 complete
- [ ] Stage 9 complete
- [ ] First `v0.1` shipped to TestPyPI: ____________
