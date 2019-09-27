This is basic user session feature. It consists of 3 endpoints:

## POST  `/api/v1/users/session`

The point of this endpoint is create user session by auth user credentials.

### SessionsController#create

```ruby
module Api::V1::Users
  class SessionsController < ApiController
    def create
      endpoint Api::V1::Users::Sessions::Operation::Create
    end
  end
end
```

### Operation

```ruby
module Api::V1::Users::Sessions::Operation
  class Create < ApplicationOperation
    step Macro::Contract::Schema(Api::V1::Users::Sessions::Contract::Create)
    step Contract::Validate(), fail_fast: true
    step Model(Account, :find_by_email, :email)
    fail Macro::Semantic(failure: :not_found)
    fail Macro::AddContractError(base: 'errors.session.not_found'), fail_fast: true
    step :authenticate
    fail Macro::Semantic(failure: :unauthorized)
    fail Macro::AddContractError(base: 'errors.session.wrong_credentials'), fail_fast: true
    step :set_user_tokens
    step Macro::Semantic(success: :created)
    step Macro::Renderer(serializer: Api::V1::Lib::Serializer::Account, meta: :tokens)
  end
end
```
### Used nested & macroses

* [Macro::Contract::Schema](https://github.com/rubygarage/boilerplate/wiki/Macro::Contract::Schema)
* [Macro::Semantic](https://github.com/rubygarage/boilerplate/wiki/Macro::Semantic)
* [Macro::AddContractError](https://github.com/rubygarage/boilerplate/wiki/Macro::AddContractError)
* [Macro::Renderer](https://github.com/rubygarage/boilerplate/wiki/Macro::Renderer)