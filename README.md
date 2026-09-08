# Fetch

Fetch is a scheduler similar to Haxl.

## API reference

```rust
impl<E, A> Fetch<E, A> {
    pub fn map<B>(self, f: impl FnOnce(A) -> B) -> Fetch<E, B>;
    pub fn and_then<B>(self, f: impl FnOnce(A) -> Fetch<E, B>) -> Fetch<E, B>;
    pub fn zip<B>(self, other: Fetch<E, B>) -> Fetch<E, (A, B)>;
}

pub fn traverse<E, T, B>(
    items: impl IntoIterator<Item = T>,
    f: impl Fn(T) -> Fetch<E, B>,
) -> Fetch<E, Vec<B>>;
```
