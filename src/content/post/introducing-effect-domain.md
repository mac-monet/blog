---
title: "Introducing effect-domain"
description: "An Effect-native library for modelling your data once and projecting it to REST, RPC, MCP, and frontend state."
publishDate: "2026-08-08"
tags: ["effect", "typescript", "graphql"]
coverImage:
  src: "../../assets/effect-domain-header.png"
  alt: "The GraphQL logo dissolving into particles that reform as the Effect logo"
---

[Effect-domain](https://github.com/mac-monet/effect-domain) is a new Effect-native library for creating your data models as a singular source of truth, and to serve it multiple ways with projections.

REST APIs, RPC, MCP, frontend state, whatever. Static routes or declarative dynamic routes. All simple compositions on top of a singular graph defined with effect-domain.

## But why?

Today, writing backend systems begins simple but becomes complex quickly. You start with a single transport, just simple REST routes. But 2 months later, you might need to integrate MCP, GraphQL or RPC. So you import a new library, like trpc, MCP sdk, or graphql-yoga depending on what you need. But each one requires translating your data or functions to the new interface. Each is a whole different subsystem you have to maintain, just to serve the same data for a new customer.

There's few annoyances as bad as needing to repeat yourself, or copy code, or worse yet, *translate* code just to fulfill an interface. AI makes this easier, but only because we don't have to think about it.

Back in the stone ages, aka pre-Opus 4.5, I got tired of rewriting my data models for different purposes. Why can't I just write my source of truth once, as types?

Yes I could custom wire up some functions, make endpoints and gql resolvers, make sure the types align, etc. But it nagged me.

## A bit on GraphQL

I'm a huge fan of the IDEA of GraphQL. Its core inspiration and design make sense, you *should* be able to declare the data you need, and I'm a sucker for declarative systems (Terraform ruined me many years ago, nothing has lived up). But it's not hard to find its criticisms. N+1 issues, dealing with a bespoke GQL schema, and so much incidental complexity.

I also at the time had been diving deep into Effect. I fell in love instantly. One small set of dependencies to get me this amount of power is really unheard of in Typescript world.

The core ideas behind GraphQL, declarative data fetching, match the thesis of Effect to a T. And it turns out Effect also solves a lot of GraphQL's fundamental problems, if you're willing to accept its constraints (I am).

- Request batching makes N+1 go away, no data loaders needed
- Schemas can represent data in an expressive manner in pure TS
- Clean composition of logic via code-as-data makes resolvers simple and reusable
- \+ all of the other benefits, like composition of services, declaration of dependencies, testing, observability, etc etc.

The path was clear. Effect did not have a GraphQL library, so I set out to create a code-first GraphQL library for Effect.

However, as I slopped through this, I kept finding this dual layering to be more and more intrusive. Converting from Effect schema to a graphql schema was already a bit of a pain. But the most egregious was lowering from the Effect down to graphql-js, using tons of glue. I felt like I was degrading my code, performance and sanity just to appease the graphql runtime.

The realization came with a simple question. Why even deal with GraphQL at all? My Effect schema is already my source of truth. Effect comes with a runtime. I already have most of the pieces, the only thing graphql-js was giving me was a graph structure and traversal.

With modern tools and capabilities, we have the opportunity to rethink the systems we took for granted for so long. GraphQL had a lot of great ideas, but so much legacy cruft that held it back from its true potential. Can we build something better?

Effect-domain is my answer to this, made 10x simpler with the abstractions offered by Effect.

## A deeper look

Domain is built on the functional idea that we can model our system once and have multiple *projections* for the data, based on what our consumers need. I tried to make the minimal set of public APIs needed to get payoffs on multiple fronts, relying on Effect's core libraries to compose with for anything users might need.

Here's some quick examples. Keep in mind these are overly simplified to illustrate the point of the library. You can look in the [`/examples`](https://github.com/mac-monet/effect-domain/tree/main/examples) directory for more realistic examples:

Lets create our data model first. As you can see below, it looks like a normal GraphQL schema declaration, but using Effect schema instead.

```ts
class UserNotFound extends Schema.TaggedErrorClass<UserNotFound>()("UserNotFound", {
  id: Schema.String,
}) {}

const Post = node(
  "Post",
  Schema.Struct({
    id: Schema.String,
    title: Schema.String,
    authorId: Schema.String,
  }),
  {},
)

const User = node(
  "User",
  Schema.Struct({
    id: Schema.String,
    firstName: Schema.String,
    lastName: Schema.String,
  }),
  (f) => ({
    fullName: f.field({
      type: Schema.String,
      resolve: ({ parent }) => Effect.succeed(`${parent.firstName} ${parent.lastName}`),
    }),
    posts: f.field({
      type: Schema.Array(Post),
      key: (user) => user.id,
      resolve: (authorIds) => PostRepo.pipe(Effect.flatMap((r) => r.findByAuthorIds(authorIds))),
    }),
  }),
)

const domain = Domain.make({
  getUser: operation({
    type: User,
    args: Schema.Struct({ id: Schema.String }),
    error: UserNotFound,
    resolve: ({ args }) => UserRepo.pipe(Effect.flatMap((r) => r.findById(args.id))),
  }),
  listUsers: operation({
    type: Schema.Array(User),
    resolve: () => UserRepo.pipe(Effect.flatMap((r) => r.listAll)),
  }),
})
```

And... that's really the hard part. Now lets look at what we can do.

Lets first make a simple query in-process:

```ts
// We deliberately must choose what fields we want, using regular JSON
const user = yield* domain.execute({
  name: "getUser",
  args: { id: "1" },
  select: { id: true, fullName: true, posts: { select: { title: true } } },
})
```

Simple. `execute` is the basic call to the graph resolver. Lets make this call into a simple, static REST endpoint, relying on Effect's HttpApi library:

```ts
const userDetail = { id: true, fullName: true, posts: { select: { title: true } } } as const

const Api = HttpApi.make("Api").add(
  HttpApiGroup.make("Users").add(
    HttpApiEndpoint.get("getUser", "/users/:id", {
      params: { id: Schema.String },
      success: domain.responseSchema("getUser", userDetail),  // response DTO: derived
      error: UserNotFound.pipe(HttpApiSchema.status(404)),
    }),
  ),
)

// Domain queries are default dynamic, so we must bind the object for static routing
const users = domain.bind({ getUser: { select: userDetail } })

const UsersLive = HttpApiBuilder.group(Api, "Users", (handlers) =>
  handlers.handle("getUser", ({ params }) => users.getUser({ id: params.id })),
)
```

Not too bad. There is boilerplate setup for the Effect http library, but this resembles a normal http route definition with little difference.

I talked a lot about GraphQL. So lets see our version: dynamic HTTP routes that take JSON selections. This introduces `handleDispatch`, which is `execute` wrapped with the wire boundary: validate the untrusted envelope, execute, and encode the result with the domain's own wire codec. Errors travel inside the response, so any transport can forward it as-is:

```ts
// POST /getUser
// { "args": { "id": "1" }, "select": { "id": true, "fullName": true, "posts": { "select": { "title": true } } } }

function operationRoute(name: string) {
  return HttpRouter.route("POST", `/${name}`, Effect.gen(function* () {
    const body = yield* (yield* HttpServerRequest.HttpServerRequest).json
    // handles validate, execute, and encode, the entire server pipeline
    const encoded = yield* domain.handleDispatch({ name, ...body })
    return yield* HttpServerResponse.json(encoded)
  }))
}

const Routes = HttpRouter.addAll(domain.operationNames().map(operationRoute))
```

The whole domain becomes a single endpoint, just like GraphQL. And if you need telemetry, more errors, caching, rate limiting or anything else, this is easily composed using the libraries provided by Effect.

Turns out GraphQL's best idea didn't need GraphQL at all.

Moving on. Nowadays many prefer RPC over REST. So lets change it to use Effect's RPC library instead:

```ts
const DomainRpcs = RpcGroup.make(
  Rpc.make("DomainExecute", {
    payload: DispatchRequestSchema, // { name, args, select }
    success: Schema.Unknown,
  }),
  Rpc.make("DomainSubscribe", {
    payload: DispatchRequestSchema,
    success: Schema.Unknown,
    stream: true,
  }),
)

const RpcLive = DomainRpcs.toLayer({
  DomainExecute: (request) => domain.handleDispatch(request),
  DomainSubscribe: (request) => domain.handleSubscription(request),
})
```

Simple. And this example also gave us streams for free, without needing to deal with streaming transports like with http.

When we control both sides of the wire, we can also use the RPC to create a fully typed client for frontends to call, using `Domain.client()`:

```ts
// Create a fully typed RPC client
const client = Domain.client(domain, {
  execute: (request) => rpcClient.DomainExecute(request),
  subscribe: (request) => rpcClient.DomainSubscribe(request),
})

// Frontend or script calls execute as if in-process
const user = yield* client.execute({
  name: "getUser",
  args: { id: "1" },
  select: { fullName: true, posts: { select: { title: true } } },
})
```

The subtle thing about this is the error handling from `Domain.client()`. Failures cross the wire and decode back into class instances, with fully typed Effect errors instead of json blobs.

This client composes beautifully with Foldkit, the elm-inspired Effect frontend library. You can see an example at [`/examples/foldkit-app`](https://github.com/mac-monet/effect-domain/tree/main/examples/foldkit-app). There are also more experiments in the examples directory going for deeper integrations with Foldkit, acting as a complete backend that feeds directly into Foldkit's state model. This is something I'm really excited to explore in the future.

I'm sure you get the idea now, but lets keep going. Our backends now have higher demands for AI integrations. We can easily interface with the Effect MCP library as well:

```ts
const operations = domain.inspect().operations

// One MCP tool per operation: input schema derived from the domain,
// selections ride along as a tool parameter.
const tools = operations.map((op) =>
  Tool.dynamic(op.name, {
    parameters: {
      args: Schema.toJsonSchemaDocument(domain.argsSchema(op.name)).schema,
      select: { description: "Field selection, e.g. { id: true, fullName: true }" },
    },
  }),
)

// Every tool handler is the same wire pipeline as HTTP and RPC:
const handlers = Object.fromEntries(operations.map((op) => [
  op.name,
  (params) => domain.handleDispatch({ name: op.name, ...params }),
]))
```

And last, what about handling batched queries? Because of Effect's request resolver batching, we get N+1 query handling for free. Within one query, selecting posts for 100 users is one batched call. And it goes further, across queries too:

```ts
const [users, user] = yield* domain.execute([
  { name: "listUsers", select: { id: true, posts: { select: { title: true }}}},
  { name: "getUser", args: { id: "1" }, select: { posts: { select: { title: true }}}},
])
// tuple typed per entry, and posts for BOTH results arrive in one
// findByAuthorIds([...]) call: batched fields coalesce across entries
```

The whole batching model is the `key:` line on the `posts` field. We get Dataloader semantics as built-in runtime capability.

So there you have it. 6 different projections, all using the same, singular object: `{ name, args, select }`. The object is the protocol.

## Wrapping up

We've been conditioned to need new libraries and systems for every new feature we want (especially in JS world unfortunately). And every library bringing its own interpretation of how it should run. But the underlying protocols and interfaces we actually need to fulfill are simple. Our data model should not be repeated again and again to fulfill these protocols. We are devs. We are *LAZY*. We should be able to define once and project outwards however we wish, with full extensibility and control. Effect-domain is my vision for how to do this.

The library is in early stages. I have been thinking about and working on this for a long time on and off, and thought it's finally ready for an initial release. But keep in mind, it's still a pre-1.0 work in progress. Also built on Effect v4, a beta with breaking changes still expected.

Try it with `npm install effect-domain`. The source, examples, and docs live at [github.com/mac-monet/effect-domain](https://github.com/mac-monet/effect-domain). Keep in mind docs are still sloppy but will be iterated on as I move forward.

Thanks for reading and please give the repo a star if you find it interesting.
