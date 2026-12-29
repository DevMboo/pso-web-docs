# PSO orchestrator

> The original orchestrator of PSO Web, --runtime pso - what it adds to the NestJS one, how to create and run it, and when to choose it.

The PSO orchestrator runs on `@pso/http`, without another framework. Ask for it with `--runtime pso`:

```bash
pso create workspace shop
cd shop
pso create orchestrator gateway --runtime pso
pso create service catalog
pso dev --install
```

`pso.workspace.json` records it as `"runtime": "node"`, `"role": "orchestrator"`, without `framework`. An orchestrator created before the NestJS one existed is a PSO orchestrator, and nothing changes in it.

## When to choose it

| You need, in the orchestrator | Page |
|---|---|
| real-time messages to the browser | [Channels](orchestrator/connections/channels.md) |
| to receive and return files | [File uploads and downloads](orchestrator/requests/file-uploads.md) |
| to publish or consume events | [PSO Dispatch](dispatch/overview.md) |
| to pass a request on as a stream, without reading it | `Upstream.forward` ([service clients](orchestrator/connections/upstream-clients.md)) |
| the 0.1 project layout | `--structure legacy` |

For anything else both orchestrators do the same, with the same modules, routes, security, generators and container. The [comparison](orchestrator/architecture.md#which-orchestrator) lists every difference.

## What a controller looks like

```ts
// users/controllers/users.controller.ts
import { Controller, RestController, Get, Post, Delete, Param, Body } from "@pso/http";
import { UsersService } from "../services/users.service";
import { CreateUserDto } from "../dto/request/create-user.dto";

@Controller()
@RestController("/users")
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get("/")
  async findAll() { return this.usersService.findAll(); }

  @Get("/:id")
  async findById(@Param("id") id: string) { return this.usersService.findById(id); }

  @Post("/")
  async create(@Body(CreateUserDto) dto: CreateUserDto) { return this.usersService.create(dto); }

  // decorated but NOT declared in ROUTES.pso.ts: must never become an endpoint
  @Delete("/:id")
  async remove(@Param("id") id: string) { return this.usersService.remove(id); }
}
```

`@Controller()` marks the class and `@RestController("/users")` gives the path. `@Body(CreateUserDto)` receives the class that has the rules. As in every PSO orchestrator, a method exists for a client only when `ROUTES.pso.ts` declares it.

## Move from one to the other

PSO has no command that converts an orchestrator. A workspace may have both, so move one module at a time:

1. create the new orchestrator beside the old one;
2. generate the module there (`pso make:crud`, `pso make:module`), or copy it and rewrite its controllers and the import of `@Injectable` ([the two forms](orchestrator/controllers.md));
3. run `pso validate` and compare `pso routes:list`;
4. point the frontends at the new one (`orchestrator.service` in `FEI.pso.ts`).

`MODULE.pso.ts`, `ROUTES.pso.ts`, the DTOs, the mappers and the contracts do not change.

## Common mistakes

- Creating the orchestrator without `--runtime pso` and then running `pso channels:enable`: the NestJS orchestrator refuses it.
- Importing `@nestjs/common` here. The decorators of this orchestrator come from `@pso/http`.

## Next steps

- [Controllers](orchestrator/controllers.md) and [routing](orchestrator/routes.md)
- [Your first orchestrator](getting-started/first-orchestrator.md)
