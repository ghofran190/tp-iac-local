FROM alpine:latest

RUN apk update && apk add nginx && rm -rf /var/cache/apk/*

RUN mkdir -p /usr/share/nginx/html /run/nginx

# Copier la config complète
COPY nginx.conf /etc/nginx/nginx.conf

# Page HTML
RUN echo "<h1>App deployed via Terraform IaC!</h1>" > /usr/share/nginx/html/index.html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
