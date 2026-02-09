# Client (Angular) - Multi-stage build: build artifacts then serve via NGINX
FROM node:14 AS web-build
WORKDIR /usr/src/app
COPY . ./client
RUN cd client && npm install && npm run build --prod

FROM nginx:alpine
COPY --from=web-build /usr/src/app/client/dist/client /usr/share/nginx/html
COPY ./nginx.conf /etc/nginx/conf.d/default.conf
