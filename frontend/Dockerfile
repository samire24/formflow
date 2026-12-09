# frontend image
FROM nginx:1.27-alpine

# version label
ARG APP_VERSION=unknown

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/index.html
RUN echo "${APP_VERSION}" > /usr/share/nginx/html/version.txt

EXPOSE 80
