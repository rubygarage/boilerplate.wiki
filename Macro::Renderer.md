## Synopsis
Provides to render operation result with specified serializer with strict following [Jsonapi specification](https://jsonapi.org/format/1.1). That means that macros aggregate `:inclusion_options` and `:links` from context too.

## Examples of usage

### With default serializer

```ruby
class SomeOperation < ApplicationOperation
  step Macro::Renderer()
end
```

### With custom serializer

```ruby
class SomeOperation < ApplicationOperation
  step Macro::Renderer(serializer: SomeSerializer)
end
```

### With meta data

Value for `:meta` is reference to `ctx[key]` => `meta: :some_meta_data` is equal to `meta: ctx[:some_meta_data]`

```ruby
class SomeOperation < ApplicationOperation
  step Macro::Assign(to: :some_meta_data, value: {})
  step Macro::Renderer(serializer: SomeSerializer, meta: :some_meta_data)
end
```