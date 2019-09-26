## Synopsis
The point of this macros is setting semantic into context. Semantic uses for handling http statuses into `ApplicationEndpoint`.

## Examples of usage

### Setting semantic success

```ruby
class SomeOperation < ApplicationOperation
  step Macro::Semantic(success: :ok) # ctx[:semantic_success] = :ok
end
```

### Setting semantic failure

```ruby
class SomeOperation < ApplicationOperation
  fail Macro::Semantic(failure: :not_found) # ctx[:semantic_failure] = :not_found
end
```