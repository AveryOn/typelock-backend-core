# Typelock Backend Core Roadmap

## 1. Основы TypeScript type system

### 001. Исследовать structural typing

Разобрать совместимость типов по структуре, а не по явному имени declaration.

### 002. Сравнить structural и nominal typing

Определить преимущества и риски structural typing для backend domain models.

### 003. Исследовать compile-time и runtime boundaries

Зафиксировать, что TypeScript types удаляются при compilation и не проверяют внешние данные во время выполнения.

### 004. Исследовать type erasure

Проверить, какие interfaces, aliases, generics и type-only imports отсутствуют в JavaScript output.

### 005. Исследовать type inference

Разобрать inference variables, return types, contextual typing и generic arguments.

### 006. Исследовать contextual typing

Проверить вывод типов callback parameters на основании ожидаемого contract.

### 007. Исследовать literal type widening

Сравнить вывод `string`, string literal и readonly literal structures.

### 008. Исследовать `as const`

Использовать const assertion для сохранения literal values и readonly properties.

### 009. Исследовать `satisfies`

Проверять соответствие contract без потери точного inferred type выражения.

### 010. Сравнить annotation, assertion и satisfies

Зафиксировать различия `: Type`, `as Type` и `satisfies Type`.

### 011. Исследовать excess property checks

Проверить различия проверки object literal и предварительно созданной variable.

### 012. Исследовать assignment compatibility

Разобрать совместимость source и target types для objects, functions и classes.

### 013. Исследовать type aliases и interfaces

Сравнить declaration merging, extends, intersections и public API use cases.

### 014. Исследовать declaration merging

Проверить объединение interface, namespace и module declarations.

### 015. Исследовать union types

Моделировать альтернативные состояния и варианты backend contracts.

### 016. Исследовать intersection types

Объединять независимые capabilities и metadata contracts.

### 017. Исследовать `unknown`

Использовать `unknown` как безопасный тип непроверенных внешних данных.

### 018. Исследовать `never`

Применять `never` для невозможных состояний, exhaustive checks и functions без нормального завершения.

### 019. Исследовать `any`

Зафиксировать потерю type safety и правила изоляции unavoidable `any`.

### 020. Создать TypeScript safety principles

Документировать правила использования inference, annotations, assertions, unknown и runtime validation.

## 2. Strict compiler configuration

### 021. Включить `strict`

Активировать полный набор строгих compiler checks.

### 022. Включить `strictNullChecks`

Разделить nullable и non-nullable значения во всех backend contracts.

### 023. Включить `noImplicitAny`

Запретить неявное появление `any`.

### 024. Включить `strictFunctionTypes`

Проверять function parameter variance для callbacks и handlers.

### 025. Включить `strictPropertyInitialization`

Требовать корректную initialization class fields.

### 026. Включить `useUnknownInCatchVariables`

Обрабатывать caught errors как `unknown`.

### 027. Включить `noUncheckedIndexedAccess`

Добавлять `undefined` при чтении arrays и index signatures.

### 028. Включить `exactOptionalPropertyTypes`

Разделить отсутствие optional property и явное значение `undefined`.

### 029. Включить `noImplicitOverride`

Требовать `override` при переопределении class members.

### 030. Включить `noFallthroughCasesInSwitch`

Предотвращать непреднамеренное продолжение switch branches.

### 031. Включить `noImplicitReturns`

Требовать явный return во всех control-flow paths.

### 032. Включить `noUnusedLocals`

Обнаруживать неиспользуемые variables, imports и declarations.

### 033. Включить `noUnusedParameters`

Обнаруживать неиспользуемые function parameters.

### 034. Включить `noPropertyAccessFromIndexSignature`

Требовать bracket access для динамических properties.

### 035. Включить `verbatimModuleSyntax`

Разделить type-only и runtime imports.

### 036. Включить `isolatedModules`

Обеспечить совместимость с per-file transpilers.

### 037. Включить `isolatedDeclarations`

Проверить возможность безопасной генерации declarations для library packages.

### 038. Настроить `moduleResolution`

Выбрать NodeNext или Bundler semantics и проверить package exports.

### 039. Создать базовый strict tsconfig

Подготовить reusable configuration для всех packages репозитория.

### 040. Создать compiler regression suite

Проверять, что ослабление strict options не проходит CI.

## 3. Generics

### 041. Исследовать generic functions

Создавать functions, сохраняющие связь типов input и output.

### 042. Исследовать generic interfaces

Моделировать repositories, handlers и serializers с параметрами типов.

### 043. Исследовать generic classes

