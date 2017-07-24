It is possible to exclude a folder(s) from checkout and/or updates

```
svn update --set-depth=exclude www
svn update --set-depth=infinity www
```


or take only few needed folders

```bash
svn checkout http://svn.example.com/repos/many-dirs --depth empty
…
$ svn update --set-depth infinity many-dirs/wanted-dir-1
…
$ svn update --set-depth infinity many-dirs/wanted-dir-2
```
from http://svnbook.red-bean.com/nightly/en/svn.advanced.sparsedirs.html
and http://blogs.collab.net/subversion/sparse-directories-now-with-exclusion (SVN 1.6+)