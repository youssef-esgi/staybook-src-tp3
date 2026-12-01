# Front StayBook — étape 2 du durcissement (TP 3, partie 2.4) : une image de base à jour.
# 1. nginx 1.31 au lieu de 1.27 : les failles connues de l'ancienne version sont corrigées.
# 2. Variante « slim » : moins de paquets installés = moins de failles à corriger demain.
# 3. apk upgrade : applique les correctifs publiés depuis la construction de l'image de base.
FROM nginxinc/nginx-unprivileged:1.31-alpine-slim

USER root
RUN apk upgrade --no-cache

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY public /usr/share/nginx/html

# UID numérique (et non un nom) : Kubernetes doit pouvoir vérifier que ce n'est pas root sans lire /etc/passwd
USER 101

EXPOSE 8080
