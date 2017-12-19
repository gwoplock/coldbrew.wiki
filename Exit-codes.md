Below is the list of exit codes, their meaning and where they're produced.

---

1. lock file exists
    * this is produced when the lock file used to lock the database exists.
    * may also be produced if permissions are wrong.
    * [produced in main.c on line 27 as of commit b1bd930.](https://github.com/gwoplock/coldbrew/blob/b1bd9308a0f99255a6b985786e897dddc73fa9a5/src/main.c#L27)