# GoCD Server for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[GoCD Server](https://www.gocd.org) — a continuous
delivery server — for TerraMaster NAS devices
running TOS 7.0+.

Single container, server only: running pipeline
jobs requires a separate GoCD Agent, which is not
included. Sign in as `admin` with the password
generated on first start and saved as `.password`
in the app folder; no credential is packaged.
Configuration, history and artifacts stay in the
app folder. Packaged from the official GoCD
container image, `gocd/gocd-server:v26.2.0`
(amd64 + arm64).

## License

GoCD is released under the **Apache-2.0**
license; see `upstream-LICENSE.txt`.

## First run

It serves plain HTTP and can hold pipeline
secrets, so use it only on a trusted LAN and
never expose it to the internet. It needs about
1 GB of memory. The first download is about
255 MB.

## Package contents

The submitted package
(`gocd-server-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `gocd-server-fe2131art.lang`
and `gocd-server-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
