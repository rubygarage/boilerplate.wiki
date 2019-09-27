## Synopsis

Provides to delete last model in chain.

## Examples of usage

### Without chain

```ruby
class SomeOperation < ApplicationOperation
  step ->(ctx, **) { ctx[:some_model] = SomeModel.create }
  step Macro::ModelDelete(path: %i[some_model]) # ctx[:some_model].delete
end
```

### With chain

```ruby
class SomeOperation < ApplicationOperation
  step ->(ctx, **) { ctx[:some_model] = SomeModel.create }
  step Macro::ModelDelete(path: %i[some_model some_relation]) # ctx[:some_model].some_relation.delete
end
```
