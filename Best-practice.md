# Parameter settings
### Graph quality control parameters

**minAf (-A):** the minimum ratio between abnormal reads and all reads, estimating the minimum allele frequency of signal node.

**minWeight (-W):** the minimum number of abnormal reads used to create a node.

**maxClusterRp (-D):** this is used cluster signal nodes produced by abnormal paired-end alignment. And split or clipped is restricted to the same position.

For discordant read-pairs created nodes, Mako requires both threshold satisfied (>=minAf && >=minWeight).

For clipped reads and split reads created nodes, Mako only require either one of these two threshold satisfied (>=minAf || >= minWeight).

### Maximal subgraph detection parameters

**searchRange (-S):** constrains the pattern growth through adjacent edges (E_pe). The default value is 2000bp.

