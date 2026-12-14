FROM alpine:latest AS binaries

ARG TARGETARCH
ARG RPING_VERSION=0.10.0
ARG FLOWSPECD_VERSION=0.2.0
ARG RUSTFLOW_VERSION=0.24.0

RUN apk add --no-cache curl
RUN set -eux; \
    case "$TARGETARCH" in \
        amd64) target=x86_64-unknown-linux-musl ;; \
        arm64) target=aarch64-unknown-linux-musl ;; \
        *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    mkdir -p /out; \
    for release in "rping:v${RPING_VERSION}" "flowspecd:v${FLOWSPECD_VERSION}" "rustflow:v${RUSTFLOW_VERSION}"; do \
        tool="${release%%:*}"; \
        version="${release#*:}"; \
        curl -fsSL -o "/out/${tool}" \
            "https://github.com/meirdev/${tool}/releases/download/${version}/${tool}-${target}"; \
        chmod +x "/out/${tool}"; \
    done

FROM alpine:latest

ARG EXABGP_VERSION=4.2.25

RUN apk add --no-cache \
        tcpdump \
        curl \
        nftables \
        python3 \
        prometheus-node-exporter

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

COPY --from=binaries /out/ /usr/local/bin/

RUN uv tool install "exabgp==${EXABGP_VERSION}"
ENV PATH="/root/.local/bin:${PATH}"

COPY exabgp/exabgp.conf /etc/exabgp/exabgp.conf
COPY exabgp/exabgp.env /etc/exabgp/exabgp.env
COPY exabgp/flowspec-api.py /usr/local/bin/flowspec-api.py
RUN chmod +x /usr/local/bin/flowspec-api.py

RUN mkfifo /run/exabgp.in  && chmod 666 /run/exabgp.in  && \
    mkfifo /run/exabgp.out && chmod 666 /run/exabgp.out && \
    mkfifo /var/run/exabgp.cmd && chmod 777 /var/run/exabgp.cmd

CMD ["tail", "-f", "/dev/null"]
