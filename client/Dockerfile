#ETAPA 1: CONSTRUCCIÓN DE LOS RECURSOS

FROM node:20 AS build

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

# /DIST 
RUN npm run build
#ETAPA 2: COSTRUCCIÓN DE LA IMAGEN FINAL
FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
