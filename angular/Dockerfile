# Angular 6 needs an old Node.js. It is used only to build; the finished image holds just the web pages and nginx.
FROM node:10-buster AS build
WORKDIR /app
COPY . .
# The versions of that time: later ones of rxjs and others no longer fit Angular 6.
RUN npm install --no-audit --no-fund --before=2018-11-15
RUN node --max_old_space_size=2048 node_modules/@angular/cli/bin/ng build --prod --progress=false

FROM nginx:stable-alpine
RUN apk upgrade --no-cache && rm -rf /usr/share/nginx/html/*
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/angular6-realworld-highly-scalable-application/ /usr/share/nginx/html/
RUN test -f /usr/share/nginx/html/index.html && nginx -t
EXPOSE 80
