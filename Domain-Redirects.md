This is a very informal spec on Domain Redirects. Comments are welcome at #3.

# Domain Redirects

The service allows any user to:

1. Setup a simple redirect to any new URL they wish
2. By just creating a simple TXT record.

This spec documents the format for the TXT record.

`v=dr1;url=https://github.com/captn3m0/lightsaber/;code=302`

Redirect all requests to `https://github.com/captn3m0/lightsaber/`, with a status code of 302.

- The TXT record must consist of multiple sections, delimited by semicolons(;). 
- Each section is a `key=value` pair.
- The encoding is utf8. 
- Punycode for domain names is permitted, but not required.
- The `url=` is permitted to be left out as the key. That way `v=lr1;https://google.com` is a valid Domain Redirect. -> The value without any key associated will default to the key `url=`.
- The ordering of the tuples (a key-value pair) is arbitary, and not mandated.
- The default status code used, if not provided, is 301.

### Placeholders

Other than basic redirects, the spec provides for placeholders that can be used to generate dynamic redirects. The various placeholders include:

- `{dir}` - The directory of the requested file (from request URI)
- `{file}` - The name of the requested file (from request URI)
- `{fragment}` - The last part of the URL starting with "#"
- `{host}` - The host value on the request
- `{hostonly}` - Same as {host} but without port information
- `{path}` - The path portion of the URL (does not include query string or fragment)
- `{port}` - The client's port
- `{query}` - The query string portion of the URL, without leading "?"
- `{scheme}` - The protocol/scheme used (usually http or https)
- `{uri}` - The request URI (includes path, query string, and fragment)

These can be used inside the `url` tuple to generate dynamic URLs at runtime.