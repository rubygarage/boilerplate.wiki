| Class | Description |
| --- | --- |
| ```ApplicationEndpoint``` | Base class that responsible for handling statuses of HTTP-responses, works with DefaultEndpoint concern |
| ```ApiController``` | Base application controller class that available for unauthorized users |
| ```ApplicationOperation``` | Base application operation class |
| ```ApplicationContract``` | Base application contract class. Use it for build/update entity. Otherwise use ```Dry::Validation.Schema``` |
| ```ApplicationSerializer``` | Base application serializer class |
| ```ApplicationWorker``` | Base application worker class |