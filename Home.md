Behold Git - a database with snapshots. That's about it.

If we want to be a bit more technical we can say that it is a key-value database.
You put in a binary blob, and get a key back. The same binary blob will always return the
same key. On top of that we implement snapshots by creating a file with all the keys
we've put in, together with their file names. Then we put that file in the database, 
and the key we get back we call a snapshot/commit. Anyone who wants to look at your snapshot
only has to lookup the key, get the list and then get the files listed in there.
If we make the key the SHA256 hash of the binary blob we get "data integrity".

Learning Git can be a bit tricky. There is a lot that does not make sense if you look at is
as a VSC. I gave that up, and decided to learn Git by implementing a Git client. Lets start
with the [Pro Git](https://git-scm.com/book/en/v2) book by Scott Chacon and Ben Straub,
and directly flip to one of the last chapters: [10 Git Internals](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain)