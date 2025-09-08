# Step 1: Build stage (Node.js for React/Vite)
#we are installing the node 18 version
# we are just building the app.
#so we named the stage as build stage. we do all the process as we have done for the previous ones.
FROM node:18 AS build-stage 
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Step 2: Runtime stage (Tomcat for serving)
# over the docekr we are trying to install a linux machine. over the linux machine we are trying to install the tomcat.
# we are going to remove all the files in the /usr/local/tomcat/webapps/* path.
# nexr we are going to create an ecommerce folder. it is mandate to use the name as "ecommerce" only.
FROM tomcat:9-jdk17
RUN rm -rf /usr/local/tomcat/webapps/*

# Copy React build output into Tomcat webapps
COPY --from=build-stage /app/dist /usr/local/tomcat/webapps/ecommerce

EXPOSE 8082
CMD ["catalina.sh", "run"]
