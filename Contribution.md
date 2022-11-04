
## Contribution

Any contributions are welcome.

- Add new feature
- Request new feature
- Bug reporting
- Any bug fixing
- Tweak tiny code fragment
- Add/Fix documents
- etc ...

## Merge sequence

1. Branch for the feature
    ```sh
    $ git checkout -b feature/blah-blah-blah
    ```
1. Add a new feature
    ```sh
    $ $EDITOR src/docker.rs ...
    ```
1. Add unit test(s) for the feature
1. Rebase on the master branch
   (this repository policy requires **fast-forward merge**)
    ```sh
    $ git remote add eldesh git@github.com:eldesh/docworker
    $ git rebase eldesh/master
    ```
1. Make your PR
1. It's confirmed that passes a test
    + Unit tests
    + Long tests
    + Build on Linux
    + Build on Windows
    + Lint check with `cargo-fmt`
1. Resolve conflicts if exists
1. Add a description of your code change
1. Review request to @eldesh or @hioki
1. Wait for a response (or ping)
1. Fix your PR (If you requested changing) and re-request review

## If you add an API wrapper

1. Update the [supported API list](https://github.com/eldesh/dockworker/blob/master/README.md#api).

    ```
    - [ ] /blah-blah-blah
    + [x] /blah-blah-blah
    ```

1. Add unit test(s) for that feature
