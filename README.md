# Specification Map

A reasoning map of an adversarial inquiry into **how biological form, size and
regeneration are specified** — and, more precisely, into where the thing that
stores a dimension turned out not to be.

**One page, no build step, no dependencies.** `site/index.html` is the whole
site: hand-authored HTML with inline SVG, laid out by a small script at load
time. Fonts come from Google Fonts; remove that one `<link>` and the page falls
back to system faces and still works.

## What the map says

The search swept every level of the organism looking for a stored dimension. It
found **executors at every level and a surveyor at none**: no mechanism
represents a tissue's dimension or compares the achieved value against it.

**But the dimension is not unspecified, and the first version of this page said
otherwise.** It carried the exhaustion account alone — a dimension is what a
process leaves behind when it stops, and it stops by running out. That explains
**maintenance** and not **origination**: it says why a value returns, not why
*that* value. The source corrected itself, and the corrected claim is that the
dimension is **implied by the material and binding properties of the proteins
that build and restrain the tissue, and those are sequence-encoded**. The
homeostats store no number; the numbers are implicit in the molecules.

Three structural claims carry the **maintenance** half, and all three still
survive on the current page:

- **Exhaustion is not comparison.** A budget ends a process by being empty, not
  by being checked against zero. There is no register, no reader, no comparator.
- **A dimension is Σ(increment per event).** Each factor carries its own units
  and is individually ignorant of the product, which is why no single factor is
  a dial for the result.
- **Window and gate are separable.** The developmental window and the
  build-or-scar gate are different objects with different costs — one is guarded
  hard, the other can be set deliberately in adult tissue.

## What the page gained

The map now runs the **whole descent and terminates**: **59 nodes across 8
levels**, ending at a physical constant (the Bohr radius) rather than at another
relocation — which closes the recursion instead of moving it. Four sections were
added beyond the map and the elimination sequence:

- **The current model** — the corrected account above, stated as the claim rather
  than as a conclusion reached.
- **The intervention ladder** — what each class of change actually buys, with its
  durability: single-factor pushes, pharmacological and genetic terminator
  removal, imposition of a total, and selection.
- **The target class** — the ~10 latent-complex anchors the search narrowed to,
  reached by three successive refutations rather than by accumulation.
- **Three error classes** — the inquiry's own failure modes, kept because the
  source treats its errors as results.

## How to read it

| axis | meaning |
|---|---|
| vertical | the biological level an object actually lives at — external operator, organism, organ, tissue, cell, subcellular, molecular, **atom** |
| horizontal | the order the inquiry went in |
| dashed edge | a correction rather than a step |

Node colour is status: **eliminated**, **corrected**, **survives**, **open**.
Click any node, or any row in the elimination sequence, for the question that was
asked, what answered it, and whether the claim held.

Most eliminations were **level errors** — a question asked at the wrong level of
description, which is why the vertical axis is the one that carries the argument.

## What "survives" means, and what it does not

Statuses reflect the source document's own evidence bar. **`survives` means a
claim withstood attempts to eliminate it, not that it is proven.** Several nodes
are marked `open` precisely because the evidence is one result, one model
organism, or one lineage. The product architecture in particular fits the cases
it was built from, and insect imaginal discs are a live counterexample: given
roughly twenty extra hours of growth they come out the same size.

Built from a **~145,000-word** adversarial synthesis held outside this
repository. **That figure is the source's own and moves with every revision** —
it was ~91,000 when this page was first built, and the source is revised **in
place** rather than appended to, so any local reading of it goes stale.

## Layout

```
site/index.html   the whole page — CSS tokens, node data (N), edges (E), layout script
site/.nojekyll    serve the bytes as committed; no Jekyll rewriting
.github/workflows/pages.yml
```

The page follows the viewer's theme: tokens are defined for light on `:root`,
redefined under `prefers-color-scheme: dark`, and again under
`[data-theme="dark"]` so an explicit choice wins either way.

## Deploying

Pushing to `main` with a change under `site/` deploys. Pages has to be switched
to workflow mode once:

```
gh api -X POST repos/<owner>/<repo>/pages -f build_type=workflow
```

The workflow is **two jobs**, `build` and `deploy`, and the `needs:` between
them is load-bearing rather than tidy. A single job that uploads the Pages
artifact and then immediately queries for it is a race: the query can return
before the upload is visible, and `deploy-pages` reports *"No artifacts named
github-pages were found"* while the upload step above it says *"successfully
finalized"*.

**This repository's first deploy failed exactly that way, and the cause was
originally recorded wrongly** — as Pages not yet being in workflow mode. The
sibling repository, with Pages enabled for weeks, hit the identical error twice
in a row with GitHub reporting all systems operational, which ruled that
explanation out. The job boundary is the fix, and it is GitHub's documented
shape.

## Licence

Not yet chosen. The code and the prose may want different ones — a permissive
licence for the page, something like CC BY for the research content. Until this
says otherwise, no licence is granted.
