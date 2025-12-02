This is a copy of the upstream CVS repository of "jupp", a fork of "joe" -- Joe's Own Editor.

Note that there is already a GitHub mirror at https://github.com/mirabilos/jupp, which presumably is the original author. However, this has not been updated for some time, and is according to the description suffering from conversion problems, and have had the code changed compared to upstream.

The home page of jupp is http://www.mirbsd.org/jupp (note, https does not work). 

I have extracted this code using:
```
CVS_RSH=ssh git cvsimport -C jupp-cvs -r cvs -k -v -d :ext:_anoncvs@anoncvs.mirbsd.org:/cvs jupp
```

(with help from [this Stackoverflow post](https://stackoverflow.com/questions/11362676/how-to-import-and-keep-updated-a-cvs-repository-in-git/11490134#11490134))

This repo was last updated at:

**2025-12-02**