# ChartBook examples

These pipelines use ChartBook 0.4.0. Install each pipeline's requirements,
then run `doit` here to build the examples, publish snapshots into
`catalog/_store/`, and render the catalog site into `docs/`.
Commit source changes before running the catalog task: snapshots identify
built outputs by their source commit and require a clean checkout.

`catalog/catalog.toml` defines the `examples` store. Its default `_store/`
folder is local and ignored by Git. A catalog discovers snapshots from stores;
it no longer registers working folders. To publish to a shared store, set its
URL in the catalog and pass the same URL through `CHARTBOOK_STORE` when
snapshotting the pipelines.
