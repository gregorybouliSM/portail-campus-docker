FROM nginx:1.27-alpine

# Numéro de groupe affiché sur la page (valeur transmise par compose.yaml / .env)
ARG GROUPE=XX

COPY default.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/index.html
RUN sed -i "s/__GROUPE__/${GROUPE}/g" /usr/share/nginx/html/index.html

EXPOSE 80
