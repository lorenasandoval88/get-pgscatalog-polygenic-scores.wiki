The limitStorage function is a cache eviction manager for LocalForage (IndexedDB) storage. Here's what it does:

Scans all stored entries with the pgs:id- key prefix, tallying their byte sizes.
Exits early if the total is under the 300 MB cap (MAX_PGS_CACHE_BYTES).
If over the limit, it evicts entries in this priority order:
First: entries whose PGS IDs are not in the current request (stale/unneeded cache) — oldest first.
Then (only if still over): entries whose IDs are in the current request — oldest first.
Stops evicting as soon as total storage drops below 300 MB.
In short: it keeps the IndexedDB cache from exceeding 300 MB by preferentially removing old, unrequested PGS score files before touching currently-needed ones.


