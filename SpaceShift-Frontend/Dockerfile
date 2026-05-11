# Stage 1: Build
FROM node:20-alpine AS build
WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm install --legacy-peer-deps

# Copy source code
COPY . .

# Build the application
# We increase memory limit as the build is heavy
ENV NODE_OPTIONS="--max-old-space-size=2048"
RUN npm run build

# Stage 2: Runtime
# TanStack Start / Nitro requires a Node runtime for SSR
FROM node:20-alpine
WORKDIR /app

# Copy the output from the build stage (Nitro server and public assets)
COPY --from=build /app/.output ./.output

# Set environment variables for Nitro server
ENV HOST=0.0.0.0
ENV PORT=3000
ENV NODE_ENV=production

# Expose the server port
EXPOSE 3000

# Run the Nitro server
CMD ["node", ".output/server/index.mjs"]
