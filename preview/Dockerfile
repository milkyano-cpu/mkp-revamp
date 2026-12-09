# TEMP client preview of site/ (noindex). Build context = repo root.
FROM nginx:1.27-alpine
RUN rm -rf /usr/share/nginx/html/* /etc/nginx/conf.d/default.conf
COPY preview/nginx.conf /etc/nginx/conf.d/mkp-preview.conf
COPY site/ /usr/share/nginx/html/
EXPOSE 80
