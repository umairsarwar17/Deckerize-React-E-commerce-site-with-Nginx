# First select base image we will use node as a base image because our site is node base  means react use node js 
# we use alpine because its small size image 
FROM node:24-bullseye
# Then we will create a working directory where we will  copy all the data from website to our container 
WORKDIR /app
#here we copied all the dependenties from package.json(written by developer) to our container(means which these need to install to use it)
COPY package*.json ./
#After getting dependenies now what we have to do with this?
# exactly we will install them so for this
RUN npm install
# After installing dependencies next we need code in our website na so now we will copy the whole code in our container
# first . is for code location means we use it when our dockerfile and  rest code in a single folder if dockerfile is in seprate folder
# we will provide the path of that folder 2nd is where to copy like here we are copied in same conatiner so use .
COPY . .
#After this its may be the part of dockerfile or not but best is to specify the port for where website will be deployed
EXPOSE 4000
# After this we simply write cmd it will tell what will be run as the container start
# we can specfied this by package.json in start script
CMD ["node", "server.js"]

