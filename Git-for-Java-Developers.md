Behold Git - a database with snapshots. That's about it.

If we want to be a bit more technical we can say that it is a key-value database.
You put in a binary blob, and get a key back. The same binary blob will always return the
same key. On top of that we implement snapshots by creating a file with all the keys
we've put in, together with their file names. Then we put that file in the database, 
and the key we get back we call a snapshot/commit. Anyone who wants to look at your snapshot
only has to lookup the key, get the list and then get the files listed in there.
If we make the key the SHA-1 hash of the binary blob we get "data integrity".

Learning Git can be a bit tricky. There is a lot that does not make sense if you look at is
as a VSC. I gave that up, and decided to learn Git by implementing a Git client. Lets start
with the [Pro Git](https://git-scm.com/book/en/v2) book by Scott Chacon and Ben Straub,
and directly flip to one of the last chapters: [10 Git Internals](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain)

There are two sets of git commands: porcelain and plumbing. The `git checkout` and all 
the other things you've probably heard about are "porcelain" commands. We are not
interested in them now. We'll start with the "plumbing" commands.

# hash-object
We create a new git project and look in the .git/objects directory.

    # git init test
    # ls .git/objects
    info  pack

Not much there. Two subdirectories but no files. We do what the book suggests and run

    # echo 'test content' | git hash-object -w --stdin
    d670460b4b4aece5915caf5c68d12f560a9fe3e4

This command took the content from stdin (--stdin) and wrote it to the database (-w), 
then it wrote the hash of the content plus a header to stdout. If we look in the 
`.git/objects directory`:

    # find .git/objects -type f
    .git/objects/d6/70460b4b4aece5915caf5c68d12f560a9fe3e4

To limit the number of files in the `.git/objects` directory it creates a subdirectory
based on the first two characters in the hash. This should limit the amount of 
subdirectories to 256 (0xff). Presumably there can be an a lot of files in each
subdirectory, but Git has a mechanism for packing files together when it becomes
cluttered (pack).
