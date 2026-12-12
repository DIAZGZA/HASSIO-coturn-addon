# Utiliza el argumento BUILD_FROM que Home Assistant proporciona.
# Si no se proporciona, usa una imagen base por defecto (buena práctica).
ARG BUILD_FROM=ghcr.io/home-assistant/amd64-base:latest
FROM $BUILD_FROM

# A partir de aquí, tu Dockerfile continúa normalmente.
# Ejemplo: Instalar coturn usando el gestor de paquetes de Alpine (apk)
RUN apk add --no-cache coturn
FROM $BUILD_FROM
ARG BUILD_FROM
ENV BASE_IMAGE=$BUILD_FROM

LABEL \
  io.hass.version="1.0.1" \
  io.hass.type="app" \
  io.hass.arch="amd64"

RUN apk add --no-cache \
    coturn \
    bind-tools

COPY detect-external-ip.sh /usr/local/bin/detect-external-ip
RUN chmod +x /usr/local/bin/detect-external-ip

COPY run.sh /run.sh
RUN chmod +x /run.sh

CMD ["/run.sh"]
