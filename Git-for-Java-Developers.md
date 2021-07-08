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

# Storing and retrieving data 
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
cluttered (pack). We can now get the content back, by running

    # git cat-file -p d670460b4b4aece5915caf5c68d12f560a9fe3e4
    test content

We can put data into the database, and we can get it out. 

# cat-file 
Jumping down a bit in the chapter to [Object Storage](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects#_object_storage)
we learn that the object files are compressed with DEFLATE, and the format is 

    format = header ' ' '\0' content
    header = type length

We can now write our own implementation of `cat-file`

```java
public static void main(String[] args) throws Exception {
    Path gitDir = Paths.get("temp/test/.git");
    Path objectFile = getObjectPath(gitDir, "d670460b4b4aece5915caf5c68d12f560a9fe3e4");
    byte[] uncompressed = deflate(objectFile);
    int idx = indexOf(uncompressed, 0);
    String header = new String(uncompressed, 0, idx, StandardCharsets.UTF_8);
    String content = new String(uncompressed, idx + 1, uncompressed.length - idx - 1, StandardCharsets.UTF_8);
    System.out.println(content);
}

private static Path getObjectPath(Path gitDir, String hash) {
    return gitDir.resolve("objects").resolve(hash.substring(0, 2)).resolve(hash.substring(2));
}

private static byte[] deflate(Path file) throws IOException {
    try(var input = new InflaterInputStream(Files.newInputStream(file))) {
        return input.readAllBytes();
    }
}

private static int indexOf(byte[] arr, int searchElement) {
    for(int i = 0; i < arr.length; i++) {
        if(arr[i] == searchElement) {
            return i;
        }
    }
    return -1;
}
```