# `IART_TRACE_MAX`
* default: `1024`
* value: 1~`isize`

The maximum number of traces for a structure.

If `alloc` is invalid, a slice of that length is created.
# `IART_TRACE_TYPE`
* default: `good`
* value: `good`/`last`/`first`

## good
A system that caused the error is not deleted; instead, the old version that was used as an intermediary is deleted and a new version is installed
## first
When a new one arrives, if the limit is reached, it will skip over the old one instead of overwriting it.
## last
A system where new data overwrites old data.
