# Upstream issue draft — file at github.com/tynes/keepassxcr

Title: Library: no way to remove a custom field (insert-only surface)

## Body

`Entry`'s custom-field surface is insert-only/read-only:
`set_custom_field` inserts, `custom_fields()` reads, but there is no
remover — `custom_fields` is private and no other mutator can drop a
field. A consumer that stamps machine-readable attributes onto entries
(per-entry generator specs, in my case) cannot un-stamp one without
hand-building a fresh `Entry`.

### Proposed API

```rust
impl Entry {
    /// Remove a custom field. Returns the removed value, or `None`
    /// if no field with that name existed. Also unmarks the field
    /// for in-memory protection.
    pub fn remove_custom_field(&mut self, key: &str) -> Option<Zeroizing<String>>
}
```

Implementation is symmetric with the setter: pop the map entry and
tidy `protected_fields` (so protection marks don't leak for a name
that no longer has a field):

```rust
pub fn remove_custom_field(&mut self, key: &str) -> Option<Zeroizing<String>> {
    self.protected_fields.remove(key);
    self.custom_fields.remove(key)
}
```

Verified on 0.3.1 with save/reload roundtrip tests: a removed field is
absent from the re-serialized XML; sibling fields and their protection
state are untouched. Patch branch:
https://github.com/xhumiq/keepassxcr/tree/pw/remove-custom-field
(70-line diff off v0.3.1: the method + two tests).

Happy to open a PR with it.
