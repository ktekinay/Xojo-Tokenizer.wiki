The included examples show various tokenizers and interpreters that you can follow as a guide, but there are some dos and don'ts that may not be obvious.

* *DO* prepare the string before calling Parse.
  * Before it is converted to a MemoryBlock, you will need to know what form the bytes will be in.
  * Ensure that the string is of a known encoding, like UTF-8, and trim it if leading and trailing spaces are not importan.
* **DON'T** bother resetting the byte position if you can't find a match. The engine will do that for you.