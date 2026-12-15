Points to address during revision
==================================

Lastal -m depends on the seed
-----------------------------

Recorded 2026-12-15; see nf-core/pairgenomealign issue #175
(https://github.com/nf-core/pairgenomealign/issues/175).

- RY seeds (RY4, the default, to RY128) make lastal run with -m2, because LAST's
  RY seed files carry `#lastal -m2` and the pipeline adds no -m.  YASS, MAM4 and
  MAM8 run at lastal's default -m10.
- Seed comparisons in the article therefore compare seed and -m together.
- Self-alignments with --m2m need --lastal_extr_args=-m10.
- In toy simulations (2026-12-15), the one-to-one (o2o) alignments did not
  change between -m2 and -m10.
