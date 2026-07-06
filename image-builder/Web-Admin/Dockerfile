# Stage 1: Build React App
FROM node:20-alpine AS build-stage
WORKDIR /app
COPY package*.json ./
RUN npm install --legacy-peer-deps
COPY . .
RUN npm run build

# Stage 2: Sajikan menggunakan Nginx ringan
FROM nginx:alpine
# KOREKSI: Masukkan konfigurasi fallback router
# COPY nginx.conf /etc/apache2/sites-available/default.conf 

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build-stage /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]