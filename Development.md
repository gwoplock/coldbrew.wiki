Before you contribute, make sure you read the [Style Guide](https://github.com/gwoplock/coldbrew/blob/master/STYLEGUIDE.rst).

Follow this [Branching Model](http://nvie.com/posts/a-successful-git-branching-model/).
Some modifications: 
* We wont have release branches
* branch diffs, ours = theirs
    * master = dev, tested in feature branch
    * known good = tested in master, all merges will be squashed into one commit
    * release = master, branch containing the final code for each release, merged on release