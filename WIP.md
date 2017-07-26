# Work In Progress

This page lists unfinished (yet potentially interesting) patches that haven't made into pull requests yet. They might be continued or at least partially reused. Not all of them have been recently rebased against master.

* [typer](https://github.com/yrashk/PumpkinDB/tree/typer) — initial bits of PumpkinScript typing
* [kv](https://github.com/yrashk/PumpkinDB/tree/kv) — initial attempt to make storage backends replaceable; got stuck on some items and attempted to switch over to lmdb-sys in [kv-lmdb-sys](https://github.com/yrashk/PumpkinDB/tree/kv-lmdb-sys)
* [immutable-handlers](https://github.com/yrashk/PumpkinDB/tree/immutable-handlers) — an attempt to make handling operations immutable. Also, there's a workaround of not being able to use AnyMap: https://gist.github.com/yrashk/6ca70659b4bc6dfa59c5f0647a43ab5d courtesy of @nercury
