# 1. Base image (lightweight web server)
FROM nginx:alpine

# 2. Optional metadata
LABEL maintainer="unnaqibm"

# 3. Create a simple custom landing page
RUN echo "<h1>Built by Jenkins & Pushed to Docker Hub</h1>" > /usr/share/nginx/html/index.html

# 4. Document the port the container listens on
EXPOSE 80

# 5. Keep Nginx running in the foreground
CMD ["nginx", "-g", "daemon off;"]
