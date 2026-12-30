# Icecast-KH23: stability & CORS fixes

English | [Русский](README.ru.md)

Custom build **2.4.0-kh23-p1** based on
[Icecast-KH23](https://github.com/karlheyes/icecast-kh/tree/3415a451a89f2e415e2a02006684523d3072bf51).
Upstream history, authorship, and the **GPL-2.0** license are preserved:
[COPYING](COPYING), [AUTHORS](AUTHORS), and the [original README](README).

## Fixes over upstream KH23

Upstream `icecast-2.4.0-kh23` already includes the path traversal security fix
(`a65db5c1`), `listclients` after source URL authentication (`6f8754c2`), and
the main XSLT NULL-worker fixes (`84ef9449`, `d145576d`), along with earlier
file/TLS/Safari/queue/Server-header changes. This build carries only the three
remaining fixes (~15 lines across 3 files):

- `src/admin.c`: a mount-specific admin request to a connecting relay returns
  HTTP 404 `Source is not available` if `source->client` or its worker is still
  `NULL`, preventing `SIGSEGV`. The source lock is released before sending the
  response. Admin commands and detailed stats work normally once the relay
  connects.
- `src/params.c`: public CORS uses `*` without reflecting arbitrary request
  origins or granting credentialed reads; credentialed access requires an
  explicitly configured origin. Redirects (`[23]*`) also include `Vary: Origin`.
- `src/xslt.c`: clears `client->aux_data = 0` before returning HTTP 404 on XSLT
  errors.

## Baseline and compatibility

The baseline is commit `3415a451a89f2e415e2a02006684523d3072bf51`, tag
`icecast-2.4.0-kh23`, shipped with AzuraCast 0.24.4 (Debian 13 `trixie`).
Previous fork history (`v2.4.0-kh22-p4`, `p3`) and upstream ancestry are
preserved.

SOURCE, MP3/AAC, relay, metadata, fallback, XML stats, listener lists with
IP/User-Agent, CORS policy, and 120-second mixed fast/slow queue behavior are
verified by isolated regression tests. See [docs/validation.md](docs/validation.md)
for results and SHA-256 checksums.

## CORS configuration

By default, public streams are accessible from any browser origin without
credentialed CORS. Icecast does not reflect arbitrary request origins or grant
credentialed reads to them. Password checks remain enforced.

For a trusted web client that needs credentialed CORS, set a fixed origin using
the existing global or mount-specific configuration. Use the client's exact
scheme, host, and port, without a trailing slash:

```xml
<http-headers>
    <header name="Access-Control-Allow-Origin"
            value="https://player.example.org" />
</http-headers>
```

Check all relevant mounts and admin responses, including any headers added by
your reverse proxy. This example permits one origin, not a list of origins.
The [Fetch standard](https://fetch.spec.whatwg.org/#http-access-control-allow-credentials)
defines the distinction between wildcard and credentialed CORS.

## Repository workflow

`master` is the target branch for the fork's validated changes. Start temporary
branches from it and open pull requests into this repository's `master`.
Integrate upstream in a temporary branch, preserve its history, and validate
the combined result before merging.

For a downloadable version, tag the validated commit as `v2.4.0-kh23-pN` and
create a GitHub Release with the compiled archive and `SHA256SUMS`. Keep binaries
out of Git.

## Build and verification

Bash, Git, and Docker Engine with access to the Docker socket are required.
Network access is needed only to download the base image and build dependencies.

```bash
bash tests/check.sh
```

The script builds baseline KH23 and the patched version from clean sources, then
checks for the expected baseline `SIGSEGV` (`connecting-relay-listclients`) and
successful responses across all seven suites in the patched version. Runtime
containers run as `nobody`, with `--network none`, no published ports or host
volumes, a read-only root, temporary `/tmp`, limits of 256 MiB RAM, one CPU and
96 PIDs, and no core dumps or Linux capabilities. The HTTP upstream and URL-auth
service run only on the container's loopback interface. Audio is a synthetic
sine wave; the installed ffmpeg generates MP3/AAC samples.

The tests cover:

- 100 admin requests while a relay connects, control requests without a relay,
  and the global `/admin/stats` endpoint;
- relay connection and reconnection, audio decoding, metadata, the global count,
  and detailed listener lists with IP/User-Agent;
- ordinary and URL-auth XSLT with valid, missing, malformed, and terminating
  templates; 60 repeated requests at concurrency 6, successful requests after
  errors, and admin XSLT;
- SOURCE MP3/AAC, metadata, listener stats, fallback, and SIGTERM;
- `listclients` with accepted and rejected source URL authentication;
- rate-limited files with URL authentication, TLS after a failed certificate
  reload, and Safari redirects with short and long query strings;
- CORS on admin, stream, redirect, and OPTIONS responses, with default and fixed
  origins, missing credentials, and missing or untrusted origins;
- 120 seconds with eight fast and four throttled listeners, queue and RSS bounds,
  slow-listener eviction/reconnection, continuous fast playback, and source restart.

`artifacts/` contains both build and test logs, the install archive, SHA-256
checksums of the archive and binary, the image ID, and a diff of the fixes. This
directory is excluded from Git. Results of a specific run are recorded in
[docs/validation.md](docs/validation.md).

To build separately without running the regression tests:

```bash
docker build -f tests/Dockerfile -t icecast-kh:kh23-p1 .
```

The install archive contains the `usr/local/` tree, including the binary,
standard web/admin templates, a sample config, and the license.

For a native build with the dependencies listed in the original README:

```bash
./configure
make clean
make -j2
make check
./src/icecast -v
```

The `version` file sets the `p1` suffix. Change the release suffix before a new
release after modifying the code. For container builds it can be overridden with
`--build-arg RELEASE=...`.

The Python base image digest is pinned in `tests/Dockerfile`; Debian package
versions are not pinned to a snapshot repository. The commands can be rerun, but
bit-for-bit reproducibility is not claimed. The checks are not a complete
security audit or a long-running production load test of Icecast-KH.
