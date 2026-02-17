# Utilise l'image officielle Node.js pour Next.js
FROM node:20-alpine

# Crée le dossier de l'app
WORKDIR /app

# Copie les fichiers de dépendances
COPY package.json package-lock.json* ./

# Installe les dépendances
RUN npm install

# Copie le reste du code
COPY . .

# Build l'app Next.js
RUN npm run build

# Expose le port interne (pas mappé par Compose, géré par Traefik)
EXPOSE 3000

# Commande de démarrage
CMD ["npm", "start"]
