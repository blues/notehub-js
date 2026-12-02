# AGENTS.md

Guidance for AI coding agents writing JavaScript applications that call the
Notehub API with this SDK. To change the SDK itself, see
[Working on this repository](#working-on-this-repository).

- Package: `@blues-inc/notehub-js`, imported as `NotehubJs`. It is generated
  from the Notehub OpenAPI spec.
- Notehub API: https://api.notefile.net
- Prefer retrieval to memory. Take every endpoint, method, parameter and model
  field name from this SDK's API reference (`src/docs/*.md` in the repository,
  linked below) or the Notehub API reference, never from training data.

## Install

```sh
npm install @blues-inc/notehub-js
```

The package ships no TypeScript declarations. In TypeScript, add a `.d.ts`
file containing `declare module "@blues-inc/notehub-js";`.

## Authenticate

These examples authenticate with a Notehub personal access token (PAT),
created in Notehub under "API Access" in the user menu. Read it from the environment and
set it once on the shared client; every API class uses that client by default.

```js
import * as NotehubJs from "@blues-inc/notehub-js";

const client = NotehubJs.ApiClient.instance;
const auth = client.authentications["personalAccessToken"];
auth.accessToken = process.env.NOTEHUB_TOKEN;
```

A PAT can do what its "Limit Access To" setting allows, chosen when the
token is created; the default is everything its user can do. Suggest the
narrowest setting that works, such as Viewer Privileges in One Project for
an app that only reads. Never commit a token or print it.

## Common calls

Every method returns a Promise and takes its required parameters first, then
an options object for the optional ones. The examples use ES modules with
top-level `await` and read the ProjectUID and DeviceUID from the environment,
so ask the user for both.

```js
const projectUID = process.env.NOTEHUB_PROJECT_UID;
const deviceUID = process.env.NOTEHUB_DEVICE_UID;
```

List a project's devices (`DeviceApi.getDevices`):

```js
const deviceApi = new NotehubJs.DeviceApi();
const { devices } = await deviceApi.getDevices(projectUID, { pageSize: 50 });
for (const device of devices) {
  console.log(device.uid, device.product_uid);
}
```

Fetch a project's events (`EventApi.getEvents`):

```js
const eventApi = new NotehubJs.EventApi();
const { events } = await eventApi.getEvents(projectUID, {
  files: "sensors.qo",
  pageSize: 100,
});
for (const event of events) {
  console.log(event.device, event.when, event.body);
}
```

To page through events, either raise `pageNum` (1, 2, ...) until `has_more` is
false, or start with `cursor: "0"` (or a Unix time in microseconds, as a
string) and pass each response's `next_cursor` back as `cursor` until
`has_more` is false. A cursor returns events in order of modification time
and can't be combined with `pageNum`, `sortBy` or `sortOrder`.

Send data to a device by adding a Note to an inbound Notefile
(`DeviceApi.addQiNote`). Notecard receives it on its next sync:

```js
const note = new NotehubJs.NoteInput();
note.body = { led: true };
await deviceApi.addQiNote(projectUID, deviceUID, "data.qi", note);
```

## Don't

- Don't invent endpoints, methods, parameters or fields. If the API docs
  (`src/docs/`, linked below) don't list a name, it doesn't exist in this SDK.
- Don't hard-code a token, ProjectUID or DeviceUID. Read them from the
  environment or configuration.
- Don't read response fields in camelCase. Methods and options are camelCase,
  but response objects keep the API's snake_case keys: `has_more`,
  `next_cursor`, `product_uid`. The `src/docs/` tables list camelCase names,
  so check a field in `src/src/model/` before you use it.
- Don't use `addQiNote` for a `.db` Notefile; use `addDbNote` or
  `updateDbNote`. `addQiNote` is for inbound `.qi` Notefiles.
- Don't page through a whole project to find one thing. Filter with `files`
  (a comma-separated string), `startDate` and `endDate` (Unix timestamps in
  seconds), or `deviceUID`, `fleetUID`, `sensorUID`, `eventUID`, `sessionUID`
  and `serialNumber`, which take arrays, even for one value.

## Docs and tools

- Notehub MCP, `https://mcp.notehub.io/mcp` (requires signing in to Notehub):
  work with a project's devices, events and data.
- Blues Expert MCP, `https://mcp.blues.io/expert/mcp` (no sign-in): Blues
  docs, and `api_validate` for Notecard requests.
- SDK guide: <https://dev.blues.io/tools-and-sdks/notehub-sdks/notehub-js-library.md>.
  Notehub API reference: <https://dev.blues.io/api-reference/notehub-api.md>.
  Any dev.blues.io page has a markdown twin: append `.md` to its URL.
- API docs: <https://github.com/blues/notehub-js/tree/main/src/docs>, one page
  per API class and model, with an example for every method. Devices, Notes and
  Notefiles are in `DeviceApi.md`, events in `EventApi.md`, and fleets,
  products and firmware in `ProjectApi.md`.
- Where sources disagree, the generated code decides what this SDK accepts and
  returns, and the Notehub API reference decides what an endpoint does.

## Working on this repository

Only when changing this SDK's own source or templates:

- Follow [CONTRIBUTING.md](https://github.com/blues/notehub-js/blob/main/CONTRIBUTING.md).
- `src/` is generated by openapi-generator from `openapi.yaml`; never edit it
  by hand. Change `openapi.yaml`, `libTemplate/` or `config.json` instead, then
  run `pnpm run filterOpenapi && pnpm run generateDocs`.
- `AGENTS.md` at the repository root is the source of the copy in
  `src/AGENTS.md`. `generateDocs` refreshes the copy; edit only the root file.
