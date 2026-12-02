# Eukaryota screening panel comparison

The Sharkmer v4.1 candidate adds the built-in `eukaryota` panel for screening
genome-skimming and whole-genome reads. This paired study compares the skimaudit
v0.2 and v0.3 panels using identical frozen reads at each depth. See the
[panel issue](https://github.com/caseywdunn/sharkmer/issues/187) for the changes
to the candidate and the historical controls.

## Study selection and read inputs

The held-out cohort includes one run per study, four studies each for animals,
fungi, green plants, and other eukaryotes. We excluded studies used in the
862-run candidate benchmark and selected different deposited labels within each
stratum. The sampling seed is `sharkmer-4.1-eukaryota-study-holdout-v1`. We chose
runs by seeded hash before inspecting any paired results. The animal, fungal,
and green plant samples come from the main archive frame, and the other
eukaryotes come from its project stratum. Interpret the recovery rates within
this small, stratified cohort.

Read inputs are the first 500,000 or 2,000,000 FASTQ records in archive order
from each frozen run. For paired data we take half the requested total from
each mate, with mate 1 followed by mate 2. Each depth was prepared separately.
Both panels reuse the same compressed FASTQ at each depth. Count fingerprints
and selected-read digests must agree within every pair. The command uses
the default k-mer length and graph/search limits, two threads, a 10 GiB memory
allowance, a per-run scratch directory and `--count-fingerprint`. Both panel
versions ran from their custom panel exports with the same panel name.

The comparison build includes the diagnostics in #183 and #184, the memory cap
in #186, and the eight-product warning cap from
[PR #194](https://github.com/caseywdunn/sharkmer/pull/194). The Sharkmer
executable SHA-256 was `be4f8c1094e9c9b97d8b3f3d57267ce8272c6929f8b39f0075d68271ee43bb3e`.
The two input YAML files had these SHA-256 digests.

| Panel | SHA-256 |
| --- | --- |
| v0.2 | `140aff844999216ce3dac8a2e9823a791644afcf7af0541f2b609218a04e8903` |
| v0.3 | `b96c0adcd6abed5d748483d1a5bec5b7994e909a50ce00431c783e94d1ace3ab` |

## Reference comparison

We selected public GenBank records for nuclear small- and large-subunit rRNA,
ITS and annotated organellar markers with Biopython 1.86. We prioritize
records for the deposited taxon and use genus references when needed. The NCBI
taxonomy lineage determines whether a reference belongs to the label, including
strain descendants. We exclude records linked to the same study or sample when
those links are present. A separate query excludes the label and samples
congeners for a limited resolution check.

A supported product aligns to a reference for its marker at 85% or greater
identity over at least 80% of the product in one BLASTN 2.17.0+ alignment.
Multi-locus nuclear rDNA records support affinity to the label and can leave the precise
locus unresolved. We count assays with any supported eukaryote product and
track exact-label and genus support separately. We compare qualified
congeneric and label matches by bit score and report ties. These results give
evidence of compatibility with available references. Species-level assignment
and absence require separate evidence.

We count both standard and flagged products as candidate sequences. Alu, ATP8
and the prokaryotic 16S targets are excluded from eukaryotic marker coverage.
Matches of the prokaryotic 16S targets to organellar 16S and nuclear 18S are
reported separately. The independent public records used here differ from the
broader databases used for the historical 862-run benchmark.

## Historical controls

In the 862-run candidate benchmark, with Sharkmer v4.0.0 and 500,000 reads
per run, v0.3 increased the number of runs with a label-compatible marker
from 604 to 616. Twelve runs gained a compatible marker, and every previously
positive run retained one. The audit classified prokaryotic 16S products in
35 of the 862 runs, with a dominant classified prokaryotic marker in 24.
The archive sample was enriched for hard cases and had no ground truth for a
prokaryotic read fraction.

The independent sentinel controls are described in the panel issue. The
published audit comment reports clean Alu products in all 41 human and 12
non-human primate runs at 500,000 reads. The ATP8 target produced a marker in
78% of human runs at 500,000 reads and 98% at 2,000,000 reads. The archived
specificity controls recorded one low-count nonprimate product. The sentinel
control numbers describe the tested samples and depths.
[Panel issue and sentinel controls](https://github.com/caseywdunn/sharkmer/issues/187)

## Held-out results

Each cell counts runs with at least one supported product. The two columns
separate matches to the deposited taxon from the broader label-or-genus
criterion. The manifest identifies any missing pairs.

| Depth | Stratum | Pairs | Label v0.2 → v0.3 | Label or genus v0.2 → v0.3 |
| ---: | --- | ---: | ---: | ---: |
| 500,000 | Animals | 4 | 1 → 1 | 4 → 4 |
| 500,000 | Fungi | 4 | 3 → 3 | 3 → 3 |
| 500,000 | Green plants | 4 | 3 → 3 | 4 → 4 |
| 500,000 | Other eukaryotes | 4 | 1 → 2 | 1 → 2 |
| 500,000 | **All** | 16 | 8 → 9 | 12 → 13 |
| 2,000,000 | Animals | 4 | 1 → 1 | 4 → 4 |
| 2,000,000 | Fungi | 4 | 3 → 3 | 3 → 3 |
| 2,000,000 | Green plants | 4 | 3 → 3 | 4 → 4 |
| 2,000,000 | Other eukaryotes | 4 | 2 → 2 | 2 → 2 |
| 2,000,000 | **All** | 16 | 9 → 9 | 13 → 13 |

- At 500,000 reads, supported-run gains in the paired comparison were `SRR2043173`.
- At 500,000 reads, supported-run losses in the paired comparison were none.
- At 2,000,000 reads, supported-run gains in the paired comparison were none.
- At 2,000,000 reads, supported-run losses in the paired comparison were none.

### Time and memory

Times exclude network fetch and use the same two-thread memory settings.
Quickly repeated runs can share filesystem cache. RSS is observed process
peak, reported separately from Sharkmer’s working-memory allowance.

| Depth | Median PCR seconds v0.2 → v0.3 | Median wall seconds v0.2 → v0.3 | Median RSS MiB v0.2 → v0.3 |
| ---: | ---: | ---: | ---: |
| 500,000 | 27.8 → 33.3 | 45.6 → 50.3 | 1638.2 → 1638.3 |
| 2,000,000 | 85.3 → 104.3 | 149.2 → 162.0 | 3270.4 → 3270.5 |

### Target recovery and resolution

Recovery counts assays with at least one label- or genus-supported product
from that target in each panel version. The resolution columns count individual v0.3
label-matching products for which a sampled congener passed both alignment
cutoffs. The two depths are combined in those columns.

| Target | At 500,000 v0.2 → v0.3 | At 2,000,000 v0.2 → v0.3 | Higher label score | Tie | Higher congener score |
| --- | ---: | ---: | ---: | ---: | ---: |
| `12S-V5` | 0 → 0 | 1 → 1 | 0 | 1 | 0 |
| `16S-16Sar-16Sbr` | 1 → 1 | 1 → 1 | 0 | 0 | 0 |
| `18S-V4-V5` | 4 → 4 | 5 → 5 | 2 | 0 | 0 |
| `18S-V7` | 4 → 4 | 4 → 4 | 0 | 0 | 0 |
| `18S-V9` | 3 → 3 | 4 → 4 | 0 | 0 | 0 |
| `18S-full` | 4 → 4 | 5 → 5 | 0 | 0 | 0 |
| `28S-D1-D3` | 4 → 4 | 5 → 5 | 0 | 0 | 0 |
| `28S-D1-D6` | 1 → 1 | 1 → 1 | 0 | 0 | 0 |
| `28S-D2-D3` | 1 → 4 | 1 → 4 | 0 | 0 | 0 |
| `CO1-FishF1-FishR1` | 1 → 1 | 0 → 0 | 0 | 0 | 0 |
| `CO1-Folmer` | 1 → 1 | 1 → 1 | 0 | 0 | 0 |
| `CO1-mlCOIintF-jgHCO2198` | 2 → 2 | 2 → 2 | 0 | 0 | 0 |
| `CytB-UCYTB151F-UCYTB270R` | 0 → 3 | 0 → 1 | 1 | 0 | 0 |
| `ITS-ITS1-5.8S-ITS2` | 5 → 5 | 6 → 6 | 5 | 0 | 0 |
| `rbcL-rbcLa` | 3 → 3 | 3 → 3 | 4 | 2 | 0 |
| `trnL-F` | 1 → 1 | 1 → 1 | 2 | 0 | 0 |

The table uses the corrected FishF1/FishR1 name for the same pair in both versions.

### Cross-matches and controls

- At 500,000 reads, v0.3 had a prokaryotic-target product that aligned to organellar 16S in 4 pairs and a product that aligned to nuclear 18S in 3 pairs.
- At 2,000,000 reads, v0.3 had a prokaryotic-target product that aligned to organellar 16S in 4 pairs and a product that aligned to nuclear 18S in 4 pairs.
- In the human validation control, the built-in panel recovered both unflagged Alu products and an ATP8 product that aligned to the human mitochondrial reference. The non-human primate findings in the historical controls make Alu a primate sentinel.

See [the cohort manifest](cohort.tsv) for the public accessions, input digests,
matching reference accessions, and pair-level counts.
