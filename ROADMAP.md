# Typelock Backend Core Roadmap

## 1. TypeScript type system fundamentals

### 001. Research structural typing

Analyze type compatibility by structure rather than by the explicit name of the declaration.

### 002. Compare structural and nominal typing

Determine the advantages and risks of structural typing for backend domain models.

### 003. Research compile-time and runtime boundaries

Record that TypeScript types are removed during compilation and do not validate external data at runtime.

### 004. Research type erasure

Check which interfaces, aliases, generics, and type-only imports are absent from the JavaScript output.

### 005. Research type inference

Analyze inference of variables, return types, contextual typing, and generic arguments.

### 006. Research contextual typing

Check inference of callback parameter types based on the expected contract.

### 007. Research literal type widening

Compare inference of `string`, a string literal, and readonly literal structures.

### 008. Research `as const`

Use const assertions to preserve literal values and readonly properties.

### 009. Research `satisfies`

Check conformance to a contract without losing the exact inferred type of the expression.

### 010. Compare annotation, assertion, and satisfies

Record the differences between `: Type`, `as Type`, and `satisfies Type`.

### 011. Research excess property checks

Check differences in validation between an object literal and a previously created variable.

### 012. Research assignment compatibility

Analyze compatibility of source and target types for objects, functions, and classes.

### 013. Research type aliases and interfaces

Compare declaration merging, extends, intersections, and public API use cases.

### 014. Research declaration merging

Check merging of interface, namespace, and module declarations.

### 015. Research union types

Model alternative states and variants of backend contracts.

### 016. Research intersection types

Combine independent capabilities and metadata contracts.

### 017. Research `unknown`

Use `unknown` as a safe type for unvalidated external data.

### 018. Research `never`

Use `never` for impossible states, exhaustive checks, and functions without normal completion.

### 019. Research `any`

Record the loss of type safety and rules for isolating unavoidable `any`.

### 020. Create TypeScript safety principles

Document rules for using inference, annotations, assertions, unknown, and runtime validation.

## 2. Strict compiler configuration

### 021. Enable `strict`

Activate the full set of strict compiler checks.

### 022. Enable `strictNullChecks`

Separate nullable and non-nullable values in all backend contracts.

### 023. Enable `noImplicitAny`

Prohibit implicit appearance of `any`.

### 024. Enable `strictFunctionTypes`

Check function parameter variance for callbacks and handlers.

### 025. Enable `strictPropertyInitialization`

Require correct initialization of class fields.

### 026. Enable `useUnknownInCatchVariables`

Handle caught errors as `unknown`.

### 027. Enable `noUncheckedIndexedAccess`

Add `undefined` when reading arrays and index signatures.

### 028. Enable `exactOptionalPropertyTypes`

Separate absence of an optional property from an explicit `undefined` value.

### 029. Enable `noImplicitOverride`

Require `override` when overriding class members.

### 030. Enable `noFallthroughCasesInSwitch`

Prevent unintended continuation between switch branches.

### 031. Enable `noImplicitReturns`

Require an explicit return in all control-flow paths.

### 032. Enable `noUnusedLocals`

Detect unused variables, imports, and declarations.

### 033. Enable `noUnusedParameters`

Detect unused function parameters.

### 034. Enable `noPropertyAccessFromIndexSignature`

Require bracket access for dynamic properties.

### 035. Enable `verbatimModuleSyntax`

Separate type-only and runtime imports.

### 036. Enable `isolatedModules`

Ensure compatibility with per-file transpilers.

### 037. Enable `isolatedDeclarations`

Check the possibility of safely generating declarations for library packages.

### 038. Configure `moduleResolution`

Choose NodeNext or Bundler semantics and check package exports.

### 039. Create a base strict tsconfig

Prepare reusable configuration for all repository packages.

### 040. Create a compiler regression suite

Check that weakening strict options does not pass CI.

## 3. Generics

### 041. Research generic functions

Create functions that preserve the relationship between input and output types.

### 042. Research generic interfaces

Model repositories, handlers, and serializers with type parameters.

### 043. Research generic classes

Create reusable containers, services, and domain abstractions.

### 044. Research generic type aliases

Combine unions, mappings, and reusable contracts.

