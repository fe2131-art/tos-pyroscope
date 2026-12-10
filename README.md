# Grafana Pyroscope for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Grafana Pyroscope](https://github.com/grafana/pyroscope)
— a continuous profiling database with profile
ingestion, queries and a flame-graph web UI —
for TerraMaster NAS devices running TOS 7.0+.

Single container with no external database or
object storage; profiles stay in the app data
folder and are kept for 31 days. A profiling
SDK or Grafana Alloy agent is needed to send
profiles to it. There is no authentication:
anyone who can reach this port can read and
ingest profiles. Packaged from the official
Docker Hub image, `grafana/pyroscope:2.5.1`
(amd64 + arm64).

## License

Grafana Pyroscope is released under the
**AGPL-3.0** license; see
`upstream-LICENSE.txt`.

## First run

WARNING: the web interface is plain HTTP, so
use it only on a trusted LAN and never expose
it to the internet. The first download is
about 50 MB.

## Package contents

The submitted package
(`pyroscope-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`,
`pyroscope-fe2131art.lang` and
`pyroscope-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