Создавать reusable containers, services и domain abstractions.

### 044. Исследовать generic type aliases

Комбинировать unions, mappings и reusable contracts.

### 045. Исследовать generic constraints

Ограничивать type parameters через `extends`.

### 046. Исследовать multiple type parameters

Моделировать взаимосвязи entity, identifier, input и result.

### 047. Исследовать generic defaults

Предоставлять безопасные значения type parameters по умолчанию.

### 048. Исследовать generic inference

Проверить вывод type parameters из arguments, callbacks и return context.

### 049. Исследовать partial inference limitation

Зафиксировать ограничения задания только части generic arguments.

### 050. Реализовать curried generic API

Разделить phases inference для сложных typed builders.

### 051. Исследовать const type parameters

Сохранять literal structure generic arguments без обязательного `as const`.

### 052. Исследовать `NoInfer`

Запрещать нежелательное влияние отдельных arguments на generic inference.

### 053. Исследовать generic parameter ordering

Расположить параметры для удобной inference и defaults.

### 054. Исследовать generic factory functions

Создавать type-safe factories без потери конкретного implementation type.

### 055. Исследовать generic callbacks

Сохранять correlation между callback parameters и return values.

### 056. Исследовать higher-order generic functions

Оборачивать handlers, middleware и repositories без потери signatures.

### 057. Исследовать generic constructor types

Моделировать class factories и runtime constructors.

### 058. Исследовать generic static limitations

Проверить отсутствие доступа static members к class type parameters.

### 059. Создать generic API design checklist

Зафиксировать требования к inference, constraints, defaults и error readability.

### 060. Тестировать generic contracts

Проверить valid inference и ожидаемые compile-time failures.

## 4. Conditional types и infer

### 061. Исследовать conditional types

Выбирать тип результата на основании отношения assignability.

### 062. Исследовать distributive conditional types

Проверить распределение conditional type по union members.

### 063. Отключать distributivity

Использовать tuple wrapping для обработки union как единого типа.

### 064. Исследовать nested conditional types

Создавать последовательную классификацию backend contract types.

### 065. Исследовать `infer`

Извлекать части function, Promise, array и object types.

### 066. Реализовать `UnwrapPromise`

Извлекать resolved value из Promise-like type.

### 067. Реализовать recursive Promise unwrapping

Обрабатывать вложенные PromiseLike structures.

### 068. Реализовать `FunctionArguments`

Извлекать tuple parameters function type.

### 069. Реализовать `FunctionResult`

Извлекать return type без использования built-in utility.

### 070. Реализовать `ConstructorArguments`

Извлекать parameters class constructor.

### 071. Реализовать `InstanceOf`

Извлекать instance type constructor.

### 072. Реализовать `ArrayElement`

Извлекать element type arrays и readonly arrays.

### 073. Реализовать `AwaitedResult`

Получать окончательный async result handler.

### 074. Извлекать discriminant union

Получать набор discriminator values из union.

### 075. Извлекать variant по discriminant

Создать utility для выбора конкретного union member.

### 076. Исключать variant по discriminant

Создать utility для удаления выбранного состояния.

### 077. Создать recursive conditional type

Обработать nested configuration или serialized domain structure.

### 078. Исследовать recursion depth

Проверить compiler limits глубоко рекурсивных types.

### 079. Оптимизировать conditional type

Сократить instantiation depth и distributive expansion.

### 080. Создать conditional type test suite

Проверить unions, never, any, unknown и recursive inputs.

## 5. Mapped types, key remapping и template literal types

### 081. Исследовать mapped types

Преобразовывать properties существующего object type.

### 082. Реализовать собственный `Partial`

Сделать все properties optional.

### 083. Реализовать собственный `Required`

Сделать все properties обязательными.

### 084. Реализовать собственный `Readonly`

Сделать properties неизменяемыми.

### 085. Реализовать собственный `Pick`

Выбирать subset properties.

### 086. Реализовать собственный `Omit`

Исключать выбранные properties.

### 087. Исследовать mapping modifiers

Добавлять и удалять readonly и optional modifiers.

### 088. Исследовать key remapping

Преобразовывать property names через `as`.

### 089. Фильтровать keys по value type

Выбирать properties, значения которых совместимы с заданным типом.

### 090. Реализовать `NullableKeys`

Получать keys nullable properties.

### 091. Реализовать `RequiredKeys`

Получать keys обязательных properties.

### 092. Реализовать `ReadonlyKeys`

Определять readonly properties compile-time utility.

### 093. Исследовать template literal types

Строить string unions из других literal types.

### 094. Создать typed event names

