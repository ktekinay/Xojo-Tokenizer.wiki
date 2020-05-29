The `Parse` function will convert your string to a `MemoryBlock`, and each `Token.GetNextToken` event will be called with that `MemoryBlock`, a `Ptr` to the `MemoryBlock`, and a byte position that your code will update. 

Why do it this way instead of, say, an array of characters or the string itself?

Speed.

Testing bytes in a `MemoryBlock` through a `Ptr` is really fast as the `Ptr` operations are operators, not functions. You can access memory directly instead of copying bytes as you would with a string. 

The drawback is that it's harder to deal with, especially if you've never used a `MemoryBlock`, and you must take precautions to prevent weird errors or even crashes, like manually checking your position to make sure you won't read past the end of the `MemoryBlock`. But the ultimate payoff should be worth it.

_(But shh, don't talk about the [Dirty Little Secret](/ktekinay/Xojo-Tokenizer/wiki/Dirty-Little-Secret).)_