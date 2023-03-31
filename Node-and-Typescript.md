## Intro

Node cannot run a typescript file, you first need to compile it to javascript.e.g

tsc app.ts

node app.js

## Setup
* Create a project in visual code
* Set it to use typescript as the project
* Do the initial install of files required (Can just accept defaults when asked) **npm init**
* Run **tsc --init** to setup the typescript side of things.
* Update the tsconfig.json file
  * can set the target e.g. es2018
  * "moduleResolution" : "node"
* Install the dependencies: **npm install --save express body-parser**
* Install nodemon to avoid having to restart node after each changed: **npm install --save-dev nodemon**
* Intall node types that are required for typescript with node: **npm install --save-dev @types/node**



