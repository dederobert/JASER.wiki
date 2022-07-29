# DNS server

## Introduction about DNS

> This is a quick explanation of main DNS' concept, please rely on more official documentation for more details

DNS (Domain name service) is used to resolve domain name. For example, when you try to access to GitHub website (`github.com`), your computer has to resolve the domain name `github.com` into the IP address of the GitHub's web server.

In order to resolve the domain name, computer has a DNS resolver which is in charge of resolve the IP address. It mades requests to DNS server. There is two way for a server to answer a request:
- it can know the requested domain name (the information is recorded in its data)
- it can request another domaine name server

It exists two way to resolve domaine name:
- non-recursively
- recursively

### Non-recursive resolution

When a server receives a non-recursive request, it tries to resolve it (from its data or by calling another servers) and gives as response the full resolution. It's usually this mode computer use to request resolution.

### Recursive resolution 

When a server receives a recursive request, it tries to resolve it partially and gives as response the next server to request to.

Example:

If you request resolution of `forum.super-website.super-company.com`, the resolution will follow this steps:
- We ask the server in charge of `.com` for the server responsible of `super-company.com`
- We ask the server in charge of `super-company.com` for the server responsible of `super-website.super-company.com`
- We ask the server in charge of `super-website.super-company.com` for the resolution of `forum.super-website.super-company.com`