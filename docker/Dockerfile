FROM traefik:v3.1

COPY traefik.yml /etc/traefik/traefik.yml
COPY dynamic.yml /etc/traefik/dynamic.yml

# file to store Let's Encrypt SSL
RUN touch /acme.json && chmod 600 /acme.json
