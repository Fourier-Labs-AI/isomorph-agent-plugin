# AI

Discover aliases and the models the app may name: `isomorph ai models --app-root . --json`. Use direct calls under `actions/` or `jobs/` (shared code in their `lib/`), never a wrapper function. Browser code invokes that action. Install `ai@7.0.118` and `@ai-sdk/openai@4.0.78`. Configure the provider from platform environment variables only (a model SDK in browser code or Vercel's hosted gateway is refused `ai.provider-not-governed`, a bare string or template literal directly as `model:`, not through `gateway`: `ai.model-not-aliased`):

```ts
import { generateText } from 'ai';
import { createOpenAI } from '@ai-sdk/openai';
export default async ({ prompt }) => {
  const gateway = createOpenAI({ baseURL: process.env.OPENAI_BASE_URL, apiKey: process.env.OPENAI_API_KEY });
  const result = await generateText({ model: gateway.chat(process.env.ISOMORPH_AI_GENERATION_MODEL_ALIAS!), prompt });
};
```

Create `gateway` inside the handler, never at module scope.

The alias is the company default. To pick a model, name one from a row's `models` in discovery, by the provider's own model name: `gateway.chat("<name>")`, `gateway.image("<name>")`. One not set up is refused with the available names; a named model has no fallback to another vendor. A model marked needs approval works only after a company admin allows it for this app. Ask for it with `isomorph ai request`, saying why the app needs it, then call it as usual once approved.

Discovery says what each alias supports. `streaming: false`: use `generateText`, never `streamText`. `imageInput: true`: to analyze an image, send its bytes (never a URL) as `{ type: 'file', mediaType: 'image/png', data }` in a user message to `generateText`. `fileInput: true`: send a file's bytes (never a URL) as `{ type: 'file', mediaType: 'application/pdf', data }` in a user message. For images use `generateImage` with `gateway.image(process.env.ISOMORPH_AI_IMAGE_MODEL_ALIAS!)`; edit with `prompt: { text, images }` only when `operations` lists `edit`. To read a scanned document or photo, call `isomorph.ai.ocr(file, { layout: true })` in an action when discovery lists a `document` alias; it answers `markdown` plus per-page `blocks` with boxes; pass that markdown to `generateText` for questions about it. For search over the app's text, `isomorph.ai.embed({ input: [text] })` in an action or job (at most 64 strings) answers `embeddings`, one per input; embed the question the same way. `isomorph ai models` prints their length (use the one it returns, such as 1024, 1536 or 3072): the pgvector column is `vector(<length>)`. Local stand-ins match it when signed in (else 1024); judge search quality with `--real`. Never return credentials or import this setup in frontend code.

Only to give it tools (discovery: `toolCalling: true`), add `tools` and `stopWhen: stepCountIs(5)`; define read tools with `tool` and a schema (both from `ai`); execute existing `isomorph.integrations.execute` reads inside the action. The invoking person is preserved. No company skills, integration writes, audio or video.

Web search (Gemini only): add `headers: { 'x-harbour-web-search': 'on' }` to the `generateText` or `streamText` call above, with `model: gateway.chat('<a Gemini model name from discovery>')`. Sources: `result.sources`. Google's search suggestions, plain calls only: add `experimental_include: { responseBody: true }` and read `result.response.body.choices[0].message.grounding_metadata.searchEntryPoint`; show them with an answer shown to people (Google's terms). Works beside your own tools. Another vendor's model is refused `web_search_unsupported`. Google bills each search to the company's Google account; the app's AI cost and budget count only the tokens, for now. Not with `companyGateway`.

To act on a website, give the agent the computer use tool in a job: jobs.md, "Computer use".

Which AI answers where: core.md, "What is real where". `AI_NOT_ENABLED`, or `AI_UNAVAILABLE` with `capability_provider_missing` or `default_route_unavailable`: the company has no provider or model for that capability yet: call one directly (core.md, Company services); never a build thread question. `AI_QUOTA_EXCEEDED`: AI budget used up: relay its message; retry after any named wait, or IT raises it. `AI_POLICY_DENIED`: a route this app was not given, or a model name that is not set up (the message lists the ones that are). `AI_PROVIDER_ERROR`: the provider failed; retry. `unsupported_request_capability`: remove that unsupported field. A chat or embed request is at most 16 KiB of JSON, envelope included (`REQUEST_TOO_LARGE`), and deployed stops at 25 s (`AI_TIMEOUT`): send less. Neither limits `generateText` or OCR. `isomorph.ai.chat()` returns `{ content, model, finishReason, usage }` and throws on failure; there is no `error` field. Omit `model` for the company default, or pass a name from discovery's `models`. If discovery reports `companyGateway`: keep this setup, write model names from company guidance as strings, and put its key in `OPENAI_API_KEY`.

A direct provider (core.md, Company services), or a key the source already has: call that vendor from an action or job with its SDK (`openai` with its `baseURL`, `@anthropic-ai/sdk`, `@google/genai`) or `fetch`, never `ai` or `@ai-sdk/*` (the company's path); its key is `process.env.<VENDOR>_API_KEY` (server.md), never `OPENAI_API_KEY` or `OPENAI_BASE_URL`. A test calling it carries `// isomorph:needs-secret <VENDOR>_API_KEY` (the check has no real keys). Its cost and limits are the company's, outside Isomorph's.
