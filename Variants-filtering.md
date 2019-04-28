When we retrieve the CADD scores from an exome, we perform the following filter before merge with the phenotypic scores.
We filter the variants with
* Allele frequency higher than 1%
* Variant effect lower than NON_CODING_TRANSCRIPT_EXON_VARIANT
* variant in the genes without phenotype mapping in omim

Please find this part in [Variant-filtering](https://github.com/PEDIA-Charite/exome-simulator/blob/development/src/main/java/de/charite/compbio/pediasimulator/cmd/JsonWithVCFExtenderCommand.java).
```
		// 1.3 init filter
		ImmutableSet<IFilter> filters = new ImmutableSet.Builder<IFilter>()
				.add(new LessOrEqualInfoFieldFilter("EXAC_BEST_AF", 0.01))
				.add(new LessOrEqualInfoFieldFilter("UK10K_AF", 0.01))
				.add(new LessOrEqualInfoFieldFilter("AFR_AF", 0.01)).add(new LessOrEqualInfoFieldFilter("AMR_AF", 0.01))
				.add(new LessOrEqualInfoFieldFilter("EAS_AF", 0.01)).add(new LessOrEqualInfoFieldFilter("EUR_AF", 0.01))
				.add(new LessOrEqualInfoFieldFilter("SAS_AF", 0.01))
				.add(new LessOrEqualInfoFieldFilter("1KG_BEST_AF", 0.01))
				.add(new JannovarEffectInfoFilter(VariantEffect.NON_CODING_TRANSCRIPT_EXON_VARIANT))
				.add(new JannovarGeneInfoFilter(genes)).build();
```