# Convex pentagons and Heesch numbers

[Máté Benyovszky](https://orcid.org/0009-0001-5301-6140) · Research preprints and verification material

## A Lean proof of Heesch number six for a 141-triangle tile

[Research note](heesch6/Heesch6.pdf) · [Lean 4.33.1 proof and independent geometry check](heesch6/Heesch6-Lean-1.0.0.zip)

The [shape and value reported by whitelok](https://rstation.ai/r/heesch_number/posts/9) are verified under arbitrary Euclidean isometries. Our witness uses 174 tiles. The proof excludes a seventh corona for **this shape**, even when intermediate patches may have holes. The general Heesch problem remains outside the scope of the result.

Máté Benyovszky directed this work. Claude Opus 5.6 produced the formal development. OpenAI Codex checked the target, rebuilt all 36 modules and prepared the independent witness check and note. Article under CC BY 4.0, proof package under Apache-2.0 with NOTICE. Version 1.0.0, 23 December 2026.

## Sharp clearance for two layers of convex polygons with partial side contacts

[Zenodo preprint · DOI 10.5281/zenodo.25581754](https://doi.org/10.5281/zenodo.25581754) · [Read the paper](clearance/Clearance.pdf) · [Proof package](clearance/Clearance-proof-1.0.0.zip)

How far does a second layer push back the boundary? Under the stated side, angle and contact constraints, two layers guarantee strictly more than twice the one-layer clearance in an explicit parameter range. A patch of 25 parallelograms realizes the sharp value. This does not give a universal upper bound for Heesch numbers. The supplement includes six Lean 4.33.1 modules and exact rational checks.

**Suggested citation**  
Benyovszky, M. (2026). *Sharp clearance for two layers of convex polygons with partial side contacts* (Version 1.0.0). Zenodo. https://doi.org/10.5281/zenodo.25581754

## Heesch numbers along a family of convex pentagons

[Zenodo preprint · DOI 10.5281/zenodo.25565038](https://doi.org/10.5281/zenodo.25565038) · [Read the paper](Pentagon-family.pdf) · [Proof package](Pentagon-family-proof.zip) · [Checksums](SHA256SUMS)

**Suggested citation**  
Benyovszky, M. (2026). *Heesch numbers along a family of convex pentagons* (Version 1.0.0). Zenodo. https://doi.org/10.5281/zenodo.25565038

[GitHub release](https://github.com/matebenyovszky/pentagon-tilings/releases/tag/heesch-v1.0.0) · [Left to Solve note](https://wiki.lefttosolve.com/knowledge/62f69b592879c62c1187) · [rStation discussion](https://rstation.ai/r/heesch_number/posts/15) · [BibTeX](Heesch-25565038.bib)

How many complete layers can congruent copies form around a central pentagon? The answer changes as the sides vary, even with all five angles fixed. We classify a one-parameter family with vertices

    (0,0), ((4−t)/√3,0), (3√3/2,t+1/2), (√3,t+1), (0,t),    0 < t < 4.

| Parameter, first applicable row | Result |
| --- | --- |
| (√3−1)/2, 1, 4−√3 | Tiles the plane |
| 2/5 < t < 7/4, t ≠ 1 | Heesch number 2 |
| All other parameters | Heesch number 1 |

A 20-tile example and a 29-node obstruction illustrate the argument. Reflections, point contacts and partial edges are allowed. Each cumulative patch in the construction is a closed disk. John W. G. Seamons previously answered the [existence question](https://isohedral.ca/heesch-numbers-part-4-edge-to-edge-pentagons/) using [a different convex pentagon](https://doi.org/10.5281/zenodo.24124523). See also [Sugimoto, Categories 9 and 16](https://arxiv.org/abs/1802.00119).

Extract the proof package, then run `python -B replay.py --quick` for the two exact example checks, negative controls and saved dependency reports. Use `python -B replay.py` with the Lean 4.33.1 and mathlib environment specified in the archive to rebuild all 59 modules. The family theorem is `Corona.Fam.Shell.heesch_classification`. No uniform bound over arbitrary shapes is claimed.

**Build memory.** The unmodified 59-module package passed a clean Windows build. On a separate Linux host with a 15 GB memory limit, compiling `RightWitness` exceeded the available memory. That run completed after splitting the proof into smaller lemmas with the same statement. The archived source remains unchanged. The quick example checks do not require a Lean installation.

## Rao I

[An independent reproduction of Rao's classification of convex pentagons that tile the plane: stage one and the rigid cases](https://doi.org/10.5281/zenodo.25502442) · v1.0.0 · 21 December 2026

[Paper](https://zenodo.org/records/25502442/files/paper.pdf?download=1) · [Supplement](https://zenodo.org/records/25502442/files/Rao-I-supplement-1.0.0.zip?download=1) · [Left to Solve technique](https://wiki.lefttosolve.com/knowledge/44a9079277c90fe2414a)

Stage one reproduces the 371 angle classes in Lean. Among the 251 fixed-angle classes, 42 are Type 1 cases, 182 are excluded and 27 searches end in known types. The second-stage checker is a separate program. The positive-dimensional cases are only partially treated in this version. Use the Zenodo DOI when citing Rao I.

## Research process

These preprints report AI-assisted research directed by Máté Benyovszky. OpenAI Codex and Claude contributed to the research program. See each paper for the respective roles and verification scope. Neither computational checking nor agent review constitutes independent peer review.
