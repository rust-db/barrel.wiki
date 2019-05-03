The current `barrel` version, at the time of writing this document, is `0.5.0-rc1`.
The last update added the new `types` module which added builder patterns for various column types.
There's a few things to do before `barrel` could be considered `1.0`.

Some of these are rather large and they are in no particular order

- [x] Finish up `0.5.0` with better docs and recently merged PRs
- [ ] Use `barrel` in a medium-sized web app, that uses `diesel.rs` as it's ORM to test this integration
- [x] Make `primary()` an explicit type that needs to be added to tables again ([#1](https://github.com/spacekookie/barrel/issues/1#issuecomment-450967055))
- [ ] Create backend specific builders to expose database-specific features
  - [ ] Move all builders that are only available for certain backends to these backends
  - [ ] Document common builders as well as how to use db-specific builders
  - [ ] If databases `A` and `B` implement feature `X` but database `C` doesn't, 
		how can we make it easy to move from `A` to `B`, 
		without making feature `X` a common builder flag? (probably traits)
- [ ] Build a generic schema API ([#55](https://github.com/rust-db/barrel/issues/55))
- [ ] Add `INDEX` abstraction/ interface ([#54](https://github.com/rust-db/barrel/issues/54))