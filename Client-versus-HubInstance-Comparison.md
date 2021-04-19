| Topic | Client | HubInstance |
| ---- | ------ | ----------- |
| History | Designed from the ground up in 2020-21 to provide a more solid foundation for long-running scripts | Developed organically since 2018 |
| Files | Client.py, Authentication.py | HubRestApi.py and all the other blackduck/*.py files |
| requests.session | Uses a single underlying [session](https://docs.python-requests.org/en/master/user/advanced/#session-objects). Connection pooling provides a significant performance benefit. | No session used, new connection established every request |
| requests | Encourages direct access to the underlying [Requests](https://docs.python-requests.org/en/latest/api) library's session.get(), put(), post(), and delete() methods and passes along named parameters via **kwargs. | Requires custom execute_get(), execute_put(), execute_post() and execute_delete() methods that do not allow **kwargs. |
| timeout | Supported | Not supported |
| retries | Supported | Not supported |
| TLS certificate verification | Set once, persisted | Same |
| Bearer token | Automatically renewed before expiry | Expires after two hours with no renewal |
| Base URL | Set once and automatically prepended to every request | User must provide with every request |
| Resources | Discover and traverse _meta/links with [list_resources()](https://github.com/blackducksoftware/hub-rest-api-python/wiki/Client-API-Reference#list) and [get_resource()](https://github.com/blackducksoftware/hub-rest-api-python/wiki/Client-API-Reference#get) | User to manually traverse |
| Endpoint methods | No endpoint specific methods provided | Plethora of methods for many endpoints e.g. get_projects(), create_project(), ... |
| Pagination | Consistently supported with [get_resource(name, items=True)](https://github.com/blackducksoftware/hub-rest-api-python/wiki/Client-API-Reference#get) and [get_items(url, page_size=100)](https://github.com/blackducksoftware/hub-rest-api-python/wiki/Client-API-Reference#items) and backed by a [generator](https://wiki.python.org/moin/Generators) to fetch only as needed | User to implement |
| Media type headers | Defaults headers provided {'accept': "application/json", 'content-type': "application/json"}, user to override | Defaults provided, with many 'accept' / 'content-type' headers hard-coded for specific endpoint methods |
| Error handling | [get_json(url)](https://github.com/blackducksoftware/hub-rest-api-python/wiki/Client-API-Reference#json) consistently checks for HTTPErrors and JSONDecodeErrors | depends on specific endpoint method |