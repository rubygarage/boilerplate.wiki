This is basic user verification feature. It consists of 1 endpoint: **GET** `/api/v1/users/verification`

**Controller**
```ruby
module Api::V1::Users
  class VerificationsController < ApiController
    def show
      endpoint Api::V1::Users::Verifications::Operation::Show
    end
  end
end
```

**Operation**
```ruby
module Api::V1::Users::Verifications::Operation
  class Show < ApplicationOperation
    step Subprocess(Api::V1::Users::Lib::Operation::DecryptEmailToken), fast_track: true # run nested operation
    step :user_account_not_verified? # is user account not verified checking
    fail Macro::AddContractError(base: 'errors.verification.user_account_already_verified'), fail_fast: true # add custom error to contract
    step :verify_user_account # add verified marker to model
    step :create_user # create nested user entity for current account entity
    step :send_notification # send email notification about successful user verification
  end
end
```


**Nested operation DecryptEmailToken**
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