Формировать значения вроде `user.created` и `project.archived`.

### 095. Создать typed permission codes

Формировать permissions в формате `resource.action`.

### 096. Создать typed configuration paths

Получать dot-separated paths nested configuration.

### 097. Реализовать path value resolver

Определять value type по typed dot path.

### 098. Создать typed getter

Получать nested value с проверяемым compile-time path.

### 099. Исследовать intrinsic string types

Использовать `Uppercase`, `Lowercase`, `Capitalize` и `Uncapitalize`.

### 100. Тестировать mapped и template literal types

Проверить optional, readonly, symbol keys, number keys и nested paths.

## 6. Variance и function type safety

### 101. Исследовать covariance

Проверить совместимость producers более конкретных значений.

### 102. Исследовать contravariance

Проверить совместимость consumers function parameters.

### 103. Исследовать invariance

Определить случаи, когда generic type не должен допускать замену параметра.

### 104. Исследовать bivariance

Разобрать special behavior methods и event handler declarations.

### 105. Проверить strictFunctionTypes

Сравнить function properties и methods.

### 106. Исследовать variance generic containers

Проверить readonly и mutable collections.

### 107. Создать covariant Producer

Смоделировать output-only generic contract.

### 108. Создать contravariant Consumer

Смоделировать input-only generic contract.

### 109. Создать invariant MutableStore

Запретить небезопасную замену entity subtype.

### 110. Исследовать variance annotations

Использовать `in`, `out` и `in out` там, где это поддерживает ясность contracts.

### 111. Исследовать callback parameter narrowing

Предотвратить небезопасный handler для более широкого event union.

### 112. Создать type-safe event handler registry

Сохранять связь event type и payload handler.

### 113. Исследовать return type covariance

Проверить overriding functions и interface implementations.

### 114. Исследовать method parameter variance

Зафиксировать потенциальную небезопасность method bivariance.

### 115. Создать invariant branded identifier

Не допускать смешивания IDs через variance generic parameter.

### 116. Проверить arrays variance

Показать различия mutable `Array<T>` и `ReadonlyArray<T>`.

### 117. Использовать readonly collections

Предотвращать mutation через более широкий reference.

### 118. Создать variance compile-time tests

Проверить допустимые и запрещённые assignments.

### 119. Документировать variance в backend APIs

Зафиксировать правила handlers, repositories и serializers.

### 120. Создать variance anti-pattern examples

Показать unsafe callbacks, mutable arrays и overly broad generics.

## 7. Branded, opaque и nominal-like types

### 121. Исследовать branded types

Добавлять phantom property для nominal-like distinction structurally identical values.

### 122. Создать generic `Brand`

Реализовать reusable branded type utility.

### 123. Создать `UserId`

Запретить смешивание user identifier с обычной строкой.

### 124. Создать `ProjectId`

Запретить передачу UserId вместо ProjectId.

### 125. Создать `TenantId`

Использовать отдельный type для tenant isolation boundaries.

### 126. Создать `Email`

Представлять только нормализованный и validated email.

### 127. Создать `HashedPassword`

Не допускать передачу raw password в persistence adapter.

### 128. Создать `PlainPassword`

Отделить непроверенный password input от hashed representation.

### 129. Создать `AccessToken`

Различать access, refresh и verification tokens.

### 130. Создать `RefreshToken`

Запретить использование refresh token в access-token API.

### 131. Создать `CorrelationId`

Отделить tracing identifier от business IDs.

### 132. Создать branded integer

Моделировать validated positive count или monetary minor units.

### 133. Реализовать brand factory

Создавать branded value только после runtime validation.

### 134. Запретить public brand assertions

Не позволять application code использовать произвольное `as Brand`.

### 135. Исследовать opaque module pattern

Экспортировать type без прямого constructor доступа.

### 136. Исследовать unique symbol brand

Скрыть brand marker от внешних packages.

### 137. Реализовать brand serialization

Преобразовывать branded values в primitive transport representation.

### 138. Реализовать brand parsing

Восстанавливать brand только через validated parser.

### 139. Тестировать brand isolation

Проверить невозможность смешивания identifiers compile-time.

### 140. Документировать branded type boundaries

Зафиксировать создание, validation, serialization и persistence branded values.

## 8. Domain modeling через type system

### 141. Исследовать discriminated unions

Моделировать domain states через общий literal discriminator.

### 142. Создать User state union

Разделить pending, active, suspended и deleted states.

### 143. Создать Payment state union

Разделить pending, authorized, succeeded и failed variants.

### 144. Реализовать exhaustive switch

