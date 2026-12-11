# Networking: HTTP in Detail

## What is HTTP?

Stands for **HyperText Transfer Protocol**. It is a set of rules used for communicating with web servers for transmitting web page data like HTML, images, etc.

## HTTPS

**HyperText Transfer Protocol Secure** is the secure version of HTTP. In it, data is encrypted so it stops others from seeing the data you are receiving and sending, but it also assures you are talking to the correct web server and not someone impersonating it.

## URL (Uniform Resource Locator)

It's an instruction on how to access a resource on the internet.

**Example:**

```
http://user:password@tryhackme.com:80/view-room?id=1-#task3
```

| Part | Value | Meaning |
|------|-------|---------|
| **Scheme** | `http` | The protocol used, like HTTP, HTTPS, FTP (e.g., `http`). |
| **User** | `user:password` | Only used for some websites for authentication to log you in. |
| **Host** | `tryhackme.com` | The domain / IP address. |
| **Port** | `80` | `80` -> HTTP, `443` for HTTPS, but varies `1–65535`. |
| **Path** | `/view-room` | The file name / location you are trying to access. |
| **Query String** | `?id=1-` | Extra bits of information that can be sent to the requested path. For example, `/blog?id=1` would tell the blog path you wish to receive the blog article with ID of `1`. |
| **Fragment** | `#task3` | A reference to a location on the actual page requested, commonly used for pages with long contents. |

---

## Making a Request

It's possible to make a request to a web server with just one line:

```http
GET / HTTP/1.1
```

- `GET`: The request method
- `/`: The path / the page that's being requested
- `HTTP/1.1`: The HTTP protocol version

### Example Request

```http
GET / HTTP/1.1
Host: tryhackme.com
User-Agent: Mozilla/5.0 Firefox/87.0
Referer: https://tryhackme.com/

```

- `Host: tryhackme.com`: Tell the web server the website we want.
- `User-Agent: Mozilla/5.0 Firefox/87.0`: Tell web server we are using Firefox version 87 browser.
- `Referer: https://tryhackme.com/`: We tell the server that the website that referred us to this one is...
- `<blank>`: We leave a blank space at the end to inform the web server that the request has finished.

### Example Response

```http
HTTP/1.1 200 OK
Server: nginx/1.15.8
Date: Fri, 09 Apr 2021 13:34:03 GMT
Content-Type: text/html
Content-Length: 98

<html>
<head>
  <title>TryHackMe</title>
</head>
</html>
```

- `HTTP/1.1`: Version
- `200 OK`: Tells request has completed successfully
- `Server: nginx/1.15.8`: Web server software and version number
- `<html> ... </html>`: The info that was requested

---

## HTTP Methods

1. **GET Request:** To get info from a web server.
2. **POST Request:** Used for submitting data to a web server to create new records.
3. **PUT Request:** To submit data to a web server to update information.
4. **DELETE Request:** Used to delete info from a web server.

---

## HTTP Status Codes

Go to DevTools -> Network -> Doc and open a website if...

- **100–199: Information Response**: A way of telling the client that the first part of their request has been accepted and should wait for the continued sending of the rest.
- **200–299:** Means client request was successful.
- **300–399:** Redirects the client's request to another resource.
- **400–499: Client Errors**: Used to inform the clients that there was an error with their request.
- **500–599:** Reserved for errors happening on the server side and usually indicate a major problem with server handling the request.

### Common Status Codes

- **200: OK**
- **201: Created** (A resource has been created)
- **301: Moved Permanently**: Tells the search engines that the page has moved somewhere else and to look there instead.
- **302: Found**: Similar to above, but only a temporary change and may change again in the future.
- **400: Bad Request**: Something is either wrong or missing in the request.
- **401: Not Authorized**: Until authorized, no permission.
- **403: Forbidden**: Even if logged in, no permission.
- **405: Method Not Allowed**: e.g., when you send a GET request when it was expecting a POST.
- **404: Page Not Found**
- **503: Service Unavailable**: The server cannot handle your request as it is either overloaded or under maintenance.

---

## Headers

They are additional bits of data you can send to the web server when making requests.

### Common Request Headers

- **Host:** Some servers have multiple websites, so you can specify the host you want.
- **User-Agent:** This is your browser software and version number, a way of telling the server...
- **Content-Length:** How much data to expect in the web request.
- **Accept-Encoding, Cookies:** (Help remember your info).

### Common Response Headers

- **Set-Cookie:** Information to store which gets sent back to web server after each request.
- **Cache-Control:** How long to store the contents before it requests again.
- **Content-Type:** This tells the web server what type of data is returned.
- **Content-Encoding:** A way to compress the data to make it smaller when sending over the internet.

---

## Cookies

Cookies are saved when you receive a `Set-Cookie` header from a web server. It can be used to remind the web server who you are, some personal settings for the website, whether you've been to this website or not.

- To view cookies: go to DevTools -> Network -> click a running program -> Cookies.
- `Set-Cookie` header is used to save cookies to your computer.
