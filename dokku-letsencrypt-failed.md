## not access http://example.com/.well-known/acme-challenge/X
We need `port 80` to finish the ACME challenge. Do make sure your app is exposing port 80.

```shell
$ dokku proxy:report react
=====> react proxy information
       Proxy enabled:                 true
       Proxy port map:                http:5000:5000
       Proxy type:                    nginx
```

To fix, run
```
dokku proxy:ports-set react http:80:5000
```
The correct report will be
```
=====> react proxy information
       Proxy enabled:                 true
       Proxy port map:                http:80:5000
       Proxy type:                    nginx
```

