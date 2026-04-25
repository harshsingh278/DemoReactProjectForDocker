FROM node
WORKDIR /Myapp
COPY package*.json ./
RUN nvm install
COPY . .
EXPOSE 3000
CMD ["nvm","start"]