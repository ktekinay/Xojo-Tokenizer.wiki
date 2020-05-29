As discussed in [Byte By Byte](/ktekinay/Xojo-Tokenizer/wiki/Byte-By-Byte), `M_Token` uses `MemoryBlock` and `Ptr` in  the `Token.GetNextToken` event, and expects you to advance the `bytePos`.

But there is nothing that forces you to do that. All the engine wants is the next `Token` subclass and it doesn't care how you get there as long as, eventually, `bytePos` is set so something past the last byte of the `MemoryBlock`.

So you could, for example, ignore the given parameters and supply the information you need in the `tag`, like the original string or perhaps an array of string, and maybe your own pointer, and returns the tokens each time the event it called. When you reach the end of your data, set `bytePos = mb.Size` and the engine will continue on its merry way.