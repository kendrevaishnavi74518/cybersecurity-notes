### Web Application Overview
- A web application would have a user interact with it and use a number of technologies such as HTML, CSS, and JavaScript to do this.

1. **HTML (Hypertext Markup Language)** is a foundational aspect of web applications. It is a set of instructions or code that instructs a web browser on what to display and how to display it. 
2. **CSS (Cascading Style Sheets)** in web applications describes a standard appearance, such as certain colours, types of text, and layouts.
3.**JS (JavaScript)**is part of a web application front end that enables more complex activity in the web browser. Whereas HTML can be considered a simple set of instructions on what to display, JavaScript is a more advanced set of instructions that allows choices and decisions to be made on what to display.

- The Back End of a web application is things you don’t see within a web browser but are important for the web application to work.

1. A **Database** is where information can be stored, modified, and retrieved. A web application may want to store and retrieve information about a visitor's preferences on what to show or not; this would be stored in a database. A planet may have more advanced inhabitants who store information about locations in maps, write notes in a diary or put books in a library and files in a filing cabinet.
2. There are many other **Infrastructure** components underpinning Web Applications, such as web servers, application servers, storage, various networking devices, and other software that support the web application.
3. **WAF (Web Application Firewall)** is an optional component for web applications. It helps filter out dangerous requests away from the Web Server and provides an element of protection.

### Uniform Resource Locator(URL)
- URL is a web address that lets you access all kinds of online content—whether it’s a webpage, a video, a photo, or other media. It guides your browser to the right place on the Internet.

- Key components:

1. Scheme- The scheme is the protocol used to access the website. The most common are HTTP (HyperText Transfer Protocol) and HTTPS (Hypertext Transfer Protocol Secure). HTTPS is more secure because it encrypts the connection, which is why browsers and cyber security experts recommend it. Websites often enforce HTTPS for added protection.
2. User- Some URLs can include a user’s login details (usually a username) for sites that require authentication. This happens mostly in URLs that need credentials to access certain resources. However, it’s rare nowadays because putting login details in the URL isn’t very safe—it can expose sensitive information, which is a security risk.

