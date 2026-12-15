ARG BUILD_FROM
FROM ${BUILD_FROM}

# Our own provider keys (Spotify, Last.fm, fanart.tv ...) are a BUILD SECRET:
#   docker build --secret id=apex_audio_app_vars,src=app_vars.json ...
# They land in the image as /etc/apex-audio/app_vars.json and never in git.
# Upstream's credential bundle (helpers/app_secrets.json) is licensed to
# upstream's builds only and is never added here.
RUN --mount=type=secret,id=apex_audio_app_vars,required=false \
    mkdir -p /etc/apex-audio \
    && if [ -s /run/secrets/apex_audio_app_vars ]; then \
        install -m 0644 /run/secrets/apex_audio_app_vars /etc/apex-audio/app_vars.json; \
    fi \
    && test ! -e /app/venv/lib/python3.14/site-packages/music_assistant/helpers/app_secrets.json

COPY rootfs /

ARG BUILD_ARCH
ARG BUILD_VERSION
LABEL \
    io.apexos.type="addon" \
    io.apexos.name="Lareton Audio" \
    io.apexos.version="${BUILD_VERSION}" \
    io.apexos.arch="${BUILD_ARCH}" \
    org.opencontainers.image.title="Lareton Audio" \
    org.opencontainers.image.source="https://github.com/apexinfosysindia/addons" \
    org.opencontainers.image.licenses="Apache-2.0"

ENTRYPOINT ["/usr/bin/tini", "-s", "--", "/usr/local/bin/apex-audio-run"]
