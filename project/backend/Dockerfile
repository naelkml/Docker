FROM node:20-alpine

WORKDIR /backend


RUN chown -R node:node /backend

USER node


COPY --chown=node:node package*.json ./
RUN npm install


COPY --chown=node:node . .

EXPOSE 3001
CMD ["npm", "run", "dev"]