### 045. Research generic constraints

Restrict type parameters through `extends`.

### 046. Research multiple type parameters

Model relationships between entity, identifier, input, and result.

### 047. Research generic defaults

Provide safe default values for type parameters.

### 048. Research generic inference

Check inference of type parameters from arguments, callbacks, and return context.

### 049. Research the partial inference limitation

Record limitations of specifying only part of generic arguments.

### 050. Implement a curried generic API

Separate inference phases for complex typed builders.

### 051. Research const type parameters

Preserve the literal structure of generic arguments without mandatory `as const`.

### 052. Research `NoInfer`

Prevent unwanted influence of individual arguments on generic inference.

### 053. Research generic parameter ordering

Arrange parameters for convenient inference and defaults.

### 054. Research generic factory functions

Create type-safe factories without losing the concrete implementation type.

### 055. Research generic callbacks

Preserve correlation between callback parameters and return values.

### 056. Research higher-order generic functions

Wrap handlers, middleware, and repositories without losing signatures.

### 057. Research generic constructor types

Model class factories and runtime constructors.

### 058. Research generic static limitations

Check the absence of access from static members to class type parameters.

### 059. Create a generic API design checklist

Record requirements for inference, constraints, defaults, and error readability.

### 060. Test generic contracts

Check valid inference and expected compile-time failures.

## 4. Conditional types and infer

### 061. Research conditional types

Select the result type based on an assignability relationship.

### 062. Research distributive conditional types

Check distribution of a conditional type over union members.

### 063. Disable distributivity

Use tuple wrapping to process a union as a single type.

### 064. Research nested conditional types

Create sequential classification of backend contract types.

### 065. Research `infer`

Extract parts of function, Promise, array, and object types.

### 066. Implement `UnwrapPromise`

Extract the resolved value from a Promise-like type.

### 067. Implement recursive Promise unwrapping

Handle nested PromiseLike structures.

### 068. Implement `FunctionArguments`

Extract tuple parameters of a function type.

### 069. Implement `FunctionResult`

Extract the return type without using a built-in utility.

### 070. Implement `ConstructorArguments`

Extract class constructor parameters.

### 071. Implement `InstanceOf`

Extract the instance type of a constructor.

### 072. Implement `ArrayElement`

Extract the element type of arrays and readonly arrays.

### 073. Implement `AwaitedResult`

Obtain the final async result of a handler.

### 074. Extract a discriminant union

Obtain the set of discriminator values from a union.

### 075. Extract a variant by discriminant

Create a utility for selecting a specific union member.

### 076. Exclude a variant by discriminant

Create a utility for removing a selected state.

### 077. Create a recursive conditional type

Process nested configuration or a serialized domain structure.

### 078. Research recursion depth

Check compiler limits for deeply recursive types.

### 079. Optimize a conditional type

Reduce instantiation depth and distributive expansion.

### 080. Create a conditional type test suite

Check unions, never, any, unknown, and recursive inputs.

## 5. Mapped types, key remapping, and template literal types

### 081. Research mapped types

Transform properties of an existing object type.

### 082. Implement a custom `Partial`

Make all properties optional.

### 083. Implement a custom `Required`

Make all properties required.

### 084. Implement a custom `Readonly`

Make properties immutable.

### 085. Implement a custom `Pick`

Select a subset of properties.

### 086. Implement a custom `Omit`

Exclude selected properties.

### 087. Research mapping modifiers

Add and remove readonly and optional modifiers.

### 088. Research key remapping

Transform property names through `as`.

### 089. Filter keys by value type

Select properties whose values are compatible with a specified type.

### 090. Implement `NullableKeys`

Obtain keys of nullable properties.

### 091. Implement `RequiredKeys`

Obtain keys of required properties.

### 092. Implement `ReadonlyKeys`

Determine readonly properties with a compile-time utility.

### 093. Research template literal types

Build string unions from other literal types.

### 094. Create typed event names

Form values such as `user.created` and `project.archived`.

### 095. Create typed permission codes

Form permissions in the `resource.action` format.

### 096. Create typed configuration paths

Obtain dot-separated paths of nested configuration.

### 097. Implement a path value resolver

Determine the value type by a typed dot path.

