# Networking — HTTP in Detail

## What is HTTP?
Stands for **HyperText Transfer Protocol**. It is a set of rules used for communicating with web servers for transmitting web page data like HTML, images, etc.

## HTTPS
**HyperText Transfer Protocol Secure** — is the secure version of HTTP. In it, data is encrypted so it stops others from seeing the data you are receiving and sending, but it also assures you are talking to the correct web server and not someone impersonating it.

## URL (Uniform Resource Locator)
It's an instruction on how to access a resource on the internet.

**Example:**
`http://user:password@tryhackme.com:80/view-room?id=1-#task3`

* **Scheme:** `http` — The protocol used, like HTTP, HTTPS, FTP (e.g., `http`).
* **User:** `user:password` — Only used for some websites for authentication to log you in.
* **Host:** `tryhackme.com` — The domain / IP address.
* **Port:** `80` — `80` -> HTTP, `443` for HTTPS, but varies `1–65535`.
* **Path:** `/view-room` — The file name / location you are trying to access.
* **Query String:** `?id=1-` — Extra bits of information that can be sent to the requested path. For example, `/blog?id=1` would tell the blog path you wish to receive the blog article with ID of `1`.
* **Fragment:** `#task3` — This is a reference to a location on the actual page requested, commonly used for pages with long contents.

---

## Making a Request
It's possible to make a request to a web server with just one line:

`GET / HTTP/1.1`
* `GET` — The request method
* `/` — The path / the page that's being requested
* `HTTP/1.1` — The HTTP protocol version

### Example Request
```http
GET / HTTP/1.1
Host: tryhackme.com
User-Agent: Mozilla/5.0 Firefox/87.0
Referer: [https://tryhackme.com/](https://tryhackme.com/)


