# PuMA-modifications

### Summary of modifications made to PuMA

While using PuMA [https://github.com/KVD-lab/puma] to annotate papillomavirus genomes recovered from metagenomic assemblies, I encountered several edge cases that caused the pipeline to terminate. I made the following modifications to the PuMA script; all were subsequently tested successfully.

**1. Handling of reverse-complement genomes when L1 was initially reported as `RC?`**

For some genomes, PuMA initially stored the L1 result as `['RC?']`. Downstream functions expected a complete L1 annotation and consequently failed with an `IndexError`.

I modified the corresponding orientation-handling step so that the genome is properly reverse-complemented and the main proteins are identified again before continuing with L1 verification. This allowed PuMA to recover L1 correctly in genomes for which the initial orientation could not be resolved.

Importantly, the L1 annotation recovered after this modification agreed with an independent ORF prediction/protein-homology analysis.

**2. Correction of circular genome linearization at the L1 boundary**

Another genome failed during `linearize_genome()` with:

`Genome lengths do not match; there was a problem linearizing genome`

Debugging showed the following case:

`Genome length: 6682`
`L1 start: 6462`
`L1 stop: 6683`

Thus, the predicted L1 endpoint extended slightly beyond the arbitrary end of the linear representation of the circular genome.

I modified the L1-based linearization to treat the genome explicitly as circular. The L1 endpoint is converted to a valid circular coordinate using modulo arithmetic, and the sequence is rotated using:

`rotated_genome = genome[cut:] + genome[:cut]`

This guarantees that linearization preserves the original genome length while correctly handling L1 features that cross the sequence boundary.

**3. Correction of URR coordinates crossing or extending beyond the genome boundary**

Following successful linearization, another edge case occurred during GenBank generation because PuMA produced an invalid URR coordinate. For example:

`Genome length: 6682`
`URR coordinates: 6685,6682,1,737`

Biopython consequently rejected the feature because its start coordinate was outside the genome.

I modified `find_urr()` to normalize coordinates according to the circular genome while preserving PuMA's convention that the URR begins immediately after the end of L1. Coordinates extending beyond the genome boundary are therefore wrapped to the corresponding position at the beginning of the circular genome.

The revised logic also distinguishes between a URR that becomes continuous after genome linearization and one that genuinely crosses the linearization boundary.

**4. Minor GenBank feature-type correction**

I also corrected the apparent typo:

`misc_feaure`

to:

`misc_feature`

for non-CDS features written to the GenBank output.

### Validation

To ensure that these modifications did not alter annotations for genomes that PuMA already handled correctly, I reran HPV15 as a reference control and compared the resulting PuMA GenBank file with the corresponding PaVE reference annotation.

After accounting for the expected rotation of the circular genome, the patched PuMA output reproduced the reference annotation correctly. The genomic sequence was identical circularly, and the nucleotide sequences and translated products of E6, E7, E1, E2, L2, L1, E1^E4, and E8^E2 were identical to the PaVE reference. The URR was also recovered correctly after rotation, together with the associated E1 and E2 binding sites.

The modifications therefore resolved the observed failures while preserving the expected annotation of a known HPV reference genome.
