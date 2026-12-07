# Use a lightweight Nginx web server image
FROM nginx:alpine

# Copy all game files into Nginx's default web directory
COPY . /usr/share/nginx/html

# Document that the container listens on port 80
EXPOSE 80