Использовать `assertNever` для проверки всех union variants.

### 145. Исключить impossible states

Не использовать набор независимых booleans для mutually exclusive states.

### 146. Создать state-specific properties

Разрешать `failureReason` только failed variant.

### 147. Создать type-safe state transitions

Ограничивать input state и output state конкретной transition function.

### 148. Исследовать typestate pattern

Кодировать разрешённые operations в generic state parameter.

### 149. Создать DraftEntity

Разрешать изменение данных только до перехода в Published state.

### 150. Создать PersistedEntity

Разделить новый domain object и entity с assigned identifier.

### 151. Создать Loaded relation state

Различать entity с загруженными и незагруженными relations.

### 152. Исследовать phantom types

Добавлять compile-time state без runtime data.

### 153. Создать validated input state

Разделить RawInput и ValidatedInput generic markers.

### 154. Создать authorized command state

Не выполнять handler до получения compile-time-marked authorization result.

### 155. Исследовать smart constructors

Создавать domain values только через validating factory.

### 156. Исследовать value objects

Моделировать immutable validated domain values.

### 157. Использовать readonly domain structures

Запретить mutation state вне aggregate operations.

### 158. Реализовать domain command union

Создать строгие contracts для всех aggregate commands.

### 159. Реализовать domain event union

Связать event type, version и payload.

### 160. Тестировать impossible states

Добавить compile-time tests на запрещённые combinations.

## 9. Result и Error models

### 161. Спроектировать `Result<T, E>`

Создать discriminated union success и failure.

### 162. Реализовать `ok`

Создавать success variant с typed value.

### 163. Реализовать `err`

Создавать failure variant с typed error.

### 164. Реализовать type guards Result

Добавить `isOk` и `isErr` с корректным narrowing.

### 165. Реализовать `map`

Преобразовывать success value без изменения error.

### 166. Реализовать `mapError`

Преобразовывать error без изменения success value.

### 167. Реализовать `flatMap`

Комбинировать последовательные operations, возвращающие Result.

### 168. Реализовать `match`

Обрабатывать success и failure exhaustive callbacks.

### 169. Реализовать `unwrapOr`

Возвращать fallback value без exception.

### 170. Реализовать `combine`

Объединять несколько Results в один typed result.

### 171. Реализовать async Result helpers

Поддержать Promise<Result<T, E>> composition.

### 172. Создать `AsyncResult<T, E>`

Определить стандартный alias для asynchronous use cases.

### 173. Сравнить Result и exceptions

Зафиксировать boundaries expected domain failures и unexpected programmer errors.

### 174. Создать base DomainError

Добавить stable code, message и metadata contract.

### 175. Создать domain-specific error unions

Разделить UserError, ProjectError и PersistenceError.

### 176. Создать error code literal unions

Запретить произвольные string codes.

### 177. Реализовать error mapping

Преобразовывать infrastructure errors в application errors.

### 178. Реализовать HTTP error mapping

Преобразовывать application error union в status и response contract.

### 179. Обрабатывать unknown exceptions

Нормализовать `unknown` без unsafe casts.

### 180. Тестировать Result и Error contracts

Проверить inference, narrowing, composition и exhaustive error handling.

## 10. Type-safe configuration

### 181. Спроектировать ConfigSchema

Определить типы server, database, Redis, auth и observability configuration.

### 182. Разделить raw environment и validated config

Не использовать `process.env` напрямую за пределами bootstrap.

### 183. Создать raw environment type

Моделировать внешние values как `string | undefined`.

### 184. Реализовать runtime config parser

Проверять values через Zod, Valibot или собственный parser.

### 185. Выводить тип из runtime schema

Не дублировать вручную schema и TypeScript interface.

### 186. Создать branded port number

Проверять диапазон network port.

### 187. Создать branded URL

Проверять protocol и допустимые origins.

### 188. Создать duration parser

Преобразовывать textual duration в branded milliseconds.

### 189. Создать byte-size parser

Преобразовывать `10MB` в validated byte count.

### 190. Создать enum config parser

Ограничивать environment mode literal union.

### 191. Реализовать nested configuration

Группировать settings по infrastructure component.

### 192. Реализовать immutable config

Экспортировать deep readonly validated structure.

### 193. Реализовать typed config paths

Получать значение по проверяемому dot-separated path.

### 194. Создать ConfigPort

Ограничить modules только нужным subset configuration.

### 195. Разделить secret и public config

Не позволять secret values попадать в client-safe contract.

### 196. Создать Secret branded type

Помечать значения, запрещённые для logging и serialization.

### 197. Реализовать config redaction

