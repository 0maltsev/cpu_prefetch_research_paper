# Research corpus

Collection date: 2026-08-16.

The repository includes 28 readable PDFs under `papers/`. The research index also records eight focused external publications, for 36 indexed records in total. The local PDFs were inspected for the paper; the external inspection depth and every limitation are recorded in `../research/CORPUS_INDEX.md`.

## Provenance and integrity

- `SHA256SUMS.txt` contains a relative-path SHA-256 checksum for every one of the 28 included PDFs.
- `SOURCES.tsv` contains all 36 corpus records: local file or external ID, canonical title, a URL/DOI only where repository evidence supports it, inclusion/access status, limitation, and checksum.
- A value of `unverified` means the repository does not contain enough evidence for a source URL or DOI; it is not a guessed value.
- `external-inspected` means the paper was inspected outside this packaged PDF set. `external-abstract-only` identifies the narrower Augur evidence boundary.

To verify the included files from this directory, run `shasum -a 256 -c SHA256SUMS.txt`. This integrity check does not establish a redistribution or source-code license.

## Inclusion caveats

- **C01 / item 1:** the local file is the readable 2007 author technical-report precursor *FastForward for Concurrent Threaded Pipelines*. The peer-reviewed PPoPP 2008 paper is separately indexed as E08 and is not the local file.
- **C08 / E05:** *BatchQueue: Fast and Memory-Thrifty Core to Core Communication* is not included as a local PDF. A full external copy was inspected and is indexed as E05.
- **C14 / E04:** *Augur: Semantics-Aware Temporal Prefetching for Linked Data Structure* is not included. Only publisher metadata and the abstract were accessible, so no full-text claim is made.
- The original title pages and copyright notices remain in the PDFs. Check publisher and author terms before redistributing any item.

## Local inventory

The 28 local files are the numbered items 01--07, 09--13, and 15--30. Numbers 08 and 14 intentionally have no local PDF. The exact filenames, titles, status, and hashes are authoritative in `SOURCES.tsv` and `SHA256SUMS.txt`; technical inspection records are authoritative in `../research/CORPUS_INDEX.md`.