3. Host/Domain- The host or domain is the most important part of the URL because it tells you which website you’re accessing. Every domain name has to be unique and is registered through domain registrars. From a security standpoint, look for domain names that appear almost like real ones but have small differences (this is called typosquatting). Fake domains are often used in phishing attacks to trick people into giving up sensitive info.
4. Port- The port number helps direct your browser to the right service on the web server. Port numbers range from 1 to 65,535, but the most common are 80 for HTTP and 443 for HTTPS.
5. Path- The path points to the specific file or page on the server that you’re trying to access. Websites need to secure these paths to make sure only authorised users can access sensitive resources.
6. Query String- The query string is the part of the URL that starts with a question mark (?). It’s often used for things like search terms or form inputs. Since users can modify these query strings, it’s important to handle them securely to prevent attacks like injections, where malicious code could be added.
7. Fragment- The fragment starts with a hash symbol (#) and helps point to a specific section of a webpage—like jumping directly to a particular heading or table. Users can modify this too, so like with query strings, it’s important to check and clean up any data here to avoid issues like injection attacks.

### HTTP Request
- An HTTP request is what a user sends to a web server to interact with a web application and make something happen. 
- Components: 
1. Request Line- The request line (or start line) is the first part of an HTTP request and tells the server what kind of request it’s dealing with. It has three main parts: the HTTP method, the URL path, and the HTTP version.
Example: `METHOD /path HTTP/version`
2. HTTP Methods
The HTTP method tells the server what action the user wants to perform on the resource identified by the URL path. Here are some of the most common methods and their possible security issue:
    1. GET- Used to fetch data from the server without making any changes. Make sure you’re only exposing data the user is allowed to see. Avoid putting sensitive info like tokens or passwords in GET requests since they can show up as plaintext.
    2. POST- Sends data to the server, usually to create or update something. Always validate and clean the input to avoid attacks like SQL injection or XSS.
    3. PUT- Replaces or updates something on the server. Make sure the user is authorised to make changes before accepting the request.
    4. DELETE- Removes something from the server.Just like with PUT, make sure only authorised users can delete resources.

- Besides these common methods, there are a few others used in specific cases:

    1. PATCH- Updates part of a resource. It’s useful for making small changes without replacing the whole thing, but always validate the data to avoid inconsistencies.
    2. HEAD- Works like GET but only retrieves headers, not the full content. It’s handy for checking metadata without downloading the full response.
    3. OPTIONS- Tells you what methods are available for a specific resource, helping clients understand what they can do with the server.
    4. TRACE- Similar to OPTIONS, it shows which methods are allowed, often for debugging. Many servers disable it for security reasons.
    5. CONNECT- Used to create a secure connection, like for HTTPS. It’s not as common but is critical for encrypted communication.
- Each of these methods has its own set of security rules. For example, PATCH requests should be validated to avoid inconsistencies, and OPTIONS and TRACE should be turned off if not needed to avoid possible security risks.

### HTTP Versions
The HTTP version shows the protocol version used to communicate between the client and server.The most common ones:

1. HTTP/0.9 (1991)- The first version, only supported GET requests.
2. HTTP/1.0 (1996)- Added headers and better support for different types of content, improving caching.
3. HTTP/1.1 (1997)- Brought persistent connections, chunked transfer encoding, and better caching. It’s still widely used today.
4. HTTP/2 (2015)- Introduced features like multiplexing, header compression, and prioritisation for faster performance.
5. HTTP/3 (2022)- Built on HTTP/2, but uses a new protocol (QUIC) for quicker and more secure connections.

- Although HTTP/2 and HTTP/3 offer better speed and security, many systems still use HTTP/1.1 because it’s well-supported and works with most existing setups. However, upgrading to HTTP/2 or HTTP/3 can provide significant performance and security improvements as more systems adopt them.

### Request Headers
- Request headers send extra information about an HTTP request to the web server.
- 
| Header | Example | Purpose |
| --- | --- | --- |
| `Host` | `Host: tryhackme.com` | Specifies the host the request is for. |
| `User-Agent` | `User-Agent: Mozilla/5.0` | Provides information about the browser sending the request. |
| `Referer` | `Referer: https://www.google.com/` | Indicates the URL from which the request originated. |
| `Cookie` | `Cookie: user_type=student; room_status=in_progress` | Sends cookies previously stored by the browser. |
| `Content-Type` | `Content-Type: application/json` | Identifies the format of the request body. |

### Request Body
- The request body contains data sent to the server in requests such as `POST` and `PUT`.
- 
| Format | Content-Type | How it works |
| --- | --- | --- |
| URL Encoded | `application/x-www-form-urlencoded` | Sends `key=value` pairs separated by `&`, such as `name=Aleksandra&age=27`. Special characters are percent-encoded. |
| Form Data | `multipart/form-data` | Sends data in parts separated by a boundary defined in the `Content-Type` header. Supports binary files such as images. |
| JSON | `application/json` | Uses comma-separated name-value pairs inside curly braces, such as `{"name":"Aleksandra","age":27}`. |
| XML | `application/xml` | Uses opening and closing tags that can be nested, such as `<user><name>Aleksandra</name></user>`. |

### HTTP Response & Status Line
- The server sends an HTTP response with a **status code** that indicates how it handled the request.
- In HTTP/1.x, the status line is the first line of the response. For example, in `HTTP/1.1 200 OK`:
    - **HTTP Version** (`HTTP/1.1`) identifies the protocol version.
    - **Status Code** (`200`) is a three-digit number that indicates the outcome.
    - **Reason Phrase** (`OK`) gives a short, human-readable description of the status code.

### Status Code Categories
| Range | Category | Meaning |
| --- | --- | --- |
| `100–199` | Informational | Gives an interim update while the request is being handled. |
| `200–299` | Successful | The request was handled successfully. |
| `300–399` | Redirection | The client may need to take another step, such as following a new URL. |
| `400–499` | Client Error | There is a problem with the request, such as missing authentication. |
| `500–599` | Server Error | The server encountered an error while handling the request. |

### Common Status Codes
| Code | Reason Phrase | Meaning |
| --- | --- | --- |
| `100` | Continue | The server received the request headers and is ready for the body. |
| `200` | OK | The request succeeded. |
| `301` | Moved Permanently | The resource has permanently moved to a new URL. |
| `404` | Not Found | The server could not find the requested resource. |
| `500` | Internal Server Error | An unexpected server error prevented the request from being fulfilled. |

### Response Headers
- HTTP response headers are key-value pairs that describe the response and tell the client how to handle it.

| Header | Purpose |
| --- | --- |
| `Date` | Shows when the server generated the response. |
| `Content-Type` | Identifies the response body’s format and, when specified, its character encoding. |
| `Content-Length` | Indicates the size of the response body in bytes. |
| `Server` | Identifies the server software. This can help with debugging but can also expose server details. |
| `Set-Cookie` | Tells the browser to store a cookie for future requests. `HttpOnly` blocks JavaScript access, and `Secure` restricts transmission to HTTPS. |
| `Cache-Control` | Controls caching. `max-age=600` keeps the response fresh for 600 seconds. `no-cache` requires revalidation before reuse, while `no-store` prevents storage. |
| `Location` | Gives the destination in a redirect response. Validate user-controlled destinations to prevent open redirects. |

### Response Body
- The HTTP response body contains the data the server sends back, such as HTML, JSON, or an image. To prevent cross-site scripting (XSS), escape user-generated content for the context where it appears and sanitize user-supplied HTML before rendering it.

## Security Headers
- HTTP security headers tell browsers how to handle web content and help mitigate attacks such as cross-site scripting (XSS).

| Header | Purpose |
| --- | --- |
| `Content-Security-Policy` (CSP) | Restricts where resources such as scripts and stylesheets can load from, helping mitigate XSS. |
| `Strict-Transport-Security` (HSTS) | Tells browsers to use HTTPS for future requests to the site. |
| `X-Content-Type-Options` | With `nosniff`, tells browsers to use the declared `Content-Type` and blocks scripts or stylesheets served with an incompatible MIME type. |
| `Referrer-Policy` | Controls how much information about the source URL is sent in the `Referer` request header. |

### CSP and HSTS Directives

| Header | Directive | Meaning |
| --- | --- | --- |
| CSP | `default-src 'self'` | Sets the same origin as the fallback for resource types without a specific policy. |
| CSP | `script-src 'self' https://cdn.tryhackme.com` | Allows scripts from the same origin and the specified CDN. |
| CSP | `style-src 'self'` | Allows stylesheets from the same origin. |
| HSTS | `max-age=63072000` | Applies the HTTPS policy for the specified number of seconds. |
| HSTS | `includeSubDomains` | Extends the policy to all subdomains. |
| HSTS | `preload` | Signals that the site opts in to preloading. Browsers with the site on their preload list enforce HTTPS from the first visit. |

### Referrer-Policy Directives

| Directive | What it sends |
| --- | --- |
| `no-referrer` | No referrer information. |
| `same-origin` | The source URL for same-origin requests only. |
| `strict-origin` | Only the origin (scheme, host, and port). Sends nothing on an HTTPS-to-HTTP downgrade. |
| `strict-origin-when-cross-origin` | The source URL for same-origin requests and only the origin for cross-origin requests. Sends nothing on an HTTPS-to-HTTP downgrade. |