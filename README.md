# Quack extension template

Start a [Quack](https://github.com/QuackEditor/Quack) extension from here. The extension at the top of this repository counts words. Replace it with your own. `examples/` has more to learn from.

## Start

1. Choose **Use this template** on GitHub and clone your new repository.
2. Change `id`, `name` and `description` in `quack.json`. The `id` looks like `publisher.name`. Keep it once people use your extension.
3. Install TypeScript with [bun](https://bun.sh): `bun install`
4. In Quack, open the command palette, choose **Extensions: Load Folder** and pick the folder.

Delete `examples/` and the `types:examples` script when you no longer need them, and put your own name in `LICENSE`.

## Check and test

`quack-ext` comes with Quack.

```sh
quack-ext check .
quack-ext test .
```

`check` builds the extension, compares it with `quack.json` and checks the types. `test` runs `src/*.test.ts` against a fake editor. `bun run types` only checks the types.

`.quack/quack.d.ts` documents the whole API. After an update of Quack, run `quack-ext types .` to refresh it. `AGENTS.md` has the instructions for AI agents.

## Examples

Load the folder of an example to try it.

| Example | Shows |
|---|---|
| [Sort Lines](examples/sort-lines/src/main.ts) | Changing a document as one undo step, giving way when the user types, setting the selection, saving, and suggesting a shortcut |
| [Headings](examples/headings/src/main.ts) | A sidebar view that follows the current document and opens a place in it |
| [npm Package](examples/npm-package/src/main.ts) | A prompt, an HTTP request and a page |
| [TypeScript Check](examples/typescript-check/src/main.ts) | Saving, running a program that `quack.json` names and listing its errors in the Problems panel |
| [Build](examples/build/src/main.ts) | The same with a command that the user types in, such as `make` or `./gradlew build` |
| [Language Server](examples/language-server/quack.json) | Problems, hover and more for another language with `quack.json` alone, without code |
| [Issues & Pull Requests](https://github.com/QuackEditor/quack-ext-issues) | In its own repository: accounts, Git and several services behind one interface |

To start from an example, copy its `quack.json` and `src`, if it has one, to the top, and change `$schema` to `./.quack/manifest.schema.json`.

## Publish

Push the repository and share its address. People install it with **Extensions: Install from Git** and get the latest commit of the default branch. Raise `version` in `quack.json` with each change.

The types here can be newer than the Quack that you have. If `check` complains about something in `quack.json`, update Quack or run `quack-ext types .`.
