The included examples show various tokenizers and interpreters that you can follow as a guide, but there are some dos and don'ts that may not be obvious.

* **DO** prepare the string before calling `Parse`.
  * `Parse` will convert the string to a `MemoryBlock`, as detailed in [Byte By Byte](/ktekinay/Xojo-Tokenizer/wiki/Byte-By-Byte).
  * Before this happens, you will need to know what form the bytes will be in.
  * Ensure that the string is of a known encoding, like UTF-8, and trim it if leading and trailing spaces are not important.
* **DON'T** read past the end of the `MemoryBlock`.
  * Make sure the current `bytePos` is always less than `mb.Size` before attempting to read a byte, and there is enough room to read to the data you desire through the `MemoryBlock` functions. 
  * For example, if the next byte represents an "I", and you figure the next characters must be spell out "Int32", make sure `bytePos` is at least 5 less than `mb.Size`.
* **DO** pay attention to case.
  * If you are looking for "Int32" but will accept "int32", or "INT32", or any other variation, account for the possible differences in case while testing.
  * `mb.StringValue` will extract a string from the `MemoryBlock`, but pay attention to `bytePos`!
* **DON'T** resize the `MemoryBlock` in the `GetNextToken` event. 
  * It is there for analysis only and resizing it will lead to the wrong results.
  * There is no drawback to changing upcoming bytes if you must.
* **DON'T** manipulate the `Token` array in the `GetNextToken` event.
  * The `Token` array is there to provide possible context, but should not be changed in any way.
* **DO** consolidate the `Token` array in your `Interpreter`.
  * The `Interpreter` is there to convert the `Token` stream to a useable form, and that might involve consolidating groups of tokens into something more useable.
  * For example, a calculator might take a group within an equation and convert it to a value.
  * It may replace that group, or anything in that group, with one or more `Tokens` as needed.
  * But **DON'T** replace anything before the start of that group.
* **DON'T** check to see if a token makes sense in the `GetNextToken` event.
  * For example, `GetNextEvent` may return an `EndBlockToken` because that is allowed after that `Token`, but there may be no corresponding `BeginBlockToken`.
  * That's ok, `Parse` or your `Interpreter` should catch that and raise the appropriate exception.