Преобразовывать secret fields в безопасное diagnostic representation.

### 198. Реализовать environment-specific refinement

Проверять обязательные production-only settings.

### 199. Создать config compile-time tests

Проверить paths, module subsets и secret separation.

### 200. Создать config runtime tests

Проверить missing, malformed и conflicting environment values.

## 11. Typed repositories

### 201. Спроектировать `Repository<TEntity, TId>`

Определить базовые операции без привязки к ORM.

### 202. Разделить domain entity и persistence row

Не возвращать database records напрямую из repository port.

### 203. Создать typed entity mapper

Преобразовывать persistence model в domain entity и обратно.

### 204. Типизировать `findById`

Связать entity и branded identifier.

### 205. Типизировать `save`

Разделить insert нового entity и update persisted entity.

### 206. Создать `NewEntity` type

Исключать generated fields из create input.

### 207. Создать `PersistedEntity` type

Гарантировать наличие ID, version и timestamps.

### 208. Создать `EntityPatch`

Разрешать изменение только mutable fields.

### 209. Исключить immutable fields

Запретить update ID, ownerId и createdAt compile-time.

### 210. Создать typed select projection

Возвращать только выбранные entity fields.

### 211. Создать projection result type

Выводить output shape из readonly tuple selected keys.

### 212. Создать typed filter operators

Ограничивать operators типом column value.

### 213. Создать equality filter

Поддерживать точное сравнение совместимого value.

### 214. Создать range filter

Разрешать gt, gte, lt и lte только ordered values.

### 215. Создать text filter

Разрешать contains и prefix только string fields.

### 216. Создать nullable filter

Поддерживать `isNull` только nullable fields.

### 217. Создать typed sorting

Разрешать только sortable entity fields.

### 218. Создать typed pagination

Разделить offset и cursor pagination contracts.

### 219. Создать branded cursor

Не принимать cursor одного query contract в другом.

### 220. Тестировать repository contracts

Проверить IDs, filters, projections, patches и cursor isolation.

## 12. Typed query builders и persistence adapters

### 221. Спроектировать query specification

Моделировать filter, order, projection и pagination единым generic contract.

### 222. Создать typed column metadata

Связать domain property, persistence column и supported operators.

### 223. Реализовать filter compiler

Преобразовывать typed filter AST в ORM или SQL conditions.

### 224. Создать typed predicate AST

Моделировать AND, OR, NOT и comparison nodes.

### 225. Ограничить operator по value type

Не позволять text search numeric field.

### 226. Реализовать typed joins

Связывать relation keys и result shape.

### 227. Создать relation metadata

Описывать one-to-one, one-to-many и optional relations.

### 228. Типизировать eager loading

Выводить loaded relation shape из include specification.

### 229. Разделить loaded и unloaded relations

Не разрешать доступ к relation без явного include.

### 230. Создать typed aggregate queries

Выводить count, sum, min, max и group result.

### 231. Ограничить sum numeric fields

Запретить aggregation несовместимых column types.

### 232. Создать typed group-by result

Связать grouped keys и aggregate aliases.

### 233. Создать typed raw query wrapper

Требовать явный runtime parser результата.

### 234. Запретить unsafe ORM casts

Не использовать `as Entity` для database result.

### 235. Создать database error union

Моделировать unique violation, foreign key violation и serialization failure.

### 236. Маппировать SQLSTATE в typed errors

Не анализировать текст database error message.

### 237. Создать optimistic version contract

Типизировать conditional update по entity version.

### 238. Создать repository capability types

Разделить read-only, writable и transactional repositories.

### 239. Реализовать in-memory repository

Соблюсти тот же generic contract для unit tests.

### 240. Запустить contract tests adapters

Проверить одинаковую семантику in-memory и PostgreSQL implementations.

## 13. Transactions и Unit of Work

### 241. Спроектировать `TransactionContext`

Создать opaque type, действительный только внутри transaction callback.

### 242. Создать `TransactionPort`

Принимать callback с transaction-scoped dependencies.

### 243. Типизировать transaction callback result

Сохранять exact success и error types use case.

### 244. Создать transactional repository

Требовать TransactionContext для mutation operations.

### 245. Запретить использование transaction после callback

Применить typestate или runtime invalidation.

### 246. Создать UnitOfWork generic contract

Связать набор repositories одним transaction context.

### 247. Выводить repositories из UnitOfWork

Не дублировать типы transaction-scoped adapters.

### 248. Типизировать isolation level

Ограничить допустимые PostgreSQL isolation values.

### 249. Типизировать retry policy

