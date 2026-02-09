# Node API - Multi-stage build
FROM node:14 AS node-build
WORKDIR /usr/src/app
COPY . ./nodeapi
RUN cd nodeapi && npm install

FROM node:14
WORKDIR /usr/src/app
COPY --from=node-build /usr/src/app/nodeapi ./nodeapi
RUN ls -la nodeapi
EXPOSE 5000
CMD ["sh", "-c", "cd nodeapi && npm start"]
