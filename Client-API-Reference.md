# class Client

A binding to Blackduck's REST API that provides a robust connection backed by a session object. A base URL, timeout, retries, proxies, and TLS verification are set upon initialization and these attributes are persisted across all requests.

At the REST API level, it provides a consistent way to discover and traverse public resources, uses a generator to fetch all items using pagination, and automatically renews the bearer token.

Client encourages usage at the requests layer i.e. directly calling request(), get(), put(), post(), and delete() methods.

Ultimately it provides a solid foundation especially suited for long-running scripts.

Methods:
* [\_\_init\_\_](#init)
* [list_resources](#list)(parent)
* [get_resource](#get)(name, parent, items)
* [get_metadata](#meta)(name, parent)
* [get_json](#json)(url)
* [get_items](#items)(url, page_size)
* [http_error_handler](#error)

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

The names and corresponding URLs are extracted from the parent's json_data['_meta']['links'].

Arguments:
* parent (dict/json): resource object from prior get_resource invocations. Defaults to None (for root /api/ base).

Returns:
* dict(str -> str): of public resource names to urls. To obtain the url to the parent itself, use key 'href'.

## <a name="get">def get_resource(name, parent=None, items=True, **kwargs):</a>

Fetch a named resource.

In essence, get_resource streamlines the following to a single call:

    resources_dict = list_resources(name, parent)
    url = resources_dict[name]
    return get_items(url)  # if items=True
    return get_json(url)  # if items=False

Arguments:
* name (str): resource name i.e. specific key from list_resources()
* parent (dict/json): resource object from prior get_resource() call. Use None for root /api/ base.
* items (bool): enable resource generator for paginated results. Defaults to True.
* **kwargs: passed to [session.request](https://docs.python-requests.org/en/latest/api)

Returns:
* list (items=True) or dict (items=False) formed from returned json

## <a name="meta">def get_metadata(name, parent=None, **kwargs):</a>

Fetch resource metadata and other useful data such as totalCount.

In essence get_metadata is short for:

    return get_resource(name, parent, items=False, params={'limit': 1})

Arguments:
* name (str): resource name i.e. specific key from list_resources()
* parent (dict/json): resource object from prior get_resource() call. Use None for root /api/ base.
* **kwargs: passed to [session.request](https://docs.python-requests.org/en/latest/api)

Returns:
* dict/json: named resource metadata

## <a name="json">def get_json(url, **kwargs):</a>

GET request to url endpoint and return json result but preserve underlying error handling.

In essence, get_json streamlines the following to a single call:

    r = bd.session.get(url)
    r.raise_for_status()
    return r.json()

Proper error handling done by get_json will check for HTTPErrors and JSONDecodeErrors and will log the Response object's status code and content body before re-raising the exception. This informs the user to a proper course of action much more effectively than a stack trace alone.

Arguments:
* url (str): of endpoint
* **kwargs: passed to [session.request](https://docs.python-requests.org/en/latest/api)

Returns:
* json/dict: requested object

## <a name="items">def get_items(url, page_size=100, **kwargs):</a>

Send necessary GET requests to url endpoint to progressive fetch all items using pagination. Automatically provide the necessary offset and limit parameters.

Arguments:
* url (str): of endpoint
* page_size (int): Number of items to get per page. Defaults to 100.
* **kwargs: passed to [session.request](https://docs.python-requests.org/en/latest/api)

Yields:
* generator(dict/json): of items

## <a name="error">def http_error_handler(r):</a>

Handle an unexpected HTTPError or Response by logging useful information.

Arguments:
* r (requests.HTTPError OR requests.Response): to handle