### 098. Create a typed getter

Retrieve a nested value using a compile-time-checked path.

### 099. Research intrinsic string types

Use `Uppercase`, `Lowercase`, `Capitalize`, and `Uncapitalize`.

### 100. Test mapped and template literal types

Check optional, readonly, symbol keys, number keys, and nested paths.


## 6. Variance and function type safety

### 101. Research covariance

Check compatibility of producers of more specific values.

### 102. Research contravariance

Check compatibility of consumers of function parameters.

### 103. Research invariance

Determine cases where a generic type must not allow substitution of its parameter.

### 104. Research bivariance

Analyze the special behavior of methods and event handler declarations.

### 105. Check strictFunctionTypes

Compare function properties and methods.

### 106. Research variance of generic containers

Check readonly and mutable collections.

### 107. Create a covariant Producer

Model an output-only generic contract.

### 108. Create a contravariant Consumer

Model an input-only generic contract.

### 109. Create an invariant MutableStore

Prohibit unsafe substitution of an entity subtype.

### 110. Research variance annotations

Use `in`, `out`, and `in out` where they improve contract clarity.

### 111. Research callback parameter narrowing

Prevent an unsafe handler for a broader event union.

### 112. Create a type-safe event handler registry

Preserve the relationship between event type and payload handler.

### 113. Research return type covariance

Check overriding functions and interface implementations.

### 114. Research method parameter variance

Record the potential unsafety of method bivariance.

### 115. Create an invariant branded identifier

Prevent mixing IDs through variance of a generic parameter.

### 116. Check array variance

Show differences between mutable `Array<T>` and `ReadonlyArray<T>`.

### 117. Use readonly collections

Prevent mutation through a broader reference.

### 118. Create variance compile-time tests

Check permitted and prohibited assignments.

### 119. Document variance in backend APIs

Record rules for handlers, repositories, and serializers.

### 120. Create variance anti-pattern examples

Show unsafe callbacks, mutable arrays, and overly broad generics.

## 7. Branded, opaque, and nominal-like types

### 121. Research branded types

Add a phantom property for nominal-like distinction of structurally identical values.

### 122. Create a generic `Brand`

Implement a reusable branded type utility.

### 123. Create `UserId`

Prohibit mixing a user identifier with a regular string.

### 124. Create `ProjectId`

Prohibit passing UserId instead of ProjectId.

### 125. Create `TenantId`

Use a separate type for tenant isolation boundaries.

### 126. Create `Email`

Represent only a normalized and validated email.

### 127. Create `HashedPassword`

Prevent passing a raw password to the persistence adapter.

### 128. Create `PlainPassword`

Separate unvalidated password input from the hashed representation.

### 129. Create `AccessToken`

Distinguish access, refresh, and verification tokens.

### 130. Create `RefreshToken`

Prohibit use of a refresh token in the access-token API.

### 131. Create `CorrelationId`

Separate the tracing identifier from business IDs.

### 132. Create a branded integer

Model a validated positive count or monetary minor units.

### 133. Implement a brand factory

Create a branded value only after runtime validation.

### 134. Prohibit public brand assertions

Do not allow application code to use arbitrary `as Brand`.

### 135. Research the opaque module pattern

Export a type without direct constructor access.

### 136. Research a unique symbol brand

Hide the brand marker from external packages.

### 137. Implement brand serialization

Transform branded values into a primitive transport representation.

### 138. Implement brand parsing

Restore a brand only through a validated parser.

### 139. Test brand isolation

Check the compile-time impossibility of mixing identifiers.

### 140. Document branded type boundaries

Record creation, validation, serialization, and persistence of branded values.

## 8. Domain modeling through the type system

### 141. Research discriminated unions

Model domain states through a common literal discriminator.

### 142. Create a User state union

Separate pending, active, suspended, and deleted states.

### 143. Create a Payment state union

Separate pending, authorized, succeeded, and failed variants.

### 144. Implement an exhaustive switch

Use `assertNever` to check all union variants.

### 145. Exclude impossible states

Do not use a set of independent booleans for mutually exclusive states.

### 146. Create state-specific properties

Allow `failureReason` only in the failed variant.

### 147. Create type-safe state transitions

