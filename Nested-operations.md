## Global nested operations

| Operation | Description |
| --- | --- |
| [`Api::V1::Lib::Operation::Filtering`](https://github.com/rubygarage/boilerplate/wiki/Nested-operation-Filtering) | Provides JSON API filtering with ```all_filters``` as default matcher |
| [`Api::V1::Lib::Operation::PerformFiltering`](https://github.com/rubygarage/boilerplate/wiki/Nested-operation-Filtering) | Provides filtering accoding params from ```filter_query```. Use ```date_equals``` predicate of ransack to get entity by date |
| [`Api::V1::Lib::Operation::Sorting`](https://github.com/rubygarage/boilerplate/wiki/Nested-operation-Sorting) | Provides JSON API sorting |
| [`Api::V1::Lib::Operation::PerformOrdering`](https://github.com/rubygarage/boilerplate/wiki/Nested-operation-Sorting) | Provides ordering accoding params from ```order_options``` |
| [`Api::V1::Lib::Operation::Inclusion`](https://github.com/rubygarage/boilerplate/wiki/Nested-operation-Inclusion) | Provides JSON API inclusion of related resources. Dot-separated relationship path supporting not implemented at this time |
| [`Api::V1::Lib::Operation::Pagination`](https://github.com/rubygarage/boilerplate/wiki/Nested-operation-Pagination) | Provides JSON API pagination with offset strategy. Accepts ```AciveRelation``` or ```Array``` as collection. By default returns 25 items per page |


## `Api::V1::Users` nested operations

| Operation | Description |
| --- | --- |
| [`Api::V1::Users::Lib::Operation::DecryptEmailToken`](https://github.com/rubygarage/boilerplate/wiki/Nested-operation-DecryptEmailToken) | Sets model from decrypted jwt email token payload |
| [`Api::V1::Users::Lib::Operation::CheckEmailTokenRedisEquality`](https://github.com/rubygarage/boilerplate/wiki/Nested-operation-CheckEmailTokenRedisEquality) | Checks jwt email token redis equality |