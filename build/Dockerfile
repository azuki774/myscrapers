# syntax=docker/dockerfile:1.29

# Base images are pinned to immutable digests for reproducible builds.
# Refresh via:
#   token=$(curl -fsS "https://auth.docker.io/token?service=registry.docker.io&scope=repository:library/<image>:pull" | jq -r .token)
#   curl -fsS -D - -o /dev/null \
#     "https://registry-1.docker.io/v2/library/<image>/manifests/<tag>" \
#     -H "Authorization: Bearer ${token}" \
#     -H 'Accept: application/vnd.docker.distribution.manifest.list.v2+json' \
#     | grep -i docker-content-digest
ARG GO_BASE=golang:1.27-bookworm@sha256:d545147393d9f53226bb60624f0f53a6173493c9d3eb456ec800e15b9152036e
ARG RUNTIME_BASE=debian:bookworm-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c

FROM ${GO_BASE} AS builder
WORKDIR /src

# Cache module download layer separately from source.
COPY myscraper/go.mod myscraper/go.sum ./
RUN go mod download

COPY myscraper/ ./
# Reproducible Go binary: strip host paths and embed no VCS info.
# Override with --build-arg SOURCE_DATE_EPOCH=$(git log -1 --format=%ct)
# at build time for bit-for-bit identical image layers.
ARG SOURCE_DATE_EPOCH=0
ENV SOURCE_DATE_EPOCH=${SOURCE_DATE_EPOCH}
RUN CGO_ENABLED=0 \
    go build \
      -trimpath \
      -buildvcs=false \
      -ldflags=-buildid= \
      -o /out/myscraper ./cmd/myscraper

# Pre-download the Playwright Node driver so the runtime image does not
# need Go or network access to install it. The driver version must match
# playwright-go's expectation (v1.64.1 for playwright-go v0.6401.0).
# We only download the driver, not browsers - the runtime image uses system chromium.
# The --version flag exits cleanly after the driver is downloaded.
ENV PLAYWRIGHT_DRIVER_PATH=/out/playwright-driver
RUN go run github.com/mxschmitt/playwright-go/cmd/playwright@v0.6401.0 --version

FROM ${RUNTIME_BASE} AS runtime

# Bump APT_REFRESH to force the apt layer below to re-run: the base image is
# digest-pinned, so without a changed input Docker would reuse a cached layer
# and the image would miss newer bookworm-security fixes (the 2026-12-10
# rebuild picks up libc6 2.36-9+deb12u15 for CVE-2026-136270 and
# dbus 1.14.10-1~deb12u2 for CVE-2026-143951, both HIGH).
# Debian's `chromium` is on PATH and is the first match in
# myscraper/internal/chromium/exec.go's lookup, so no third-party
# apt source or apt-key is required. The apt version is intentionally
# NOT pinned so `apt-get upgrade` can roll forward with Debian
# security updates; only the base image is digest-pinned.
ARG APT_REFRESH=2027-01-01
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y --no-install-recommends \
      ca-certificates \
      chromium \
      fonts-noto-cjk \
      libglib2.0-0 \
      libnss3 \
      libfontconfig1 && \
    rm -rf /var/lib/apt/lists/*

ENV PLAYWRIGHT_DRIVER_PATH=/playwright/.driver
COPY --from=builder /out/playwright-driver ${PLAYWRIGHT_DRIVER_PATH}
RUN chmod +x ${PLAYWRIGHT_DRIVER_PATH}/node

RUN useradd --system --uid 10001 --create-home --home-dir /home/myscraper myscraper
WORKDIR /home/myscraper

COPY --from=builder /out/myscraper /usr/local/bin/myscraper
RUN mkdir -p /data && chown -R myscraper:myscraper /data
VOLUME ["/data"]
ENV TZ=Asia/Tokyo

USER myscraper
ENTRYPOINT ["myscraper"]

# The default runs the MoneyForward scraper. The same image can run the other
# scrapers by replacing the arguments: SBI uses ["sbi", "--s3-upload"], and
# NRKN uses ["nrkn", "--s3-upload", "--output", "/data/nrkn-assets.json"].
# ENTRYPOINT supplies myscraper, so Docker trailing arguments, Compose
# `command`, or Kubernetes `args` replace this CMD without a rebuild.
# Credentials and S3 settings are supplied through environment variables.
# All `--s3-upload` modes require BUCKET_URL, BUCKET_NAME, BUCKET_DIR,
# AWS_REGION, AWS_ACCESS_KEY_ID, and AWS_SECRET_ACCESS_KEY.
# MoneyForward optionally accepts MF_COOKIE_PATH (default /data/cookie.json)
# and MF_OUTPUT_DIR (default /data); the cookie file is required for a run.
# SBI S3 mode fetches BUCKET_DIR/passkey.json; local mode uses SBI_PASSKEY_PATH,
# and SBI_OUTPUT optionally selects a local JSON output file.
# NRKN requires NRKN_ID, NRKN_PASS, and NRKN_BIRTHDAY (YYYYMMDD); NRKN_OUTPUT
# optionally selects output when --output is not supplied.
CMD ["moneyforward", "--fetch", "--s3-upload"]