Restrict the input state and output state of a specific transition function.

### 148. Research the typestate pattern

Encode allowed operations in a generic state parameter.

### 149. Create DraftEntity

Allow data modification only before transition to the Published state.

### 150. Create PersistedEntity

Separate a new domain object from an entity with an assigned identifier.

### 151. Create a Loaded relation state

Distinguish an entity with loaded and unloaded relations.

### 152. Research phantom types

Add compile-time state without runtime data.

### 153. Create a validated input state

Separate RawInput and ValidatedInput generic markers.

### 154. Create an authorized command state

Do not execute the handler before obtaining a compile-time-marked authorization result.

### 155. Research smart constructors

Create domain values only through a validating factory.

### 156. Research value objects

Model immutable validated domain values.

### 157. Use readonly domain structures

Prohibit state mutation outside aggregate operations.

### 158. Implement a domain command union

Create strict contracts for all aggregate commands.

### 159. Implement a domain event union

Link event type, version, and payload.

### 160. Test impossible states

Add compile-time tests for prohibited combinations.

## 9. Result and Error models

### 161. Design `Result<T, E>`

Create a discriminated union of success and failure.

### 162. Implement `ok`

Create a success variant with a typed value.

### 163. Implement `err`

Create a failure variant with a typed error.

### 164. Implement Result type guards

Add `isOk` and `isErr` with correct narrowing.

### 165. Implement `map`

Transform the success value without changing the error.

### 166. Implement `mapError`

Transform the error without changing the success value.

### 167. Implement `flatMap`

Combine sequential operations that return Result.

### 168. Implement `match`

Handle success and failure with exhaustive callbacks.

### 169. Implement `unwrapOr`

Return a fallback value without an exception.

### 170. Implement `combine`

Combine multiple Results into one typed result.

### 171. Implement async Result helpers

Support composition of Promise<Result<T, E>>.

### 172. Create `AsyncResult<T, E>`

Define a standard alias for asynchronous use cases.

### 173. Compare Result and exceptions

Record boundaries between expected domain failures and unexpected programmer errors.

### 174. Create a base DomainError

Add a stable code, message, and metadata contract.

### 175. Create domain-specific error unions

Separate UserError, ProjectError, and PersistenceError.

### 176. Create error code literal unions

Prohibit arbitrary string codes.

### 177. Implement error mapping

Transform infrastructure errors into application errors.

### 178. Implement HTTP error mapping

Transform an application error union into a status and response contract.

### 179. Handle unknown exceptions

Normalize `unknown` without unsafe casts.

### 180. Test Result and Error contracts

Check inference, narrowing, composition, and exhaustive error handling.

## 10. Type-safe configuration

### 181. Design ConfigSchema

Define types for server, database, Redis, auth, and observability configuration.

### 182. Separate raw environment and validated config

Do not use `process.env` directly outside bootstrap.

### 183. Create a raw environment type

Model external values as `string | undefined`.

### 184. Implement a runtime config parser

Validate values through Zod, Valibot, or a custom parser.

### 185. Infer the type from the runtime schema

Do not duplicate the schema and TypeScript interface manually.

### 186. Create a branded port number

Validate the network port range.

### 187. Create a branded URL

Validate the protocol and allowed origins.

### 188. Create a duration parser

Transform a textual duration into branded milliseconds.

### 189. Create a byte-size parser

Transform `10MB` into a validated byte count.

### 190. Create an enum config parser

Restrict environment mode to a literal union.

### 191. Implement nested configuration

Group settings by infrastructure component.

### 192. Implement immutable config

Export a deep readonly validated structure.

### 193. Implement typed config paths

Retrieve a value by a checked dot-separated path.

### 194. Create ConfigPort

Restrict modules to only the required subset of configuration.

### 195. Separate secret and public config

Do not allow secret values to enter a client-safe contract.

### 196. Create a Secret branded type

Mark values prohibited from logging and serialization.

### 197. Implement config redaction

Transform secret fields into a safe diagnostic representation.

### 198. Implement environment-specific refinement

Validate mandatory production-only settings.

### 199. Create config compile-time tests

Check paths, module subsets, and secret separation.

### 200. Create config runtime tests

Check missing, malformed, and conflicting environment values.


