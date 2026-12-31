# Ruxl

Ruxl is a scheduler similar to [Haxl](https://github.com/meta/Haxl).

On each run, Ruxl automatically batches requests, deduplicates them, and caches results by key.

## Example

Ruxl batches all four user lookups into a single SQL query.

```rust
let (viewer, authors) = ruxl::run(&Database(client), async |cx| {
    let viewer = cx.fetch(UserById(7));
    let authors = ruxl::traverse([7, 1, 1], |id| cx.fetch(UserById(id)));
    futures_util::future::try_join(viewer, authors).await
})
.await?;
```

```rust
#[derive(Clone, PartialEq, Eq, Hash)]
struct UserById(i32);

impl Request for UserById {
    type Output = Option<String>;
}

struct Database(tokio_postgres::Client);

impl Env for Database {
    type Error = Arc<tokio_postgres::Error>;
}

impl DataSource<UserById> for Database {
    async fn fetch<'a>(
        &self,
        reqs: impl IntoIterator<Item = &'a UserById> + Send,
    ) -> Result<HashMap<UserById, Option<String>>, Self::Error> {
        let ids: Vec<_> = reqs.into_iter().map(|req| req.0).collect();
        let sql = "SELECT ids.id, users.name
                   FROM unnest($1::int[]) AS ids(id)
                   LEFT JOIN users USING (id)";
        let rows = self.0.query(sql, &[&ids]).await?;

        rows.into_iter()
            .map(|row| Ok((UserById(row.try_get("id")?), row.try_get("name")?)))
            .collect()
    }
}
```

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
## TODO

- [ ] Memoization
- [ ] Observability
