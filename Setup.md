# Setup

Here you will find a brief description, on how to set up your local development environment.<br>
After following these steps, you will be able to:
* Get all the tools needed
* Clone the repository.
* Get all the needed dependencies
* Build the project locally
* Test it on your machine
* Push your changes and trigger a rebuild and deployment on the live server

## Tools
We are using some tools that are needed or recommended.

### Visual Studio Code
While it is not necessary, I would suggest to use Visual Studio Code.<br>
You can get the latest version for your platform here:<br>
[https://code.visualstudio.com/download](https://code.visualstudio.com/download)

#### Plugins
Here is a list of plugins I am using, in no particular order:
* 

### Git
You will need some form of a git client. You can use a VS Code extension, the GitHub client or the CLI.

### Docker (Desktop)
It is the easiest way to get a local Postgres database up and running.<br>
Docker Desktop is the most convenient way to get Docker with an GUI to manage it.<br>
[https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)

After installing, you will get a suggestion for a Postgres container:
![grafik](https://user-images.githubusercontent.com/6331964/188328075-a8413a4f-5aba-4a09-9af6-d038d35f7474.png)

If you want to install it manually, you will find the image here:<br>
[https://hub.docker.com/_/postgres/](https://hub.docker.com/_/postgres/)

### Node.js
You will need to have installed Node.js.<br>
This code is tested with version 17.16.00. You can find out your current version by typing `node -v` to the command line.
You will find an installer for your operating system here:<br>
[https://nodejs.org/en/](https://nodejs.org/en/)

### Blitz.js
This project is build with blitz. Blitz is installed with npm which comes with node.
Please use this command:<br>
`npm install -g blitz`<br>
Official website [https://blitzjs.com/](https://blitzjs.com/)
<br><br>
You will need blitz to run the development version and also to add new stuff.

## Clone
Open your preferred git client and clone this repository:<br>
`https://github.com/Aurjay/Tech_Labs_Sustainablity.git`<br>

The following steps are for [GitHub Desktop](https://desktop.github.com/), but should be similar with other clients.
![grafik](https://user-images.githubusercontent.com/6331964/188328766-0b53de61-cbab-46f1-bfa8-0d7349a99dc7.png)
![grafik](https://user-images.githubusercontent.com/6331964/188328774-cf885e76-99ce-4723-a122-e569516ebed5.png)

## Get dependencies
Open the project folder in your editor and run `npm install` in the terminal.

## Build locally
Before we can run the first local build, we have to connect our local Postgres database to the project.<br>
Please make sure, that the Postgres docker container is running<br>
You will need the connection string:<br>
![grafik](https://user-images.githubusercontent.com/6331964/188329182-6f61dac7-82b2-40bc-8b05-a5e02f9fa524.png)

Add a new file .env.local and put in the following code:<br>
`DATABASE_URL=postgres://postgres:postgrespw@localhost:49153/Tech_Labs_Sustainablity`<br>
You maybe have to modify the connection string, to match your Postgres setup and location.<br>
Now we can start the development server by typing in<br>
`blitz dev`<br>
This will build and run a local test server. You can access it by visiting [localhost:3000](localhost:3000) in your web browser.

## Push changes and rebuild
Currently every commit to main will lead to an automatic build and deployment on the live server.<br>
You can see the result here, [https://blitzapp-0p81.onrender.com](https://blitzapp-0p81.onrender.com). It can take up to 30 second to load the page after it was not visited for a while (due to the free plan). A Build will take about 5-10 minutes. 