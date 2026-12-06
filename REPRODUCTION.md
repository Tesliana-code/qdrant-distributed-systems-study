# Reproduction notes

## Offline (recommended first)

From the repository root, run `python3 scripts/verify_exact_cosine.py` and `python3 -m unittest discover -s tests -p 'test_qdrant_failover_offline.py' -v`. The reference uses original JSONL, filters before ranking, and compares saved API scores with absolute tolerance 1e-5. An empty result has no recall denominator.

## Historical Kubernetes configuration

The study used Qdrant/chart 1.20.2, Kubernetes 1.37.2, kubectl 1.36.7 and Helm 4.3.1. The observed deployment used three workers (2 vCPU, 4 GB RAM each), three 40 GiB HDD volumes, required pod anti-affinity and a NetworkPolicy-enforcing CNI. The preserved [values](kubernetes/values-article.yaml) and [network policy](kubernetes/network-policy-article.yaml) are historical article-aligned inputs. The combined policy was not independently deployed as a unit.

For a different Kubernetes environment, inspect and override the storage class (the original is VKE-specific), verify storage capacity and topology, DNS domain, TLS SANs, API reachability, CNI policy enforcement and chart compatibility before deployment. For example, use a separately reviewed Helm override with `--set persistence.storageClassName=<your-storage-class>`; this is an adaptation, not a validated portable deployment. Never run destructive tests on an existing production cluster. Use a dedicated authorized lab; keep generated keys outside Git. Refer to the [pinned original reproduction notes](https://github.com/Tesliana-code/vultr-qdrant-vertex-migration-lab/blob/4f490a42eae5ef017dc15e1bc0dbb49c84901257/REPRODUCTION.md) for the detailed historical steps. Its article-validation checksum manifest belongs to that original repository, not this curated copy.

## Local Docker experiment

The separate three-peer Docker experiment is described in [tests/README-failover.md](tests/README-failover.md). Its three-shard topology and local results are distinct from the six-shard Kubernetes run. Its scripts retain original identifiers for reproducibility. Do not rerun against pre-existing containers or collections. Read the cleanup and reuse boundaries before running. No live experiments were rerun as part of repository creation.

## Recovery

Original snapshot binaries are not distributed in this companion; the manifest records their checksums and shard coverage. The preserved recovery evidence is sufficient to inspect the reported outcomes, not to replay the exact original archive restore. Repeat recovery on a newly generated, separately authorized test cluster; verify counts, identities, payloads, vectors, queries, replica placement and independence from the source.
