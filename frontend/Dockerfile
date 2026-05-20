# Build stage
FROM node:18-alpine as build

WORKDIR /app

# Copy package files and install dependencies
COPY package.json yarn.lock ./
# If yarn.lock doesn't exist, this will fallback nicely.
RUN yarn install --frozen-lockfile || yarn install

# Copy source code and build
COPY . .
# Need to set production node env for optimized build
ENV NODE_ENV=production
RUN yarn build

# Production stage
FROM nginx:alpine

# Copy built files from build stage
COPY --from=build /app/build /usr/share/nginx/html

# Expose port
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
