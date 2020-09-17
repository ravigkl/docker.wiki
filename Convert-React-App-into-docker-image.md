# Install create-react-app
$npm i -g create-react-app@3.4.1
# Create new project using create-react-app
$npm init create-react-app sample-app --use-npm

Change the directory to sample-app , $cd sample-app

# Create a Dockerfile at the root of the project
`
# fetch the official nodejs image
FROM node:13.12.0-alpine

#set the working directory
WORKDIR /app

ENV PATH /app/node_modules/.bin:$PATH

#install app dependencies
COPY package.json ./
COPY package-lock.json ./
RUN npm install --silent
RUN npm install react-scripts@3.4.1 -g --silent

COPY . ./

CMD ["npm", "start"]
`

#Add .dockerignore to expedite the local build since node_modules dependency will not be sent to docker deamon
`
    node_modules
    build
    .dockerignore
    Dockerfile
    Dockerfile.prod
    
`
# Build image locally using docker and run it interactive or detached mode
$docker build -t sample:dev .

**Note in Windows OS, run the below command using the Powershell(PS) else PWD will not work, if not using PS, then pass the complete path of PWD**

$docker run -it --rm -v ${PWD}:/app -v /app/node_modules -p 3001:3000 -e CHOKIDAR_USEPOLLING=true sample:dev

** Detach mode **
$docker run -itd --rm -v ${PWD}:/app -v /app/node_modules -p 3001:3000 -e CHOKIDAR_USEPOLLING=true sample:dev



#Production Dockerfile named as Dockerfile.prod, In case you are using React router then nginx/nginx.conf file would be required
`
#1 fetch the official nodejs image
FROM node:13.12.0-alpine as build

#2 set the working directory
WORKDIR /app
#step 3
ENV PATH /app/node_modules/.bin:$PATH

#4 install app dependencies
COPY package.json ./
#step 5
COPY package-lock.json ./
#step 6
#RUN npm install --silent
RUN npm ci --silent
#step 7
RUN npm install react-scripts@3.4.1 -g --silent
#step 8
COPY . ./
#step 9
RUN npm run build
#CMD ["npm", "start"]
#step 10
FROM nginx:stable-alpine
#step 11
COPY --from=build /app/build/ /usr/share/nginx/html
#in case react router is used
COPY nginx/nginx.conf /etc/nginx/conf.d/default.conf
#step 12
EXPOSE 80
#step 13
CMD ["nginx", "-g", "daemon off;"]

`

# docker-compose can be used to create multiple services and containers and make it up and down by single command
for development, the following the docker-compose.yml file
`
version: '3.7'

services:

    sample:
        container_name: sample
        build:
            context: ./
            dockerfile: Dockerfile
        volumes: 
            -  '.:/app'
            -  '/app/node_modules'
        ports:
            -  "3001:3000"
        environment: 
            -  CHOKIDAR_USEPOLLING=true
`

# Run and stop using docker-compose as follows
$docker-compose up -d --build
$docker-compose stop


# Dockerfile.prod for Production deployment on nginx server

**Dockerfile.prod**
`
#1 fetch the official nodejs image
FROM node:13.12.0-alpine as build

#2 set the working directory
WORKDIR /app
#step 3
ENV PATH /app/node_modules/.bin:$PATH

#4 install app dependencies
COPY package.json ./
#step 5
COPY package-lock.json ./
#step 6
#RUN npm install --silent
RUN npm ci --silent
#step 7
RUN npm install react-scripts@3.4.1 -g --silent
#step 8
COPY . ./
#step 9
RUN npm run build
#CMD ["npm", "start"]
#step 10
FROM nginx:stable-alpine
#step 11
COPY --from=build /app/build/ /usr/share/nginx/html
#in case react router is used
COPY nginx/nginx.conf /etc/nginx/conf.d/default.conf
#step 12
EXPOSE 80
#step 13
CMD ["nginx", "-g", "daemon off;"]

`

# docker-compose.prod.yml for docker-compose file
`
version: '3.7'

services:

    sample-prod:
        container_name: sample-prod
        build:
            context: ./
            dockerfile: Dockerfile.prod
        ports:
            -  '1337:80'
`

# Build the production docker image and run it
$docker build -f Dockerfile.prod -t sample:prod .
$docker run -it --rm -p 1337:80 sample:prod

# Use docker-compose for prod as docker-compose.prod.yml
`
version: '3.7'

services:

    sample-prod:
        container_name: sample-prod
        build:
            context: ./
            dockerfile: Dockerfile.prod
        ports:
            -  '1337:80'
`

# Fire up the container using docker-compose
$docker-compose -f docker-composer.prod.yml up -d --build


# Push code into Docker Hub
`
$docker build -f Dockerfile.prod -t ravigkl/sample:prod .
$docker build -t ravigkl/sample:dev .
or
$docker build -f Dockerfile -t ravigkl/sample:dev

$docker push ravigkl/sample:dev
$docker push ravigkl/sample:prod
`

# Run code from Docker Hub
$docker run -it --rm -p 3001:3000 ravigkl/sample:dev
$docker run -it --rm -p 1337:80 ravigkl/sample:prod

_Note: The prod will ask to allow the deployment and enable port to access
_