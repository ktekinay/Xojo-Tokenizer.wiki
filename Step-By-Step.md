### Basic

The basic steps are:

* Create `M_Token.Token` subclasses to represent the tokens that might appear in your string.
* Implement the `GetNextToken` event in each that will evaluate the string at its current position and return the next `Token`, or nil if no valid token is found.
* Call `M_Token.Parse` to convert the string into an array of `Token`. Optionally give it an instance of your `M_Token.InterpreterInterface` object to convert the token stream into data.

### Detailed

To create your own tokenizer:

* Create a series of `M_Token.Token` subclasses that represent your tokens.
  * Each `Token` can represent different substrings that mean the same thing, e.g., "Int", "Integer", and "Int32".
  * Use the special subclasses `BeginBlockToken` and `EndBlockToken` to represent blocks in the token stream.
  * Use the special subclass `M_Token.IgnoreThisToken` to represent necessary items in your string that must be present but that do not have to be included in the token stream, e.g., commas.
* In each `Token` subclass, implement the `GetNextToken` event that will test the upcoming characters for a valid string that would logically follow and, if matched, return a new instance of one of your `Token` subclasses.
* Call `M_Token.Parse` on your string and give it an initial `Token` that represents the start of your document (This will not be included in the ultimate token stream).