# Muro plugins

The plugins you can add to [Muro](https://github.com/atelier-sam/muro) from the app. Each one has a file in [`plugins/`](plugins), with its author, its code, the exact commit and the checks it passed. Withdrawn versions are in [`retraits.toml`](retraits.toml), with the reason.

[Lire en français](README.fr.md)

## Submit a plugin

You need a GitHub account and a public repository. It's free.

1. Write a `wasm` plugin and fill in `publication.toml`: [the guide](https://github.com/atelier-sam/muro/blob/main/docs/plugins.en.md) shows how.
2. Run `muro-plugin catalogue verifier .`: it reads your listing the way the robot does. The robot then checks your repository and builds your code.
3. Tag the version in your repository, for example `v1.0.0`.
4. [Fill in the form](../../issues/new?template=plugin.yml): the address of your repository, and the version. That's all.

The robot answers on your request. You can have one open request at a time, and editing it starts the checks again. It runs at most ten times per account in 24 hours. Don't attach a module: the one people get is built by the robot, from your code.

## The rules

A refusal gives the number of the rule, or the step to redo when the form, the listing or the size is wrong.

1. **The code is public**, with a license that lets anyone build it and share the result. MIT and Apache-2.0 do.
2. **It builds the same way twice.** Two fresh machines build your plugin at the tagged commit, with your `Cargo.lock`. Both modules must be identical, byte for byte. Your repository has a single `Cargo.lock`, and no `.gitattributes` that changes the code when it is fetched: the fetched code is, byte for byte, the code of your commit.
3. **Your package runs nothing during the build.** Your package has no `build.rs`. Those of your dependencies, and their macros, do run on GitHub's machine during the build. Your repository has no `.cargo` folder and no `rust-toolchain` file. Dependencies come from crates.io, not from an address or a folder. One exception: the Muro kit, at the tag `init` wrote.
4. **No known vulnerability** in the dependencies.
5. **It asks only for what it shows.** Every site, token and command must have a visible use on the card.
6. **It does what it says.** No ads, no tracking, no data sent that the person wouldn't expect.
7. **Its name can't be mistaken for another one**, and doesn't pretend to come from a brand.
8. **The example is made up.** `exemple.json` is shown to everyone: never put your own data in it.

## What happens after the robot

- **A first version sent by someone else is read by a person.** So is any version that changes what the plugin can do, its author, its repository, its name or its settings. There is no promised delay.
- **Any other update** comes out 48 hours after the checks. If your account was stolen, that leaves you time to say so.

## If you disagree, or want to leave

- **A refusal seems wrong:** answer on your request. A person reads it.
- **You want your plugin removed:** open a request from the account that submitted it. It leaves the library, and stays with the people who already installed it.
- **A plugin does something it shouldn't:** [report it in private](../../security/advisories/new). A dangerous version is withdrawn, and the app stops it on every Mac that installed it from here.

## What these checks don't prove

The robot runs the author's code on a throwaway machine that holds no secret. Its report could still be wrong, because that code ran next to it. What counts for publishing is checked again elsewhere, from the module itself, without running the author's build.

Two identical builds show that the module comes from this code and these dependencies, nothing more. A dependency can change what gets built without the plugin's code showing it. The first version is read, not every dependency or every update.

What protects you is the sandbox. An accepted plugin stays in it: it can't read your files, and it only reaches the sites it declares or you type in. It can still show wrong information, or send those sites what you typed into it. That's why the app shows them to you and asks first.
