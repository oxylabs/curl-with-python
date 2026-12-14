# How to Use cURL With Python

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=curl-with-python&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-with-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-with-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-with-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>


Follow this guide to learn how to use cURL in Python to easily send HTTP requests to websites. We'll overview how to send GET and POST requests, custom HTTP headers, handle redirects, and how to fix common PycURL issues.

See the [full article](https://oxylabs.io/blog/curl-with-python?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877) on our website.

- [What is PycURL?](#what-is-pycurl)
- [Install Python cUrl Library](#install-python-curl-library)
- [GET Requests with PycURL](#get-requests-with-pycurl)
- [POST Requests with PycURL](#post-requests-with-pycurl)
- [Sending Custom HTTP Headers](#sending-custom-http-headers)
- [Sending JSON Data with PycURL](#sending-json-data-with-pycurl)
- [Handling Redirects](#handling-redirects)
  * [Get only HTTP headers](#get-only-http-headers)
- [PycURL vs. Requests: pros and cons](#pycurl-vs-requests-pros-and-cons)
- [Web Scraping with PycURL](#web-scraping-with-pycurl)
- [Common errors and resolutions](#common-errors-and-resolutions)
  * [1. ImportError for pycurl and openssl](#1-importerror-for-pycurl-and-openssl)
- [Conclusion](#conclusion)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is PycURL?

PycURL is a thin Python wrapper around libcurl, the C library behind the `curl` command. Instead of
building requests in Python, you set libcurl options — the URL, the headers, the payload, the proxy
— and libcurl performs the transfer, writing the response into a buffer you provide.

The trade is deliberate: the API is lower level than `requests`, and in exchange you get libcurl's
speed, its multi-handle interface for concurrent transfers, and support for protocols far beyond
HTTP. For anyone already comfortable with `curl` on the command line, the option names are the ones
you know, which is what makes this a practical way to use cURL with Python.

## Install Python cUrl Library

You can install PycURL using `pip`, the package installer for Python:

```bash
pip install pycurl
```

## GET Requests with PycURL

For this tutorial, we’ll be using this website – [https://httpbin.org](https://httpbin.org), which returns data in JSON with all the headers, data, form, and files found within the request. Moreover, this website accepts only POST request methods, while [https://httpbin.org/get](https://httpbin.org/get) accepts `GET` requests. 

Executing a `GET` request with PycURL is a rather straightforward process. If you use the cURL command and don’t provide the `-X` option, a `GET` request is sent by default.

```bash
$ curl https://httpbin.org/get
```

You can do the same thing using the PycURL library: 

```python
import pycurl
from io import BytesIO

buffer = BytesIO()
c = pycurl.Curl()
c.setopt(c.URL, 'https://httpbin.org/get')
c.setopt(c.WRITEDATA, buffer)
c.perform()
c.close()

body = buffer.getvalue()
print(body.decode('utf-8'))
```

In this example, we’re creating a PycURL object, setting the URL option, and providing a buffer to store the response data. For comparison, see [how GET requests can be sent via cURL](https://oxylabs.io/blog/curl-get-requests?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877) in the terminal.

## POST Requests with PycURL

POST requests send data to a server, typically to create or update a resource. To send a `POST` request with PycURL, use the following code:

```python
# imports here
data = {"field1": "value1", "field2": "value2"}
post_data = "&".join([f"{k}={v}" for k, v in data.items()])
buffer = BytesIO()

c = pycurl.Curl()
c.setopt(c.URL, "https://httpbin.org/post")
c.setopt(c.POSTFIELDS, post_data)
c.setopt(c.WRITEDATA, buffer)
c.perform()
c.close()

response = buffer.getvalue()
print(response.decode("utf-8"))
```

Here, we’re creating a dictionary with the data we want to send, convert to a query string format, and setting the `POSTFIELDS` option to the prepared data. If you're interested in running cURL via your terminal, see this post on [how to send POST requests with cURL](https://oxylabs.io/blog/curl-post-requests?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877).

## Sending Custom HTTP Headers

HTTP headers are used to provide additional information about a request or a response. Custom headers can also be included in `GET` requests, depending on your requirements.

To send custom HTTP headers with a PycURL `GET` request, use the following code:

```python
# imports here
headers = ["User-Agent: Python-PycURL", "Accept: application/json"]
buffer = BytesIO()
c = pycurl.Curl()
c.setopt(c.URL, "https://httpbin.org/headers")
c.setopt(c.HTTPHEADER, headers)
c.setopt(c.WRITEDATA, buffer)
c.perform()
c.close()
response = buffer.getvalue()
print(response.decode("utf-8"))
```

In this example, we’re creating a list of custom headers and setting the `HTTP HEADER` option to this list. After executing the request, we close the PycURL object and print the response. The process of [sending HTTP headers with cURL ](https://oxylabs.io/blog/curl-send-headers?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877)via the terminal doesn't differ too much.

## Sending JSON Data with PycURL

JSON is a popular data format for exchanging data between clients and servers. To send data in a `POST` request using PycURL, see the following example:

```python
# imports here
data = {'field1': 'value1', 'field2': 'value2'}
post_data = json.dumps(data)
headers = ['Content-Type: application/json']
buffer = BytesIO()

c = pycurl.Curl()
c.setopt(c.URL, 'https://httpbin.org/post')
c.setopt(c.POSTFIELDS, post_data)
c.setopt(c.HTTPHEADER, headers)
c.setopt(c.WRITEDATA, buffer)
c.perform()
c.close()

response = buffer.getvalue()

print(response.decode('utf-8'))
```

In this example, we’re converting the data dictionary to a JSON-formatted string and setting the `POSTFIELDS` option to the JSON string. We’re also setting the content-type header with the intention of informing the server that we’re sending JSON data.

## Handling Redirects

PycURL can automatically follow HTTP redirects by setting the `FOLLOWLOCATION` option:

```python
# imports here
buffer = BytesIO()
c = pycurl.Curl()
c.setopt(c.URL, "http://httpbin.org")
c.setopt(c.FOLLOWLOCATION, 1)
c.setopt(c.WRITEDATA, buffer)
c.perform()
c.close()
response = buffer.getvalue()
print(response.decode("utf-8"))
```

This example demonstrates how to follow redirects by setting the `FOLLOWLOCATION` option to 1 (True).

### Get only HTTP headers

To get only the HTTP headers, you can set the `HEADERFUNCTION` option to a custom function, which will process the received headers:

```python
# imports here
def process_header(header_line):
    print(header_line.decode('utf-8').strip())

c = pycurl.Curl()
c.setopt(c.URL, 'https://httpbin.org/headers')
c.setopt(c.HEADERFUNCTION, process_header)
c.setopt(c.NOBODY, 1)
c.perform()
c.close()
```

## PycURL vs. Requests: pros and cons

When it comes to choosing between PycURL and Requests, each library has its own strengths and weaknesses. Let’s take a closer look at both:

|          | PycURL                                                                   | Requests                                                              |
|----------|--------------------------------------------------------------------------|-----------------------------------------------------------------------|
| Pros     | Faster than Requests, powerful, flexible, supports multiple protocols.   | Easier to learn and use, more readable syntax, better suited for simple tasks. |
| Cons     | Steeper learning curve, more verbose syntax.                             | Slower than PycURL, supports only the HTTP and HTTPS protocols.       |

If you prioritize performance and flexibility, PycURL might be a better choice. However, if you’re looking for a simpler and more user-friendly library, you should probably go with Requests.

## Web Scraping with PycURL
Web scraping is a technique for extracting information from websites by parsing the HTML content. To perform web scraping tasks, you’ll need additional libraries like BeautifulSoup or lxml. Also, PycURL is particularly useful for web scraping tasks that require handling redirects, cookies, or custom headers.

Typically, web scraping begins with a `GET` request for retrieving the HTML content of the target webpage. Here's an example of web scraping with PycURL and BeautifulSoup:

```python
import pycurl
from io import BytesIO
from bs4 import BeautifulSoup

buffer = BytesIO()
c = pycurl.Curl()
c.setopt(c.URL, "https://books.toscrape.com")
c.setopt(c.WRITEDATA, buffer)
c.perform()
c.close()
html = buffer.getvalue().decode("utf-8")
soup = BeautifulSoup(html, "html.parser")
# Extract data from the parsed HTML
title = soup.find("title")
print(title.text)
```

In this example, we’re using PycURL to fetch the HTML content. Then, we parse it with BeautifulSoup to extract the desired data. 

## Common errors and resolutions

### 1. ImportError for pycurl and openssl

In some cases, you may have an error in running the code with the libcurl library. It would look something like this:

```bash
mportError: pycurl: libcurl link-time ssl backends (secure-transport, openssl) do not include compile-time ssl backend (none/other)
```

This error means that the OpenSSL headers are missing from your system. To fix this, use the following commands depending on your operating system.

**On macOS**, install OpenSSL 1.1 with Homebrew:

```bash
brew install openssl@1.1
export LDFLAGS="-L/usr/local/opt/openssl@1.1/lib"
export CPPFLAGS="-I/usr/local/opt/openssl@1.1/include"
```

Afterwards, reinstall PycURL: 

```bash
pip uninstall pycurl
pip install pycurl --no-cache-dir
```

**On Windows**, [download](https://slproweb.com/products/Win32OpenSSL.html) and install the OpenSSL 1.1.x binaries. After that, add the following environment variables:

- `PYCURL_SSL_LIBRARY` with the value / `openssl`
- `LIB` with the value `C:\OpenSSL-Win64\lib` (replace `C:\OpenSSL-Win64` with the actual installation path if different)
- `INCLUDE` with the value `C:\OpenSSL-Win64\include`

Reinstall the Python library PycURL, and your code should now work.

2. UnicodeEncodeError when sending non-ASCII data

This error occurs when you try to send non-ASCII characters in a PycURL request without properly encoding the data. 

To resolve this issue, make sure to encode the data using the appropriate character encoding (usually `'utf-8'`) before sending it with PycURL:

```python
# imports here

data = {"field1": "value1", "field2": "valüe2"}
post_data = "&".join([f"{k}={v}" for k, v in data.items()]).encode('utf-8')
buffer = BytesIO()

c = pycurl.Curl()
c.setopt(c.URL, "https://httpbin.org/post")
c.setopt(c.POSTFIELDS, post_data)
c.setopt(c.WRITEDATA, buffer)
c.perform()
c.close()

response = buffer.getvalue()
print(response.decode("utf-8"))
```

## Conclusion

Using cURL with Python through the PycURL library offers a range of powerful features for interacting with web resources and APIs. Following the examples in this guide, you can perform tasks such as GET and POST requests, handling HTTP requests, headers and form data, and even web scraping.

We hope that you found this guide helpful. If you're curious to learn more about the topic, check out our articles on [How to Use cURL With Proxy?](https://oxylabs.io/blog/curl-with-proxy?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877), [cURL with Python](https://oxylabs.io/blog/curl-with-python?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877), and [cURL with APIs](https://oxylabs.io/blog/curl-with-api?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| GET requests | A page fetched with `pycurl.Curl` and written into a `BytesIO` buffer |
| POST requests | Form fields and JSON payloads sent through `POSTFIELDS` |
| Custom headers | User-Agent and any other header set with `HTTPHEADER` |
| Redirects | `FOLLOWLOCATION` in use, and how to request only the response headers |
| Scraping with PycURL | A fetched page handed to a parser to pull values out of the HTML |
| Troubleshooting | The `ImportError` between PycURL and OpenSSL, and how to resolve it |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### PycURL or Requests — which should I use?

`requests` for readability and for most everyday work; PycURL when throughput matters or when you need something libcurl exposes and `requests` does not. The comparison section above lists the trade-offs side by side.

### Why does `pip install pycurl` fail with an SSL error?

Because the wheel was built against a different SSL backend than the `curl` on your machine. The fix is to reinstall with the backend made explicit, which is covered step by step under [Common errors and resolutions](#common-errors-and-resolutions).

### Can PycURL send requests through a proxy?

Yes — set `pycurl.PROXY` and `pycurl.PROXYUSERPWD`, which mirror `curl`'s `-x` and `-U` flags. [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877) both accept username and password authentication, and the [cURL with proxy guide](https://github.com/oxylabs/curl-with-proxy) shows the same setup on the command line.

### Does PycURL run JavaScript?

No. Like `curl`, it returns exactly what the server sends, so a page that builds itself in the browser comes back nearly empty. Either drive a real browser, or have [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877) render the page and return the finished HTML.

### Is PycURL actually faster than Requests?

It is measurably faster per request, because the transfer happens in C rather than in Python, and its multi-handle interface runs many transfers on one thread. Whether that shows up in your program depends on what else it does — measure before rewriting working code.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877)
- [How to use cURL with Python](https://oxylabs.io/blog/curl-with-python?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877) — the full write-up
- [cURL with a proxy](https://github.com/oxylabs/curl-with-proxy) and [cURL GET requests](https://oxylabs.io/blog/curl-get-requests?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877)
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-with-python&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
