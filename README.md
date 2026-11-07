# Ruxl

Ruxl is a scheduler similar to [Haxl](https://github.com/meta/Haxl).
The scheduler runtime will automatically batches and deduplicates requests and caches results by keys for a single run.

## API reference

```rust
pub async fn run<E: Env, A>(
    env: &E,
    computation: impl for<'a> AsyncFnOnce(&'a Cx<E>) -> A,
) -> A;

pub fn traverse<T, U, E, F>(
    items: impl IntoIterator<Item = T>,
    f: impl FnMut(T) -> F,
) -> impl Future<Output = Result<Vec<U>, E>>
where
    F: Future<Output = Result<U, E>>;

impl<E: Env> Cx<E> {
    pub fn fetch<R>(
        &self,
        req: R,
    ) -> impl Future<Output = Result<R::Output, FetchError<E::Error>>> + Send + '_
    where
        E: DataSource<R>,
        R: Request + 'static,
        R::Output: Clone + Send + 'static;
}
```
