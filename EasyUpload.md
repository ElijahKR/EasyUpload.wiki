Welcome to the EasyUpload wiki!

Easy Upload  is a Javascript plugin provides an easy way to upload multifile asynchronously.

A File object is a specific kind of a Blob, and can be used in any context that a Blob can. So we can use Blob.slice() to cut a file into to individual slices, and post to server one by one. This makes it possible to upload large files. 
Encapsulate this, and make multiple requests at the same time, we can upload multiple files simultaneously.