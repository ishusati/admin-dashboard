# Stage 1: Build the React application
FROM node:22-alpine AS build

WORKDIR /app
ARG REACT_APP_BASE_URL=http://localhost:9000
ENV REACT_APP_BASE_URL=${REACT_APP_BASE_URL}

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Stage 2: Run the built client with Node.js
FROM node:22-alpine AS runtime

WORKDIR /app
RUN npm install --global serve
COPY --from=build /app/build ./build

EXPOSE 3000

CMD ["serve", "-s", "build", "-l", "3000"]
