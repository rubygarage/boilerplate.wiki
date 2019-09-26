## Synopsis
Provides to use `Dry::Validation.Schema` as operation contract. 

## Examples of usage

### Operation

#### With default namespace

```ruby
class SomeOperation < ApplicationOperation
  step Macro::Contract::Schema(SomeContract)
  step Contract::Validate()
end
```

#### With custom namespace

```ruby
class SomeOperation < ApplicationOperation
  step Macro::Contract::Schema(SomeContract, name: :some_namespace)
  step Contract::Validate(name: :some_namespace)
end
```

### Contract

```ruby
SomeContract = Dry::Validation.Schema { required(:some_attribute).filled(:str?) }
```
