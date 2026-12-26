# Changelog

All notable changes to ai-sdk-threads are listed here, newest first. Versions follow [Semantic Versioning](https://semver.org).

## 0.1.8

- **Fixed:** `ai-sdk-threads/resume` could not load with `resumable-stream` 2.2.0 to 2.2.9. The package now asks for 2.2.10 or newer.
- **Docs:** the README names the `ai` versions that CI tests: 7.1.x and the newest 6.x.
- **Chore:** newer development tools. The API, the types and the tables do not change.

## 0.1.7

- **Security:** the CLI no longer prints an unknown command. A database URL in the wrong place showed its password.
- **Changed:** needs `ai` `>=6.0.214 <7` or `>=7.0.4 <8`, because older releases have a security advisory.
- **Changed:** needs `drizzle-orm` `^0.45.2`, because older releases have an SQL injection advisory.

## 0.1.6

- **Added:** `pruneBranches(threadId)` deletes the messages that the active branch does not use, and returns them.

## 0.1.5

- **Fixed:** `listThreads` reads a deep page about as fast as the first page. Before, deep pages became slower and slower.
- **Docs:** corrected speed numbers and comparison table in the README.

## 0.1.4

- **Docs:** the README states that everything in the package stays free and under the MIT license.

## 0.1.3

- **Docs:** the README shows measured numbers.

## 0.1.2

- **Docs:** a new top section and logo in the README.

## 0.1.1

- **Docs:** the API reference moved to [ai-sdk-threads.nixrajput.com](https://ai-sdk-threads.nixrajput.com).

## 0.1.0

- **Added:** stores for Postgres (`ai-sdk-threads/drizzle`) and SQLite (`ai-sdk-threads/sqlite`) that keep each `UIMessage` as it is.
- **Added:** `chatHandler` runs a whole chat route, and `resumableChat` lets a client continue a stream.
- **Added:** branches: regenerate or edit a message, and keep the old version.
- **Added:** `convertToUIMessages` turns model messages into UI messages.
- **Added:** a command line tool with `migrate` and `import-vercel`.

## 0.0.1

- A placeholder that reserved the package name.
