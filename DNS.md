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

# JASER DNS

JASER has an implementation of DNS protocole for sever. It is able to resolve DNS request from DNS resolver.

## Non-recursive resolution 

JASER supports the non-recursive resolution. In this purpose, the server reads, on start, files containing known domain name. These files are called __master files__.

### Master file

Master files are plain text files, which contain all domain name known by the server, they are read once when the server starts.

The server is able to read multiple file, so you can split by domain.

#### Structure

Each lines in the master file are an entry, they are defined by: a domain name, a DNS class, a DNS record type, a TTL and values.

For example: 
```
www.example.com. 150 IN A 192.168.1.50
```
- `www.example.com.` is the domain name
- `150` is the TTL (time to live) of the record in second
- `IN` is the DNS class (IN = internet)
- `A` is the record type (A = IPv4 address)
- `192.168.1.50` is the data, it depends on the record type

> Note:
> - The period at the end of domain name marks it as absolute.
> - Domain name without period at the end are relative, they are concatenated to origin domain
> - It is possible to write the class before the TTL. 
> - Domaine name can be omit, the origin domain will be used

#### Control

It exists some control, they start with a `$`:
- `$ORIGIN <domain-name>`: Defines the origin domain
- `$INCLUDE <file>`: Includes a file into the current master file 
- `$TTL <ttl>`: Defines default TTL value
- `$CLASS <class>`: Defines default class value

> Note:
> - When TTL and class default values are define, they can be omitted
> - The file name defines the origin domain

#### Comment

It is possible to add comment which will be ignored. Use `;` to delimit a comment wherever you want in the master file.

#### Complete example

```
; ZONE example.com for IN class
$TTL 20
$CLASS IN
      150 IN SOA ns1.example.com. hostmaster.example.com. 1 1 1 1 1
      150 IN A 192.168.0.1
forum 150 IN A 192.168.0.1
          IN AAA 8888:9999:aaaa:bbbb:cccc:dddd:eeee:ffff
          IN 150 MX 10 mail.example.com ; TTL after class
      150    NS ns1.example.com
             TXT "1|localhost test"
ns1   150 IN A 192.168.0.1

; ZONE example.com for IN class
test.example.fr. 150 IN A 192.168.0.1

; ZONE example.com for IN class
$ORIGIN example.be.
 150 IN A 192.168.0.1

; ZONE sub.example.com for IN class
$INCLUDE sub.example.com.zone
example.com. 150 IN CNAME www.example.com
```