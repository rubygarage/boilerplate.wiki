## Synopsis

Provides to destroy last model in chain.

## Examples of usage

### Without chain

```ruby
class SomeOperation < ApplicationOperation
  step ->(ctx, **) { ctx[:some_model] = SomeModel.create }
  step Macro::ModelDestroy(path: %i[some_model]) # ctx[:some_model].destroy
end
```

### With chain

```ruby
class SomeOperation < ApplicationOperation
  step ->(ctx, **) { ctx[:some_model] = SomeModel.create }
  step Macro::ModelDestroy(path: %i[some_model some_relation]) # ctx[:some_model].some_relation.destroy
end
```
