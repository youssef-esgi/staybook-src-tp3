# Front StayBook — étape 1 du durcissement (TP 3, partie 2.3) : ne plus tourner en root.
# Image de base « unprivileged » : nginx y tourne sous l'utilisateur 101 et écoute sur 8080
# (un utilisateur ordinaire ne peut pas ouvrir un port inférieur à 1024).
# La version de nginx, elle, n'a pas changé : 1.27, comme avant.
FROM nginxinc/nginx-unprivileged:1.27-alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY public /usr/share/nginx/html

# UID numérique (et non un nom) : Kubernetes doit pouvoir vérifier que ce n'est pas root sans lire /etc/passwd
USER 101

EXPOSE 8080
