# awesome-preact

Preact resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [preactjs.com/guide/v10/getting-started](https://preactjs.com/guide/v10/getting-started/)
- [preactjs.com/guide/v10/signals](https://preactjs.com/guide/v10/signals/)
- [preactjs/preact](https://github.com/preactjs/preact)
- [testing-library.com/docs/preact-testing-library/intro](https://testing-library.com/docs/preact-testing-library/intro/)

## Practical comparison

Mount a quantity selector in a static page. Unmount and remount it without duplicating event subscriptions.

Compare signals with component state for a derived subtotal.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
