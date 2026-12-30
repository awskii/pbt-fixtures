# Partitioned binary trie fixtures

The release archive contains the `testdata/` directory. Clients can verify its SHA-256 digest before extracting it. No node or generator is needed to read the fixtures.

## Sources

The starting corpus is [Erigon at 7d400f9](https://github.com/erigontech/erigon/tree/7d400f9c2a010a0b1c4fbbcba440e2ef6a692a15).

| Path under `testdata/` | Contents and origin |
| --- | --- |
| `hive/` | Genesis, manifest, valid snapshot and preimages, and malformed inputs. The [Hive generator](https://github.com/CPerezz/hive/blob/1d1a94c0e4a98ea0871d305364b118f9349c376a/simulators/ethereum/pbt-artifacts/Dockerfile) uses CPerezz/go-ethereum at `fbfd486b126fcdfe131dd94ac467ace881e0b31b`. |
| `binary_trie_vectors.json` | Execution specs, projects/binary-trie at `8d258bc1d07fd0563e8eea5c0c732ed5fb803f4e`. |
| `eip8297_vectors.json` | Execution specs, eip-8297-tests at `ec412acfd`, from `export_vectors.py`. |
| `geth_blobs.json` | [Geth witness generation](geth-blobs.md) at `793dedb`. |
| `values.json` | Basic data and storage encoding cases from Erigon’s `execution/commitment/eip8297/values_test.go`. Balances use decimal strings. |
| `artifact.json` | Handwritten snapshot encoding and digest from Erigon’s EIP-8297 artifact tests. |
| `conversion.json` | Erigon conversion roots, file names and rows for the migration tests. |

The Hive manifest has 53 snapshot rejection cases, 13 preimage rejection cases and two producer cases. A verifier checks the valid pair and the 66 malformed inputs. The producer cases require a client that can remove a source preimage.

The historical hex witness baseline is kept separately in `hex_witness_baseline.json`. The release archive excludes it.

## Packaging

From the repository root, use GNU tar and gzip.

```sh
tar --sort=name --format=ustar --mtime=@0 --owner=0 --group=0 --numeric-owner --mode=u+rwX,go+rX,go-w -cf - testdata | gzip -n -9 > pbt-fixtures.tar.gz
sha256sum pbt-fixtures.tar.gz
```
