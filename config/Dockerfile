FROM rust:alpine AS binaries

ARG RPING_VERSION=0.9.0
ARG FLOWSPECD_VERSION=0.1.1-dev
ARG RUSTFLOW_VERSION=0.24.0

RUN apk add --no-cache build-base git
RUN set -eux; \
    mkdir -p /out; \
    for release in "rping:v${RPING_VERSION}" "flowspecd:v${FLOWSPECD_VERSION}" "rustflow:v${RUSTFLOW_VERSION}"; do \
        tool="${release%%:*}"; \
        version="${release#*:}"; \
        git clone --depth 1 --branch "$version" "https://github.com/meirdev/${tool}.git" "/src/${tool}"; \
        cargo build --locked --release --manifest-path "/src/${tool}/Cargo.toml" --bin "$tool"; \
        cp "/src/${tool}/target/release/${tool}" /out/; \
        rm -rf "/src/${tool}"; \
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
