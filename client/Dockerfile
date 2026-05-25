# Step 1: Build the React application
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .

# Overwrite/Create production env file with relative URLs for proxy routing
RUN echo "VITE_API_URL=/api/v1" > .env.production
RUN echo "VITE_API_BASE=" >> .env.production

RUN npm run build

# Step 2: Serve the built application with Nginx
FROM nginx:alpine
# Copy the custom Nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf
# Copy built files from the build stage
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
