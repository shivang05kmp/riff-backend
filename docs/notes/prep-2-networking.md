# Prep 2 — Networking for backend engineers

Run on 2026-12-07, macOS 27.2.1, Python 3.9.6, curl 8.7.1, `dig` 9.10.6.
Lab: a throwaway folder with one `index.html` (`<h1>hello riff</h1>`), served by `python3 -m http.server`.

## 1. A real HTTP exchange (`curl -v`)

```
$ curl -v http://localhost:8000/
* Host localhost:8000 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8000...
* Connected to localhost (::1) port 8000
> GET / HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/8.7.1
> Accept: */*
>
* Request completely sent off
* HTTP 1.0, assume close after body
< HTTP/1.0 200 OK
< Server: SimpleHTTP/0.6 Python/3.9.6
< Date: Mon, 07 Dec 2026 12:19:20 GMT
< Content-type: text/html
< Content-Length: 20
< Last-Modified: Mon, 07 Dec 2026 12:19:19 GMT
<
* Closing connection
<h1>hello riff</h1>
```

- `>` = what I sent, `<` = what came back, `*` = curl's own notes.
- `localhost` resolved to both `::1` and `127.0.0.1`; curl tried IPv6 (`::1`) first.
- The empty `>` line ends the request headers. The empty `<` line separates the response headers from the body.
- The server answers `HTTP/1.0`, so it closes the connection after one response ("assume close after body").
- `Content-Length: 20` = the 19 characters of `<h1>hello riff</h1>` + the newline `echo` added.

A missing file: `curl -v http://localhost:8000/nope` → `< HTTP/1.0 404 File not found`.

Server log (Tab A), one line per request:

```
::1 - - [07/Dec/2026 17:49:20] "GET / HTTP/1.1" 200 -
::1 - - [07/Dec/2026 17:49:20] "GET /nope HTTP/1.1" 404 -
```

## 2. The TCP socket behind it

```
$ lsof -nP -iTCP:8000 -sTCP:LISTEN
COMMAND   PID    USER   FD   TYPE  ...  NODE NAME
Python  72985 shivang    5u  IPv6  ...   TCP *:8000 (LISTEN)

$ nc -zv localhost 8000
Connection to localhost port 8000 [tcp/irdmi] succeeded!
```

`*:8000` = listening on every address. `irdmi` is just the name `/etc/services` gives port 8000; it means nothing here.

## 3. HTTP typed by hand with `nc`

```
$ printf 'GET / HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n' | nc localhost 8000
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.9.6
Date: Mon, 07 Dec 2026 12:19:20 GMT
Content-type: text/html
Content-Length: 20
Last-Modified: Mon, 07 Dec 2026 12:19:19 GMT

<h1>hello riff</h1>
```

Interactive version: `nc -c localhost 8000`, type `GET / HTTP/1.1`, `Host: localhost`, then an empty line.
`-c` makes macOS's `nc` send `\r\n` line endings, which HTTP requires.

A typo in the method (`GTE / HTTP/1.1`) gets:

```
HTTP/1.0 501 Unsupported method ('GTE')
```

The server only understands the exact grammar. (A broken request *line* gives `400 Bad request`. A well-formed line with an unknown method gives `501`.)

## 4. localhost vs 0.0.0.0

Two servers at once: `:8000` on all addresses, `:8001` with `--bind 127.0.0.1`. My Wi-Fi IP (`ipconfig getifaddr en0`) was `192.168.2.250`.

| URL | Result |
|---|---|
| `http://192.168.2.250:8000/` | `200` |
| `http://192.168.2.250:8001/` | `000`: `curl: (7) Failed to connect … Couldn't connect to server` |
| `http://127.0.0.1:8001/` | `200` |

`lsof` showed the difference: `TCP *:8000 (LISTEN)` vs `TCP 127.0.0.1:8001 (LISTEN)`.
Android parallel: the emulator's `10.0.2.2` maps to the Mac's `127.0.0.1`, so it reaches both servers. A real phone on the same Wi-Fi uses `192.168.2.250`, so it only reaches `:8000`.

## 5. NAT

```
$ ipconfig getifaddr en0
192.168.2.250                      # private (192.168.x.x), only means something inside my home
$ curl -s https://checkip.amazonaws.com
<my public IP, redacted>           # what the internet sees, after the router's NAT
```

Router (default gateway): `192.168.1.1`. Two different addresses → NAT sits in between.

## 6. DNS with `dig`

```
$ dig open.spotify.com
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 39186
;; QUESTION SECTION:
;open.spotify.com.              IN  A

;; ANSWER SECTION:
open.spotify.com.            1  IN  CNAME  atc.spotify.map.fastly.net.
atc.spotify.map.fastly.net. 49  IN  A      151.101.67.42
atc.spotify.map.fastly.net. 49  IN  A      151.101.195.42
atc.spotify.map.fastly.net. 49  IN  A      151.101.3.42
atc.spotify.map.fastly.net. 49  IN  A      151.101.131.42

;; Query time: 14 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
```

- `open.spotify.com` is a CNAME (alias) to Fastly, a CDN. Fastly hands out 4 IPv4 addresses.
- The number after each name is the TTL in seconds: how long a resolver may cache the answer.
- `SERVER: 8.8.8.8#53` = I asked Google Public DNS on port 53. My Mac is set to `8.8.8.8` / `8.8.4.4` (`scutil --dns`), not the router.
- `dig +short spotify.com AAAA` → `2600:1901:1:7c5::` (an IPv6 address; `open.spotify.com` above only has `A` records through Fastly).

### Walking the tree

`dig +trace spotify.com` stopped after one line (`Received 28 bytes from 8.8.8.8`), so I did the walk by hand with `+norecurse` (ask one server, don't let it go and look elsewhere):

```
$ dig +norecurse @198.41.0.4 spotify.com NS     # a.root-servers.net
com.          172800 IN NS l.gtld-servers.net.   # root: "ask the .com servers"
$ dig +norecurse @192.5.6.30 spotify.com NS     # a.gtld-servers.net
spotify.com.  172800 IN NS dns1.p07.nsone.net.   # .com: "ask Spotify's own servers"
spotify.com.  172800 IN NS ns-cloud-a1.googledomains.com.
$ dig +norecurse @dns1.p07.nsone.net open.spotify.com
open.spotify.com. 300 IN CNAME atc.spotify.map.fastly.net.   # the real answer
```

The authoritative TTL is `300`. Google's cached copy showed `1`: a cache counts the TTL down and asks again when it hits 0.

## Notes

1. HTTP is just text over a TCP socket: a request line, headers, an empty line. I can speak it with `nc`.
2. Who can reach a server depends on its bind address: `*:port` for everyone, `127.0.0.1:port` for this machine only. Check it with `lsof -nP -iTCP:<port> -sTCP:LISTEN`.
3. Surprise: `open.spotify.com` isn't served by Spotify at all. It's a CNAME to Fastly's CDN, and the TTL is tiny (300 s at the source).
4. Surprise: a mistyped method gives `501`, not `400`. And `dig +trace` can fail on my network while the manual walk works.
5. Still fuzzy: how one public IP serves many sites (the `Host` header? TLS SNI?), and what exactly sits between my router and `8.8.8.8`.