Разделить retryable и non-retryable transaction errors.

### 250. Создать serialization failure type

Моделировать SQLSTATE `40001` отдельным error variant.

### 251. Создать deadlock error type

Моделировать SQLSTATE `40P01` отдельным error variant.

### 252. Реализовать transaction retry helper

Сохранять typed result и error union после retries.

### 253. Запретить external side effects в retried callback

Добавить architectural contract и lint rule.

### 254. Создать after-commit callbacks

Планировать side effects только после успешного commit.

### 255. Создать typed outbox writer

Связать integration event union и transaction context.

### 256. Типизировать transaction state

Разделить active, committed и rolled-back states.

### 257. Создать savepoint API

Возвращать typed nested transaction result.

### 258. Ограничить nested transaction semantics

Документировать savepoint вместо независимой transaction.

### 259. Тестировать transaction types

Проверить scope leakage, retries и repository access.

### 260. Тестировать transaction runtime behavior

Проверить commit, rollback, deadlock и after-commit callbacks.

## 14. Strict application contracts

### 261. Спроектировать `Command<TType, TPayload>`

Связать command name и payload.

### 262. Спроектировать `Query<TType, TPayload, TResult>`

Связать query input и expected result.

### 263. Создать command union

Собрать все application commands в discriminated union.

### 264. Создать query union

Собрать все application queries в discriminated union.

### 265. Создать typed command handler

Выводить конкретный command variant по type.

### 266. Создать typed query handler

Выводить input и result из query contract.

### 267. Создать handler registry

Гарантировать наличие handler для каждого command type.

### 268. Запретить duplicate handlers

Обнаруживать повторную регистрацию compile-time или bootstrap validation.

### 269. Создать typed dispatcher

Возвращать правильный Result для переданного command.

### 270. Создать middleware contract

Сохранять типы command, context и result через middleware chain.

### 271. Создать ApplicationContext

Типизировать actor, tenant, request и transaction metadata.

### 272. Создать capability-based context

Предоставлять handler только необходимые capabilities.

### 273. Разделить authenticated и anonymous context

Не использовать optional userId для всех use cases.

### 274. Создать authorized context

Представлять результат успешной access check отдельным type.

### 275. Создать validated command

Отделить transport DTO от application command.

### 276. Реализовать command factory

Выполнять validation и brand creation на boundary.

### 277. Создать use-case result union

Моделировать все expected outcomes конкретной operation.

### 278. Реализовать exhaustive result mapping

Требовать обработку каждого domain error на delivery layer.

### 279. Тестировать application contracts

Проверить handler coverage, dispatcher inference и context requirements.

### 280. Документировать use-case boundary

Зафиксировать transport, validation, authorization и domain transitions.

## 15. HTTP API contracts и runtime validation

### 281. Разделить Request DTO и domain model

Не использовать domain entity как HTTP input или response.

### 282. Создать runtime request schemas

Проверять body, query, params и headers.

### 283. Выводить DTO types из schemas

Не поддерживать дублирующиеся schema и interface вручную.

### 284. Создать typed route definition

Связать method, path, params, query, body и response.

### 285. Извлекать path parameters

Получать parameter names из template literal route path.

### 286. Типизировать route handler

Выводить context на основании route definition.

### 287. Создать response status map

Связать HTTP status codes с конкретными response payloads.

### 288. Запретить недокументированный status

Не позволять handler возвращать отсутствующий в contract status.

### 289. Создать typed error response

Связать application error code и HTTP response schema.

### 290. Реализовать typed controller adapter

Преобразовывать transport input в application command.

### 291. Создать typed middleware context augmentation

Добавлять authenticated user и request metadata без unsafe declaration merging.

### 292. Типизировать pagination query

Проверять limit, cursor, sort и filters.

### 293. Типизировать HTTP headers

Ограничивать known headers и normalized values.

### 294. Создать typed cookies contract

Разделить access, refresh и CSRF cookies.

### 295. Создать OpenAPI schema generation

Генерировать specification из runtime contracts.

### 296. Проверять OpenAPI compatibility

Обнаруживать breaking changes response и request schemas.

### 297. Создать typed API client

Генерировать client methods из route contracts.

### 298. Тестировать client-server compatibility

Проверять одинаковый contract на обеих сторонах.

### 299. Создать contract fuzz tests

Генерировать malformed payloads по schema boundaries.

### 300. Документировать runtime validation boundary

Зафиксировать переход `unknown → parsed DTO → domain value`.

## 16. Events, messaging и asynchronous contracts

### 301. Спроектировать `DomainEvent<TType, TPayload>`

