#### Sequence processing

Processing step     | Closed reference                      | Open reference                    | De novo
:-------------------|---------------------------------------|-----------------------------------|---------
OTU picking         | SortMeRNA vs GG97 v13.8 or Silva v123 | Sumaclust/SortMeRNA vs rep_set.fa | Swarm v2
Taxonomy assignment | (comes with GG or Silva)              | SortMeRNA                         | (same as open-ref)
Alignment           | (comes with GG or Silva)              | SSU-ALIGN(a) (not PyNAST)         | (same as open-ref)
Tree building       | (comes with GG or Silva)              | FastTreeMP(b)                     | (same as open-ref)
Outputs (+Map)      | BIOM, Taxonomy, Tree                  | BIOM, Taxonomy, Tree              | BIOM, Taxonomy, Tree

(a): Greg's preferred option.
(b): With double precision.

