Builder pattern is commonly used when creating/modifying domain model via form. Typically flow looks like this:

1. `View` passes user-entered raw values (`String`s) to `Presenter`
2. `Presenter` converts raw data to partial models (i.e. `String -> Double`) via `Parser`s, `Presenter` also handles empty strings.
3. `Presenter` passes partial models to `Builder`
4. `View` invokes some sort of `submit` action on `Presenter`
5. `Presenter` calls `Builder.build()`
6. `Builder` constructs final domain model, while performing necessary validations, and returns either model or validation error / errors.
7. `Presenter` handles the results.