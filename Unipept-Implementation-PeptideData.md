The [PeptideData](https://github.com/unipept/unipept/blob/develop/src/logic/ontology/peptides/PeptideData.ts)
 class defines a highly efficient data structure for representing the JSON objects returned by Unipept’s pept2data endpoint.
Instead of using regular JavaScript objects — which need to be fully serialized and copied when sent between web workers — each PeptideData instance is backed by a DataView operating on a shared ArrayBuffer. This design allows data to be read and written directly from binary memory, without conversion to JSON.

By storing these structures in a [ShareableMap](https://github.com/pverscha/SharedCore)
 (a shared-memory hash map), multiple web workers can access and manipulate pept2data entries concurrently without incurring the overhead of serialization or data duplication. In practice, this makes it possible to transfer complex Unipept datasets between workers at near zero cost, enabling high-performance parallel processing and efficient use of system memory.

## Internal Layout of `PeptideData`

### Properties

| Field           | Offset (bytes) | Size (bytes) | Type      | Description                                                                                               
|-----------------|----------------|--------------|-----------|-----------------------------------------------------------------------------------------------------------|
| LCA      | 0              | 4            | uint32    | The Lowest Common Ancestor taxon ID for the peptide.                                                      |
| Lineage array   | 4              | 4 × 28 = 112 | int32[28] | List of NCBI taxon IDs representing the lineage of the peptide. There are currently 28 ranks (hardcoded). |
| FA count (all)  | 116            | 4            | uint32    | Total number of functional annotations.                                                                   |
| FA count (EC)   | 120            | 4            | uint32    | Count of EC (Enzyme Commission) annotations.                                                              |
| FA count (GO)   | 124            | 4            | uint32    | Count of GO (Gene Ontology) annotations.                                                                  |
| FA count (IPR)  | 128            | 4            | uint32    | Count of IPR (InterPro) annotations.                                                                      |
| FA index (EC)   | 132            | 4            | uint32    | Pointer (byte offset) to the start of the EC annotation data section.                                     |
| FA index (GO)   | 136            | 4            | uint32    | Pointer to the start of the GO annotation data section.                                                   |
| FA index (IPR)  | 140            | 4            | uint32    | Pointer to the start of the IPR annotation data section.                                                  |
| FA data section | 144            | variable     | —         | Binary-encoded functional annotation data (see below).                                                    |
| Taxa section    | after FA data  | variable     | —         | List of taxon IDs associated with the peptide.                                                            |

### Offsets

| Symbolic Name         | Computation                       |
|-----------------------|-----------------------------------|
| `LCA_OFFSET`          | 0                                 |
| `LINEAGE_OFFSET`      | `LCA_OFFSET + 4`                  |
| `FA_ALL_COUNT_OFFSET` | `LINEAGE_OFFSET + 4 × RANK_COUNT` |
| `FA_EC_COUNT_OFFSET`  | `FA_ALL_COUNT_OFFSET + 4`         |
| `FA_GO_COUNT_OFFSET`  | `FA_EC_COUNT_OFFSET + 4`          |
| `FA_IPR_COUNT_OFFSET` | `FA_GO_COUNT_OFFSET + 4`          |
| `FA_EC_INDEX_OFFSET`  | `FA_IPR_COUNT_OFFSET + 4`         |
| `FA_GO_INDEX_OFFSET`  | `FA_EC_INDEX_OFFSET + 4`          |
| `FA_IPR_INDEX_OFFSET` | `FA_GO_INDEX_OFFSET + 4`          |
| `FA_DATA_START`       | `FA_IPR_INDEX_OFFSET + 4`         |

### Functional Annotation Data Layout

#### EC section

| Subfield      | Size (bytes) | Type   | Description                                                                                                       |
|---------------|--------------|--------|-------------------------------------------------------------------------------------------------------------------|
| count         | 4            | uint32 | Number of EC entries.                                                                                             |
| Each EC entry | 20           | —      | Stored as: four 32-bit integers for the EC number parts (x.y.z.w, using -1 for missing) + one 32-bit count value that takes track of how many times this EC entry occurred. |

#### GO section

| Subfield      | Size (bytes) | Type     | Description                                                                 |
|---------------|--------------|----------|-----------------------------------------------------------------------------|
| `count`       | 4            | `uint32` | Number of GO entries.                                                       |
| Each GO entry | 8            | —        | Stored as: 32-bit GO term ID (integer form of “GO:xxxxxxx”) + 32-bit count. |

#### IPR section

| Subfield       | Size (bytes) | Type     | Description                                                            |
|----------------|--------------|----------|------------------------------------------------------------------------|
| `count`        | 4            | `uint32` | Number of IPR entries.                                                 |
| Each IPR entry | 8            | —        | Stored as: 32-bit IPR ID (integer form of “IPRxxxxxx”) + 32-bit count. |

### Taxon counts

| Subfield      | Size (bytes) | Type     | Description                                            |
|---------------|--------------|----------|--------------------------------------------------------|
| `taxa_count`  | 4            | `uint32` | Number of taxa in this peptide’s associated taxa list. |
| Each taxon ID | 4            | `uint32` | NCBI taxon ID.                                         |
