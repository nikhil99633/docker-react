FROM node:14-alpine
WORKDIR /usr/apps
COPY ./package.json ./
RUN npm install
COPY ./ ./
CMD [ "npm", "start" ]
