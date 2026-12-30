# Webhook Breaker

A customer pays, a webhook tells the shop, the shop ships. Pick what goes wrong and Webhook Breaker shows the shortest way it ends badly.

**[Try it in your browser](https://rajprasad19.github.io/webhook-breaker/)**

One result that surprises people: remembering which webhooks you have handled does not protect you from a crash. The server ships the order, dies before saving, gets the webhook again and ships a second time.

```
$ webhook-breaker --duplicate --crash --fix dedupe
The order was shipped twice

1.   The customer pays
2. ! The server crashes halfway through the webhook
3.   The "payment succeeded" webhook arrives
```

(Shortened. The real output explains each step.)

## What it knows

| Failure | Flag | What can break |
|---|---|---|
| The webhook is sent twice | `--duplicate` | Ships twice |
| It is slow, so the customer pays again | `--late` | Charges twice |
| It is lost | `--lost` | Paid, never ships |
| It arrives out of order | `--reorder` | Ships a refunded order |
| The server crashes halfway | `--crash` | Ships twice |

| Fix | `--fix` name |
|---|---|
| Remember handled webhooks | `dedupe` |
| Use idempotency keys for payments and shipments | `idempotency` |
| Check the payment's current status before shipping | `verify` |
| Run a job that finds paid orders the shop missed | `cleanup` |

In this model the last three together cover every failure here. With idempotency keys on, `dedupe` adds nothing.

## How it works

The shop is a small state machine in [`shop.blood`](shop.blood). [Blood](https://github.com/anomalyco/blood)'s `verify` package tries every order of events, shortest first, so the first broken rule comes with the shortest replay. With everything switched on, that is 601 situations.

The same engine builds as a Terminal program and as a 63 KB WebAssembly file for the browser. The tests check all 512 combinations of failures and fixes against a table worked out by hand.

## Limits

- One order, one shop, one imaginary provider. Each failure can happen up to twice.
- If the server crashes, the provider sends the webhook again.
- The cleanup job waits until no payment webhook is still on its way.
- "Ships a refunded order" means the shop had already been told about the refund. A refund that happens moments before a normal shipment isn't counted.
- It is a model for thinking with. It connects to nothing and does not test your code. "No rule broke" is about this model, not your shop.

## Build it

Needs Blood 0.0.27. Blood is early pre-alpha, so later versions may not build this.

```sh
blood test
blood build webhook_breaker.main --release -o webhook-breaker
./webhook-breaker --all
```

It exits with 0 if no rule broke, 1 if one did, and 2 if there was no answer. `--json` prints the same report the browser uses.

For the browser version, which also needs `wasm-ld`:

```sh
blood build webhook_breaker.web --target wasm32-unknown-unknown --emit cdylib --opt s -o docs/webhook_breaker.wasm
cd docs && python3 -m http.server
```

## Licence

MIT. The Barlow font in `docs/fonts` has its own [licence](docs/fonts/LICENSE). Made with Claude, which wrote the code; I chose the project and directed it.