Связать event type и immutable payload.

### 302. Спроектировать `IntegrationEvent`

Добавить version, eventId, occurredAt и correlation metadata.

### 303. Создать event catalog type

Сопоставить event name и payload schema.

### 304. Создать typed publisher

Принимать только известный event type с соответствующим payload.

### 305. Создать typed subscriber

Выводить payload handler из event type.

### 306. Создать event handler map

Требовать обработчики выбранного event subset.

### 307. Реализовать multi-handler registry

Поддержать несколько subscribers одного event.

### 308. Создать versioned event union

Разделить `user.created.v1` и `user.created.v2`.

### 309. Типизировать event upcaster

Связать конкретную старую версию с новой.

### 310. Создать runtime event schemas

Проверять envelope и payload после broker delivery.

### 311. Выводить event type из schema registry

Не дублировать broker contracts вручную.

### 312. Создать typed routing keys

Формировать RabbitMQ routing key из event catalog.

### 313. Создать typed Kafka topics

Связать topic, key и value contracts.

### 314. Создать typed Redis jobs

Связать job name, payload и result.

### 315. Создать typed retry metadata

Разделить original event и delivery attempt information.

### 316. Создать typed dead-letter record

Сохранять known event contract и normalized failure.

### 317. Создать idempotency key type

Связать key с конкретным command или event family.

### 318. Типизировать outbox records

Сохранять event type и serialized payload correlation.

### 319. Тестировать messaging contracts

Проверить publishers, handlers, versions и incompatible payloads.

### 320. Создать broker adapter contract tests

Проверить сохранение typed semantics RabbitMQ, Kafka и in-memory adapters.

## 17. Authorization и security type patterns

### 321. Создать typed permission codes

Формировать `resource.action` из resource и action unions.

### 322. Создать `PermissionSet<T>`

Ограничивать набор permissions конкретным application module.

### 323. Создать typed role definition

Проверять permissions при declaration роли.

### 324. Создать resource-action matrix

Запретить несуществующие combinations вроде `invoice.deploy`.

### 325. Создать authorization request type

Связать subject, action и resource type.

### 326. Создать authorization decision union

Разделить allow и deny с reason code.

### 327. Создать `Authorized<TAction, TResource>`

Представлять доказательство успешной authorization.

### 328. Требовать authorization proof

Принимать critical application operation только с подходящим proof type.

### 329. Ограничить lifetime authorization proof

Не сериализовать и не сохранять proof между requests.

### 330. Создать typed API key scopes

Ограничивать scopes известным permission union.

### 331. Создать token claims schema

Проверять external JWT claims во время выполнения.

### 332. Создать branded verified token

Разделить raw token и cryptographically verified claims.

### 333. Создать redacted secret type

Предотвращать случайную сериализацию sensitive values.

### 334. Создать safe logger metadata type

Исключать поля, помеченные Secret.

### 335. Создать public response projection

Удалять internal и sensitive fields compile-time mapping.

### 336. Создать PII field marker

Отделить fields с ограничениями logging и export.

### 337. Создать sanitized type transformation

Преобразовывать PII и Secret fields в redacted representation.

### 338. Тестировать security contracts

Проверить permissions, proofs, verified tokens и redaction.

### 339. Создать security lint rules

Запретить raw token logging и unsafe secret casts.

### 340. Документировать пределы type-level security

Зафиксировать необходимость runtime authorization и cryptographic checks.

## 18. Type-level testing

### 341. Подключить type assertion library

Использовать `expectTypeOf`, `tsd` или собственные compile-time utilities.

### 342. Создать `Equal<A, B>`

Сравнивать types в compile-time tests.

### 343. Создать `Expect<T extends true>`

Проверять истинность type-level assertions.

### 344. Создать `ExpectFalse`

Проверять ожидаемое отрицательное условие.

### 345. Использовать `@ts-expect-error`

Фиксировать intentional compile-time failures.

### 346. Запретить `@ts-ignore`

Не скрывать неожиданные compiler errors.

### 347. Тестировать generic inference

Проверять точный inferred result public APIs.

### 348. Тестировать branded identifiers

Проверять невозможность смешивания разных brands.

### 349. Тестировать discriminated unions

Проверять narrowing и exhaustive handling.

### 350. Тестировать Result contracts

Проверять success, error и async composition types.

### 351. Тестировать repository projections

Проверять exact result shape выбранных fields.

### 352. Тестировать typed filters

Проверять rejection несовместимых operators.

### 353. Тестировать route contracts

Проверять params, body и response status types.

### 354. Тестировать event catalog

Проверять correlation event name и payload.

