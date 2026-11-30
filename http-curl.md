# HTTP, HTTPS and `curl` — Practical Networking Notes

**Date:** 28–29 November 2026  
**Environment:** Windows 11 + WSL2 Ubuntu 26.04.1 LTS  
**Tool:** `curl 8.18.0`  
**Purpose:** Understand how a command-line HTTP client resolves a hostname, establishes a connection, negotiates TLS, sends an HTTP request, and receives a response.

> These notes document commands and results actually shown in my terminal. Commands that failed are retained as troubleshooting observations. Explanations are added to clarify what the output demonstrates.

---

## 1. HTTP response headers with `curl -I`

### Command

```bash
curl -I https://example.com
```

### Observed output (trimmed)

```text
HTTP/2 200
content-type: text/html; charset=utf-8
server: cloudflare
allow: GET, HEAD
cf-cache-status: HIT
```

### What I learned

- `-I` makes a **HEAD** request. The server returns response headers without the response body.
- `HTTP/2 200` means the server returned status code `200` using HTTP/2. The request succeeded.
- `content-type` describes the media type of the response.
- `server` identifies the server software or intermediary that supplied the header; here it says `cloudflare`.
- `cf-cache-status: HIT` indicates Cloudflare served this response from its cache.

A HEAD request is useful for checking status and metadata without downloading the full response body. It is not identical to a GET request, although a server should generally return the headers that would accompany the corresponding GET response.

---

## 2. Inspecting the connection with `curl -v`

### Command

```bash
curl -v https://example.com
```

### Observed output (trimmed)

```text
* Host example.com:443 was resolved.
* IPv6: 2606:4700:10::ac42:93f3, ...
* IPv4: 172.66.147.243, 104.20.23.154
* Trying [2606:4700:10::ac42:93f3]:443...
* Immediate connect fail ... Network is unreachable
* Trying 172.66.147.243:443...
* TLSv1.3 (OUT), TLS handshake, Client hello (1)
* TLSv1.3 (IN), TLS handshake, Server hello (2)
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519MLKEM768
* ALPN: server accepted h2
* using HTTP/2
> GET / HTTP/2
< HTTP/2 200
```

### The connection sequence

The verbose output makes several layers visible. A simplified sequence for this HTTPS request is:

1. **DNS resolution** — `curl` resolves `example.com` into IP addresses. The output shows both IPv6 and IPv4 addresses.
2. **Transport connection** — `curl` attempts to connect to an address on TCP port `443`. The IPv6 attempt fails because the environment reports `Network is unreachable`; curl then tries IPv4.
3. **TLS negotiation** — after the TCP connection succeeds, the client and server perform a TLS 1.3 handshake.
4. **Certificate verification** — curl receives the server certificate and verifies that it is valid for `example.com` and chains to a trusted certificate authority in the local trust store.
5. **ALPN negotiation** — Application-Layer Protocol Negotiation selects the application protocol. The server accepts `h2`, meaning HTTP/2.
6. **HTTP request and response** — curl sends `GET /` over the established HTTP/2 connection and receives `HTTP/2 200`.

This is a simplified conceptual sequence. DNS may use a cache, and TLS 1.3 can use session resumption in other circumstances. The important observation here is that the TCP connection was established before the TLS handshake, and the HTTP request followed the successful TLS negotiation.

### IPv6 fallback

The IPv6 connection attempt failed:

```text
Immediate connect fail ... Network is unreachable
```

Curl then tried an IPv4 address and successfully established the connection. This demonstrates address fallback in this run; it does not establish that IPv6 is universally unavailable on the computer or network.

### TLS certificate observations

The output included:

```text
subject: CN=example.com
subjectAltName: "example.com" matches cert's "example.com"
SSL certificate verified via OpenSSL.
```

The hostname matched the certificate's Subject Alternative Name (SAN), and curl reported successful certificate verification.

The negotiated connection also reported:

```text
TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519MLKEM768
```

- `TLSv1.3` is the negotiated TLS protocol version.
- `TLS_AES_256_GCM_SHA384` is the negotiated TLS 1.3 cipher suite.
- `X25519MLKEM768` identifies a hybrid key-exchange group combining X25519 with ML-KEM-768, a post-quantum key-encapsulation mechanism.

The cipher suite and key-exchange group serve different purposes: the cipher suite specifies the symmetric encryption and hashing algorithms for the TLS connection; the key-exchange mechanism helps establish shared key material.

### HTTP/2 and ALPN

