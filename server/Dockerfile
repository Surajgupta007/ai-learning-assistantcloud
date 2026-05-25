FROM node:20-alpine

# Install build dependencies if needed (e.g., pdf-parse, bcrypt might require make/python in some environments)
# alpine usually needs some tools if binary packages are compiled.
RUN apk add --no-cache python3 make g++

WORKDIR /app

COPY package*.json ./

RUN npm install --only=production

COPY . .

EXPOSE 5001

CMD ["npm", "start"]
