# Actions & Forms

## Contents

- [Actions](#actions)
- [Actions vs API Routes](#actions-vs-api-routes)
- [Plain Form Handling](#plain-form-handling-without-actions)
- [Common Agent Mistakes](#common-agent-mistakes)

## Actions

Astro Actions are type-safe server functions with built-in validation. They replace manual API route boilerplate for most form/data mutation use cases.

### Action input formats

Check the installed Astro and Zod versions against the [Actions guide](https://docs.astro.build/en/guides/actions/) and the project's generated types. The examples use Astro 7 and Zod 4. Use an adapter for on-demand rendering.

Choose the input format per action. `accept: 'form'` takes `FormData` even when called from JavaScript or server code. The default takes JSON. The schema validates both inputs and passes a parsed object to the handler.

```ts
// src/actions/index.ts
import { defineAction } from 'astro:actions'
import { z } from 'astro/zod'

const input = z.object({ email: z.email() })
const handler = async ({ email }: z.infer<typeof input>) => ({ email })

export const server = {
  newsletter: defineAction({ accept: 'form', input, handler }),
  newsletterJson: defineAction({ input, handler }),
}
```

These examples only validate the address. In production, expose only the formats you need and enforce authorization in the handler before writing data.

### Native HTML form

```astro
---
import { actions, isInputError } from 'astro:actions'
export const prerender = false
const result = Astro.getActionResult(actions.newsletter)
const error = result?.error
---
<form method="POST" action={actions.newsletter}>
  <label>Email <input name="email" type="email" required /></label>
  <button>Check address</button>
</form>
{isInputError(error) && <p>{error.fields.email?.join(', ')}</p>}
{error && !isInputError(error) && <p>Could not check the address.</p>}
{result?.data && <p>{result.data.email}</p>}
```

### JavaScript callers

Choose one call per submission. For a form, pass the submitted element to `FormData`. For JSON, pass an object to the JSON action.

```ts
import { actions, isInputError } from 'astro:actions'

export async function checkForm(form: HTMLFormElement) {
  const { data, error } = await actions.newsletter(new FormData(form))
  if (isInputError(error)) return error.fields.email?.join(', ')
  return error ? 'Could not check the address.' : data.email
}

export async function checkJson(email: string) {
  const { data, error } = await actions.newsletterJson({ email })
  if (isInputError(error)) return error.fields.email?.join(', ')
  return error ? 'Could not check the address.' : data.email
}
```

### Server callers

Use `Astro.callAction` in page frontmatter or `context.callAction` in an endpoint. The input format stays the same. For a separate POST handler, choose one of these alternatives. A native form targeting the action directly already invokes it.

```ts
// Form POST in on-demand page frontmatter
const result = await Astro.callAction(actions.newsletter, await Astro.request.formData())

// JSON object in an endpoint with a known email string
const resultJson = await context.callAction(actions.newsletterJson, { email })
```

### Input checks

Run the project's type check. Submit the same address through HTML, JavaScript with `FormData`, and JSON. Each path should return the address. Repeat with an invalid address and check the `email` field error. To exercise server validation, use a direct POST or bypass browser validation in the test fixture.

### Organizing actions

```ts
// src/actions/user.ts
export const user = {
  getProfile: defineAction({ /* ... */ }),
  updateProfile: defineAction({ /* ... */ }),
}

// src/actions/index.ts
import { user } from './user'
export const server = { user }
// Usage: actions.user.getProfile()
```

### Form input validation types

Form data has special coercion rules:

```ts
input: z.object({
  name: z.string(),                    // text input
  age: z.coerce.number(),              // number input (string → number)
  agreed: z.coerce.boolean(),          // checkbox (on/off → true/false)
  files: z.array(z.instanceof(File)),  // file input with multiple
})
```

Empty form values become `null` (except booleans → `false` and arrays → `[]`).

### Return type serialization

Actions serialize: Date, Map, Set, URL, BigInt, Uint8Array. Inspect `data` in code, not raw network responses (they use devalue format, not plain JSON).

## Actions vs API Routes

| | Actions | API Routes |
|---|---|---|
| **Use when** | Form handling, data mutations, RPC-style calls | Webhooks, third-party integrations, streaming responses |
| **Validation** | Built-in Zod | Manual |
| **CSRF** | Protected by default | Manual |
| **Type safety** | End-to-end (input + output) | Manual |
| **Location** | `src/actions/` | `src/pages/api/` |

Prefer Actions for most form/mutation work. Use API routes when you need raw Request/Response control.

Security note: treat Actions as public server endpoints. Validate authorization in the handler, and keep authentication state in server-side sessions / HttpOnly cookies rather than browser storage.

## Plain Form Handling (without Actions)

For simple forms without Actions:

```astro
---
// src/pages/contact.astro
export const prerender = false  // required for POST handling

let message = ''
if (Astro.request.method === 'POST') {
  const formData = await Astro.request.formData()
  const name = formData.get('name')
  // process...
  message = 'Received!'
}
---
<form method="POST">
  <input name="name" required />
  <button>Send</button>
</form>
{message && <p>{message}</p>}
```

## Common Agent Mistakes

| Agents do | Correct |
|---|---|
| Build manual POST API routes for forms | Use Actions — they handle validation, CSRF, types |
| Forget `accept: 'form'` for form submissions | JSON by default; form data needs explicit `accept: 'form'` |
| Post a native HTML form to a prerendered page | Native form submissions require on-demand rendering (`export const prerender = false` or `output: 'server'`) |
| Don't handle errors from Actions | Always check `error` — actions return `{ data, error }`, not raw data |
| Assume Actions are private | Actions are **public endpoints** at `/_actions/[name]` — always validate authorization in the handler |
| Import from wrong module | Actions: `astro:actions`, Zod: `astro/zod` (not `zod` directly) |
| Use `z.string().email()` | `z.email()` (Zod 4 top-level validators) |
| Use `z.string().url()` | `z.url()` (Zod 4 top-level validators) |
| Use `{ message: "..." }` in Zod errors | `{ error: "..." }` (Zod 4 syntax) |
