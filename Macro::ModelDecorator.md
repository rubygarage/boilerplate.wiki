## Synopsis

Provides to decorate model with specified decorator. Supports object or collection as model.

## Examples of usage

`ctx[:model]` should exists

```ruby
class SomeOperation < ApplicationOperation
  step :set_model
  step Macro::ModelDecorator(decorator: SomeDecorator)
end
```
