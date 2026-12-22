# Apache

A customer describes a stuck banking problem once. Our agent asks the agents on
the shop's and banks' own websites, finds where it is stuck, and gets the right
one to fix it.

Built for the [Open Agentic Web Challenge](https://cognizant-agenticweb.devpost.com/).

> The shop, the banks and all data in this project are made up. No real money moves.

**Status:** early setup. The sites are not built yet.

## Problems it covers

1. Money cut, shop not paid
2. Refund "processed" but missing
3. Money sent to the wrong account
4. Account frozen

## Layout

```text
sites/
  helper/          Site 1: chat, case screen, money trail
  shop/            Site 2
  shop-bank/       Site 3
  customer-bank/   Site 4
shared/
  contract/        action names, inputs and answers agreed by both
  design/          colours, fonts, buttons
tests/             the four full cases
docs/              README images, demo script
```

## Working on it

You need Node.js 22 or newer and Git. On Windows, use Git Bash.

1. Pull `main` and make a branch, such as `shop/refund-status`.
2. Commit small pieces and open a pull request the same day.
3. The other person reviews it before it goes into `main`.

Never commit keys or database links. They live only in Vercel settings, and
`.env` files are ignored by Git.

## Licence

[Apache 2.0](LICENSE)