## 11. Typed repositories

### 201. Design `Repository<TEntity, TId>`

Define basic operations without binding to an ORM.

### 202. Separate the domain entity and persistence row

Do not return database records directly from the repository port.

### 203. Create a typed entity mapper

Transform the persistence model into a domain entity and back.

### 204. Type `findById`

Link the entity and branded identifier.

### 205. Type `save`

Separate insertion of a new entity and update of a persisted entity.

### 206. Create the `NewEntity` type

Exclude generated fields from create input.

### 207. Create the `PersistedEntity` type

Guarantee the presence of ID, version, and timestamps.

### 208. Create `EntityPatch`

Allow modification of mutable fields only.

### 209. Exclude immutable fields

Prohibit updating ID, ownerId, and createdAt at compile time.

### 210. Create a typed select projection

Return only selected entity fields.

### 211. Create a projection result type

Infer the output shape from a readonly tuple of selected keys.

### 212. Create typed filter operators

Restrict operators by the column value type.

### 213. Create an equality filter

Support exact comparison with a compatible value.

### 214. Create a range filter

Allow gt, gte, lt, and lte only for ordered values.

### 215. Create a text filter

Allow contains and prefix only for string fields.

### 216. Create a nullable filter

Support `isNull` only for nullable fields.

### 217. Create typed sorting

Allow only sortable entity fields.

### 218. Create typed pagination

Separate offset and cursor pagination contracts.

### 219. Create a branded cursor

Do not accept a cursor from one query contract in another.

### 220. Test repository contracts

Check IDs, filters, projections, patches, and cursor isolation.

## 12. Typed query builders and persistence adapters

### 221. Design a query specification

Model filter, order, projection, and pagination with a single generic contract.

### 222. Create typed column metadata

Link the domain property, persistence column, and supported operators.

### 223. Implement a filter compiler

Transform a typed filter AST into ORM or SQL conditions.

### 224. Create a typed predicate AST

Model AND, OR, NOT, and comparison nodes.

### 225. Restrict the operator by value type

Do not allow text search on a numeric field.

### 226. Implement typed joins

Link relation keys and the result shape.

### 227. Create relation metadata

Describe one-to-one, one-to-many, and optional relations.

### 228. Type eager loading

Infer the loaded relation shape from the include specification.

### 229. Separate loaded and unloaded relations

Do not allow access to a relation without an explicit include.

### 230. Create typed aggregate queries

Infer count, sum, min, max, and group results.

### 231. Restrict sum to numeric fields

Prohibit aggregation of incompatible column types.

### 232. Create a typed group-by result

Link grouped keys and aggregate aliases.

### 233. Create a typed raw query wrapper

Require an explicit runtime parser for the result.

### 234. Prohibit unsafe ORM casts

Do not use `as Entity` for a database result.

### 235. Create a database error union

Model unique violation, foreign key violation, and serialization failure.

### 236. Map SQLSTATE to typed errors

Do not analyze database error message text.

### 237. Create an optimistic version contract

Type a conditional update by entity version.

### 238. Create repository capability types

Separate read-only, writable, and transactional repositories.

### 239. Implement an in-memory repository

Maintain the same generic contract for unit tests.

### 240. Run adapter contract tests

Check identical semantics of in-memory and PostgreSQL implementations.

## 13. Transactions and Unit of Work

### 241. Design `TransactionContext`

Create an opaque type valid only inside a transaction callback.

### 242. Create `TransactionPort`

Accept a callback with transaction-scoped dependencies.

### 243. Type the transaction callback result

Preserve the exact success and error types of the use case.

### 244. Create a transactional repository

Require TransactionContext for mutation operations.

### 245. Prohibit transaction use after the callback

Apply typestate or runtime invalidation.

### 246. Create a generic UnitOfWork contract

Link a set of repositories with one transaction context.

### 247. Infer repositories from UnitOfWork

Do not duplicate types of transaction-scoped adapters.

### 248. Type the isolation level

Restrict allowed PostgreSQL isolation values.

### 249. Type the retry policy

Separate retryable and non-retryable transaction errors.

### 250. Create a serialization failure type

Model SQLSTATE `40001` as a separate error variant.

