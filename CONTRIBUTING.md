# Contributing to zec-agent-wallet

Thank you for helping. This wallet moves real money for people who chose Zcash for privacy, so changes are held to the standard of Zcash's own Rust code. The [`librustzcash` contribution guide](https://github.com/zcash/librustzcash/blob/main/CONTRIBUTING.md#styleguides) is the primary reference; this file lists how it applies here and what is specific to this project.

## Before you start

- **Security issues:** do not open a public issue. Report privately through GitHub (Security, then "Report a vulnerability"), as described in [SECURITY.md](SECURITY.md).
- **Bugs:** open an issue with the version (`zaw --version`), network (testnet or mainnet), operating system, the exact steps, and what you expected. Never paste a seed, password, viewing key, wallet file, address or memo you do not want public.
- **Larger changes:** open an issue first and describe the problem and the approach. The approval model and the threat model in [docs/design.md](docs/design.md) are deliberate; a change that weakens either needs a discussion before code.

## Git usage

This repository follows the `librustzcash` [merge workflow](https://github.com/zcash/librustzcash/blob/main/CONTRIBUTING.md#merge-workflow) and [branch history](https://github.com/zcash/librustzcash/blob/main/CONTRIBUTING.md#branch-history) rules:

- Branch from `main`. Pull requests are merged with merge commits; history is preserved.
- Each commit is one discrete change that builds and passes the tests. No "work in progress" commits; fold review fixes into the commit they belong to (for example with `git revise` or an interactive rebase) before the pull request is merged.
- A bug fix starts with a commit that adds a failing test, followed by the commit that fixes it.
- Open pull requests as Draft until CI passes.
- If `main` moves and causes a conflict, rebase your branch on the latest `main`.

## Commit messages

Following the `librustzcash` [commit message rules](https://github.com/zcash/librustzcash/blob/main/CONTRIBUTING.md#commit-messages):

- A short title, under about 120 characters, in the imperative ("Refuse bills with an expired approval").
- A body that explains why the change is needed, unless the change is trivial.
- `Co-Authored-By:` lines for everyone who wrote part of the commit.

## Coding style

The `librustzcash` [coding style](https://github.com/zcash/librustzcash/blob/main/CONTRIBUTING.md#coding-style) applies, in particular:

- **Type safety.** Make invalid states unrepresentable. Use newtypes for amounts, addresses and identifiers instead of bare integers and strings, and enums instead of boolean flags. Constructors that can fail return `Result` or `Option`.
- **Errors.** Use `Result` with custom error enums. No `unwrap()` or `expect()` on data that comes from the network, the database, the owner or the agent.
- **Side effects.** Pass capabilities (clock, network, storage) in explicitly so that logic can be tested without them.
- **Formatting and lints.** Run `cargo fmt` and keep `cargo clippy` free of new warnings.
- **Documentation.** New or changed public items need complete `rustdoc` comments.

## Rules specific to this wallet

These protect the promises in the README and [docs/design.md](docs/design.md). A pull request that breaks one of them will not be merged.

1. **Nothing private reaches the model.** No MCP tool or agent API response may contain a key, an address, a transaction id, a memo or text written by a counterparty. If you add or change a tool or endpoint, extend `scripts/leak_check.py` so it covers the new output, and run it.
2. **The agent can only pay what the owner approved.** No code path may let the agent token approve a bill, unlock the wallet, change limits or recipients, or widen an existing approval. Approvals stay single-use snapshots checked right before signing.
3. **A retry never pays twice.** Changes to the payment flow keep the existing one-operation-per-bill guarantees and their tests (repeated and concurrent `pay_bill`).
4. **No secrets in git.** Never commit seeds, passwords, wallet databases (`*.sqlite`), `.env` files or real addresses and memos. Wallet data lives outside the checkout.
5. **Shielded only.** The wallet sends only to unified addresses with an Orchard receiver on the same network. Adding transparent or Sapling sends is a design change that needs an issue first.
6. **Dependencies.** Keep `Cargo.lock` committed and builds `--locked`. New dependencies must be justified in the pull request and must pass `cargo audit`.

## Before you open a pull request

```
cargo fmt --all
cargo clippy --all-targets --locked
cargo test --locked
cargo audit
```

If your change touches anything the agent can see, also run the leak check against a testnet wallet:

```
python scripts/leak_check.py --data-dir <wallet dir> --zaw target/debug/zaw --recipient <testnet unified address>
```

Test on testnet. Use mainnet only with small amounts you can afford to lose, and never paste mainnet wallet details into issues or pull requests.

## AI-assisted contributions

Code written with AI assistance is welcome on the same terms as any other code: you must have read every line, understand it, have run the checks above, and be able to answer review questions about it yourself.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE), the same as the rest of the project.
