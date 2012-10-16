Some notes taken when reading: http://git-scm.com/book/en/Git-Internals

Git is a simple key-value data store.

Create empty git repo:
```
mkdir git-test
cd git-test
git init
Initialized empty Git repository in /tmp/test/.git/

# List all files and folders etc.
find .git/objects
.git/objects
.git/objects/info
.git/objects/pack

# Search for regular files
find .git/objects -type f
```

Store some content:
```
echo 'test content' | git hash-object -w --stdin
```