### 251. Create a deadlock error type

Model SQLSTATE `40P01` as a separate error variant.

### 252. Implement a transaction retry helper

Preserve the typed result and error union after retries.

### 253. Prohibit external side effects in a retried callback

Add an architectural contract and lint rule.

### 254. Create after-commit callbacks

Schedule side effects only after a successful commit.

### 255. Create a typed outbox writer

Link the integration event union and transaction context.

### 256. Type transaction state

Separate active, committed, and rolled-back states.

### 257. Create a savepoint API

Return a typed nested transaction result.

### 258. Restrict nested transaction semantics

Document savepoints instead of an independent transaction.

### 259. Test transaction types

Check scope leakage, retries, and repository access.

### 260. Test transaction runtime behavior

Check commit, rollback, deadlock, and after-commit callbacks.

## 14. Strict application contracts

### 261. Design `Command<TType, TPayload>`

Link the command name and payload.

### 262. Design `Query<TType, TPayload, TResult>`

Link query input and expected result.

### 263. Create a command union

Combine all application commands into a discriminated union.

### 264. Create a query union

Combine all application queries into a discriminated union.

### 265. Create a typed command handler

Infer a specific command variant by type.

### 266. Create a typed query handler

Infer input and result from the query contract.

### 267. Create a handler registry

Guarantee the presence of a handler for each command type.

### 268. Prohibit duplicate handlers

Detect duplicate registration at compile time or through bootstrap validation.

### 269. Create a typed dispatcher

Return the correct Result for the supplied command.

### 270. Create a middleware contract

Preserve command, context, and result types through the middleware chain.

### 271. Create ApplicationContext

Type actor, tenant, request, and transaction metadata.

### 272. Create a capability-based context

Provide the handler with only the required capabilities.

### 273. Separate authenticated and anonymous context

Do not use an optional userId for all use cases.

### 274. Create an authorized context

Represent the result of a successful access check as a separate type.

### 275. Create a validated command

Separate the transport DTO from the application command.

### 276. Implement a command factory

Perform validation and brand creation at the boundary.

### 277. Create a use-case result union

Model all expected outcomes of a specific operation.

### 278. Implement exhaustive result mapping

Require handling of every domain error at the delivery layer.

### 279. Test application contracts

Check handler coverage, dispatcher inference, and context requirements.

### 280. Document the use-case boundary

Record transport, validation, authorization, and domain transitions.

## 15. HTTP API contracts and runtime validation

### 281. Separate Request DTO and domain model

Do not use a domain entity as HTTP input or response.

### 282. Create runtime request schemas

Validate body, query, params, and headers.

### 283. Infer DTO types from schemas

Do not manually maintain duplicate schemas and interfaces.

### 284. Create a typed route definition

Link method, path, params, query, body, and response.

### 285. Extract path parameters

Obtain parameter names from a template literal route path.

### 286. Type the route handler

Infer context based on the route definition.

### 287. Create a response status map

Link HTTP status codes to specific response payloads.

### 288. Prohibit an undocumented status

Do not allow the handler to return a status absent from the contract.

### 289. Create a typed error response

Link the application error code and HTTP response schema.

### 290. Implement a typed controller adapter

Transform transport input into an application command.

### 291. Create typed middleware context augmentation

Add the authenticated user and request metadata without unsafe declaration merging.

### 292. Type the pagination query

Validate limit, cursor, sort, and filters.

### 293. Type HTTP headers

Restrict known headers and normalized values.

### 294. Create a typed cookies contract

Separate access, refresh, and CSRF cookies.

### 295. Create OpenAPI schema generation

Generate the specification from runtime contracts.

### 296. Check OpenAPI compatibility

Detect breaking changes in response and request schemas.

### 297. Create a typed API client

Generate client methods from route contracts.

### 298. Test client-server compatibility

Check the same contract on both sides.

### 299. Create contract fuzz tests

Generate malformed payloads at schema boundaries.

### 300. Document the runtime validation boundary

Record the transition `unknown → parsed DTO → domain value`.


## 16. Events, messaging, and asynchronous contracts

### 301. Design `DomainEvent<TType, TPayload>`

Link the event type and immutable payload.

### 302. Design `IntegrationEvent`

