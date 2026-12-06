# Use an official lightweight Node.js base image
FROM node:18-alpine

# Set the working directory inside the container
WORKDIR /app

# Copy package.json first so the dependency layer is cached
COPY package*.json ./

# Install dependencies (express, axios)
RUN npm install

# Copy the rest of the source code (app.js)
COPY . .

# Product Service listens on port 3001
EXPOSE 3001

# Start the service
CMD ["node", "app.js"]