### 355. Создать public API type snapshots

Обнаруживать изменения exported signatures.

### 356. Создать declaration tests

Компилировать generated `.d.ts` в consumer fixture.

### 357. Тестировать multiple TypeScript versions

Проверять минимально и максимально поддерживаемые compiler versions.

### 358. Создать negative test fixtures

Хранить отдельные files с ожидаемыми compilation failures.

### 359. Интегрировать type tests в CI

Запускать их отдельно от runtime unit tests.

### 360. Создать type coverage report

Отслеживать `any`, unsafe assertions и непроверенные boundaries.

## 19. Compiler performance и maintainability

### 361. Измерить TypeScript compilation time

Зафиксировать cold и incremental build baseline.

### 362. Использовать `--extendedDiagnostics`

Анализировать parse, bind, check и emit durations.

### 363. Использовать `--generateTrace`

Исследовать медленные type instantiations.

### 364. Найти expensive conditional types

Определить recursive и distributive hotspots.

### 365. Сократить union explosion

Перепроектировать types с чрезмерным числом combinations.

### 366. Ограничить recursive depth

Добавить depth parameters или упростить nested path utilities.

### 367. Кэшировать type transformations

Выносить сложные expressions в именованные aliases.

### 368. Избегать excessive type-level programming

Не заменять понятный runtime code нечитаемой type logic.

### 369. Контролировать error readability

Перепроектировать APIs с неинформативными compiler messages.

### 370. Создать helper types для diagnostics

Использовать branded failure markers в complex generic constraints.

### 371. Исследовать project references performance

Сравнить monolithic и composite builds.

### 372. Настроить incremental compilation

Использовать `.tsbuildinfo` в local и CI environments.

### 373. Настроить declaration-only build

Разделить JavaScript bundling и type declaration generation.

### 374. Проверить package boundary types

Не раскрывать internal implementation types через inferred exports.

### 375. Добавить explicit return types public API

Стабилизировать declarations и снизить accidental coupling.

### 376. Использовать type-only imports

Уменьшить runtime dependency graph.

### 377. Настроить API Extractor

Формировать и проверять public type surface packages.

### 378. Создать compiler performance budget

Ограничить допустимый рост type-check duration.

### 379. Создать type complexity guidelines

Зафиксировать допустимые generics, recursion и conditional nesting.

### 380. Документировать отказ от overtyping

Показывать случаи, где простой explicit contract лучше сложной inference.

## 20. Архитектура и production-style реализация

### 381. Создать modular backend example

Разделить Users, Projects, Billing и Audit modules.

### 382. Реализовать Hexagonal Architecture

Использовать typed ports, adapters, commands и domain results.

### 383. Создать typed composition root

Связать modules без service locator и unsafe casts.

### 384. Создать type-safe Users module

Реализовать branded IDs, value objects, repository и Result model.

### 385. Создать type-safe Projects module

Реализовать scoped access, state transitions и typed queries.

### 386. Создать type-safe Billing module

Реализовать Money, invoice states и payment error unions.

### 387. Создать type-safe Audit module

Реализовать versioned event catalog и sanitized metadata.

### 388. Реализовать PostgreSQL adapter

Проверять rows runtime schemas до mapping в domain entities.

### 389. Реализовать Redis adapter

Создать typed cache keys, values и expiration policies.

### 390. Реализовать RabbitMQ adapter

Проверять typed event contracts на publication и consumption.

### 391. Реализовать NestJS delivery adapter

Сохранить strict application contracts за пределами decorators и framework DTOs.

### 392. Создать end-to-end typed request flow

Показать путь unknown request → validated DTO → command → domain → response.

### 393. Создать end-to-end typed error flow

Показать domain error → application union → HTTP response.

### 394. Создать end-to-end typed persistence flow

Показать database row → runtime parser → mapper → branded domain entity.

### 395. Создать end-to-end typed event flow

Показать domain event → outbox → serialized contract → validated consumer payload.

### 396. Создать architecture tests

Проверять module boundaries, forbidden imports и public API contracts.

### 397. Создать README

Описать цели Typelock, структуру, запуск и основные type-safety patterns.

### 398. Создать ADR по type-safety boundaries

Зафиксировать, где применяются compile-time guarantees, runtime schemas и explicit assertions.

### 399. Создать anti-pattern catalog

Документировать unsafe casts, overgeneric APIs, leaking ORM types и type-only validation.

### 400. Подготовить production readiness checklist

Проверить strict compiler settings, runtime validation, branded boundaries, Result models, repository contracts, type tests, compiler performance и public API stability.
