# Tiptap Comment Extension (TipTap v3 Fork)

> **Note:** This is a fork of [@sereneinserenade/tiptap-comment-extension](https://github.com/sereneinserenade/tiptap-comment-extension) updated for **TipTap v3** compatibility.
>
> This fork is available on the `v3-extension` branch at [brianredbeard/tiptap-comments-sereneinserenade](https://github.com/brianredbeard/tiptap-comments-sereneinserenade/tree/v3-extension).

<p align="center">
  <img src="assets/logo.svg" width="200"/>
</p>

[Tiptap Extension](https://tiptap.dev/guide/custom-extensions) for having Google-Docs like pro-commenting in Tiptap.

## TipTap v3 Changes

This fork includes:
- Updated to TipTap v3 (`@tiptap/core@^3.0.0`, `@tiptap/pm@^3.0.0`)
- Replaced Rollup with tsup for modern builds
- Modernized TypeScript configuration
- Fixed `setComment` command missing return statement
- Fixed `onCommentActivated` type to accept `string | null`

## Demo

Try live demo: https://sereneinserenade.github.io/tiptap-comment-extension/

https://github.com/sereneinserenade/tiptap-comment-extension/assets/45892659/5d66b6b7-7de0-4cc4-bfe4-0ec00d34aa4a

## Installation

Install directly from the git repository:

```bash
# npm
npm install github:brianredbeard/tiptap-comments-sereneinserenade#v3-extension

# yarn
yarn add github:brianredbeard/tiptap-comments-sereneinserenade#v3-extension

# pnpm
pnpm add github:brianredbeard/tiptap-comments-sereneinserenade#v3-extension
```

Or add to your `package.json` directly:

```json
{
  "dependencies": {
    "@sereneinserenade/tiptap-comment-extension": "github:brianredbeard/tiptap-comments-sereneinserenade#v3-extension"
  }
}
```

## How to use

```ts
import StarterKit from "@tiptap/starter-kit";
import CommentExtension from "@sereneinserenade/tiptap-comment-extension";

/* or
import { CommentExtension } from "@sereneinserenade/tiptap-comment-extension";
*/

const extensions = [
  StarterKit,
  CommentExtension.configure({
    HTMLAttributes: {
      class: "my-comment",
    },
    onCommentActivated: (commentId: string | null) => {
      setActiveCommentId(commentId);

      if (commentId) setTimeout(() => focusCommentWithActiveId(commentId));
    },
  }),
];
```

For more details, look at [react demo.](https://github.com/sereneinserenade/tiptap-comment-extension/blob/main/demos/react/src/components/Tiptap.tsx#L77-L91)

## API

### CommentExtension.configure

```ts
CommentExtension.configure({
  HTMLAttributes: {
    class: "my-comment",
  },
  // commentId is string | null - null when no comment is selected
  onCommentActivated: (commentId: string | null) => {
    setActiveCommentId(commentId);

    if (commentId) setTimeout(() => focusCommentWithActiveId(commentId));
  },
});
```

## Commands:

- `setComment`: Sets the comment for the current selection with the given commentId. <br/>
  Example: `editor.commands.setComment('<a-comment-id>')`
- `unsetComment`: Unsets the comment for the given commentId. <br/>
  Example: `editor.commands.unsetComment('<a-comment-id>')`

## Stargazers

[![Stargazers repo roster for @sereneinserenade/tiptap-comment-extension](https://reporoster.com/stars/dark/sereneinserenade/tiptap-comment-extension)](https://github.com/sereneinserenade/tiptap-comment-extension/stargazers)
