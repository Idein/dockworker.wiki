(for a project owner \in https://crates.io/teams/github:idein:engineers)


## Release Sequence

1. Make a release branch
    1. git checkout -b release/x.y.z
1. Bump up version
    1. Update `Cargo.toml > version`
    1. `cargo build` (updating `Cargo.lock`)
1. Commit
    1. `git add Cargo.toml`
    1. `git add Cargo.lock`
    1. `git commit -m "bump up x.y.z"`
1. Push the branch
    ```
    $ git push origin release/x.y.z
    ```
1. Make a pull request with following format:
    ```
    Bump up the version to `x.y.z`.
    
    # <PR category>
    - <1 line descriprion> #<PR>
    - <1 line description> #<PR>
    ..
    ```
    where the `<PR category>` := Improvements | Bugfixes | New Features | etc...
1. Merge the pull request
1. Add a new tag (`vX.Y.Z`)
    ```
    $ git tag -a vX.Y.Z        # The annotation should be the same as the body of the PR.
    $ git push origin vX.Y.Z
    ```
    Pushing tags publishes crates to [crates.io](https://crates.io/crates/dockworker).
1. :tada:

