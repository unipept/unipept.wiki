**NOTE: this article is still in draft and will be updated soon.**

This article provides an in-depth explanation of how exactly Unipept analysis a sample (starting from a list of peptides up to the visualisations provided by the web application). We will refer to the corresponding parts of Unipept's codebase where possible.

The examples in this article build upon the same set of peptides that's fed into Unipept:

```
LSSPATLNSR
APVLSDSSCK
SSGSSYPSLLQCLK
```

Unipept's database is derived from UniProtKB and maps peptides upon taxonomic information and functional annotations. The UniProtKB is a database which contains proteins and their associated data (e.g. taxa, GO-terms, EC-numbers, InterPro-entries, etc). The Unipept DB is built by performing an in-silico trypsic digest on each of the proteins present in UniProt. For every tryptic peptide, we keep a reference to the original protein and thus also it's associated data (the taxa and functional annotations).

# pept2data
Pept2data is an endpoint provided by the Unipept web application that allows us to query the database for peptides. This endpoint returns all taxonomic information and functional annotations for a list of peptides. The resulting data for the peptide list above is:

```json
{
    "peptides": [
        {
            "sequence": "APVLSDSSCK",
            "..."
        },
        {
            "sequence": "LSSPATLNSR",
            "lca": 40674,
            "lineage": [
                2759,
                33208,
                null,
                null,
                7711,
                89593,
                8287,
                40674,
                null,
                null,
                null,
                null,
                null,
                null,
                null,
                null,
                null,
                null,
                null,
                null,
                null,
                null,
                null,
                null,
                null,
                null,
                null,
                null
            ],
            "fa": {
                "counts": {
                    "all": 38,
                    "EC": 2,
                    "GO": 36,
                    "IPR": 36
                },
                "data": {
                    "EC:3.4.21.4": 4,
                    "GO:0016021": 1,
                    "GO:0006508": 4,
                    "GO:0004252": 36,
                    "IPR:IPR018114": 35,
                    "GO:0005615": 4,
                    "IPR:IPR033116": 28,
                    "IPR:IPR009003": 36,
                    "IPR:IPR001254": 36,
                    "IPR:IPR001314": 36,
                    "GO:0007586": 2,
                    "GO:0046872": 2
                }
            }
        },
        {
            "sequence": "SSGSSYPSLLQCLK",
            "..."
        }
    ]
}
```

As each of these peptides is tryptic, we can directly match them with peptides in our database (that were derived from UniProt proteins before), and thus get access to the associated annotations. This associated information is returned as part of this API. Each of the returned fields can be explained in more detail:

* `lca`: lowest common ancestor. Please note that each peptide could occur in more than one protein (or in none), which makes it sensible to compute the lowest common ancestor for a specific peptide. This is the most specific taxon in the taxonomic hierarchy to which the taxa associated with all matched proteins belong.
* `lineage`: This is a combination of the taxonomic lineages of all proteins that were matched. Every item in the resulting array corresponds to a specific taxonomic rank.
* `fa`: Provides the functional annotations associated with this peptide. This object consists of two main parts:
    * `counts` reveals how many of the matched proteins are annotated with a specific annotation type (e.g. 38 of the matched proteins are annotated with some functional annotation, 2 of the matched proteins are annotated with at least one EC-number, etc).
    * `data` gives a more detailed view on how many proteins are associated with which specific functional annotations (e.g. 35 of the matched proteins are annotated with `IPR018114`).

# Peptides to count tables
We want the visualisations, provided by Unipept, to work with a broad range of different data types (not just peptides). By utilising count tables as the input format for each visualisation, we are able to visualise data from a variety of different sources and that's way of list of peptides is first converted into a count table by Unipept.

If we apply this process to the example from the introduction, we get the following count table:

|peptide|count|
|---|---|
|LSSPATLNSR|1|
|APVLSDSSCK|1|
|SSGSSYPSLLQCLK|1|

Note that in this example every peptide only occurs once. It's possible for some peptides to occur more than once in certain samples (if the user decides that Unipept should not filter out duplicates).

Such a count table is represented by the `PeptideCountTable` class.

## Preparing for taxonomic visualisations
This count table of peptides cannot be directly used for a taxonomic visualisation. We first need to match every peptide with the organisms in which proteins, containing this peptide, occur. For every peptide in the count table, we request all associated data through the `pept2data` endpoint. Since we get an lca per peptide, we can aggregate these results and perfectly visualise them.





