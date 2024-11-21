# The project is spread between a tree of files. The most important of these trees is **src**, the **source** files.

***

## datatables
This folder contains the CSV files which are effectively the tables within the database.

***

## dist
When you run the `start` script it runs _"npm run build && electron src/electron/main.js"_ which effectively builds the app with vite. Then it calls the electron loader which is pointed to the main.js in the electron files starting the application.

***

## node_modules
This folder is added to the _.gitignore_ because it is large and contains all the dependencies for the project. When you run `npm install` this is where new or missing packages are installed.

***

## public
This folder contains a template index.html which helps vite to build the project as when _"vite build"_ is called it does not create a index.html, only the CSS and JS files are built. Thanks to a package, "vite-plugin-static-copy", it can create / add a index.html file to the dist directory everytime the project is built.

***

## src:


### assets
This folder contains visual altering assets, the CSS file(s).

### components
This folder probably won't be necessary but it is for any global components that are used across the different **view** files. (ex: Search.vue)

### electron
This folder contains all the project relevant information regarding electron.

* **main.js** defines how the electron app is made using methods like _createWindow_. It also connects the database to the window of the application.
* **database.js** defines the database connection (in our case to the sqlite file) and defines the methods that can be called by the frontend and will query the database returning information.
* **preload.js** defines a bridge between electrons renderer and the database's API, essentially making **database.js** available to the electron application and front end.

### router
This folder contains a index.js which defines the router for the application, the "tab" or window switcher, switching between the different _.vue_ files in the "views" folder.

### views
Contains the views of the front end of the application. This is where page specific html, js, and css is defined.

### App.vue
This file defines the router and works in conjunction with the **index.js** in the router folder to define where each page links.

### main.js
This is the **main.js** of vue, defining where the CSS file is located and creating the vue app.

### router.js
This also works in conjunction to develop the vue router.

***

## .gitignore
Defines the files & folders to be ignored when creating a commit.

## DMS-Project / DMS-Project.sqlite
The project database.

## package.json
This defines the information of the application like name, version, scripts (for running it), devDependencies, and dependencies.

## package-lock.json
This file is automatically manage by `npm` and is created whenever running `npm install`

## README.md
The project Readme seen on the github home page.

## vite.config.js
This defines the configuration of vite. 