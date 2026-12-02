# --- Stage 1: Build the React App ---
FROM node:22-alpine AS build
WORKDIR /app

# Copy package files FIRST to leverage Docker caching
COPY package*.json ./

# CRITICAL: Install dependencies inside the container
RUN npm ci 

# Copy source code
COPY . .

# Now this command will work because 'tsc' is installed via npm ci
RUN npm run build

# --- Stage 2: Serve with Nginx ---
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]