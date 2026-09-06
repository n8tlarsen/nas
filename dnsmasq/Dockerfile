FROM alpine:latest
ARG IMMICH_DOMAIN_NAME
ARG IMMICH_SUBNET_IP
RUN apk update && apk --no-cache add dnsmasq
RUN mkdir -p /etc/default && echo -e "ENABLED=1\nIGNORE_RESOLVCONF=yes" > /etc/default/dnsmasq
COPY dnsmasq.conf /etc/dnsmasq.conf
RUN sed -i -e "s/%IMMICH_DOMAIN_NAME%/${IMMICH_DOMAIN_NAME}/" \
    -e "s/%IMMICH_SUBNET_IP%/${IMMICH_SUBNET_IP}/" /etc/dnsmasq.conf
EXPOSE 53/udp
ENTRYPOINT ["dnsmasq", "--no-daemon", "-q"]
