# Content

## bingo's flag

###  -enable-global-cache

bingo will create a global cache on startup, this will take some time.

If your disk io performance is very poor, you can get a good experience on hover, go to definition, find references by set the -enable-global-cache flag to true. 

But this will lead to miss some result for them, because currently bingo only rebuild the global cache when go.mod changes.

So the -enable-global-cache flag is great for reading a large go language project's code, you will have very fast hover, find references,  workspace symbol search etc.
