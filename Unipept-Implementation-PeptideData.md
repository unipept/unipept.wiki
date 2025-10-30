# Introduction

The [PeptideData](https://github.com/unipept/unipept/blob/develop/src/logic/ontology/peptides/PeptideData.ts)
 class defines a highly efficient data structure for representing the JSON objects returned by Unipept’s pept2data endpoint.
Instead of using regular JavaScript objects — which need to be fully serialized and copied when sent between web workers — each PeptideData instance is backed by a DataView operating on a shared ArrayBuffer. This design allows data to be read and written directly from binary memory, without conversion to JSON.

By storing these structures in a [ShareableMap](https://github.com/pverscha/SharedCore)
 (a shared-memory hash map), multiple web workers can access and manipulate pept2data entries concurrently without incurring the overhead of serialization or data duplication. In practice, this makes it possible to transfer complex Unipept datasets between workers at near zero cost, enabling high-performance parallel processing and efficient use of system memory.

# Internal Layout of `PeptideData`

## Properties (Header Layout)

| Field                             | Offset (bytes) | Size (bytes) | Type     | Description                                                                             |
|-----------------------------------|----------------|--------------|----------|-----------------------------------------------------------------------------------------|
| `LCA`                             | 0              | 4            | `uint32` | Lowest Common Ancestor taxon ID for the peptide.                                        |
| `Lineage array length`            | 4              | 4            | `uint32` | Number of entries in the lineage array.                                                 |
| `Lineage array pointer`           | 8              | 4            | `uint32` | Pointer (byte offset) to the start of the lineage array in the variable-length section. |
| `FA count (all)`                  | 12             | 4            | `uint32` | Total number of functional annotations.                                                 |
| `FA count (EC)`                   | 16             | 4            | `uint32` | Number of EC (Enzyme Commission) annotations.                                           |
| `FA count (GO)`                   | 20             | 4            | `uint32` | Number of GO (Gene Ontology) annotations.                                               |
| `FA count (IPR)`                  | 24             | 4            | `uint32` | Number of IPR (InterPro) annotations.                                                   |
| `FA index (EC)`                   | 28             | 4            | `uint32` | Pointer to the start of the EC annotation data section.                                 |
| `FA index (GO)`                   | 32             | 4            | `uint32` | Pointer to the start of the GO annotation data section.                                 |
| `FA index (IPR)`                  | 36             | 4            | `uint32` | Pointer to the start of the IPR annotation data section.                                |
| **Start of variable-length data** | 40             | —            | —        | Beginning of lineage, FA data, and taxa arrays.                                         |

## Offsets

| Symbolic Name                | Computation                      |
|------------------------------|----------------------------------|
| `LCA_OFFSET`                 | `0`                              |
| `LINEAGE_COUNT_OFFSET`       | `LCA_OFFSET + 4`                 |
| `LINEAGE_ARRAY_INDEX_OFFSET` | `LINEAGE_COUNT_OFFSET + 4`       |
| `FA_ALL_COUNT_OFFSET`        | `LINEAGE_ARRAY_INDEX_OFFSET + 4` |
| `FA_EC_COUNT_OFFSET`         | `FA_ALL_COUNT_OFFSET + 4`        |
| `FA_GO_COUNT_OFFSET`         | `FA_EC_COUNT_OFFSET + 4`         |
| `FA_IPR_COUNT_OFFSET`        | `FA_GO_COUNT_OFFSET + 4`         |
| `FA_EC_INDEX_OFFSET`         | `FA_IPR_COUNT_OFFSET + 4`        |
| `FA_GO_INDEX_OFFSET`         | `FA_EC_INDEX_OFFSET + 4`         |
| `FA_IPR_INDEX_OFFSET`        | `FA_GO_INDEX_OFFSET + 4`         |
| `DATA_START`                 | `FA_IPR_INDEX_OFFSET + 4`        |

## Variable-Length Sections

### Lineage Section

| Subfield           | Size (bytes) | Type     | Description                                                               |
|--------------------|--------------|----------|---------------------------------------------------------------------------|
| `count`            | 4            | `uint32` | Number of lineage entries.                                                |
| Each lineage entry | 4            | `int32`  | Taxon ID for each rank in the peptide’s lineage (0 is stored for `null`). |

This section is referenced by the pointer at `LINEAGE_ARRAY_INDEX_OFFSET`.

### Functional Annotation (FA) Data
Each FA type (EC, GO, IPR) is stored sequentially after the lineage section.
Each type begins with a 4-byte integer specifying the number of entries.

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

### Taxon Section

| Subfield      | Size (bytes) | Type     | Description                                           |
|---------------|--------------|----------|-------------------------------------------------------|
| `taxa_count`  | 4            | `uint32` | Number of taxa in the peptide’s associated taxa list. |
| Each taxon ID | 4            | `uint32` | NCBI taxon ID.                                        |

## Memory Layout Diagram

```
┌────────────────────────────────────────────┐
│ 0   LCA (4 bytes)                          │
├────────────────────────────────────────────┤
│ 4   Lineage length (4 bytes)               │
├────────────────────────────────────────────┤
│ 8   Lineage pointer → variable section     │
├────────────────────────────────────────────┤
│ 12  FA count (all)                         │
│ 16  FA count (EC)                          │
│ 20  FA count (GO)                          │
│ 24  FA count (IPR)                         │
├────────────────────────────────────────────┤
│ 28  FA pointer (EC) → variable section     │
│ 32  FA pointer (GO) → variable section     │
│ 36  FA pointer (IPR) → variable section    │
├────────────────────────────────────────────┤
│ 40  ───── Start of variable-length data ───│
│     [ Lineage array (n × 4 bytes) ]        │
│     [ EC section ]                         │
│     [ GO section ]                         │
│     [ IPR section ]                        │
│     [ Taxon section ]                      │
└────────────────────────────────────────────┘
```
