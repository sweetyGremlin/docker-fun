FROM nginx:1.29.1-alpine
EXPOSE 8080
RUN apk --update add postgresql-client
COPY Nginx/src/html /usr/share/nginx/html
COPY Nginx/config/default.conf /etc/nginx/conf.d/default.conf