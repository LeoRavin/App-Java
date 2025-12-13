FROM node:18-alpine AS frontend
WORKDIR /app
COPY . . 
RUN npm install
RUN npm run build 
#npm start will start the app directly 
#npm build --> Just create a build package but does'nt executes it
FROM nginx:alpine
COPY --from=frontend /app/build /usr/share/nginx/html
EXPOSE 80
