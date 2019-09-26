## Synopsis
The point of this nested operation is checking jwt email token equality.

## Code
```ruby
module Api::V1::Users::Lib::Operation
  class CheckEmailTokenRedisEquality < ApplicationOperation
    step :tokens_eql? # find the same jwt email tokin in redis
    fail Macro::AddContractError(base: 'errors.email_token.already_used')
  end
end
```

## Used nested & macroses

* [Macro::AddContractError](https://github.com/rubygarage/boilerplate/wiki/Macro::AddContractError)