Add version, eventId, occurredAt, and correlation metadata.

### 303. Create an event catalog type

Map the event name to the payload schema.

### 304. Create a typed publisher

Accept only a known event type with the corresponding payload.

### 305. Create a typed subscriber

Infer the payload handler from the event type.

### 306. Create an event handler map

Require handlers for the selected event subset.

### 307. Implement a multi-handler registry

Support multiple subscribers for one event.

### 308. Create a versioned event union

Separate `user.created.v1` and `user.created.v2`.

### 309. Type the event upcaster

Link a specific old version to a new one.

### 310. Create runtime event schemas

Validate the envelope and payload after broker delivery.

### 311. Infer the event type from the schema registry

Do not duplicate broker contracts manually.

### 312. Create typed routing keys

Form a RabbitMQ routing key from the event catalog.

### 313. Create typed Kafka topics

Link topic, key, and value contracts.

### 314. Create typed Redis jobs

Link job name, payload, and result.

### 315. Create typed retry metadata

Separate the original event from delivery attempt information.

### 316. Create a typed dead-letter record

Store a known event contract and normalized failure.

### 317. Create an idempotency key type

Link the key to a specific command or event family.

### 318. Type outbox records

Store event type and serialized payload correlation.

### 319. Test messaging contracts

Check publishers, handlers, versions, and incompatible payloads.

### 320. Create broker adapter contract tests

Check preservation of typed semantics in RabbitMQ, Kafka, and in-memory adapters.

## 17. Authorization and security type patterns

### 321. Create typed permission codes

Form `resource.action` from resource and action unions.

### 322. Create `PermissionSet<T>`

Restrict the permission set to a specific application module.

### 323. Create a typed role definition

Validate permissions when declaring a role.

### 324. Create a resource-action matrix

Prohibit nonexistent combinations such as `invoice.deploy`.

### 325. Create an authorization request type

Link subject, action, and resource type.

### 326. Create an authorization decision union

Separate allow and deny with a reason code.

### 327. Create `Authorized<TAction, TResource>`

Represent proof of successful authorization.

### 328. Require authorization proof

Accept a critical application operation only with an appropriate proof type.

### 329. Limit the lifetime of authorization proof

Do not serialize or store proof between requests.

### 330. Create typed API key scopes

Restrict scopes to a known permission union.

### 331. Create a token claims schema

Validate external JWT claims at runtime.

### 332. Create a branded verified token

Separate a raw token from cryptographically verified claims.

### 333. Create a redacted secret type

Prevent accidental serialization of sensitive values.

### 334. Create a safe logger metadata type

Exclude fields marked Secret.

### 335. Create a public response projection

Remove internal and sensitive fields through compile-time mapping.

### 336. Create a PII field marker

Separate fields with logging and export restrictions.

### 337. Create a sanitized type transformation

Transform PII and Secret fields into a redacted representation.

### 338. Test security contracts

Check permissions, proofs, verified tokens, and redaction.

### 339. Create security lint rules

Prohibit raw token logging and unsafe secret casts.

### 340. Document the limits of type-level security

Record the need for runtime authorization and cryptographic checks.

## 18. Type-level testing

### 341. Add a type assertion library

Use `expectTypeOf`, `tsd`, or custom compile-time utilities.

### 342. Create `Equal<A, B>`

Compare types in compile-time tests.

### 343. Create `Expect<T extends true>`

Check the truth of type-level assertions.

### 344. Create `ExpectFalse`

Check an expected negative condition.

### 345. Use `@ts-expect-error`

Record intentional compile-time failures.

### 346. Prohibit `@ts-ignore`

Do not hide unexpected compiler errors.

### 347. Test generic inference

Check the exact inferred result of public APIs.

### 348. Test branded identifiers

Check the impossibility of mixing different brands.

### 349. Test discriminated unions

Check narrowing and exhaustive handling.

### 350. Test Result contracts

Check success, error, and async composition types.

### 351. Test repository projections

Check the exact result shape of selected fields.

### 352. Test typed filters

Check rejection of incompatible operators.

### 353. Test route contracts

Check params, body, and response status types.

### 354. Test the event catalog

Check correlation between event name and payload.

### 355. Create public API type snapshots

