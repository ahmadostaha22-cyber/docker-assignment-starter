FROM node:22-alpine
WORKDIR /application
COPY package.json package-lock.json ./
RUN npm ci
COPY app.js message.txt ./
EXPOSE 3000
CMD ["npm", "start"]