```text
ALPN: server accepted h2
using HTTP/2
```

ALPN allows the client and server to agree on the application protocol during the TLS handshake. In this connection, they selected HTTP/2 (`h2`).

The request was displayed as:

```text
> GET / HTTP/2
> :method: GET
> :scheme: https
> :authority: example.com
> :path: /
```

These are HTTP/2 pseudo-headers. They represent the method, scheme, authority (host), and path.

---

## 3. HTTP versus HTTPS

### Commands

```bash
curl -I http://example.com
curl -I https://example.com
```

### Observed HTTP response (trimmed)

```text
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Connection: keep-alive
Server: cloudflare
```

### Observed HTTPS response (trimmed)

```text
HTTP/2 200
content-type: text/html; charset=utf-8
server: cloudflare
```

### What I learned

- The HTTP request used port `80` by default and returned an HTTP/1.1 response.
- The HTTPS request used port `443` by default and negotiated HTTP/2 over TLS.
- In this test, the HTTP URL returned `200 OK`; it did **not** return a `301` or `302` redirect to HTTPS.

This observation applies to the request and response captured during this test. It does not prove that the domain never redirects under other conditions or that it has no HSTS policy. HSTS is communicated through HTTPS responses, so an HTTP response alone cannot establish whether HSTS is configured.

HTTPS protects HTTP traffic with TLS. HTTP itself does not provide that TLS protection.

---

## 4. Understanding HTTP status codes: 200 and 404

### Command

```bash
curl -I https://example.com/does-not-exist
```

### Observed output

```text
HTTP/2 404
content-type: text/html; charset=utf-8
server: cloudflare
```

### What I learned

- `200 OK`: the server successfully handled the request.
- `404 Not Found`: the server could not find a resource matching the requested path.

The 404 is an HTTP response, not a DNS or TCP failure. The connection reached an HTTP server, which returned a status code for the requested resource.

---

## 5. Extracting only the HTTP status code

