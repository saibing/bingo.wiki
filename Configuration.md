# Content

## bingo's flag

### --trace

print all requests and responses

### --logfile &lt;path&gt;

log both stdout and stderr to a file

### --format-style &lt;style&gt;

which format style is used to format documents. Supported: gofmt and goimports

### --diagnostics-style &lt;style&gt;

which diagnostics style is used to diagnostics current document. Supported: none, instant, onsave.
###  --enable-global-cache

bingo will create a global cache on startup, this will take some time.

If your disk io performance is very poor, you can get a good experience on hover, go to definition, find references by set the -enable-global-cache flag to true. 

But this will lead to miss some result for them, because currently bingo only rebuild the global cache when go.mod changes.

So the -enable-global-cache flag is great for reading a large go language project's code, you will have very fast hover, find references,  workspace symbol search etc.
