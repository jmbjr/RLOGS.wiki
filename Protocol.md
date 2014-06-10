## HTTP protocol for webtiles
* Keep it simple -- gzipped JSON?  How efficient is this?
* Available bandwidth per client update in bytes = (Target connection speed in kB/sec) * ((Max acceptable latency in ms) - (Total client/server processing time in ms))
* Ballpark figures: 500 kB/sec connection, 40 ms acceptable latency, 20 ms processing time = 10 kB per update (plenty?)
* Plausible to gzip websocket data?  What about multiple JSON digests over single connection?

## Digest requirements
* TODO