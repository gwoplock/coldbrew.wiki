Below is the list of exit codes, their meaning and where they're produced.

---

1. lock file exists
    * this is produced when the lock file used to lock the database exists.
    * may also be produced if permissions are wrong.
    * [produced in main.c on line 31 as of commit 6e5020cc3.](https://github.com/gwoplock/coldbrew/blob/6e5020cc3b695a1ca430094535d5667cb7688f4e/src/main.c#L31)

2. unsupported mode
    * this is produced when a made that should exist per the wiki is used but it hasn't been written yet.
    * by the time of the first release this exit code shouldn't happen
    * [produced in CommandLineParser.c on lines 31-88 as of commit 6e5020cc3](https://github.com/gwoplock/coldbrew/blob/6e5020cc3b695a1ca430094535d5667cb7688f4e/src/commandLine/CommandLineParser.c#L31-L88)

3. mode not in list of valid modes
    * produced if the default case is hit when processing mode options.
    * should never be seen
    * [produced in CommandLineParser.c on line 226 as of commit 6e5020cc3](https://github.com/gwoplock/coldbrew/blob/6e5020cc3b695a1ca430094535d5667cb7688f4e/src/commandLine/CommandLineParser.c#L226)

4. unsupported mode option
    * similar to exit 2 except for mode options
    * [produced in CommandLineParser.c on line 145 as of commit 6e5020cc3](https://github.com/gwoplock/coldbrew/blob/6e5020cc3b695a1ca430094535d5667cb7688f4e/src/commandLine/CommandLineParser.c#L145)