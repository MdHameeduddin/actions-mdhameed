# --- Stage 1: Build the Vite + React app ---
FROM node:22-alpine AS build
WORKDIR /app

# Install dependencies first (cached layer). Requires package-lock.json.
COPY package*.json ./
RUN npm ci

# Copy the rest of the source and build (tsc -b && vite build -> ./dist)
COPY . .
RUN npm run build

# --- Stage 2: Serve the static build with Nginx ---
FROM nginx:alpine

# Optional SPA fallback so client-side routes (e.g. /todos) don't 404 on refresh
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy Vite's build output (dist) into Nginx's web root
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]