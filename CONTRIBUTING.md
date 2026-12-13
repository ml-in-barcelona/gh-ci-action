# Contributing

## Release

1. Squash-merge the pull request into `main`.
2. Tag the merge commit and push the tag:

   ```sh
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```

3. Create the release:

   ```sh
   gh release create vX.Y.Z --generate-notes
   ```

4. A maintainer moves the `v1` tag to the new release, so users of `@v1` get it:

   ```sh
   git tag -f v1 vX.Y.Z
   git push -f origin v1
   ```

A change to the opam cache key makes every user's next run miss the cache
once. When the prefix changes, for example with a new setup-ocaml version, the
run builds the switch from scratch; otherwise it restores the newest switch
with the same prefix and updates it. Put key changes together in one release.
