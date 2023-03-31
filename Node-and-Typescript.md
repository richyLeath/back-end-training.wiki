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

## Creating a server to respond to requests

### The app.ts

The app file uses express and routines within to handle the requests
The body-parser allows us to parse the request body. The json method is called to look for json data in the incoming request, extract the json data to the body key.
We call out to the todoRoutes which uses express Routes to handle the different requests.

```

import express, { Request, Response, NextFunction } from 'express';
import todoRoutes from './routes/todos';
import {json} from 'body-parser';

const app = express();

// parse the incoming json data in the requrest body
app.use(json());

// for request from the /todos page, use the todoRoutes function
app.use('/todos', todoRoutes);

// this handles any errors that fall through
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {

    res.status(500).json({message: err.message});
});

app.listen(3000);
```

### The routes/todos.ts

Use Router from express to setup the different requests for the routes. 
The post command will use the createToDo function from the todos to handle the post request.

```
import {Router} from 'express';
import { createTodo } from '../controllers/todos';

// this sets up the routes
const router = Router();

router.post('/', createTodo);

router.get('/');

router.patch('/:id');

router.delete('/:id');

export default router;
```

### The controllers/todos.ts

The createTodo function of type RequestHandler handles the post request, creating a new Todo item and adding it to our array (normally this would be db stored).
It then responds by sending a message back to the client, along with an object holding the new Todo object.

```
import { RequestHandler } from "express";
import {Todo} from '../models/todos';

// This would normally be replaced by connecting to the DB
const TODOS : Todo[]= [];

// A more efficient way of writing a handler function for the request, create a RequestHandler so it knows the arguments
export const createTodo : RequestHandler = (req, res, next) => {
  const text = (req.body as {text: string}).text;
  const newTodo = new Todo(Math.random().toString(), text);

  TODOS.push(newTodo);
 
  res.status(201).json({message: 'Created the todo.', createdTodo: newTodo});
};
```



