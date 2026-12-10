# @snappa/feedback-widget-react

React component and hook for the Snappa feedback widget. The adapter loads the same versioned CDN module used by the script installation; it does not bundle a second widget runtime.

## Installation

```bash
npm install @snappa/feedback-widget-react
```

React and React DOM are peer dependencies. The adapter loads:

```text
https://cdn.snappa.dev/widget/v1/snappa-widget.js
```

Render one `<SnappaWidget />` for a project on a page. Do not also add the CDN script tag manually.

## Add the widget

Get a project key from [snappa.dev](https://snappa.dev) and allow your website's
origin for that key.

```tsx
import { SnappaWidget } from "@snappa/feedback-widget-react";

export function App() {
  return (
    <>
      <main>Your application</main>
      <SnappaWidget
        projectKey="YOUR_PROJECT_KEY"
        environment="production"
        userData={{
          id: "user-123",
          email: "user@example.com",
          name: "Jane Doe",
        }}
        customMetadata={{ plan: "team" }}
      />
    </>
  );
}
```

`SnappaWidget` loads the script after the component mounts in the browser and renders no React DOM of its own; the CDN widget mounts its UI into the page.
Its props are initialization-only. Use `useSnappa()` to update the user, environment, metadata, or visibility after mount.

### Props

| Prop             | Required | Description                                                                                 |
| ---------------- | -------- | ------------------------------------------------------------------------------------------- |
| `projectKey`     | Yes      | Browser-facing project key. Restrict it to the website origins where the widget should run. |
| `apiBaseUrl`     | No       | API base URL override. Defaults to `https://snappa.dev`.                                    |
| `environment`    | No       | Environment label. Defaults to `default`.                                                   |
| `userData`       | No       | Initial reporter fields: `id`, `email`, `name`, and `image`.                                |
| `customMetadata` | No       | Initial custom string metadata.                                                             |
| `defaultVisible` | No       | Whether the trigger is initially visible. Defaults to `true`.                               |

The CDN script and its API are global and support one project/API base URL per page.

## Control the widget with the hook

Call `useSnappa()` in a React component to read widget state and control the
widget after it has loaded.

### State

| Property | Type | Description |
| --- | --- | --- |
| `loaded` | `boolean` | Whether the widget runtime is ready for API calls. |
| `loading` | `boolean` | Whether the widget runtime is still loading or initializing. |
| `error` | `Error \| null` | CDN load or widget initialization error, if one occurred. |
| `visible` | `boolean` | Whether the widget trigger is visible. |
| `user` | `SnappaUserData` | Current reporter data. |
| `environment` | `string` | Current environment label; defaults to `"default"`. |
| `customMetadata` | `SnappaCustomMetadata` | Current custom string metadata. |

### Methods

| Method | Parameters | Description |
| --- | --- | --- |
| `showWidget()` | None | Shows the trigger without opening the report dialog. |
| `hideWidget()` | None | Hides the trigger without closing the report dialog. |
| `open(mode?)` | `mode?: SnappaShowMode` | Opens the report flow. Modes: `"simple"`, `"screenshot"`, `"video"`, `"speak"`, or `"select-element"`. Defaults to `"simple"`. |
| `close()` | None | Closes the report dialog without hiding the trigger. |
| `setUser(userData)` | `userData: SnappaUserData` | Sets reporter data (`id`, `email`, `name`, and/or `image`). |
| `clearUser()` | None | Clears reporter data. |
| `setEnvironment(environment)` | `environment: string` | Sets the current environment label. |
| `clearEnvironment()` | None | Clears the environment; the returned state resets to `"default"`. |
| `setCustomMetadata(metadata)` | `metadata: SnappaCustomMetadata` | Sets custom string metadata. |
| `clearCustomMetadata()` | None | Clears custom metadata. |

API methods throw if called before the CDN API is available. Disable host controls until `loaded` is true. `error` reports CDN script-load failures and widget initialization failures; `loading` remains true until the widget is ready.

## API events

The hook subscribes to Snappa's browser events and updates its returned state when reporter, environment, metadata, or trigger visibility changes. Event constants are exported if you need to subscribe directly:

```tsx
import {
  SNAPPA_USER_CHANGE_EVENT,
  SNAPPA_VISIBILITY_CHANGE_EVENT,
} from "@snappa/feedback-widget-react";

window.addEventListener(SNAPPA_USER_CHANGE_EVENT, (event) => {
  console.log((event as CustomEvent).detail);
});
```

Available event constants:

- `SNAPPA_USER_CHANGE_EVENT`
- `SNAPPA_VISIBILITY_CHANGE_EVENT`
- `SNAPPA_SHOW_EVENT`
- `SNAPPA_CLOSE_EVENT`
- `SNAPPA_READY_EVENT`
- `SNAPPA_ERROR_EVENT`
- `SNAPPA_ENVIRONMENT_CHANGE_EVENT`
- `SNAPPA_CUSTOM_METADATA_CHANGE_EVENT`

User, visibility, environment, and metadata change events include the updated value in `CustomEvent.detail`. The ready event fires after initialization; the error event carries the initialization error in `CustomEvent.detail`.

## Next.js

The package entry is marked as a Client Component, so you can render
`<SnappaWidget />` directly from a Server Component, including `app/layout.tsx`.
You do not need to mark the importing Server Component with `"use client"`.

```tsx
import { SnappaWidget } from "@snappa/feedback-widget-react";

export default function RootLayout({
  children,
}: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en">
      <body>
        {children}
        <SnappaWidget
          projectKey={process.env.NEXT_PUBLIC_SNAPPA_PROJECT_KEY!}
          environment="production"
        />
      </body>
    </html>
  );
}
```

Components that call `useSnappa()` must themselves be Client Components:

```tsx
"use client";

import { SnappaWidget } from "@snappa/feedback-widget-react";

export function FeedbackWidget() {
  return (
    <SnappaWidget
      projectKey={process.env.NEXT_PUBLIC_SNAPPA_PROJECT_KEY!}
      environment="production"
    />
  );
}
```
