# class Client

A binding to Blackduck's REST API that provides a robust connection backed by a session object. A base URL, timeout, retries, proxies, and TLS verification are set upon initialization and these attributes are persisted across all requests.

At the REST API level, it provides a consistent way to discover and traverse public resources, uses a generator to fetch all items using pagination, and automatically renews the bearer token.

Ultimately it provides a solid foundation especially suited for long-running scripts.

Methods:
* [\_\_init\_\_](#init)
* [list_resources](#list)
* [get_resource](#get)
* [get_metadata](#meta)
* [checked_request](#checked)
* [get_items](#items)

## <a name="init">def \_\_init\_\_(token=None, base_url=None, session=None, auth=None, verify=True, timeout=15.0, retries=3):</a>

Instantiates a new Client with a binding to Blackduck's REST API.

Arguments:
* token (str): Access Token obtained from the Hub UI: System -> My Access Tokens
* base_url (str): e.g. "https://your.blackduck.url"
* session (requests.Session): custom session if specified. For advanced users only. If not provided, a HubSession with recommended defaults will be generated and used. Any custom session must incorporate a base_url in every request as a plain requests.Session() will not work.  See HubSession implementation for an example.
* auth (requests.auth.AuthBase): custom authorization if specified. For advanced users only. If not provided, one based on the access token is generated and used.
* verify (bool): TLS certificate verification. Defaults to True.
* timeout (float): request timeout in seconds. Defaults to 15 seconds.
* retries (int): maximum number of times to retry a request. Defaults to 3.

## <a name="list">def list_resources(self, parent=None):</a>

List named resources that can be fetched.

Arguments:
* parent (dict/json): resource object from prior get_resource invocations. Defaults to None (for root /api/ base).

Returns:
* dict(str -> str): of public resource names to urls. To obtain the url to the parent itself, use key 'href'.

## <a name="get">def get_resource(name, parent=None, items=True, **kwargs):</a>

Fetch a named resource.

Arguments:
* name (str): resource name i.e. specific key from list_resources()
* parent (dict/json): resource object from prior get_resource() call. Use None for root /api/ base.
* items (bool): enable resource generator for paginated results. Defaults to True.
* **kwargs: passed to [session.request](https://docs.python-requests.org/en/latest/api)

Returns:
* list (items=True) or dict (items=False) formed from returned json

## <a name="meta">def get_metadata(name, parent=None, **kwargs):</a>

Fetch resource metadata and other useful data such as totalCount.

Arguments:
* name (str): resource name i.e. specific key from list_resources()
* parent (dict/json): resource object from prior get_resource() call. Use None for root /api/ base.
* **kwargs: passed to [session.request](https://docs.python-requests.org/en/latest/api)

Returns:
* dict/json: named resource metadata

## <a name="checked">def checked_request(method, url, name='', **kwargs):</a>

Utility method to request from url endpoint and return json result.

Arguments:
* method (str): http request type e.g. 'get', 'post', etc.
* url (str): of endpoint
* name (str, optional): for informational purposes in case of error. Defaults to ''.
* **kwargs: passed to [session.request](https://docs.python-requests.org/en/latest/api)

Returns:
* json/dict: requested object

## <a name="items">def get_items(url, page_size=100, name='', **kwargs):</a>

Fetch all items using pagination.

Arguments:
* url (str): of endpoint
* page_size (int): Number of items to get per page. Defaults to 100.
* name (str, optional): for informational purposes in case of error. Defaults to ''.
* **kwargs: passed to [session.request](https://docs.python-requests.org/en/latest/api)

Yields:
* generator(dict/json): of items

