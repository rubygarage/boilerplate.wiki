```ruby
module Api::V1::Users::Lib::Operation
  class DecryptEmailToken < ApplicationOperation
    step Macro::Contract::Schema(Api::V1::Users::Lib::Contract::DecryptEmailTokenValidation) # use DrySchema as Contract for validation params case
    step Contract::Validate(), fail_fast: true
    step Macro::Assign(to: :email_token, path: %w[contract.default email_token]) # sets to email_token to context, equal ctx[:email_token] = ctx['contract.default'].email_token
    step :set_payload # extracts and sets payload from email_token to context
    fail Macro::AddContractError(base: 'errors.verification.invalid_email_token'), fail_fast: true # add custom error
    step :set_model # sets model by payload
    fail Macro::Semantic(failure: :not_found), fail_fast: true # sets not_found status
  end
end
```