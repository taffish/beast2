# syntax=docker/dockerfile:1.7

FROM docker.io/library/debian:12-slim@sha256:abd67ffcfa541b485a3dff59865ab629aa048a6c613e639d36e7456b0b229241 AS assets

ARG TARGETARCH
ARG BEAST_PACKAGE_VERSION=2.7.8
ARG BEAST_BUNDLE_VERSION=2.7.7
ARG BEAST_BUNDLE_AMD64_SHA256=a866f3e5da4ef890a042f01849e32322aa0a8e16e3e1cb2c59f823de2611781a
ARG BEAST_BUNDLE_ARM64_SHA256=aa14e4a950fe2d9f3db24102a4e7365d8d42f79da1d9b1cdcf3016e927d18b9e
ARG BEAST_BASE_SHA256=c18e33dd3cbe126050a0881c658c0051495bcee0496384c5157006605b727f46
ARG BEAST_APP_SHA256=89088b592e635d47b735d5557d938d8a8d80965a9609466e6f3c42b4aba85001
ARG BEAGLE_VERSION=3.1.2+dfsg-13
ARG BEAGLE_AMD64_SHA256=0f3d4dd1cbab0ec7ac3bcb015025d9f3bc7498eb357b7319896aa87b166c4aa0
ARG BEAGLE_ARM64_SHA256=d972fcdad6f9584fd094a3f856a4059387c767b85f5a9d549430fad12a8cec37

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked set -eux; \
    rm -f /etc/apt/apt.conf.d/docker-clean; \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache; \
    for attempt in 1 2 3 4 5; do \
      rm -rf /var/lib/apt/lists/*; \
      apt-get -o Acquire::Retries=5 -o Acquire::http::No-Cache=true update \
      && apt-get -o Acquire::Retries=5 -o Acquire::http::No-Cache=true install -y --no-install-recommends \
        ca-certificates curl tar unzip \
      && break; \
      test "$attempt" -lt 5; \
      sleep $((attempt * 5)); \
    done; \
    case "$TARGETARCH" in \
      amd64) beast_arch=x86; bundle_sha="$BEAST_BUNDLE_AMD64_SHA256"; deb_arch=amd64; beagle_sha="$BEAGLE_AMD64_SHA256" ;; \
      arm64) beast_arch=aarch64; bundle_sha="$BEAST_BUNDLE_ARM64_SHA256"; deb_arch=arm64; beagle_sha="$BEAGLE_ARM64_SHA256" ;; \
      *) echo "unsupported TARGETARCH: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    bundle_url="https://github.com/CompEvol/beast2/releases/download/v${BEAST_BUNDLE_VERSION}/BEAST.v${BEAST_BUNDLE_VERSION}.Linux.${beast_arch}.tgz"; \
    base_url="https://github.com/CompEvol/beast2/releases/download/v${BEAST_PACKAGE_VERSION}/BEAST.base.package.v${BEAST_PACKAGE_VERSION}.zip"; \
    app_url="https://github.com/CompEvol/beast2/releases/download/v${BEAST_PACKAGE_VERSION}/BEAST.app.package.v${BEAST_PACKAGE_VERSION}.zip"; \
    beagle_file="libhmsbeagle1v5_${BEAGLE_VERSION}_${deb_arch}.deb"; \
    beagle_url="https://deb.debian.org/debian/pool/main/libh/libhmsbeagle/${beagle_file}"; \
    curl --http1.1 -fL --retry 5 --retry-delay 5 --retry-all-errors -o /tmp/beast.tgz "$bundle_url"; \
    echo "$bundle_sha  /tmp/beast.tgz" | sha256sum -c -; \
    curl --http1.1 -fL --retry 5 --retry-delay 5 --retry-all-errors -o /tmp/base.zip "$base_url"; \
    echo "$BEAST_BASE_SHA256  /tmp/base.zip" | sha256sum -c -; \
    curl --http1.1 -fL --retry 5 --retry-delay 5 --retry-all-errors -o /tmp/app.zip "$app_url"; \
    echo "$BEAST_APP_SHA256  /tmp/app.zip" | sha256sum -c -; \
    curl --http1.1 -fL --retry 5 --retry-delay 5 --retry-all-errors -o "/tmp/$beagle_file" "$beagle_url"; \
    echo "$beagle_sha  /tmp/$beagle_file" | sha256sum -c -; \
    mkdir -p /opt /tmp/base /tmp/app /opt/beagle; \
    tar -xzf /tmp/beast.tgz -C /opt; \
    mv /opt/beast /opt/beast2; \
    unzip -q /tmp/base.zip -d /tmp/base; \
    unzip -q /tmp/app.zip -d /tmp/app; \
    install -m 0644 /tmp/base/lib/BEAST.base.jar /opt/beast2/lib/packages/BEAST.base.jar; \
    install -m 0644 /tmp/base/BEAST.base.src.jar /opt/beast2/lib/packages/BEAST.base.src.jar; \
    install -m 0644 /tmp/base/version.xml /opt/beast2/lib/packages/BEAST.base.version.xml; \
    install -m 0644 /tmp/app/lib/BEAST.app.jar /opt/beast2/lib/packages/BEAST.app.jar; \
    install -m 0644 /tmp/app/BEAST.app.src.jar /opt/beast2/lib/packages/BEAST.app.src.jar; \
    install -m 0644 /tmp/app/version.xml /opt/beast2/lib/packages/BEAST.app.version.xml; \
    rm -rf /opt/beast2/examples /opt/beast2/fxtemplates; \
    cp -a /tmp/app/examples /tmp/app/fxtemplates /opt/beast2/; \
    dpkg-deb -x "/tmp/$beagle_file" /tmp/beagle; \
    triplet="$(find /tmp/beagle/usr/lib -mindepth 1 -maxdepth 1 -type d -printf '%f\n')"; \
    cp -a "/tmp/beagle/usr/lib/$triplet"/. /opt/beagle/; \
    mkdir -p /opt/beagle/share/doc; \
    cp -a /tmp/beagle/usr/share/doc/libhmsbeagle1v5/copyright /opt/beagle/share/doc/; \
    rm -f /tmp/beast.tgz /tmp/base.zip /tmp/app.zip "/tmp/$beagle_file"; \
    rm -rf /tmp/base /tmp/app /tmp/beagle /var/lib/apt/lists/*

FROM docker.io/library/debian:12-slim@sha256:abd67ffcfa541b485a3dff59865ab629aa048a6c613e639d36e7456b0b229241 AS novnc

ARG NOVNC_VERSION=1.7.0
ARG NOVNC_SOURCE_SHA256=b1003a11b6e6e8d8f7f5e5586daae7f8ca651d8aee0aa155ff9ac841c48f52c6
ARG WEBSOCKIFY_VERSION=0.13.0
ARG WEBSOCKIFY_SOURCE_SHA256=b6413e364efd04f3c92ec8c17747e3c4adc20157c2ef1c5d019a26d944a46df8

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked set -eux; \
    rm -f /etc/apt/apt.conf.d/docker-clean; \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache; \
    for attempt in 1 2 3 4 5; do \
      rm -rf /var/lib/apt/lists/*; \
      apt-get -o Acquire::Retries=5 -o Acquire::http::No-Cache=true update \
      && apt-get -o Acquire::Retries=5 -o Acquire::http::No-Cache=true install -y --no-install-recommends ca-certificates curl \
      && break; \
      test "$attempt" -lt 5; \
      sleep $((attempt * 5)); \
    done; \
    curl --http1.1 -fL --retry 5 --retry-delay 5 --retry-all-errors \
      -o /tmp/novnc.tar.gz "https://github.com/novnc/noVNC/archive/refs/tags/v${NOVNC_VERSION}.tar.gz"; \
    echo "$NOVNC_SOURCE_SHA256  /tmp/novnc.tar.gz" | sha256sum -c -; \
    curl --http1.1 -fL --retry 5 --retry-delay 5 --retry-all-errors \
      -o /tmp/websockify.tar.gz "https://github.com/novnc/websockify/archive/refs/tags/v${WEBSOCKIFY_VERSION}.tar.gz"; \
    echo "$WEBSOCKIFY_SOURCE_SHA256  /tmp/websockify.tar.gz" | sha256sum -c -; \
    mkdir -p /opt; \
    tar -xzf /tmp/novnc.tar.gz -C /opt; \
    mv "/opt/noVNC-${NOVNC_VERSION}" /opt/noVNC; \
    tar -xzf /tmp/websockify.tar.gz -C /opt; \
    mv "/opt/websockify-${WEBSOCKIFY_VERSION}" /opt/websockify; \
    rm -f /tmp/novnc.tar.gz /tmp/websockify.tar.gz; \
    rm -rf /var/lib/apt/lists/*

FROM docker.io/library/debian:12-slim@sha256:abd67ffcfa541b485a3dff59865ab629aa048a6c613e639d36e7456b0b229241

ARG TARGETARCH
ARG BEAST_PACKAGE_VERSION=2.7.8
ARG BEAST_BUNDLE_VERSION=2.7.7
ARG BEAST_COMMIT=a40b83d4076119321e465b62df556afcd33385ff
ARG BEAST_BUNDLE_AMD64_SHA256=a866f3e5da4ef890a042f01849e32322aa0a8e16e3e1cb2c59f823de2611781a
ARG BEAST_BUNDLE_ARM64_SHA256=aa14e4a950fe2d9f3db24102a4e7365d8d42f79da1d9b1cdcf3016e927d18b9e
ARG BEAST_BASE_SHA256=c18e33dd3cbe126050a0881c658c0051495bcee0496384c5157006605b727f46
ARG BEAST_APP_SHA256=89088b592e635d47b735d5557d938d8a8d80965a9609466e6f3c42b4aba85001
ARG BEAGLE_VERSION=3.1.2+dfsg-13
ARG BEAGLE_AMD64_SHA256=0f3d4dd1cbab0ec7ac3bcb015025d9f3bc7498eb357b7319896aa87b166c4aa0
ARG BEAGLE_ARM64_SHA256=d972fcdad6f9584fd094a3f856a4059387c767b85f5a9d549430fad12a8cec37
ARG NOVNC_VERSION=1.7.0
ARG NOVNC_SOURCE_SHA256=b1003a11b6e6e8d8f7f5e5586daae7f8ca651d8aee0aa155ff9ac841c48f52c6
ARG WEBSOCKIFY_VERSION=0.13.0
ARG WEBSOCKIFY_SOURCE_SHA256=b6413e364efd04f3c92ec8c17747e3c4adc20157c2ef1c5d019a26d944a46df8

ENV DEBIAN_FRONTEND=noninteractive

COPY --from=assets /opt/beast2/ /opt/beast2/
COPY --from=assets /opt/beagle/ /opt/beagle/
COPY --from=novnc /opt/noVNC/ /opt/noVNC/
COPY --from=novnc /opt/websockify/ /opt/websockify/

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked set -eux; \
    rm -f /etc/apt/apt.conf.d/docker-clean; \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache; \
    for attempt in 1 2 3 4 5; do \
      rm -rf /var/lib/apt/lists/*; \
      apt-get -o Acquire::Retries=5 -o Acquire::http::No-Cache=true update \
      && apt-get -o Acquire::Retries=5 -o Acquire::http::No-Cache=true install -y --no-install-recommends \
        ca-certificates coreutils curl dbus-x11 findutils fontconfig fonts-dejavu-core \
        grep libasound2 libfontconfig1 libfreetype6 libglib2.0-0 libgtk-3-0 \
        libx11-6 libxext6 libxi6 libxrandr2 libxrender1 libxtst6 procps python3 \
        sed twm x11vnc xauth xdotool xvfb \
      && break; \
      test "$attempt" -lt 5; \
      sleep $((attempt * 5)); \
    done; \
    printf '%s\n' '#!/bin/sh' 'exec /opt/websockify/run "$@"' > /usr/local/bin/websockify; \
    chmod 0755 /opt/websockify/run /usr/local/bin/websockify; \
    mkdir -p /beast-packages /usr/share/beast2-taffish; \
    case "$TARGETARCH" in \
      amd64) beast_arch=x86; bundle_sha="$BEAST_BUNDLE_AMD64_SHA256"; beagle_sha="$BEAGLE_AMD64_SHA256" ;; \
      arm64) beast_arch=aarch64; bundle_sha="$BEAST_BUNDLE_ARM64_SHA256"; beagle_sha="$BEAGLE_ARM64_SHA256" ;; \
      *) echo "unsupported TARGETARCH: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    printf '%s\n' \
      'upstream_repo=https://github.com/CompEvol/beast2' \
      "upstream_tag=v${BEAST_PACKAGE_VERSION}" \
      "upstream_commit=${BEAST_COMMIT}" \
      "package_release_version=${BEAST_PACKAGE_VERSION}" \
      "complete_bundle_version=${BEAST_BUNDLE_VERSION}" \
      "complete_bundle_arch=${beast_arch}" \
      "complete_bundle_sha256=${bundle_sha}" \
      "beast_base_package_sha256=${BEAST_BASE_SHA256}" \
      "beast_app_package_sha256=${BEAST_APP_SHA256}" \
      "beagle_debian_version=${BEAGLE_VERSION}" \
      "beagle_debian_sha256=${beagle_sha}" \
      "novnc_version=${NOVNC_VERSION}" \
      "novnc_source_sha256=${NOVNC_SOURCE_SHA256}" \
      "websockify_version=${WEBSOCKIFY_VERSION}" \
      "websockify_source_sha256=${WEBSOCKIFY_SOURCE_SHA256}" \
      "architecture=${TARGETARCH}" \
      > /usr/share/beast2-taffish/source.txt; \
    dpkg-query -W -f='${Package}\t${Version}\t${Installed-Size}\n' > /usr/share/beast2-taffish/debian-packages.tsv; \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/*

COPY docker/beast2-launch /usr/local/bin/beast2-launch
COPY docker/beast2-package-manager /usr/local/bin/beast2-package-manager
COPY docker/beast2-gui /usr/local/bin/beast2-gui
COPY docker/beast2-smoke /usr/local/bin/beast2-smoke

ENV BEAST=/opt/beast2
ENV JAVA_HOME=/opt/beast2/jre
ENV PATH=/usr/local/sbin:/usr/local/bin:/opt/beast2/bin:/opt/beast2/jre/bin:/usr/sbin:/usr/bin:/sbin:/bin
ENV LD_LIBRARY_PATH=/opt/beagle
ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8
ENV HOME=/root
ENV LIBGL_ALWAYS_SOFTWARE=1
ENV _JAVA_AWT_WM_NONREPARENTING=1

RUN set -eux; \
    chmod 0755 /usr/local/bin/beast2-launch /usr/local/bin/beast2-package-manager /usr/local/bin/beast2-gui /usr/local/bin/beast2-smoke; \
    for command in beast beauti treeannotator logcombiner loganalyser densitree applauncher packagemanager; do \
      ln -s /usr/local/bin/beast2-launch "/usr/local/bin/$command"; \
    done; \
    beast2-smoke buildtime

EXPOSE 5801

WORKDIR /root

ENTRYPOINT []
CMD []

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=beast2