Detect changes in exported signatures.

### 356. Create declaration tests

Compile generated `.d.ts` files in a consumer fixture.

### 357. Test multiple TypeScript versions

Check the minimum and maximum supported compiler versions.

### 358. Create negative test fixtures

Store separate files with expected compilation failures.

### 359. Integrate type tests into CI

Run them separately from runtime unit tests.

### 360. Create a type coverage report

Track `any`, unsafe assertions, and unvalidated boundaries.

## 19. Compiler performance and maintainability

### 361. Measure TypeScript compilation time

Record cold and incremental build baselines.

### 362. Use `--extendedDiagnostics`

Analyze parse, bind, check, and emit durations.

### 363. Use `--generateTrace`

Research slow type instantiations.

### 364. Find expensive conditional types

Identify recursive and distributive hotspots.

### 365. Reduce union explosion

Redesign types with an excessive number of combinations.

### 366. Limit recursive depth

Add depth parameters or simplify nested path utilities.

### 367. Cache type transformations

Extract complex expressions into named aliases.

### 368. Avoid excessive type-level programming

Do not replace understandable runtime code with unreadable type logic.

### 369. Control error readability

Redesign APIs with uninformative compiler messages.

### 370. Create helper types for diagnostics

Use branded failure markers in complex generic constraints.

### 371. Research project references performance

Compare monolithic and composite builds.

### 372. Configure incremental compilation

Use `.tsbuildinfo` in local and CI environments.

### 373. Configure declaration-only build

Separate JavaScript bundling and type declaration generation.

### 374. Check package boundary types

Do not expose internal implementation types through inferred exports.

### 375. Add explicit return types to the public API

Stabilize declarations and reduce accidental coupling.

### 376. Use type-only imports

Reduce the runtime dependency graph.

### 377. Configure API Extractor

Generate and validate the public type surface of packages.

### 378. Create a compiler performance budget

Limit acceptable growth of type-check duration.

### 379. Create type complexity guidelines

Record allowed generics, recursion, and conditional nesting.

### 380. Document rejection of overtyping

Show cases where a simple explicit contract is better than complex inference.

## 20. Architecture and production-style implementation

### 381. Create a modular backend example

Separate Users, Projects, Billing, and Audit modules.

### 382. Implement Hexagonal Architecture

Use typed ports, adapters, commands, and domain results.

### 383. Create a typed composition root

Connect modules without a service locator and unsafe casts.

### 384. Create a type-safe Users module

Implement branded IDs, value objects, a repository, and the Result model.

### 385. Create a type-safe Projects module

Implement scoped access, state transitions, and typed queries.

### 386. Create a type-safe Billing module

Implement Money, invoice states, and payment error unions.

### 387. Create a type-safe Audit module

Implement a versioned event catalog and sanitized metadata.

### 388. Implement a PostgreSQL adapter

Validate rows with runtime schemas before mapping them to domain entities.

### 389. Implement a Redis adapter

Create typed cache keys, values, and expiration policies.

### 390. Implement a RabbitMQ adapter

Validate typed event contracts during publication and consumption.

### 391. Implement a NestJS delivery adapter

Preserve strict application contracts outside decorators and framework DTOs.

### 392. Create an end-to-end typed request flow

Show the path unknown request → validated DTO → command → domain → response.

### 393. Create an end-to-end typed error flow

Show domain error → application union → HTTP response.

### 394. Create an end-to-end typed persistence flow

Show database row → runtime parser → mapper → branded domain entity.

### 395. Create an end-to-end typed event flow

Show domain event → outbox → serialized contract → validated consumer payload.

### 396. Create architecture tests

Check module boundaries, forbidden imports, and public API contracts.

### 397. Create a README

Describe Typelock's goals, structure, startup, and main type-safety patterns.

### 398. Create an ADR for type-safety boundaries

Record where compile-time guarantees, runtime schemas, and explicit assertions are used.

### 399. Create an anti-pattern catalog

Document unsafe casts, overgeneric APIs, leaking ORM types, and type-only validation.

### 400. Prepare a production readiness checklist

Check strict compiler settings, runtime validation, branded boundaries, Result models, repository contracts, type tests, compiler performance, and public API stability.
