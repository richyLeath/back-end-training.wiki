## Define the repository interfaces/classes to be used by a service

We make the Repo classes injectable, meaning they can be injected in to other classes for use.

```
import { injectable } from "tsyringe";

export interface Repo {
  get(): string;
}

@injectable()
export class RepoOne implements Repo  {
  get() {
    return "One";
  }
}

@injectable()
export class RepTwo implements Repo {
  get() {
    return "Two";
  }
}
```

## Create a service class which makes use of the repo class and is also injectable itself

The AService class sets up in its constructor parameter to use a Repo object, this will be injected in to the AService class 
```
import { inject, injectable } from "tsyringe";
import { Repo} from "./Repo";

@injectable()
export class AService {

  constructor(@inject("Repo") private repository: Repo) {}

  get() {
    return this.repo.get();
  }
}
```

## The controller class will makes use of the service class and is also injectable itself

The Controller class sets up in its constructor parameter to use a AService object, this will be injected in to the Controller class

```
import { inject, injectable } from "tsyringe";
import { AService } from "./Service";

@injectable()
export class Controller {
  constructor(@inject(AService) private service: AService) {}

  open() {
    return `Opening ${this.service.get()}`;
  }
}
```

## In the index.ts, we make use of the Controller but also need to set which Repo class we are using (as Repo is an interface)

First we register with the tsyringe container an instance of the RepoTwo class against the "Repo" string, which is used in the injection to the AService class.

Then we use the container to resolve the Controller, which will create an object of the Controller and will also create the other objects being injected within the contained classes e.g. AService, Repo.

```
import "reflect-metadata";
import { Controller } from "./Controller";
import { container } from "tsyringe";
import { RepoTwo } from "./Repo";

container.registerInstance("Repo", new RepoTwo());
const controller = container.resolve(Controller);
```