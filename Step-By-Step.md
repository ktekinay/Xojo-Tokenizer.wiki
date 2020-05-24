### Basic

The basic steps are:

* Create `M_Token.Token` subclasses to represent the tokens that might appear in your string.
* Implement the `GetNextToken` event in each that will evaluate the string at its current position and return the next `Token`, or nil if no valid token is found.
* Call `M_Token.Parse` to convert the string into an array of `Token`. Optionally give it an instance of your `M_Token.InterpreterInterface` object to convert the token stream into data.

### Detailed

To create your own tokenizer:

* Create a series of `M_Token.Token` subclasses that represent your tokens.
  * Each `Token` represents a character or series of characters in your string. For example, you might create a `ValueToken` that represents a number and an `OperatorToken` to represent an operator like "+" or "/".
  * Each `Token` can represent different substrings that mean the same thing, e.g., "Int", "Integer", and "Int32".
  * Use the special subclasses `BeginBlockToken` and `EndBlockToken` to represent blocks in the token stream.
  * Use the special subclass `M_Token.IgnoreThisToken` to represent necessary items in your string that must be present but that do not have to be included in the token stream, e.g., commas.
* In each `Token` subclass, implement the `GetNextToken` event.
  * This will test the upcoming characters for a valid string that would logically follow.
  * If matched, you will return a new instance of one of your `Token` subclasses and set the `bytePos` parameter to a point after that string, preferably at the start of the next potential token.
  * If a match can't be found, you will return `Nil` to stop the process.
* Call `M_Token.Parse` on your string to convert it to an array of `Token`.
  * Give it an initial `Token` that represents the start of your document.
    * If this initial token is a `BeginBlockToken`, it will be the first token in the stream. Otherwise, the first `Token` it produces will be the first in the stream.
    * If the initial `Token` is a `BeginBlockToken`, and you want the last token in the stream to be its corresponding `EndBlockToken`, implement the `CorrespondingEndBlockToken` event in that subclass. It need only return a new instance of the corresponding `EndBlockToken` subclass.
  * You may optionally provide a `tag` parameter.
    * The `tag` is a Variant and can be anything you desire.
    * It will be sent to each `Token.GetNextToken` event and to `Interpreter.Interpret` (see below).
    * You can use the `tag` to adjust the behavior of the parser or send messages from one `Token` to the next, or to the `Interpreter`.
  * You may optionally provide an `Interpreter` subclass or an object that has implemented the `InterpreterInterface` interface.
    * The `Interpreter` will be called every time an `EndBlockToken` is encountered and again at the end of the string.
    * It may manipulate or consolidate the `Token` stream within its block. For example, given a string "(4+5)*2", a calculator will be called after the closing parenthesis and may replace the first five tokens, defined as `BeginGroupToken`, `ValueToken`, `OperatorToken`, `ValueToken`, and `EndGroupToken`, with a single `ValueToken` whose value is 9.

See the [API](/ktekinay/Xojo-Tokenizer/wiki/API) section for more details.