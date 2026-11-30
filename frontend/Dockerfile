FROM node:20-alpine AS build

WORKDIR /app

RUN apk add --no-cache git
RUN git clone -b develop https://github.com/MattuSani/SomeBankingApp.git /tmp/repo
WORKDIR /tmp/repo/frontend

RUN npm ci
RUN npm run build

FROM nginx:alpine
COPY --from=build /tmp/repo/frontend/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]