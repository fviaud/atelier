# Use official nginx image
FROM nginx:alpine

# Create directory for the volume
RUN mkdir -p /usr/share/nginx/html


# Copy the HTML file to the nginx html directory
COPY index.html /usr/share/nginx/html/

# Create a volume mount point for custom content
VOLUME /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Nginx will start automatically, no need for CMD
