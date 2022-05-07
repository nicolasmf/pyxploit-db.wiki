# Presentation of PyxploitDB

During the development of another project ([autoPyntest](https://github.com/nicolasmf/autoPyntest)), I needed to check if a certain version of a WordPress Plugin is exploitable. Hence, I visited exploit-db.com to check for some API documentation. I noticed that not only they didn't have any API, but I also couldn't find any python API that was well documented and complete. So I decided to code my own API, and make it as complete and documented as I would have wanted to find during my research. With this thought was born pyxploitdb, my first python package.

# How to use : searchEDB()

## How does it work 

searchEDB is a function that searches exploit-db.com using advanced search, with all possible filters. It uses a get request with all possible fields, with their value