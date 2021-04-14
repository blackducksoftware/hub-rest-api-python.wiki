# Introduction

The Client class is a binding to Blackduck's REST API that provides a robust connection backed by a [Session](https://docs.python-requests.org/en/master/user/advanced/#session-objects) object. The user specifies a base URL, timeout, retries, proxies, and TLS verification upon initialization and these attributes are persisted across all requests.

At the REST API level, the Client class provides a consistent way to discover and traverse public resources, uses a [generator](https://wiki.python.org/moin/Generators) to fetch all items using pagination, and automatically renews the bearer token.

Note that unlike HubRestApi's HubInstance, Client does not provide a multitude of methods to simplify specific end-point use.

It is designed to provide a solid foundation especially suited for long-running scripts.

## Table of Contents

* [Installation](#installation)
* [Quickstart](#quickstart)
  * [Authenticate](#authenticate)
  * [List Resources](#list_resources)
  * [Get Resource](#get_resource)
* [Advanced Usage](#advanced)
  * [Media Types](#media)
  * [Direct Request](#direct) 
  * [Password Authentication](#password)

# <a name="installation">Installation</a>

Python 3 is required. Use pip to install the library from [PyPI](https://pypi.org/project/blackduck).

`pip install blackduck`


# <a name="quickstart">Quickstart</a>

## <a name="authenticate">Authenticate</a>

First generate an access token from Blackduck's UI: My Access Tokens

Save the token and provide it to Client. In the following example, the token is saved to an environment variable: blackduck_token

    from blackduck import Client
    import logging
    import os

    logging.basicConfig(
        level=logging.INFO,
        format='[%(asctime)s] {%(module)s:%(lineno)d} %(levelname)s - %(message)s'
    )

    bd = Client(
        token=os.environ.get('blackduck_token'),
        base_url="https://your.blackduck.url",
        # verify=False  # TLS certificate verification
    )

    for project in bd.get_resource('projects'):
        print(project.get('name'))


## <a name="list_resources">List Resources</a>

Blackduck's REST API provides a way to discover and traverse available resources identified by name. To take advantage of this mechanism, Client provides two key methods: **list_resources()** and **get_resource()**

    def list_resources(parent=None)
        # parent (json/dict) = if None, list root level resources

To fetch what public resources are available, use the method list_resources() which returns a Python dict.

    from pprint import pprint

    pprint(bd.list_resources())  # resources available at the root level

For an object returned from get_resource(), one can invoke list_resources() on it to see what sub-resources are available.

    from pprint import pprint
    import sys

    for project in bd.get_resource('projects'):
        pprint(bd.list_resources(project))
        sys.exit(0)

To see the URL for the resource itself use the 'href' key:

    resources_dict = bd.list_resources(project)
    print(resources_dict['href'])


## <a name="get_resource">Get Resource</a>

To fetch a resource use get_resource(name). Pass in the name (str) provided by an earlier list_resources() call.

    def get_resource(name, parent=None, items=True)
        # name (str) = resource name
        # parent (json/dict) = if None, get resource at root level
        # items (bool) = get all items via generator

If the resource is paginated it will automatically return a [generator](https://wiki.python.org/moin/Generators) that will fetch items as required and eventually will return all items. This generator can naturally be used in a for loop:

    for project in bd.get_resource('projects'):
        print(project['name'])

To fetch a sub-resource, pass in the parent. To get the versions for each project:

    for project in bd.get_resource('projects'):
        print(project['name'])
        for version in bd.get_resource('versions', project):
            print(version['versionName'])

If the resource is not paginated pass items=False and a dict will be returned:

    bd.get_resource('maxSnippetFileSize', items=False)


# <a name="advanced">Advanced Usage</a>

This covers a few key advanced topics that are relevant to a user more familiar with the REST API.

## <a name="media">Media Types</a>

By default, the following media type headers are sent with every get_resource() call:

    headers = {
        'accept': "application/json",
        'content-type': "application/json"
    }

Generally "application/json" instructs the REST API to use the most recent external version of an end-point. To use a specific media type header:

    headers = {
        'accept': "application/vnd.blackducksoftware.user-4+json",
        'content-type': "application/vnd.blackducksoftware.user-4+json"
    }
    items = bd.get_resource('dormantUsers', headers=headers)


## <a name="direct">Direct Request</a>

The underlying session can be accessed directly and this allows a user to customize the URL directly to send an arbitrary request. It is expected that the user provides any headers and handles the response object. See the very excellent [Requests documentation](https://docs.python-requests.org/en/latest/user/quickstart).

    response = bd.session.get("/api/projects?offset=0&limit=10")

    response.raise_for_status()
    d = response.json()
    items = d['items']

Additionally to see the requests sent to the server, set the logging level to DEBUG

    logging.basicConfig(
        level=logging.DEBUG,
        ...
    )


## <a name="password">Password Authentication</a>

Username/password authentication is not recommended and it may be deprecated in the future. It is recommended to use the more secure access token authentication instead.

However, it is still possible to authenticate via username/password if required:

    from blackduck import Client
    from blackduck.Client import HubSession
    from blackduck.Authentication import CookieAuth
    import logging

    logging.basicConfig(
        level=logging.INFO,
        format='[%(asctime)s] {%(module)s:%(lineno)d} %(levelname)s - %(message)s'
    )

    verify = False  # TLS certificate verification
    base_url = "https://your.blackduck.url"
    session = HubSession(base_url, timeout=15.0, retries=3, verify=verify)
    auth = CookieAuth(session, username="sysadmin", password="PASSWORD")

    bd = Client(
        base_url=base_url,
        session=session,
        auth=auth,
        verify=verify
    )