### Command

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```

### Observed output

```text
200
```

### Option breakdown

- `-s` — silent mode; suppresses the progress meter and ordinary error messages.
- `-o /dev/null` — sends the response body to `/dev/null`, so it is discarded.
- `-w` — prints selected information after the transfer.
- `%{http_code}` — outputs the HTTP response status code.
- `\n` — prints a newline.

This is useful in shell scripts and simple availability checks when I only need the HTTP status code.

---

## 6. Verbose connection details without displaying the response body

### Command

```bash
curl -v -o /dev/null https://example.com
```

### Observed output (trimmed)

```text
* Host example.com:443 was resolved.
* Trying 172.66.147.243:443...
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519MLKEM768
* ALPN: server accepted h2
> GET / HTTP/2
< HTTP/2 200
100 577 0 577 0 0 ...
* Connection #0 to host example.com:443 left intact
```

### What I learned

This combines two useful options:

- `-v` shows connection and protocol details.
- `-o /dev/null` discards the downloaded response body.

The transfer meter reported `577` bytes downloaded in this run. This is the response-body transfer reported by curl, not a measurement of every byte exchanged at the network level. DNS, TCP, TLS, HTTP headers, and other protocol overhead are not represented by that body-size figure.

---

## 7. Downloading content with `wget`

### Commands

```bash
wget http://linuxcommand.org/index.php
wget https://example.com
```

### Observed output (trimmed)

```text
Resolving linuxcommand.org ... 216.105.38.11
Connecting to linuxcommand.org|216.105.38.11|:80... connected.
HTTP request sent, awaiting response... 200 OK
Saving to: 'index.php'
```

```text
Resolving example.com ...
Connecting to example.com|172.66.147.243|:443... connected.
HTTP request sent, awaiting response... 200 OK
Saving to: 'index.html'
```

I then inspected the downloaded file:

```bash
file index.php
```

Observed:

```text
index.php: HTML document, ASCII text
```

And displayed its contents:

```bash
cat index.php
```

The file contained HTML markup, including the page title `LinuxCommand.org: Learn The Linux Command Line. Write Shell Scripts.`

### What I learned

`wget` is designed to retrieve resources and save them to files by default. `curl` is more commonly used to transfer data to standard output or to build and inspect HTTP requests, although it can also save response bodies to files with `-o`.

A filename ending in `.php` does not mean the downloaded file is necessarily PHP source code. In this test, `file` identified the downloaded content as an HTML document.

---

## 8. Cookies and a local HTTP service

I experimented with sending and saving cookies against `127.0.0.1:8000`.

### Commands attempted

```bash
curl -i -b "session=abc123" http://127.0.0.1:8000
curl -i -c jar.txt http://127.0.0.1:8000
```

### Observed result

Both requests failed:

```text
curl: (7) Failed to connect to 127.0.0.1 port 8000
```

I inspected the cookie-jar file:

```bash
cat jar.txt
```

Observed:

```text
# Netscape HTTP Cookie File
# https://curl.se/docs/http-cookies.html
# This file was generated by libcurl! Edit at your own risk.
```

### What I learned

- `127.0.0.1` is the IPv4 loopback address: it refers to the local machine.
- Port `8000` is not a default HTTP port; it must have a service listening on it for the connection to succeed.
- `-b` sends cookies in a request.
- `-c` writes cookies received from the server to a cookie-jar file.

The requests failed before an HTTP response was received. Therefore, these attempts did **not** demonstrate successful cookie transmission to an application or successful cookie storage from a server response. The cookie jar contained only its generated header comments.

A next step is to start a local HTTP server, then repeat the requests against it.

---

## 9. Troubleshooting and mistakes

### Mistake 1 — Using `curl man` instead of `man curl`

Commands attempted:

```bash
curl man
curl help
```

Observed:

```text
curl: (6) Could not resolve host: man
curl: (6) Could not resolve host: help
```

Why it happened: curl interpreted `man` and `help` as hostnames/URLs to contact. They are not curl help options.

Correct ways to access documentation:

```bash
man curl
curl --help
curl --manual
```

### Mistake 2 — Understanding curl error 6

Observed:

```text
curl: (6) Could not resolve host: man
```

Curl error 6 means it could not resolve the supplied hostname. In this case, the command was malformed for the intended purpose: `man` was treated as the host. This was not evidence of a general DNS outage.

### Mistake 3 — Understanding curl error 7

Observed:

```text
curl: (7) Failed to connect to 127.0.0.1 port 8000
```

Curl error 7 means it failed to establish a connection to the target. In this experiment, no local service was accepting the connection on port 8000. This is a connection failure, not an HTTP status code.

### Mistake 4 — Confusing a local service with a remote website

`127.0.0.1` does not refer to `example.com` or another public website. It refers to the local machine. A local web application or server must be running and listening on the specified port before curl can connect to it.

---

## 10. Key concepts learned

| Concept | Evidence from this experiment |
|---|---|
| DNS | `Host example.com:443 was resolved` and IP addresses were displayed. |
| IPv4 / IPv6 | IPv6 connection attempt failed; curl then connected over IPv4. |
| TCP | Curl established a connection to the server on port 443 before TLS. |
| TLS | The verbose output showed a TLS 1.3 handshake and certificate verification. |
| Certificates | The certificate SAN matched `example.com`; curl reported successful verification. |
| ALPN | The server accepted `h2`. |
| HTTP/2 | Curl sent a GET request using HTTP/2 and received `HTTP/2 200`. |
| HTTP status codes | I observed `200` and `404`. |
| HTTP vs HTTPS | The tested HTTP request returned HTTP/1.1 200; HTTPS negotiated HTTP/2 over TLS. |
| Cookies | I learned the purpose of `-b` and `-c`, but the local server test remains incomplete. |
| File retrieval | `wget` downloaded HTML documents that I inspected with `file` and `cat`. |

---

## 11. Next experiments

These are planned exercises, not results demonstrated in this write-up:

1. Start a local HTTP server on port 8000 and repeat the localhost requests.
2. Build a small test endpoint that sets a cookie, then inspect the response with `curl -i` and save the cookie with `-c`.
3. Compare GET and POST requests.
4. Observe HTTP redirects (301, 302, 307, and 308) and inspect them with and without `-L`.
5. Examine 403 Forbidden responses in a controlled test environment.
6. Intercept and inspect requests using Burp Suite.
7. Compare HTTP/1.1 and HTTP/2 behavior where the server supports both.

---

## 12. References

- [curl documentation](https://curl.se/docs/)
- [curl man page](https://curl.se/docs/manpage.html)
- [MDN — HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [MDN — TLS](https://developer.mozilla.org/en-US/docs/Web/Security/Transport_Layer_Security)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9113 — HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)

---

**Author's note:** This is a learning record from hands-on work in WSL2 Ubuntu. It distinguishes observed terminal output from explanations and experiments that are still planned.
