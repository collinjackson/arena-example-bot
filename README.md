# arena-example-bot

An example [Battle Lab](https://battlelab.tv/bots/guide) bot in Rust, made from its
[bot template](https://github.com/collinjackson/libaw-arena/tree/main/templates/bot): it attacks
when it can, else captures, else builds, else takes libaw's baseline pick.

    ./build.sh

`build.sh` builds it reproducibly: the same commit gives the same module and sha256 on any machine.

Pushing to `main` runs `.github/workflows/release.yml`: when the module has changed, it attaches it
to a new release and puts its `bots.json` entry in the release notes.
Battle Lab's build workflow makes it, so GitHub signs which commit it came from:
`gh attestation verify arena-example-bot.wasm --repo collinjackson/arena-example-bot`.

MIT or Apache-2.0, at your option.
