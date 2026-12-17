**If you have feedback and the feature is released as experimental, please leave it on the Stage 3 PR. Otherwise, comment on the Stage 2 issue (links below).**

- Start Date: 2026-09-16
- Reference Issues: https://github.com/withastro/roadmap/discussions/1272, https://github.com/withastro/roadmap/discussions/1116
- Implementation PR: https://github.com/withastro/astro/pull/17892
- Stage 2 Issue: https://github.com/withastro/roadmap/issues/1428
- Stage 3 PR: https://github.com/withastro/roadmap/pull/1438

# Summary

Content collection schemas and JSON action inputs accept any [Standard Schema](https://standardschema.dev) validator. You can call `image()` and `reference()` in schema transforms and parse `FormData` in form action handlers.

# Example

This example validates a collection with Valibot and does not use Zod:

```ts
// src/content.config.ts
import { defineCollection } from 'astro:content';
import { glob } from 'astro/loaders';
import * as v from 'valibot';

const blog = defineCollection({
  loader: glob({ pattern: '**/*.md', base: './src/blog' }),
  schema: v.object({
    title: v.string(),
    draft: v.optional(v.boolean(), false),
  }),
});

export const collections = { blog };
```

`image()` and `reference()` become ordinary functions that you call from a schema transform. `image()` returns a marker that Astro resolves after validation. `reference()` returns a normalized reference value:

```diff
- import { defineCollection, reference } from 'astro:content';
+ import { defineCollection } from 'astro:content';
+ import { image, reference } from 'astro/content/fields';
  import { glob } from 'astro/loaders';
  import { z } from 'astro/zod';

  const blog = defineCollection({
    loader: glob({ pattern: '**/*.md', base: './src/blog' }),
-   schema: ({ image }) => z.object({
+   schema: z.object({
      title: z.string(),
-     cover: image(),
+     cover: z.string().transform((src) => image(src)),
-     author: reference('authors'),
+     author: z.string().transform((id) => reference('authors', id)),
    }),
  });
```

Actions accept any Standard Schema validator for JSON payloads. For example:

```ts
// src/actions/index.ts
import { defineAction } from 'astro:actions';
import { type } from 'arktype';

export const server = {
  subscribe: defineAction({
    input: type({ channel: 'string' }),
    handler: async ({ channel }) => {
      // `channel` is typed as `string`
    },
  }),
};
```

For form actions, omit `input` to receive `FormData` in the handler. This example uses the optional [`@standard-community/standard-form` package](#form-actions) to convert and validate the fields:

```diff
- import { defineAction } from 'astro:actions';
+ import { parseFormData } from '@standard-community/standard-form';
+ import { ActionInputError, defineAction } from 'astro:actions';
  import { z } from 'astro/zod';

  const schema = z.object({ comment: z.string() });

  export const server = {
    comment: defineAction({
      accept: 'form',
-     input: schema,
-     handler: async ({ comment }) => {
+     handler: async (formData) => {
+       const result = await parseFormData(schema, formData);
+       if (result.issues) {
+         throw new ActionInputError(result.issues);
+       }
+       const { comment } = result.value;
        return comment;
      },
    }),
  };
```

# Background & Motivation

Astro has used Zod for a long time, both internally and in its public APIs. This RFC changes only the public APIs.

Work on Astro 6 exposed the cost of that coupling. Astro ships a copy of Zod through `astro/zod`, so each Zod major becomes an Astro major. Users cannot upgrade Zod independently, and Astro cannot upgrade Zod without risking a breaking change. Users who already use Valibot or ArkType elsewhere in their stack need a second validator for their content collections.

[Standard Schema](https://standardschema.dev) addresses this problem, and the ecosystem has converged on it. Adopting it is not a drop-in change because Astro's public APIs do more than validate:

- `astro/zod` re-exports Astro's own copy of Zod.
- `image()` and `reference()` return Zod schemas that other validators cannot use.
- Form actions coerce `FormData` into an object by walking the Zod schema. This requires introspection that the spec does not describe.
- `astro sync` writes each collection's entry type by resolving the Zod schema it found.

The work is not limited to calling `~standard.validate` instead of `safeParse`. Astro must redesign the four places where it inspects or constructs schemas rather than using them only for validation.

# Goals

- Allow users to use other validators than Zod
- Be backward compatible
- Ensure Astro's internal validator does not leak into the runtime

# Non-goals

- Replace Zod as Astro's internal validator. Astro continues to parse its own config, manifests, and loader returns with Zod. Users do not see this internal use.
- Remove the deprecated APIs in this RFC. The changes ship in a minor release, and the removals are scheduled for Astro 8.
- Ship a first-party `FormData` parser. Users choose how to parse fields in [form actions](#form-actions).
- Support validators that do not implement Standard Schema.

# Detailed Design

## Terminology

- **Standard Schema**: the [spec](https://standardschema.dev) a validator implements by exposing a `~standard` property with a `validate()` method. Zod (3.24+), Valibot (1.0+), ArkType (2.0+), and many others implement it.
- **Standard JSON Schema**: the [companion spec](https://standardschema.dev/json-schema) for describing a schema as JSON Schema. It is optional, and Astro treats it as a capability rather than a requirement.
- **Vendor**: the validator behind a schema, read from `schema['~standard'].vendor` (`'zod'`, `'valibot'`, `'arktype'`, and other values).

Astro validates through `schema['~standard'].validate(data)`. Astro resolves content field markers after validation.

## Content collections

### Schemas

`schema` accepts any Standard Schema validator directly:

```ts
type BaseSchema = StandardSchemaV1;

type CollectionConfig<S extends BaseSchema> = {
  schema?: S;
  // ...
};
```

A schema that does not implement Standard Schema is rejected with `InvalidCollectionSchemaError`. This avoids a failure deep in the content layer. Astro formats validation issues from every vendor as the existing bulleted schema-error list. It also resolves the YAML line for the first issue from its path, so the error points to the relevant line in the entry.

Loaders can also provide a `StandardSchemaV1` validator, either directly in `schema` or in the result of `createSchema()`.

### From schema factories to plain functions

Standard Schema defines how to validate data with a schema, but it does not define how to construct one. Instead of building Zod schemas, `image()` and `reference()` take values and return results synchronously. You can call them in any validator that supports synchronous transforms.

Import `image()` and `reference()` from `astro/content/fields` in `src/content.config.ts`. Astro should export future field helpers from the same entry point.

Like `astro/loaders`, `astro/content/fields` runs in Node.js at build time. Its modules can use Node.js APIs, such as `node:fs` for resolving local images. Keeping these dependencies out of `astro:content` lets pages query collections on runtimes such as Cloudflare Workers and Deno.

### `image()`

`image(src)` marks an image path for Astro to resolve after validation. For example, a Valibot schema can mark a cover image with a synchronous transform:

```ts
import { image } from 'astro/content/fields';
import * as v from 'valibot';

const schema = v.object({
  cover: v.pipe(v.string(), v.transform((src) => image(src))),
});
```

Although `image()` has the return type `ImageMetadata`, the validator only receives a marker. You can read the dimensions and format from the queried entry. For example, `post.data.cover` for a 1200 × 800 PNG might look like this in development:

```ts
{
  src: '/@fs/project/src/content/blog/cover.png',
  width: 1200,
  height: 800,
  format: 'png',
}
```

Astro resolves the image while syncing content:

1. A remote URL passes through unchanged. So does an entry whose loader does not provide an absolute path.
2. Astro looks for a sibling file directly on disk. It normalizes a bare filename found this way to `./name`, matching Markdown frontmatter resolution. If a `./` or `../` source does not resolve, Astro reports an error immediately.
3. Astro passes other sources, such as a Vite alias, a root-absolute path, or a bare specifier with no sibling file, to Vite's plugin container. This matches how Vite resolves the source at read time. The resolver is available for the duration of a sync. If no resolver is available, as when a loader runs outside a sync, Astro defers resolution to read time.

Resolving images after validation has two effects:

- Astro reports a missing image, broken alias, or invalid root-absolute path during sync and identifies the entry. The error does not wait until read time.
- Astro populates the image dimensions in the resolved content data.

At this point, `src` is not final. It is a `/@fs/...` URL in development and a hashed emitted asset in a build. Only Vite knows the final value. Astro keeps `src` as a marker until read time, then replaces it with the real `ImageMetadata`. SVGs resolve to a component factory rather than metadata, so Astro replaces the marker with that factory.

### `reference()`

Call `reference(collection, lookup)` in a schema transform. The accepted lookup values and the way you query references stay the same. For example, you can still use `getEntry(post.data.author)` to look up the author of a [blog post](#example). Astro checks that referenced entries exist after all loaders finish.

### JSON Schema for data collections

If you use `astro/zod`, you don't need to change your editor configuration. `astro sync` still generates `.astro/collections/<name>.schema.json` for completion and validation. For the `file()` loader, this file references a sibling `<name>.entry.json` that describes a single entry.

Astro uses the [Standard JSON Schema](https://standardschema.dev/json-schema) method `schema['~standard'].jsonSchema.input()` instead of `z.toJSONSchema()` to describe data before any transforms run. If the schema lacks this method, Astro logs a warning naming the collection and skips the file. Entry validation and TypeScript inference still work. For editor support in the [Valibot example](#example), wrap `v.object(...)` in [`toStandardJsonSchema()`](https://standardschema.dev/json-schema#valibot) from `@valibot/to-json-schema`.

The converter accepts an optional `libraryOptions` field defined by [`StandardJSONSchemaV1.Options`](https://standardschema.dev/json-schema#the-interface). Astro supplies settings for Zod, Valibot, and ArkType to preserve the existing editor behavior: dates appear as strings, and a field without a JSON representation doesn't prevent validation of other fields. Other converters use their defaults.

### Type inference

`astro sync` generates `.astro/content.d.ts` so TypeScript can infer entry data from each validator's Standard Schema output type. For example, a project with build-time collections in `src/content.config.ts` and live collections in `src/live.config.ts` gets these declarations:

```ts
declare module 'astro:content' {
  export type ContentConfig = typeof import("../src/content.config.js");
  export type LiveContentConfig = typeof import("../src/live.config.js");

  interface InferredDataMap {
    "authors": InferCollectionData<ContentConfig, "authors">;
    "blog": InferCollectionData<ContentConfig, "blog">;
  }
  export interface DataMap extends InferredDataMap {}

  export interface LiveDataMap extends InferLiveData<LiveContentConfig> {}
}
```

`DataMap` maps each collection name to the type of its entry's `data`. The other types in `astro:content` derive from `DataMap`. Entry types therefore stay accurate as users edit schemas instead of reflecting only the last sync.

Astro lists each build-time collection by name so TypeScript knows `keyof DataMap` before it checks calls to `reference()` in `src/content.config.ts`. Inferring the entire map at once would create a circular dependency and cause every collection's data type to resolve to `any`.

`DataMap` is an interface. Projects can augment it to provide a collection type manually or to describe a collection shipped by an integration that Astro cannot infer:

```ts
declare module 'astro:content' {
  interface DataMap {
    blog: { title: string; draft: boolean };
  }
}
```

An integration can use `InferData<TConfig>` from `astro:content` to infer the data types of all its collections at once. In this example, `./collections.js` exports a `collections` object and never calls `reference()`, so inferring the whole map is safe:

```ts
import type { InferData } from 'astro:content';

type IntegrationConfig = typeof import('./collections.js');

declare module 'astro:content' {
  interface DataMap extends InferData<IntegrationConfig> {}
}
```

When `DataMap` is empty, as in a project that has not synced, it falls back to `Record<string, any>`. This prevents missing sync output from causing type errors throughout the project.

A build-time collection without a collection or loader schema still has `any` as its data type. When a loader builds its schema in `createSchema()`, TypeScript cannot infer the type from `src/content.config.ts`. In this case, `astro sync` continues to write the types supplied by the loader to a separate file.

Live collections use `LiveDataMap`, keyed by collection name and mapping to the types accepted or returned by each loader. A project declares only the parts it uses:

```ts
declare module 'astro:content' {
  interface LiveDataMap {
    products: { data: Product; entryFilter: { sku: string } };
  }
}
```

- `data` is the loader's return type, or the collection schema's output type when the collection has a schema.
- `entryFilter` and `collectionFilter` are the types accepted by `getLiveEntry()` and `getLiveCollection()`.
- `error` is the type of error the loader can return.

Astro does not load `src/live.config.ts` during sync, so it cannot list live collection names. TypeScript can infer the whole `LiveDataMap` because the live collection configuration does not reference it.

The following types remain exported until Astro 8, when Astro removes them:

| Deprecated | Replacement |
| --- | --- |
| `DataEntryMap` | `DataMap` |
| `InferEntrySchema<C>` | `CollectionEntry<C>['data']` |
| `InferLoaderSchema<C>` | `CollectionEntry<C>['data']` |
| `ContentCollectionKey` | `CollectionKey` |
| `DataCollectionKey` | `CollectionKey` |

`@astrojs/yaml2ts` uses `CollectionEntry<C>['data']` to type Markdown frontmatter.

## Actions

### JSON actions

The `input` option accepts any Standard Schema validator. The handler receives the validator's *output* type, and the client uses its *input* type. This matches the existing Zod behavior:

```ts
export function defineAction<TOutput, TInputSchema extends StandardSchemaV1 | undefined>(params: {
  accept?: 'json';
  input?: TInputSchema;
  handler: ActionHandler<TInputSchema, TOutput>;
}): ActionClient<TOutput, 'json', TInputSchema> & string;
```

Astro validates input with `await inputSchema['~standard'].validate(unparsedInput)`. It throws validation issues as `ActionInputError`, as before.

### Form actions

Converting `FormData` into the value a schema expects requires knowing the schema's shape. For example, the parser might convert `age=25` to `{ age: 25 }`, a checkbox to a boolean, or dotted keys to nested objects. Standard Schema covers validation but does not provide a portable way to inspect a schema. Astro's current implementation walks the Zod abstract syntax tree, so it cannot support other validators.

For actions with `accept: 'form'`, Astro deprecates `input`. Omit it to receive the original `FormData` in the handler. You can read fields with `formData.get()` and `formData.getAll()`, or use a parser if you want automatic conversion.

The optional community package [`@standard-community/standard-form`](https://github.com/standard-community/standard-form) provides `parseFormData()`, which converts fields according to your schema and validates the result. It includes adapters for Zod 4, Valibot, and ArkType. You can register or override an adapter with `loadVendor()`.

To use `parseFormData()` in your handler, install the package directly with `npm install @standard-community/standard-form`. Astro uses it internally for the deprecated Zod `input` option, but does not re-export it or require it as a peer dependency. A direct dependency lets you update the parser and its validator adapters independently of Astro.

If you pass a non-Zod schema to `input` on a form action, Astro throws `ActionsInvalidInputSchemaError`. The error names the validator and directs you to parse the form in the handler.

Two additional details affect `defineAction`:

- `defineAction` has three overloads: form, JSON, and a fallback for a non-literal `accept` value, such as a value forwarded from a wrapper. The fallback remains Zod-only, matching the existing behavior. Astro removes it in Astro 8 along with form action `input`.
- `defineAction` checks `input` at runtime with an `isStandardSchema` guard. Types reject invalid schemas, but an untyped actions file would otherwise fail later in the request.

### `ActionInputError`

`ActionInputError#fields` is built from Standard Schema issues. It supports both path segment shapes allowed by the spec: a key or a `{ key }` object. The `#issues` property remains typed as `z.$ZodIssue[]` because changing it would break users who read `issue.code`. Astro maps non-Zod issues to that shape with `code: 'custom'`, Zod's code for issues that do not come from a built-in check. In Astro 8, the property changes to `StandardSchemaV1.Issue[]`.

Form handlers can throw `new ActionInputError(result.issues)` with Standard Schema issues, as in the [form example](#example). Import `ActionInputError` from `astro:actions`. Clients can still use `isInputError()` to recognize these errors.

## `astro/zod`

`astro/zod` stays so that libraries and integrations can continue to use it.

## New errors

| Error | When |
| --- | --- |
| `InvalidCollectionSchemaError` | `schema` is not a Standard Schema validator |
| `InvalidContentReferenceError` | `reference()` was given something it cannot turn into a reference |
| `ActionsInvalidInputSchemaError` | `input` is not a Standard Schema validator, or a form action was given a non-Zod one |

# Testing Strategy

The implementation pull request covers these tests:

- **Unit tests** cover `defineAction` overloads and runtime guards, `ActionInputError` field extraction across vendors, schema validation through the Standard Schema interface, `image()` source resolution (sibling, relative miss, alias, root-absolute, remote, and no resolver), resolver scoping across overlapping syncs, and data transforms through the store.
- **Type tests** cover a Zod collection, a non-Zod collection, a collection with no schema, a loader schema, a `createSchema()` loader, a collection whose schema calls `reference()`, manually augmented `DataMap` and `LiveDataMap` entries, and action input and output inference for each validator.
- **Integration tests** cover `astro sync` output, content collection fixtures using both `image()` and `reference()` forms, `.schema.json` generation across vendors, omission of that file when a validator lacks the capability, and image errors reported during sync rather than at read time.
- **Regression tests** verify that deprecated forms behave as before throughout the deprecation window.

# Drawbacks

- **More deprecated APIs.** Even projects that keep using Zod might need to migrate collection schemas, content types, and form actions before upgrading to Astro 8.
- **More verbose `image()` and `reference()` calls.** `z.string().transform((src) => image(src))` is longer than `image()`, and the wrapper adds code that the old API hid.
- **Form handlers require more code.** Users who rely on automatic field conversion must choose a parser or implement their own conversion rules.
- **Image metadata is not available during validation.** Astro resolves image markers after schema validation. This matches the existing behavior.
- **Validator support remains bounded by ecosystem capabilities.** Astro supports validators that implement Standard Schema and provide the capabilities needed by a feature. Standard JSON Schema remains optional. Astro generates collection schema files only when a validator implements that capability.
- **Some errors have less detail.** Astro's collection errors previously used Zod issue codes. Standard Schema guarantees only `message` and `path`, so errors from non-Zod validators contain less structure.
- **More choices for users to learn.** Documentation and examples must still choose a validator, and users face this choice when creating their first collection. The docs and official examples continue to use Zod, while explaining other validators as an option for users who need them.

# Alternatives

**Keep Zod and upgrade it more often.** This does not resolve the coupling. Zod major versions remain tied to Astro major versions, and users still cannot choose another validator.

**Make `zod` a peer dependency.** Users control the version, but must still use Zod. Peer dependency ranges also create version-management work.

**Provide adapters for each validator.** Astro could keep these helpers as schema factories and ship adapters for Zod, Valibot, and other validators. This multiplies maintenance work by the number of supported validators and still prevents users from validating the helper's result. Plain functions support every validator without adapters.

**Ship a first-party `FormData` parser.** Astro could generalize coercion by inspecting each validator through a vendor-specific API. This creates the same per-vendor maintenance burden for a feature users already find too opinionated. A general-purpose parser is also useful outside Astro, which supports providing it as a community package instead.

**Infer the whole `DataMap`.** This simplifies the generated types but introduces a [circular dependency](#type-inference) when a schema calls `reference()`.

**Do nothing.** Astro remains tied to Zod's release cadence, and users continue to bundle a validator they might not want. The two most-requested discussions on this subject, [1272](https://github.com/withastro/roadmap/discussions/1272) and [1116](https://github.com/withastro/roadmap/discussions/1116), remain unresolved.

# Adoption strategy

## Experimental release

In Astro 7.7, `experimental.standardSchema` defaults to `false`. To try validators other than Zod 4 in build-time and live collections, loaders, or JSON actions, enable the flag in `astro.config.mjs`:

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  experimental: { standardSchema: true },
});
```

Importing `astro/content/fields` also requires the flag, even with Zod 4. To use the [examples](#example) during the experiment, alias the experimental exports:

```ts
import {
  experimental_image as image,
  experimental_reference as reference,
} from 'astro/content/fields';
```

Astro checks the flag at runtime. With the flag off, Astro throws `StandardSchemaNotEnabled` if you import `astro/content/fields` or use another Standard Schema validator.

The TypeScript declarations are the same with either setting. For compatibility with integrations, `BaseSchema` remains a Zod 4 type. The second type parameter of `Loader` lets you specify the validator type and defaults to Zod 4.

Existing Zod 4 schemas work with either setting. Form action `input` still accepts only Zod 4. To use another validator, omit `input` and [parse `FormData` in the handler](#form-actions).

## Stable release and migration

When the feature stabilizes, Astro removes the flag and the `experimental_` prefix from both helpers. You can switch validators one collection or JSON action at a time.

The deprecations proposed in this RFC begin with the stable release. The affected APIs remain available until **Astro 8**. A codemod can handle common migrations:

- **Images.** Pass the schema directly to `defineCollection()` instead of using the `({ image }) => ...` callback. Import `image` from `astro/content/fields` and replace `image()` with `z.string().transform((src) => image(src))`.
- **References.** `reference(collection)` from `astro:content` still returns a Zod schema and reports invalid lookups alongside other validation issues. Move the import to `astro/content/fields`. For string IDs, replace `reference('authors')` with `z.string().transform((id) => reference('authors', id))`.
- **Content types.** Use the [replacement types](#type-inference), such as `CollectionEntry<C>['data']` for `InferEntrySchema<C>`.
- **Zod imports.** If you import `z` from `astro:schema` or `astro:content`, use `astro/zod` instead.

Form action `input` requires a manual migration. The handler must parse the form and decide how to handle validation issues.

**Ecosystem impact.** Integrations that provide collections or loaders are most affected. Loader `schema` types widen from Zod to Standard Schema, which remains source-compatible with existing Zod loaders. Integrations that augment `DataEntryMap` should switch to `DataMap`. Integrations can continue to use `astro/zod`.

**Documentation.** The content collections and actions guides need updated examples and validator-agnostic introductions. They also need migration sections for each deprecated API and an entry in the upgrade guide.
