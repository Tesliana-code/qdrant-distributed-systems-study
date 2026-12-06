# Qdrant Distributed Systems Study

*An empirical study of vector data portability, distributed architecture, availability and recoverability on Kubernetes.*

This repository is the research companion to **Qdrant Distributed Systems Study** by Iva Vrtarić. It preserves the experimental configuration, synthetic data, verification code and selected original evidence. The article is a separate editorial work.

## Key observations

| Experiment | Observed outcome |
| --- | --- |
| Cluster topology | 3 peers, 6 logical shards, 12 active replicas |
| Synthetic migration | 12/12 records |
| Filtered retrieval | 4/4 cases; recall@10 = 1.0 for the 3 nonempty cases |
| Single-peer read availability | 28/28 successful queries across baseline, degraded and recovered phases |
| Snapshot archive integrity | 3/3 checksums matched |
| Initial distributed restore | Green collection, 9/12 records — FAIL |
| Sequential restore | Both replicas of shard 1 unavailable — FAIL |
| Targeted repair from intact source | 12/12 records; 12/12 retrieval checks; 14 active replicas instead of 12 |

The targeted repair did not prove recovery from the original backups alone. A confirmed upstream root cause was not established.

## Reproduce without cloud resources

Clone this repository and run from its root with Python 3:

```bash
python3 scripts/verify_exact_cosine.py
python3 -m unittest discover -s tests -p 'test_qdrant_failover_offline.py' -v
```

The first command computes exhaustive cosine similarity from the source-format vectors and checks saved real query results. It does not contact a vector database. The second exercises offline local-failover validation logic, not a live cluster. See [Reproduction notes](REPRODUCTION.md).

## Evidence

- [Synthetic dataset](datasets/synthetic-v1/)
- [Migration and filtered queries](kubernetes/evidence/vke-research-20261203/migration-20261202T234612Z/)
- [Read-availability measurements](kubernetes/evidence/vke-research-20261203/failover-20261202T235214Z/results.json)
- [Snapshot manifest](kubernetes/evidence/vke-research-20261203/snapshots-20261202T235410Z/manifest.json)
- [Final recovery results](kubernetes/evidence/vke-recovery-final-20261204/FINAL-CONCLUSIONS.md)
- [Provenance and scope](PROVENANCE.md)

## Limits

The recorded Kubernetes experiments used VKE, not an arbitrary cloud. The reference architecture is portable in principle, but storage and network-policy enforcement require environment-specific validation. The consolidated deployment was not rerun end-to-end. The fixture is synthetic, not a live Google Vertex AI migration. Timings include client overhead and are not a representative performance benchmark. Controlled pod removal does not establish node-failure resilience or degraded write availability. Independent disaster recovery was not tested.

No original snapshot archive binaries or raw diagnostic logs are included here. The repository does not contain the Vultr article.
