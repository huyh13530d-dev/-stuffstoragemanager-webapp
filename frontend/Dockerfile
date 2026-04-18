FROM ghcr.io/cirruslabs/flutter:stable AS build
WORKDIR /app

COPY pubspec.yaml pubspec.lock* ./
RUN flutter pub get

COPY . .
RUN flutter build web --release

FROM nginx:alpine
COPY nginx-pwa.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /app/build/web /usr/share/nginx/html

EXPOSE 8080

CMD ["/bin/sh", "-c", "PORT=${PORT:-8080} envsubst < /etc/nginx/templates/default.conf.template > /etc/nginx/conf.d/default.conf && echo '=== Generated nginx config ===' && cat /etc/nginx/conf.d/default.conf && echo '=== End config ===' && nginx -t && nginx -g 'daemon off;'"]
