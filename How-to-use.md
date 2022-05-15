# searchEDB()

## General overview

_**searchEDB**_ is a function that searches exploit-db.com using advanced search, with all possible filters. It uses a get request with all possible fields, with their value initialized as blank. With this, the function offers the complete choice of filters, hence is very flexible.
The function returns an array with the exploit's characteristics, and can also print the result in a table by toggling the __print_ argument.

## Arguments

```python
def searchEDB(
    title: str = "",
    nb_results: int = 10,
    _type: str = "",
    platform: str = "",
    port: int | str = "",
    content: str = "",
    author: str = "",
    tag: int | str = "",
    tag_verify: bool = True,
    verified: bool = "",
    hasapp: bool = "",
    nomsf: bool = "",
    _print: bool = False,
) -> list:
```

`title` - The title or description of the exploit.

`nb_results` - The maximum number of results to print/return.

`_type` - The exploit type. 

Possible types are :

[dos, local, remote, shellcode, papers, webapps].

`platform` - The platform in which the exploit is written.

`port` - The exploit target port.

`content` - The exploit content. **Warning, may increase response time**.

`author` - The exploit's author.

`tag` - The exploit's tag.

Possible tags are : 

[WordPress Core, Metasploit Framework (MSF), WordPress Plugin, SQL Injection (SQLi), Cross-Site Scripting (XSS), File Inclusion (LFI/RFI), Cross-Site Request Forgery (CSRF), Denial of Service (DoS), Code Injection, Command Injection, Authentication Bypass / Credentials Bypass (AB/CB), Client Side, Use After Free (UAF), Out Of Bounds, Remote, Local, XML External Entity (XXE), Integer Overflow, Server-Side Request Forgery (SSRF), Race Condition, NULL Pointer Dereference, Malware, Buffer Overflow, Heap Overflow, Type Confusion, Object Injection, Bug Report, Console, Pwn2Own, Traversal, Deserialization].

`tag_verify` - Make user choose between different tags if the tag string in argument is contained in multiple possible tags, or checks if no tags were found with the user input.

`verified` - Search only verified / unverified exploits.

`hasapp` - Search only exploits that have / don't have  a vulnerable application attached.

`nomsf` - Search only exploits that use / don't use Metasploit Framework.

`_print` - Switch to print a table with results.


## Returns

Returns a list of the exploits' information using this template :

[id, description, type, platform, date_published, verified, port, tag_if_any, author, link]

If multiple exploits are found, returns a list of lists.

## Practical

### Searching for Gitlab v14.9 exploits written in ruby.

```python
import pyxploitdb

gitlab_14_9 = pyxploitdb.searchEDB("Gitlab 14.9", platform="ruby", _print=False)
```

### Searching for 15 exploits written in python

```python
import pyxploitdb

python_exploits = pyxploitdb.searchEDB(platform="python", nb_results=15)
```

***

# searchCVE()

## General overview

_**searchCVE**_ is a function that gathers information about a CVE on exploit-db.com. It uses a get request with only the CVE field, because a CVE being unique, using filters is not helpful.

## Arguments

`cve` - The CVE to search. The argument can be given in 2 different forms : CVE-1234-1234 or 1234-1234.

## Returns

Returns a list of the CVE's characteristics using this template :

[id, description, type, platform, date_published, verified, tag_if_any, author, link]

## Practical

### Searching for Eternal Blue POC.

```python
import pyxploitdb

eternal_blue = pyxploitdb.searchCVE("CVE-2017-0144")
```