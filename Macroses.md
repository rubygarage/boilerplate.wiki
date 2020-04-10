| Macros | Description |
| --- | --- |
| [`Macro::AddContractError`](https://github.com/rubygarage/boilerplate/wiki/Macro::AddContractError) | Provides to set custom error into `ctx['contract.name']` |
| [`Macro::Assign`](https://github.com/rubygarage/boilerplate/wiki/Macro::Assign) | Provides to assign into context value from other context/context chains |
| [`Macro::Model`](https://github.com/rubygarage/boilerplate/wiki/Macro::Model) | Provides to assign model into context. Supports assign by relation chain, relation find_by |
| [`Macro::ModelDelete`](https://github.com/rubygarage/boilerplate/wiki/Macro::ModelDelete) | Provides to delete last model in chain  |
| [`Macro::ModelDestroy`](https://github.com/rubygarage/boilerplate/wiki/Macro::ModelDestroy) | Provides to destroy last model in chain |
| [`Macro::Decorate`](https://github.com/rubygarage/boilerplate/wiki/Macro::Decorate) | Provides to decorate model with specified decorator. Supports object or collection as model |
| [`Macro::Inject`](https://github.com/rubygarage/boilerplate/wiki/Macro::Inject) | Provides to set dependency injection in operations |
| [`Macro::LinksBuilder`](https://github.com/rubygarage/boilerplate/wiki/Macro::LinksBuilder) | Provides to proxy resource path to ```Service::JsonApi::Paginator``` and sets composed links into context |
| [`Macro::Renderer`](https://github.com/rubygarage/boilerplate/wiki/Macro::Renderer) | Provides to render operation result with specified serializer with strict following Jsonapi specification |
| [`Macro::Contract::Schema`](https://github.com/rubygarage/boilerplate/wiki/Macro::Contract::Schema) | Provides to use ```Dry::Validation.Schema``` as operation contract |
| [`Macro::Semantic`](https://github.com/rubygarage/boilerplate/wiki/Macro::Semantic) | Provides to set value of semantic marker (```semantic_success``` or ```semantic_failure```) into context |
| [`Macro::AddContractError`](https://github.com/rubygarage/boilerplate/wiki/Macro::AddContractError) | Provides to set custom error to namespaced contract) |